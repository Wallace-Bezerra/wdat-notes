# 03 — Limitações e Armadilhas

Este é o arquivo mais valioso do dossiê. Citar duas ou três destas limitações no documento
de inscrição é a forma mais barata de sinalizar competência técnica — e é o que sustenta a
nota de **Viabilidade (30 pts)**.

---

## ❌ O que NÃO existe (e reprova propostas)

| Não existe | Consequência |
|---|---|
| **Wake word / lançamento por voz** para apps de terceiros | A sessão nasce no celular. Não venda "hands-free absoluto" |
| **Áudio espacial / HRTF** documentado | Só panorâmica L/R na mão, via estéreo A2DP |
| **Profundidade, distância métrica** | Nada de "escada a três passos" ou volume preciso |
| **IMU, GPS ou bússola nos óculos** | Use os sensores do celular no bolso |
| **Mic e áudio HQ simultâneos** | HFP e A2DP são excludentes |
| **Captação de som ambiente ou de terceiros** | O beamforming trabalha contra você — mata tradutor, transcrição de reunião, análise de som |
| **Câmera vendo o usuário** | É sempre POV — mata postura, exercício, fisioterapia, maquiagem, "me avalie" |
| **Rodar código nos óculos** | Tudo executa no celular |
| **Sessões simultâneas** | Uma por dispositivo; outro app derruba a sua |
| **Publicação em loja** | Só canais de release por convite |

---

## ⚠️ Armadilhas de implementação

### 1. `initialize()` antes de tudo
Qualquer API chamada antes retorna `WearablesError.NOT_INITIALIZED`.

### 2. `capturePhoto()` exige stream ativo
Não existe foto avulsa. O padrão é **abrir stream → capturar → fechar**, em janela de 2–3 s.

### 3. HFP tem que ser configurado ANTES do stream de câmera
Ordem invertida = falha. Regra explícita da documentação.

### 4. Os 2 segundos de estabilização de rota
Depois de configurar o HFP, espere ~2 s e **valide** `currentRoute.inputs`. Numa demo ao
vivo, é a diferença entre funcionar e travar na frente da banca.

### 5. HFP × A2DP: interação half-duplex obrigatória
Escuta (8 kHz) → processa → responde (48 kHz) → volta a escutar. Cada troca custa tempo.

### 6. `DeviceSessionState` não diz o porquê
Você reage ao estado observável; nunca deduza a causa.

### 7. Nunca reinicie a sessão em `PAUSED`
Proibição explícita da doc.

### 8. Hastes fechadas = `STOPPED` = sessão nova
Reabrir restaura o Bluetooth, mas **não retoma** a sessão. Você precisa criar outra.

### 9. Compressão silenciosa
Mesmo pedindo `HIGH`, a imagem chega comprimida conforme a banda. Nunca prometa qualidade
de imagem baseada no perfil solicitado.

### 10. Developer Mode: um app de terceiro por vez
Registrar um novo **desregistra** o anterior. Com 5 equipes num hackathon compartilhando
aparelhos, isso vira problema logístico real.

---

## 🐛 Bugs conhecidos (documentados pela Meta)

| Bug | Impacto prático |
|---|---|
| SDK Android **quebra** com capturas rápidas repetidas em streams acima de **1 minuto** | Não faça stream longo com captura em rajada. Janelas curtas. |
| Instalação falha se a bateria estiver **abaixo de 10%** | Carregue tudo antes do hackathon |
| Transferência do app falha **silenciosamente** com Wi-Fi desligado | Nenhuma mensagem de erro — você fica perdido |
| Falhas intermitentes na configuração/reset da conexão | Preveja tempo de re-pareamento |
| Em V272, o registro instala em **apenas um dispositivo** quando o Meta AI tem vários conectados | |
| Apps com SDK desatualizado não funcionam com o Developer Center atual | Fixe a versão |
| Bundle ID iOS **não aceita hífen** | |
| E-mail de testador precisa **já estar vinculado a uma conta Meta** | Cadastre a equipe antes |
| Conflito de domínio: estar logado em `developers.meta.com` gera erro ao abrir links do Wearables Developer Center | Use janela anônima |
| Distribuição exige firmware **mínimo v125** | |

---

## 📉 Realidade do Bluetooth Classic

O sensor captura **12 MP / 2K**. O que passa pelo cano do Bluetooth é no máximo
**720×1280 comprimido**. Existe um abismo entre os dois.

**Conclusão de arquitetura:** o stream do DAT **não é a sua câmera, é o seu sensor.**
Para material de qualidade, use a captura nativa dos óculos (32 GB) e sincronize depois
por Wi-Fi (~4 Mbps, não funciona em dados móveis), reconciliando por timestamp.

---

## 🔋 Estratégias de bateria (checkpoint obrigatório do edital)

1. **Nunca streame continuamente.** Rajadas curtas sob demanda.
2. **Use a menor resolução que resolve a tarefa.** `LOW` classifica cena; `HIGH` só para OCR.
3. **2 ou 7 fps para indexar.** 15+ só quando precisa de movimento.
4. **Dispare por evento, não por tempo:** palavra-chave falada, som de interação, ou o
   acelerômetro do celular indicando parado/andando.
5. **Feche o stream imediatamente** após a captura.
6. **Referência acadêmica:** o *EgoTrigger* (arXiv 2508.01915) mostra que disparar a captura
   por som de interação mão-objeto reduz **54% dos frames** com apenas **1,7 ponto
   percentual** de perda de acurácia. Citar isso no documento é o parágrafo mais barato e
   mais impressionante da seção de bateria.

---

## 🎭 Checklist pré-demo

- [ ] Óculos, celular e notebook com bateria acima de 50%
- [ ] Wi-Fi disponível e testado
- [ ] Firmware ≥ v127 e app Meta AI V272
- [ ] Apenas **um** app de terceiro registrado
- [ ] Sequência testada: HFP → 2 s → validação → sessão → stream → foto
- [ ] Plano B se a rota HFP não estabilizar
- [ ] Plano C: rodar tudo no **Mock Device Kit** se o hardware falhar
- [ ] Nenhum stream acima de 1 minuto no roteiro da apresentação
