# 01 — Hardware e Capacidades

Tudo que o Meta Wearables Device Access Toolkit (DAT) expõe, versão **0.8.0**.

---

## Dispositivos suportados

| Modelo | Tem display? | Observação |
|---|---|---|
| Ray-Ban Meta (Gen 1) | ❌ | |
| Ray-Ban Meta (Gen 2) | ❌ | |
| Ray-Ban Meta Optics | ❌ | lentes de grau |
| **Meta Ray-Ban Display** | ✅ 600×600 | único com tela |
| Oakley Meta HSTN | ❌ | |
| Oakley Meta Vanguard | ❌ | |

> ⚠️ **O programa AI Glasses Brasil usa o Wayfarer, sem display.** Toda a interação é
> visão + voz, com resposta por áudio. O módulo de display está fora de escopo.

## Plataformas

| | Mínimo | IDE |
|---|---|---|
| iOS | 15.2+ | Xcode 14.0+ |
| Android | 10+ (API 29) | Android Studio Flamingo+ |

Módulos do SDK: `core`, `camera`, `display`, `mockdevice` — todos em `0.8.0`.

---

## 📷 Câmera

### Streaming

`StreamConfiguration` aceita três perfis de resolução:

| Perfil | Resolução |
|---|---|
| `HIGH` | 720 × 1280 |
| `MEDIUM` | 504 × 896 |
| `LOW` | 360 × 640 |

**Frame rates válidos:** `2`, `7`, `15`, `24`, `30` FPS.

**Escada adaptativa automática:** se a banda do Bluetooth apertar, o SDK derruba a
resolução um degrau; se ainda apertar, derruba o frame rate — **mas nunca abaixo de 15 fps**.

> Aviso literal da doc: *"A imagem entregue ao seu app pode parecer de qualidade inferior
> à esperada, mesmo quando a resolução reporta HIGH ou MEDIUM. Isso se deve à compressão
> por frame que se adapta à banda disponível do Bluetooth Classic."*

### Captura de foto

- `capturePhoto()` (Android) / `capturePhoto(format: .jpeg)` (iOS)
- ⚠️ **Só funciona com um stream ativo.** Não existe foto avulsa.
- iOS entrega via `photoDataPublisher`; Android retorna direto.
- Resolução da foto **não documentada** — verificar na API reference 0.8.

### Entrega de frames

- Android: `stream.videoStream.collect { frame -> }` (Flow contínuo)
- iOS: `videoFramePublisher` (Combine)
- Entrega depende da conectividade Bluetooth óculos↔celular.

### Guia prático de configuração

| Tarefa | Perfil recomendado |
|---|---|
| Classificar cena, detectar objeto | `LOW` @ 2 fps |
| OCR (etiqueta, preço, nº de série) | `HIGH` @ 2–7 fps |
| Movimento (cadência, gesto) | `MEDIUM` @ 15 fps |

---

## 🎙️ Microfone

- Perfil **HFP** sobre Bluetooth
- **8 kHz, mono**
- **Beamforming que isola a voz de quem está usando** — reduz de propósito o som ambiente
  e outras pessoas
- Buffers **PCM crus**
  - iOS: `AVAudioEngine` + `installTap`
  - Android: `AudioManager.setCommunicationDevice()` (API 31+, `TYPE_BLUETOOTH_SCO`)

**Consequência de design:** ótimo para captar o usuário em ambiente barulhento.
**Péssimo** para captar outras pessoas, som ambiente, música ou instrumentos.

---

## 🔊 Alto-falantes

| Perfil | Qualidade | Bidirecional? |
|---|---|---|
| **A2DP** | 44.1 / 48 kHz **estéreo** | ❌ só saída |
| **HFP** | 8 kHz mono | ✅ entrada + saída |

- Reprodução de áudio arbitrário via APIs padrão da plataforma
  (`AVAudioPlayer`, `AVSpeechSynthesizer` no iOS)
- Roteamento automático para os óculos pareados
- Verificar rota: `audioSession.currentRoute.outputs` → `.bluetoothA2DP`

> Doc: *"Use A2DP quando você só precisa tocar áudio, já que ele tem fidelidade
> significativamente maior que o HFP."*

⚠️ **Os dois perfis são mutuamente exclusivos.** Ativar HFP derruba o A2DP.
Panorâmica esquerda/direita é possível via estéreo A2DP (não há API de áudio espacial/HRTF).

---

## 👆 Gestos e sensores de estado

O Mock Device Kit simula estes sinais, o que confirma que são expostos pelo hardware real:

| Sinal | Descrição |
|---|---|
| **Tap** | toque simples no sensor capacitivo da haste |
| **Tap-and-hold** | toque longo |
| **Power** | óculos ligado/desligado |
| **Don** | está sendo usado (wear detection) |
| **Unfold** | hastes abertas/fechadas |

Esses eventos disparam transições de sessão (pausar, retomar, parar).

