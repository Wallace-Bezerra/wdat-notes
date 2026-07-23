# 02 — API e Código

SDK `0.8.0`. Snippets de áudio são **literais da documentação**; os de câmera foram montados
a partir dos nomes de API documentados (assinaturas exatas ficam na API reference 0.8).

---

## Instalação

**Android** — GitHub Packages (exige um Personal Access Token):

```
com.meta.wearables:core:0.8.0
com.meta.wearables:camera:0.8.0
com.meta.wearables:display:0.8.0
com.meta.wearables:mockdevice:0.8.0
```

**iOS** — Swift Package Manager: `https://github.com/facebook/meta-wearables-dat-ios`

```swift
import MWDATCore
import MWDATCamera
```

### Manifesto / Info.plist

```xml
<!-- AndroidManifest.xml -->
<meta-data android:name="com.meta.wearables.APPLICATION_ID" android:value="..." />
<meta-data android:name="com.meta.wearables.CLIENT_TOKEN"   android:value="..." />
<!-- permissões: BLUETOOTH, INTERNET, CAMERA -->
<!-- intent-filter com o seu URI scheme, para o app Meta AI fazer callback -->
```

iOS `Info.plist`: `AppLinkURLScheme`, `MetaAppID`, `ClientToken`, `TeamID`,
`UISupportedExternalAccessoryProtocols` e background mode de Bluetooth.

> ⚠️ Bundle ID no iOS **não aceita hífen** (`-`).

---

## Fluxo completo — Android / Kotlin

```kotlin
// 1. Inicialização — uma vez, no startup do app
Wearables.initialize(context)
// Chamar qualquer outra API antes disso → WearablesError.NOT_INITIALIZED

// 2. Registro no app Meta AI — uma vez por usuário
Wearables.startRegistration(activity)
Wearables.registrationState.collect { state -> /* ... */ }

// 3. Permissão
val status = Wearables.checkPermissionStatus(Permission.CAMERA)
// se negada → disparar via contract launcher do SDK

// 4. Sessão
val session = Wearables.createSession(AutoDeviceSelector())
session.state.collect { state ->
    when (state) {
        STARTED -> { /* trabalhe */ }
        PAUSED  -> { /* segure — NÃO tente reiniciar */ }
        STOPPED -> { /* libere recursos */ }
    }
}

// 5. Stream
val stream = session.addStream(
    StreamConfiguration(
        quality   = LOW,   // HIGH 720x1280 | MEDIUM 504x896 | LOW 360x640
        frameRate = 2      // 2, 7, 15, 24, 30
    )
)
stream.state.collect { /* ... */ }
stream.videoStream.collect { frame -> /* Flow contínuo de frames */ }

// 6. Foto — exige stream ativo
val photo = stream.capturePhoto()
```

## Fluxo completo — iOS / Swift

```swift
Wearables.configure()                                   // no launch

Wearables.shared.startRegistration()
// observar: registrationStateStream() e devicesStream()

try await Wearables.shared.requestPermission(.camera)
let session = try await Wearables.shared.createSession(deviceSelector: ...)

for await state in session.stateStream() { /* STARTED / PAUSED / STOPPED */ }

let stream = try await session.addStream(StreamConfiguration(...))  // .high/.medium/.low
// frames  → videoFramePublisher
// fotos   → photoDataPublisher
try await stream.capturePhoto(format: .jpeg)
```

---

## Áudio — código literal da documentação

### A2DP: tocar áudio nos óculos (alta fidelidade)

```swift
import AVFoundation

let audioSession = AVAudioSession.sharedInstance()
try audioSession.setCategory(.playback, mode: .default, options: [])
try audioSession.setActive(true, options: .notifyOthersOnDeactivation)

let player = try AVAudioPlayer(contentsOf: audioFileURL)
player.play()
```

Confirmar que a saída realmente foi para os óculos:

```swift
let hasA2DPOutput = audioSession.currentRoute.outputs.contains {
    $0.portType == .bluetoothA2DP
}
```

### HFP: capturar o microfone (8 kHz, beamformed)

```swift
let granted = await withCheckedContinuation { continuation in
    AVAudioApplication.requestRecordPermission { granted in
        continuation.resume(returning: granted)
    }
}
guard granted else { return }

let audioSession = AVAudioSession.sharedInstance()
try audioSession.setCategory(.playAndRecord, mode: .default, options: [.allowBluetoothHFP])
try audioSession.setActive(true, options: .notifyOthersOnDeactivation)

if let hfpInput = audioSession.availableInputs?.first(where: { $0.portType == .bluetoothHFP }) {
    try audioSession.setPreferredInput(hfpInput)
}

let audioEngine = AVAudioEngine()
let inputNode = audioEngine.inputNode
let format = inputNode.inputFormat(forBus: 0)

inputNode.installTap(onBus: 0, bufferSize: 1024, format: format) { buffer, _ in
    handleAudioBuffer(buffer)
}
audioEngine.prepare()
try audioEngine.start()
```

