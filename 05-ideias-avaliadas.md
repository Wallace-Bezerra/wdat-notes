# 05 — Ideias Avaliadas

Registro das ideias discutidas, com veredito. Serve para não repetir caminho já descartado.

---

## 🚫 Território ocupado — não vá

| Área | Quem já está lá |
|---|---|
| **Livestream POV** | **Twitch + Streamlabs (Logitech)** — parceiros oficiais, com acesso antecipado ao DAT, já prototipado e validado com criadores |
| **Acessibilidade visual / descrever cena** | **Be My Eyes** (já embarcado nos Ray-Ban Meta), **Aira**, **Envision** — produtos em produção |
| **Parques temáticos** | Disney Imagineering |
| **Golfe** | 18Birdies |
| **Edição / primeiro corte automático** | Adobe Firefly Quick Cut; logging por IA já classifica cena com ~94% de acurácia |
| **Descrever, traduzir, responder pergunta simples** | Meta AI nativa |

Outros parceiros em teste: Microsoft, L+R, Pixel and Texel.

> Propor o roadmap de um parceiro oficial para uma banca que inclui a Meta é o pior movimento possível.

---

## ✅ Espaço livre

- **O instante da captura** — Streamlabs cuida da transmissão, Adobe da edição.
  O momento em que ainda dá para consertar o take **não tem dono**.
- **IA como árbitro** (julgar estado, validar passo, contar) em vez de descritora.
- **Qualquer coisa com estado persistente** — memória, banco, comparação temporal.
- **Sistemas de duas pessoas** (um usa os óculos, outro opera o celular).

---

## Ideias com melhor conjunto de notas

### 1. Copiloto de compras no supermercado — *Produtividade*
Lista com estado no ouvido, total correndo, comparação de preço por quilo, e **auditoria do
cupom fiscal** contra os preços da gôndola.
**Forte:** viabilidade altíssima (OCR + banco + aritmética), universal, demo trivial, dinheiro em jogo semanal.
**Fraco:** originalidade média — depende do recorte "auditoria de cupom" para se destacar.

### 2. "Já tá no ponto?" — árbitro de estado na cozinha — *Produtividade*
A receita diz "refogue até dourar" e ninguém sabe o que é. O app julga o estado visual
contra o passo atual da receita.
**Forte:** arquitetura sai direto da forma da API (sessão longa, voz primeiro, câmera em
janelas, resposta curta); demo com churrasco é inesquecível.
**Fraco:** risco de leitura como "app de receita".

### 3. Copiloto de conserto e montagem doméstica — *Produtividade*
Tutorial que sabe em que passo você está, verifica visualmente, identifica peças e pega
erro retroativo. Ativo de dados: a **ficha técnica da sua casa**, construída sozinha.
**Forte:** dor universal, moat real, monetização B2B (varejo reduz devolução).
**Fraco:** frequência de uso baixa.

### 4. RCP assistida por vídeo — *Bem-Estar*
A literatura registra que o vídeo-atendimento melhora posição das mãos e cadência, **mas
não foi explorado quando o socorrista está sozinho** — porque não há quem segure o celular.
Os óculos eliminam exatamente essa limitação.
**Forte:** usa os quatro canais (câmera POV, ouvido, mic, alto-falante do celular) ao mesmo
tempo; números brutais (só 6% dos leigos fazem RCP de qualidade); demo teatral.
**Fraco:** domínio crítico exige enquadramento cuidadoso (a IA mede, o humano decide).

### 5. Registro alimentar "ingerido vs. servido" — *Bem-Estar*
Toda a categoria fotografa o prato cheio. O método *plate waste* (foto antes/depois) tem
r = 0,995 contra pesagem, e ninguém usa porque exige duas fotos. Nos óculos, custa zero.
Público: contagem de carboidrato em **diabetes tipo 1** (obrigatória, não estética).
Truque técnico: **a sua mão como régua de escala** — sempre presente em visão POV.
**Fraco:** associação com Cal AI pode custar Originalidade se a tese não abrir o documento.

### 6. "O momento que você perdeu" — buffer retroativo — *Criatividade*
Os últimos 15 s sempre em memória; você salva **depois** que o momento aconteceu.
Inverte o modelo de captura de todas as câmeras da história.
**Forte:** consumidor puro, emocionalmente forte (pais), demo de 3 segundos.
**Fraco:** buffer contínuo brigar com bateria e com o bug de streams > 1 min — exige
modo-momento com expiração.

### 7. Sistema de duas pessoas — celular como mesa de direção — *Criatividade*
Um usa os óculos, o outro segura o celular e dirige: vê o POV, manda instrução no ouvido,
marca o take. Tudo local, sem internet.
**Forte:** ninguém propõe sistema de duas pessoas; demo obriga a banca a olhar duas telas.

---

## Ideias descartadas e o motivo

| Ideia | Por que não |
|---|---|
| Navegação em tempo real para cegos ("radar de proximidade") | Latência do Bluetooth impede tempo real; sem sensor de profundidade; stream contínuo reprova no checkpoint de bateria; risco ético alto (decisão de travessia); categoria saturada com produtos comerciais |
| Tradutor de conversa | Beamforming abafa a outra pessoa; tradução ao vivo já é nativa |
| Transcrição de reunião | O mic não capta terceiros com qualidade |
| Postura, exercício, fisioterapia, maquiagem | A câmera é POV — nunca vê o usuário |
| Aprender instrumento musical | Mic de 8 kHz beamformed na voz não capta instrumento |
| Livestream / vlog ao vivo | Território da Twitch/Streamlabs |

---

## Perguntas-filtro antes de fechar qualquer ideia

1. **O celular consegue fazer isso?** Se sim, o produto é fraco. Tem que ser impossível ou
   constrangedor com celular — mão suja, luva, altura, momento fugaz, ou situação social.
2. **A resposta cabe em uma frase curta?** Sem display, resposta longa mata a experiência.
3. **Precisa de memória, regra ou histórico para responder?** Se não precisa, a Meta AI já
   faz e você perdeu 30 pontos de Originalidade.
4. **Dá para demonstrar numa sala, em 5 minutos, com objetos improvisados?**
5. **A privacidade dá material para uma seção honesta?** São 20 pontos quase de graça.
