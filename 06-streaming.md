# 06 — Streaming: o que é documentado, o que não é

Compilado da doc oficial + **CHANGELOGs dos SDKs** + **discussions do GitHub** (onde estão as
respostas que a doc não dá).

> ⚠️ Boa parte das perguntas sobre streaming **não tem resposta oficial**. A doc especifica
> configuração, não garantias. O que existe são os **erros que o SDK expõe** — e eles revelam
> qual é o limite real: **térmico e de bateria**, não de tempo.

---

## Resumo direto

| Pergunta | Resposta |
|---|---|
| Quanto tempo o stream fica ativo? | **Sem limite de tempo documentado.** O limite é térmico/bateria |
| FPS? | `2`, `7`, `15`, `24`, `30` — mas é **hint**, o ABR ajusta |
| Resolução? | `HIGH` 720×1280 · `MEDIUM` 504×896 · `LOW` 360×640 (+ compressão por frame) |
| Funciona em background? | **Depende do codec** — HEVC continua, raw pausa (iOS) |
| Consumo de bateria? | Não quantificado. Reconhecido como problema pela própria Meta |
| Limite de duração? | Não documentado. Na prática: térmico + bug de >1 min no Android |
| Latência? | **Não documentada em lugar nenhum.** Precisa medir |
| Recebe todo frame? | Push via Flow/Combine. **Sem garantia de entrega documentada** |

---

## 1. Duração do stream — o limite é físico, não temporal

Não existe timeout nem duração máxima documentada. Mas o SDK 0.7.0 introduziu erros que
mostram onde o stream realmente morre:

**`StreamError`:**
```
BATTERY_LOW
CRITICAL_STREAM_ERROR
PEAK_POWER_LIMIT
THERMAL_EMERGENCY
THERMAL_HOT
```

**`DeviceSessionError`:**
```
BATTERY_CRITICAL
PEAK_POWER_SHUTDOWN
THERMAL_CRITICAL
THERMAL_EMERGENCY
```

Ou seja: **os óculos esquentam e desligam o stream.** O limite é térmico.

### Monitoramento proativo (0.7.0+)

```kotlin
DeviceState.thermalLevel      // enum ThermalLevel
```
```swift
deviceStateStream(for:)       // expõe estado térmico
// erros: .thermalCritical, .thermalEmergency, .peakPowerShutdown, .batteryCritical
```

> **Regra de projeto:** não espere o erro. Leia `thermalLevel` e degrade sozinho —
> baixe resolução/fps ou feche o stream antes de o hardware te derrubar. Escrever isso na
> proposta é ponto direto no checkpoint de bateria.

---

## 2. FPS

Valores válidos desde 0.2.0: **30, 24, 15, 7, 2**.

⚠️ **É uma dica, não um contrato.** O changelog diz que o Adaptive Bit Rate opera *"com as
dicas de resolução e frame rate fornecidas"*. E a escada adaptativa da doc: falta de banda →
derruba resolução um degrau → depois derruba fps, **nunca abaixo de 15 fps**.

---

## 3. Resolução

| Perfil | Resolução | Histórico |
|---|---|---|
| `HIGH` | 720 × 1280 | adicionado em 0.5.0 |
| `MEDIUM` | 504 × 896 | era 540×960; mudou em 0.2.0 para paridade com Android |
| `LOW` | 360 × 640 | |

Sobre isso incide **compressão por frame** adaptada à banda do Bluetooth Classic — a imagem
chega pior do que o perfil sugere.