### ⚠️ Regra de ouro: áudio ANTES da câmera

> Doc: *"Ao usar HFP com um stream de câmera do DAT, o microfone HFP precisa estar
> completamente configurado **antes** de o stream começar."*

E a rota precisa de tempo para estabilizar:

```swift
try await Task.sleep(nanoseconds: 2 * NSEC_PER_SEC)

let hasHFPRoute = audioSession.currentRoute.inputs.contains { $0.portType == .bluetoothHFP }
guard hasHFPRoute else {
    audioEngine.stop()
    try audioSession.setActive(false, options: .notifyOthersOnDeactivation)
    throw MyError.hfpRouteUnavailable
}
```

Limpeza:

```swift
inputNode.removeTap(onBus: 0)
audioEngine.stop()
try audioSession.setActive(false, options: .notifyOthersOnDeactivation)
```

### Android: rotear para SCO/HFP (API 31+)

```kotlin
private fun routeAudioToBluetooth(context: Context): Boolean {
  if (Build.VERSION.SDK_INT < Build.VERSION_CODES.S) return false

  val audioManager = context.getSystemService(AudioManager::class.java)
  val devices = audioManager.availableCommunicationDevices
  val selectedDevice = devices.firstOrNull {
      it.type == AudioDeviceInfo.TYPE_BLUETOOTH_SCO
  } ?: return false

  audioManager.mode = AudioManager.MODE_IN_COMMUNICATION
  return audioManager.setCommunicationDevice(selectedDevice)
}
```

---

## Padrão de loop recomendado (voz → foto → resposta)

```
1. Wearables.initialize()                    [uma vez]
2. startRegistration()                       [uma vez por usuário]
3. requestPermission(CAMERA)
4. configura HFP  ──────────────────► ⚠️ ANTES do stream
5. sleep 2s + valida rota HFP
6. createSession(AutoDeviceSelector())
7. observa session.state

   loop:
     a. escuta comando            [HFP 8 kHz]
     b. addStream(perfil, fps)    [janela curta]
     c. capturePhoto()
     d. fecha o stream            ← bateria + evita o bug de streams > 1 min
     e. troca para A2DP e responde [48 kHz, frase curta]
     f. volta para HFP
```

Como HFP e A2DP são excludentes, a interação é **half-duplex**: escuta → processa → fala →
volta a escutar. Nunca desenhe algo que exija ouvir e falar ao mesmo tempo.

---

## Mock Device Kit — construa sem hardware

**É por aqui que se começa.** Simula registro, permissões, streaming, captura de foto,
gestos e mudanças de estado.

### Modo interativo (app de exemplo)

1. Rodar o app de exemplo **CameraAccess** em debug
2. Tocar no ícone da joaninha 🐞 → folha do Mock Device Kit
3. **Enable MockDeviceKit**
4. **Pair RayBan Meta** → dispositivo simulado
5. Alternar **Power**, **Don** (usando), **Unfold** — o aparelho precisa estar ligado e
   "vestido" para transmitir

Suporta até **3 dispositivos simulados** simultaneamente.
Fonte de imagem: câmera do celular (frontal/traseira) ou **arquivo de vídeo em h265**.
(O exemplo Android **não** converte o vídeo automaticamente; o iOS converte.)

### Em testes automatizados (Android)

```kotlin
val mockDeviceKit = MockDeviceKit.getInstance(context)   // MockDeviceKitInterface

mockDeviceKit.enable()                                    // setup
val result = mockDeviceKit.pairGlasses(GlassesModel.RAYBAN_META)

val camera = device.services.camera                       // streaming e captura

mockDeviceKit.disable()                                   // teardown
```

Permissões em teste (`BLUETOOTH_CONNECT`, `CAMERA`) são concedidas por comando de shell.
Padrão recomendado: uma classe base/rule reutilizável que configura o MDK, concede
permissões e reseta o estado.

---

## MCP oficial de documentação

A Meta publica um servidor MCP com busca semântica na doc — útil dentro do Claude Code:

```bash
claude mcp add --transport http wearables https://mcp.developer.meta.com/wearables
```

Ferramenta exposta: `search_dat_docs`. Endpoint público: `https://mcp.developer.meta.com/wearables`

A doc também traz guias prontos de desenvolvimento assistido para **Claude Code**, Codex,
GitHub Copilot, Cursor e um `AGENTS.md` de referência.

---

## Canais de release e distribuição

- **Versões** seguem semver e registram nome do produto, ícone e permissões
- **Canais** controlam quem recebe qual versão — hoje **apenas por convite**
- Um canal comporta **uma versão por vez**; a mesma versão pode ir para vários canais
- Testadores são convidados **por e-mail já vinculado a uma conta Meta**
- Remover um usuário do canal **não** desregistra o app dele no Meta AI
- Publicação na App Store ainda não é suportada — use canais de release
