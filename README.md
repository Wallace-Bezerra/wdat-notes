# AI Glasses Brasil 2026 — Dossiê Técnico

Documentação consolidada do **Meta Wearables Device Access Toolkit (DAT)** para o programa
AI Glasses Brasil (CEIA/UFG + FUNAPE + Meta).

Compilado a partir da documentação oficial em `wearables.developer.meta.com` (SDK **v0.8.0**),
do edital do programa e de pesquisa de mercado.

---

## Índice

| Arquivo | Conteúdo |
|---|---|
| [01-hardware-e-capacidades.md](01-hardware-e-capacidades.md) | Todos os recursos: câmera, mic, áudio, gestos, estados, display |
| [02-api-e-codigo.md](02-api-e-codigo.md) | API real, snippets Kotlin/Swift, fluxos, Mock Device Kit, MCP |
| [03-limitacoes-e-armadilhas.md](03-limitacoes-e-armadilhas.md) | O que NÃO dá, bugs conhecidos, ordem obrigatória de chamadas |
| [04-edital-checklist.md](04-edital-checklist.md) | Prazos, requisitos, critérios de pontuação, checkpoints |
| [05-ideias-avaliadas.md](05-ideias-avaliadas.md) | Ideias discutidas, com nota estimada e veredito |
| [06-streaming.md](06-streaming.md) | Streaming a fundo: duração, fps, background, térmico, latência, bugs ativos |

---

## Resumo em 10 linhas

1. Os óculos são **entrada e saída**. Todo código roda no **celular**.
2. Canais: **câmera POV**, **mic (só a sua voz)**, **alto-falante (só pra você)**, **toque na haste**.
3. O modelo do programa (Wayfarer) **não tem display**. Saída é 100% áudio.
4. Vídeo trafega por **Bluetooth Classic** — comprimido, no máximo 720×1280.
5. `capturePhoto()` **só funciona dentro de um stream ativo**.
6. Mic é **HFP 8 kHz mono com beamforming** — capta você, abafa o resto.
7. **HFP e A2DP são excludentes**: ou escuta, ou fala bem. Interação é turno a turno.
8. O **áudio precisa ser configurado antes da câmera**, com 2 s de estabilização.
9. Sem wake word, sem GPS/IMU nos óculos, sem profundidade. O **celular** supre.
10. **Mock Device Kit** permite construir tudo sem hardware — comece por ele.

---

## Regra de ouro para a proposta

> Foto sozinha é commodity — a Meta AI nativa já faz.
> **Foto + memória**, **foto + regra** ou **foto + tempo** é produto.

Se a sua ideia responde a uma pergunta única sem contexto, ela perde em Originalidade (30 pts).

---

## Links oficiais

- Doc: https://wearables.developer.meta.com/docs/develop/
- API reference: https://wearables.developer.meta.com/docs/reference/
- SDK Android: https://github.com/facebook/meta-wearables-dat-android
- SDK iOS: https://github.com/facebook/meta-wearables-dat-ios
- MCP de documentação: `https://mcp.developer.meta.com/wearables`
- Edital: https://aiglassesbrasil.ceia.digital/
- Contato: aiglassesbrasil@ceia.ufg.br