> Observação: no MDK os gestos simulam os sensores capacitivos da haste, **sem feedback háptico**.

---

## 🔄 Ciclo de vida da sessão

Três estados, entregues de forma assíncrona:

| Estado | Significado | O que o app faz |
|---|---|---|
| `STARTED` | sessão ativa, transmitindo dados | trabalhe |
| `PAUSED` | suspensa temporariamente | segure; **não reinicie** |
| `STOPPED` | inativa, não vai reconectar | libere recursos |

- Android: `session.state.collect { }` · iOS: `for await state in session.stateStream()`
- ⚠️ **`DeviceSessionState` não expõe o motivo da transição.**
- Em `PAUSED` a conexão continua viva, mas os streams param de entregar dados.
- **Fechar as hastes** desconecta o Bluetooth e força `STOPPED`. Reabrir restaura a
  conectividade mas **exige criar uma sessão nova**.

**O que leva a `STOPPED`:** gesto do sistema abrindo outra experiência · outro app tomando
a sessão · óculos removidos ou dobrados · app removido do Meta AI · queda de conectividade.

---

## 🖥️ Display (apenas Meta Ray-Ban Display — fora de escopo do programa)

- Resolução **600 × 600**
- Componentes: `FlexBox`, `Text`, `Image`, `Button`, `Icon`, `Video`
- ⚠️ **`send()` substitui a view inteira** — não existe atualização parcial
- Um display por sessão
- Vídeo: manter abaixo de 400 px por lado e ~70.000 px totais
- Estado da aplicação vive no celular, não nos óculos

---

## 📱 O que o CELULAR fornece (e os óculos não têm)

Os óculos **não expõem** GPS, IMU, bússola nem sensor de profundidade. O celular no bolso tem tudo:

| Recurso | Uso estratégico |
|---|---|
| GPS | localização, geofence, contexto de lugar |
| Acelerômetro / giroscópio | detectar parado/andando/correndo → **gatilho de captura barato** |
| Bússola | direção do corpo |
| Tela + toque | edição fina, listas, dashboards, revisão |
| Internet | LLM/VLM, bancos de dados, APIs |
| CPU/GPU | todo o processamento pesado |
| Mic do celular | capta **outras pessoas** em alta qualidade (o dos óculos não faz isso) |
| Alto-falante do celular | canal **público**, complementar ao canal privado do ouvido |

**Padrão de arquitetura recomendado:** óculos = captura e resposta no momento da ação;
celular = memória, cruzamento de dados e tela onde tudo faz sentido depois.

---

## 🎥 Câmera nativa (fora do DAT)

O hardware captura muito mais do que o Bluetooth entrega ao seu app:

- Fotos de **12 MP**, vídeo **2K/QHD**, **32 GB** de armazenamento
- Limite de clipe de **~3 minutos**; mínimo de 15 segundos
- Transferência da mídia para o celular via **Wi-Fi** pelo app Meta AI (~4 Mbps),
  **não funciona em dados móveis**

### Arquitetura proxy/master

| Trilha | Canal | Uso |
|---|---|---|
| **Proxy** | DAT via Bluetooth, baixa resolução | o "cérebro": indexar, classificar, decidir |
| **Master** | captura nativa 12 MP / 2K, offload por Wi-Fi | o material final |

Cola entre as duas: **timestamp**. Sincronize os relógios no início da sessão
(uma "claquete digital" resolve o drift).

---

## 🔐 Registro e permissões

- O app registra-se **uma vez** no app **Meta AI** com os óculos conectados
- Usuário escolhe **"permitir uma vez"** ou **"permitir sempre"**
- Usuário pode desregistrar a qualquer momento pelo Meta AI
- Permissões conhecidas: `Permission.CAMERA` (Android) / `.camera` (iOS)
- Em multi-dispositivo: se **qualquer** aparelho vinculado conceder, o app recebe "granted"
- ⚠️ Em **Developer Mode, só um app de terceiro fica registrado por vez** — registrar outro
  desregistra o anterior

## Matriz de versões

| DAT | App Meta AI | Firmware (Ray-Ban Meta) |
|---|---|---|
| **0.8.0** | **V272** | **V127** |
| 0.7.0 | V272 | V125 |
| 0.6.0 / 0.5.0 | V254 | V22 |
| 0.4.0 | V254 | V20 |
| 0.3.0 | V249 | V20 |

Distribuição exige firmware **mínimo v125**.

---

## 📊 Telemetria (coletada automaticamente pelo SDK)

Nove categorias: identificação do app · contexto do aparelho · fluxo de registro ·
permissões · ciclo de vida da sessão · streaming de câmera (codec, resolução, duração) ·
entrega de display · descoberta de dispositivos · diagnóstico de erros.

O desenvolvedor pode **optar por não enviar**, via configuração no manifesto.
Vale mencionar isso na seção de privacidade da proposta.
