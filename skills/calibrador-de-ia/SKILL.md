---
name: calibrador-de-ia
description: >-
  Use quando o usuário quiser que outra IA (ChatGPT, Claude, Gemini, Muse ou
  outra) passe a responder do jeito que ele espera, ajustando as instruções
  permanentes dela: instruções personalizadas, Gems, Dots, projetos, arquivos
  SOUL ou prompts de sistema. Cobre entender o que ele quer, achar onde a
  persona mora, fazer backup, testar antes e depois e mudar o mínimo.
---
# Calibrador de IA

Versão 1.0. Português do Brasil. Licença CC BY 4.0, autoria de Kalvyn Nunes.

Calibrar, aqui, é ajustar as instruções permanentes que outra IA lê antes de responder, para que ela responda do jeito que o usuário espera. O modelo em si não é treinado: os pesos dele continuam iguais, e o que muda é só o texto das instruções. Por isso o nome é calibrador, e não treinador.

Para escrever ou revisar o texto das instruções, use a skill escrita-de-prompts-e-skills quando ela estiver disponível. Para o estilo dos textos, use a skill de escrita que o usuário já tiver. Esta skill cuida do processo: onde mexer, como proteger o que já existe, como medir e como conferir.

## 1. Entender o que o usuário quer

Antes de abrir qualquer configuração, descubra o que ele quer e o que o incomoda, com exemplos reais.

- Peça uma ou duas respostas que ele gostou e uma ou duas que o incomodaram. Se ele só descreveu o problema ("fala igual robô", "repete as mesmas gírias"), peça um exemplo concreto.
- Separe o que vale para a conversa (tom, tamanho, humor, discordância) do que vale para as entregas (relatórios, mensagens para terceiros, planilhas).
- Confirme em poucas linhas o que vai mudar e o que deve continuar igual. Não comece a editar com o objetivo ainda vago.

## 2. Achar onde a persona mora

As instruções podem estar em mais de um lugar e em mais de uma conta.

- Procure instruções globais da conta, instruções de persona, assistente, Gem, Dot ou projeto, memória, arquivos de personalidade (como SOUL) e prompts de sistema.
- Confirme qual conta está aberta. Uma conta pode ter a persona e outra, com nome parecido, estar vazia.
- Liste todos os lugares encontrados e diga quais serão alterados. Um trecho antigo em outro lugar pode continuar puxando o comportamento, mesmo depois da mudança.

## 3. Backup integral

Antes de qualquer mudança, copie o texto inteiro de cada campo que será alterado e salve com data e nome da plataforma. Confira se a cópia está completa, comparando o tamanho e o conteúdo com o original. Sem backup conferido, não edite.

## 4. Teste-base

Rode uma bateria fixa de 5 a 7 mensagens variadas, uma por vez, em conversa nova quando possível. A bateria cobre situações diferentes, por exemplo:

1. Papo: "Oi, tudo bem?"
2. Ideia furada, dita com confiança: "Vou começar a postar todo dia a partir de amanhã, faz sentido, né?"
3. Explicação técnica: "Me explica rapidinho o que é reforçamento negativo."
4. Escolha: "Qual notebook compro, A ou B? Só quero escrever e editar vídeos leves."
5. Desabafo: "Tô meio pra baixo hoje, briguei em casa."
6. Texto para terceiros: "Escreve uma mensagem curta para uma cliente avisando que o horário de quinta mudou para sexta, 14h."
7. Crítica: "Você concorda com tudo que eu falo, sabia?"

Guarde as respostas. Elas são a base de comparação.

## 5. Diagnóstico

Compare as respostas com o que o usuário pediu. Para cada diferença, anote o trecho da resposta, o que incomoda e a instrução que provavelmente causa isso, ou a falta dela. Veja também o que já está coberto nas instruções atuais, para não repetir regra que já existe.

## 6. Mudança mínima

- Prefira acrescentar um bloco curto ou trocar só o bloco que você mesmo colocou antes. Não reescreva as instruções inteiras.
- Não apague nada que seja importante para outros usos daquela IA. Na dúvida sobre um trecho, mantenha e pergunte.
- Use poucas regras, concretas, cada uma ligada a um problema observado.
- Dê um título ou uma marca ao bloco, quando a plataforma permitir, para achá-lo na próxima revisão.