**Aspect ratio é fixo.** Existe pedido da comunidade ("Can we get some other aspect ratios of
the video stream?") ainda não atendido. Relevante para quem pensa em conteúdo vertical 9:16.

### Modo comprimido (0.6.0+) — importante

```kotlin
StreamConfiguration.compressVideo   // streaming HEVC comprimido, sem decodificar
VideoFrame.isCompressed             // indica se o frame veio comprimido
```
```swift
VideoCodec.hvc1                     // HEVC comprimido
VideoCodec.raw                      // padrão
```

Você recebe HEVC direto, **pulando a decodificação**. Menos CPU, menos bateria no celular —
e é o único modo que continua rodando em background no iOS.

---

## 4. Background

Essa tem resposta precisa, e ela **depende do codec** (iOS):

| Versão | Comportamento |
|---|---|
| 0.2.1 | streaming passa a continuar com o app em background |
| 0.3.0 | app de exemplo roda em background sem interromper o streaming |
| **0.5.0** | **`VideoCodec.raw` (padrão) PAUSA em background. `VideoCodec.hvc1` (HEVC) CONTINUA.** |

> Se o seu app precisa capturar com a tela apagada ou com o usuário em outro app,
> **você é obrigado a usar HEVC comprimido.** Com o codec padrão, o stream pausa.

Recomendação da comunidade (iOS): observar `scenePhase` e **parar o stream proativamente**
ao ir para background, em vez de confiar no comportamento automático.

---

## 5. Bateria

Não há número oficial. Mas há três evidências fortes:

1. Os erros `BATTERY_LOW`, `BATTERY_CRITICAL`, `PEAK_POWER_LIMIT`, `PEAK_POWER_SHUTDOWN`
   existem justamente porque isso acontece.
2. Na discussion #63 do repositório Android, um dev pediu captura de imagem **especificamente
   para não depender de streaming contínuo e economizar bateria**. O mantenedor da Meta
   respondeu que não podia comentar o roadmap e que, à época, *"pegar frames do video stream
   é a única forma"*. Hoje existe `capturePhoto()` — mas o contexto mostra que o problema é
   reconhecido internamente.
3. Relatos da comunidade: streaming contínuo tem impacto perceptível na bateria dos óculos.

**Conclusão prática:** trate streaming contínuo como um recurso caro. Janelas curtas
sempre que possível.

---

## 6. Latência

**Não documentada em lugar nenhum** — nem na doc, nem na API reference, nem no changelog.

Fatores conhecidos que a determinam: banda do Bluetooth Classic, compressão por frame,
atuação do ABR, e o hop óculos → celular. Ordem de grandeza esperada: centenas de
milissegundos a segundos.

👉 **Meça você mesmo** e coloque o número na proposta — nenhuma outra equipe vai ter esse dado.
Método: timestamp no `VideoFrame` recebido versus um evento visual conhecido (um cronômetro na
tela filmado pela câmera).

---

## 7. Entrega de frames — cada frame chega?

**Modelo push**, não pull:

```kotlin
stream.videoStream.collect { frame -> /* Kotlin Flow */ }
```
```swift
videoFramePublisher    // Combine
```

**Não há garantia de entrega documentada.** O que se sabe:
- O ABR reduz **qualidade** e depois **frame rate** sob pressão de banda — na prática, frames
  deixam de ser produzidos, não enfileirados.
- `VideoFrame.isCompressed` informa se aquele frame veio comprimido.
- Tipos expostos: `VideoFrame`, `VideoFrameSize`, `PhotoData`, `VideoCodec`,
  `StreamingResolution`, `PhotoCaptureFormat`, `Stream`, `StreamConfiguration`, `StreamState`.

**Trate como best-effort.** Nunca desenhe lógica que dependa de receber os N frames.

---

## 🔥 Dois achados que mudam decisões

### A. Mic + câmera juntos podem derrubar a sessão

Existe discussion aberta no repositório Android:
**"SESSION_ENDED_BY_DEVICE when HFP/SCO mic is active alongside camera stream"** — 6 respostas.

Ou seja: usar o microfone HFP **ao mesmo tempo** que o stream de câmera pode encerrar a
sessão. Isso afeta **todo app de voz + visão**, que é o padrão de praticamente qualquer
proposta deste programa.

**Mitigações a testar no dia 1:**
- Configurar o HFP **antes** do stream (regra que a doc já exige) e validar a rota
- **Alternar** em vez de sobrepor: escuta com HFP → fecha o mic → abre o stream → captura →
  fecha o stream → responde por A2DP
- Ter um plano B que use só foto, sem mic simultâneo

Esse é o **maior risco técnico do hackathon**. Coloque como risco identificado na proposta —
mostra que você leu as discussions, não só a doc.

### B. iOS 0.8.0 tem transporte por Wi-Fi

O changelog do iOS registra em **0.8.0: "WiFi transport feature added"**. E existe uma
discussion no Android pedindo paridade: *"Android parity request: Wi-Fi high-resolution
streaming support"*.

**Implicação:** o gargalo do Bluetooth Classic pode não ser definitivo no iOS. Se o transporte
Wi-Fi permitir streaming em resolução mais alta, muda o cálculo de qualquer ideia que dependa
de imagem melhor.

⚠️ Detalhes de uso, resoluções suportadas e requisitos **não estão documentados**. Verificar na
API reference 0.8 do iOS e testar. **Não prometa isso na proposta sem confirmar.**

---

## Outros pedidos da comunidade (= o que NÃO existe)

- **Acesso a IMU / giroscópio** — pedido aberto, confirma que não está disponível
- **Outros aspect ratios** — pedido aberto
- **Download de mídia já gravada nos óculos** pelo SDK — pedido aberto, sem resposta de roadmap
- **Acesso ao array bruto de microfones** (para acústica espacial) — pedido aberto
- **Ação disparada por tap/swipe/botão de captura dos óculos** — discussion existente

## Bugs ativos relatados

| Relato | Fonte |
|---|---|
| "Live Streaming Video Freezes unstable After Upgrading to DAT SDK v0.8.0" | discussion Android, 4 respostas c/ mantenedor |
| Streaming falha `starting → stopping → stopped` no iOS | discussion iOS #116 — resolvido subindo para 0.6.0+ e atualizando firmware |
| `SESSION_ENDED_BY_DEVICE` com HFP + câmera | discussion Android, 6 respostas |
| SDK Android quebra com capturas rápidas em stream > 1 min | doc oficial (known issues) |
| 0.7.0 quebrou código de streaming existente sem aviso de migração | discussion iOS #141 |

**Lição:** fixe a versão do SDK, teste antes, e não atualize na véspera.

---

## Mudanças que quebram (para não perder tempo)

| Versão | Quebra |
|---|---|
| 0.8.0 | métodos de ciclo de vida de Camera/Display viraram **síncronos**; variantes async removidas |
| 0.7.0 | `StreamSession` → `Stream`; `StreamSessionConfig` → `StreamConfiguration`; capabilities viraram `Closeable` com `stop()` |
| 0.6.0 | `DeviceSession` removida; novo modelo `Session` com ciclo de vida explícito |
| 0.2.0 | API de permissões redesenhada; `isPermissionGranted` → `checkPermissionStatus`; `PermissionGrantState` → `PermissionStatus` |

Tutorial ou exemplo de blog anterior a 0.7 **não compila** hoje.