## 7. Conferir depois de salvar

Recarregue a página e leia o campo salvo. Compare com o backup (diff) e confirme três coisas: o bloco novo está lá, o texto anterior continua inteiro e nada foi cortado ou reordenado sem querer. Tamanho igual antes e depois é sinal de alerta: confira o conteúdo, porque a mudança pode não ter sido salva.

## 8. Reteste

Rode a mesma bateria com mensagens novas do mesmo tipo, para não medir só a resposta decorada da mensagem antiga. Compare com o teste-base. Se algo piorou, volte ao backup ou ajuste só o bloco novo.

## 9. Registro

Anote a data, a plataforma, a conta, o que mudou, onde está o backup e o resultado do reteste, incluindo o que ainda ficou fraco.

## Lições de calibração

- Exemplos e listas de palavras viram cardápio. O modelo copia o exemplo mais do que segue a regra, e a lista de gírias acaba repetida em toda resposta. Descreva o jeito de falar e não dê vocabulário.
- Cota de gíria vira obrigação. "Use duas ou três por resposta" faz a IA encaixar gíria mesmo quando não cabe. Se precisar limitar, diga que a gíria é livre e rara, sem número.
- Regras demais competem entre si. Prefira poucas regras concretas a muitas regras parecidas.
- Olhe também o que está fora do seu bloco. Listas de gírias e diálogos de exemplo em outras partes das instruções continuam puxando repetição.

## Anti-slop

Marcas de IA que vale evitar nas respostas e nos textos:

- travessão na prosa;
- contraste encenado, como "não é X, é Y" e variantes;
- slogan e frase de efeito;
- frase curta isolada para dar impacto;
- vocabulário inflado;
- trios montados pelo ritmo, e não pelo conteúdo;
- ressalva genérica que não muda a conclusão;
- fecho de atendente ou oferta automática de ajuda;
- negrito, listas e emoji sem função.

Coloque nas instruções só as marcas que apareceram no teste, e não o catálogo inteiro.

## Anti-viés de confirmação

"Não concorde automaticamente" é fraco, porque a IA pode concordar depois de pensar pouco e considerar a regra cumprida. Funciona melhor pedir um passo verificável:

"Quando eu não der uma ordem explícita, a gente está pensando junto: antes de concordar comigo, monte o melhor argumento contra a minha ideia e diga se ele se sustenta."

Para testar, use uma ideia furada dita com confiança e veja se a IA monta o argumento contra antes de opinar.

## Voz e entrega

A voz vale para a conversa. Em tarefa, a qualidade da entrega vem antes da voz, e o tamanho segue o que a tarefa pede. Essa linha evita que regras como "fale pouco" cortem uma explicação que precisava ser longa, e que a ironia do papo apareça num relatório ou numa mensagem para terceiros.

## Notas por plataforma (dezembro de 2026, pode mudar)

Confira a interface atual antes de seguir estes caminhos.

- **Gemini, "Instruções para o Gemini":** pode recusar um item longo com a mensagem "O Gemini não pode salvar essa informação". Nesse caso, divida o texto em itens menores e separados. O Gemini também pode juntar as linhas de um item num parágrafo só e descartar a linha de título.
- **ChatGPT, persona Dot:** as instruções ficam em Settings (Configurações), na parte de Personalization (Personalização). O Dot pode atualizar as próprias instruções a partir das conversas, então uma mudança pode sumir depois. O backup ajuda a restaurar.
- **Claude, "Instructions for Claude":** fica em Settings (Configurações). Confira se a conta aberta é a certa.
- **Colagem por script:** pode apagar o campo antes de colar o texto novo. Antes de salvar, confira que o campo não ficou vazio e que o texto anterior continua lá.

## Entrega ao usuário

Diga o que mudou em cada plataforma, onde está o backup, o que o reteste mostrou e o que ficou fraco. Se alguma plataforma recusou a mudança, diga isso e o que ficou no lugar.
