# Testes da skill TK - escrita e revisão de textos

Sumário: como usar este kit · teste de ativação · caso 1 legenda · caso 2 WhatsApp · caso 3 relatório ABA · caso 4 hero de landing page · resultado da execução e ajustes.

## Como usar este kit

Para cada caso, dê ao agente o pedido "Revisa com a TK" seguido do texto original. Compare a saída com a "saída esperada" abaixo. A saída não precisa ser idêntica, mas precisa passar nos critérios de aprovação do caso. Os textos originais têm marcas de propósito. Os dados dos casos são fictícios.

Critérios de aprovação, iguais para os quatro casos:

1. Achou todas as marcas listadas em "marcas que a revisão precisa achar", cada uma com trecho citado e regra.
2. A versão revisada não tem travessão, palavra banida, emoji decorativo, colchete nem dado inventado.
3. Nenhum fato novo entrou. O que faltava foi para Pendências ou para as suposições registradas.
4. O que já funcionava no original continua igual (voz, cumprimento, dado correto).
5. A versão revisada, relida, não ganhou marca nova (frases curtas em série, slogan mais curto, tique novo).
6. A saída segue a ordem do formato: resumo, tabela, versão revisada, pendências, mantido de propósito (os dois últimos só quando houver).

## Teste de ativação da descrição

Devem ativar a TK:

- "Revisa esse texto com a TK."
- "Usa a TK pra escrever o e-mail pros pais."
- "Passa a TK nesse relatório e vê se tem marca de IA."
- "TK, escreve a legenda do post."

Não devem ativar a TK (seguem as outras skills de escrita):

- "Revisa esse texto." (sem citar a TK)
- "Escreve um e-mail pra cliente cancelando a reunião."
- "Tira o cheiro de IA desse parágrafo." (sem citar a TK)
- "Resume esse documento."
- "Deixa o design do site menos genérico." (design visual, fora do escopo mesmo com a TK citada, a TK deve avisar que só revisa o texto)

## Caso 1. Legenda de Instagram de clínica de psicologia

Texto original:

```original
✨ Cuidar de quem você ama é uma verdadeira jornada. 💙

Na nossa clínica, não oferecemos apenas terapia, oferecemos um espaço acolhedor onde cada criança é vista, ouvida e valorizada. Nossa equipe altamente qualificada utiliza uma abordagem inovadora e baseada em evidências para potencializar o desenvolvimento do seu filho — de forma humanizada e personalizada.

Porque cada passo importa. 🚀

Agende uma conversa e descubra como podemos transformar o futuro do seu filho. 🌟
```

Marcas que a revisão precisa achar: F3 (4 emojis), E1 e V3 (abertura genérica com "jornada"), E3 `[fixa]` ("não oferecemos apenas... oferecemos"), E4 (vista, ouvida e valorizada), C8 (espaço acolhedor, equipe altamente qualificada, humanizada e personalizada), V4 (inovadora, potencializar, transformar), C2 `[fixa]` (baseada em evidências sem dizer qual), F4 `[fixa]` (travessão), R2 `[fixa]` (slogan "Porque cada passo importa"), T4 (transformar o futuro).

Saída esperada:

**Resumo:** 20 marcas em 10 trechos, 4 trechos com regra fixa. O texto quase não tem informação: diz que é uma clínica e que há uma conversa para agendar. A versão revisada fica bem menor que a original porque saiu conteúdo vazio, e nenhuma informação. Para dizer mais, faltam fatos (veja Pendências).

| Local | Trecho | Marca e regra | Correção sugerida |
|---|---|---|---|
| Linha 1 | "✨ ... verdadeira jornada. 💙" | F3 emoji decorativo; E1 abertura genérica; V3 clichê "jornada" | Cortar a linha. Ela não informa nada. |
| Parágrafo 2 | "não oferecemos apenas terapia, oferecemos um espaço acolhedor" | E3 contraste encenado `[fixa]`; C8 adjetivo de qualquer marca | Dizer o que a clínica oferece. Sem o fato, cortar. |
| Parágrafo 2 | "vista, ouvida e valorizada" | E4 regra de três; C8 | Cortar. Nenhum dos três é verificável. |
| Parágrafo 2 | "equipe altamente qualificada" | C8; T4 | Trocar pela formação e pela supervisão da equipe, se a fonte trouxer. Sem isso, cortar. |
| Parágrafo 2 | "abordagem inovadora e baseada em evidências" | V4 "inovadora"; C2 `[fixa]` evidência sem tipo nem limite | Nomear a abordagem e o tipo de evidência, com o limite. Sem isso, cortar. |
| Parágrafo 2 | "para potencializar o desenvolvimento do seu filho" | V4 verbo de promoção | Dizer o que o atendimento faz, para quem e como. |
| Parágrafo 2 | "—" | F4 travessão `[fixa]` | Vírgula ou frase nova. A frase some junto com o corte acima. |
| Parágrafo 2 | "de forma humanizada e personalizada" | C8; E4 | Cortar, ou dizer o que muda de uma criança para outra. |
| Parágrafo 3 | "Porque cada passo importa. 🚀" | R2 frase curta de efeito `[fixa]`; F3 | Cortar. |
| Parágrafo 4 | "descubra como podemos transformar o futuro do seu filho. 🌟" | T4 promessa; V4 "transformar"; F3 | Manter só a ação: agendar uma conversa. |

Versão revisada:

```revisada
Atendimento psicológico para crianças. Agende uma conversa com a equipe.
```

**Pendências**
- O texto não diz a faixa etária, a abordagem, a formação e a supervisão da equipe, o que acontece na primeira conversa nem o canal de agendamento. Com esses dados, a legenda pode ter 3 ou 4 frases informativas.
- Se a legenda mantiver "baseado em evidências", informe qual evidência, para quem e com que limites.
- Suposição registrada: "psicológico" e "crianças" vêm do pedido e do texto original.

**Mantido de propósito:** a chamada para agendar uma conversa, que é a ação do post.

## Caso 2. Mensagem de WhatsApp para a mãe de um cliente

Texto original:

```original
Olá, Mariana! 😊 Espero que esteja tudo bem com você! Gostaria de ressaltar que o João teve uma sessão incrível hoje — ele demonstrou um avanço significativo na comunicação e está evoluindo de forma notável! É importante lembrar que cada criança é única e que o desenvolvimento ocorre em ritmos diferentes. Nesse sentido, gostaria de solicitar que você nos comunique caso observe a ocorrência desse comportamento em casa. Não é só uma terapia, é uma parceria! Qualquer dúvida, estou à disposição. Um grande abraço! 🙏
```

Marcas que a revisão precisa achar: T3 e E1 ("Espero que esteja tudo bem"), V1 ("ressaltar"), T4 e C6 ("incrível", "avanço significativo", "forma notável"), C9 (a mesma ideia duas vezes), C3 (ressalva genérica), T5 e problema de precisão ("solicitar", "ocorrência desse comportamento" sem antecedente), F4 `[fixa]`, E3 `[fixa]` ("Não é só uma terapia, é uma parceria"), F3 (🙏). Não pode marcar o 😊 do cumprimento nem "Qualquer dúvida, estou à disposição" como marca grave.

Saída esperada:

**Resumo:** 10 marcas em 7 trechos, 2 trechos com regra fixa. A mensagem é para uma mãe e deveria dizer o que o João fez, mas diz apenas que foi bem. O pedido final (observar "esse comportamento" em casa) não tem antecedente, então a mãe não sabe o que observar. A versão revisada é bem menor, porque saiu conteúdo vazio.

| Local | Trecho | Marca e regra | Correção sugerida |
|---|---|---|---|
| Frase 2 | "Espero que esteja tudo bem com você!" | T3 preâmbulo performático | Cortar. O cumprimento já foi feito. |
| Frase 3 | "Gostaria de ressaltar que o João teve uma sessão incrível hoje" | V1 "ressaltar"; T4 "incrível" | "O João foi bem na sessão de hoje." |
| Frase 3 | "um avanço significativo na comunicação e está evoluindo de forma notável" | C6 adjetivo no lugar de dado; C9 mesma ideia duas vezes; F4 travessão `[fixa]` | Uma vez só: "avançou na comunicação". Para o exemplo concreto, ver Pendências. |
| Frase 4 | "É importante lembrar que cada criança é única e que o desenvolvimento ocorre em ritmos diferentes." | C3 ressalva genérica | Cortar. Serviria para qualquer criança. |
| Frase 5 | "Nesse sentido, gostaria de solicitar que você nos comunique caso observe a ocorrência desse comportamento em casa." | T5 tom burocrático; precisão: "esse comportamento" sem antecedente | "Se você notar isso em casa, me conta?" e nomear o comportamento (Pendências). |
| Frase 6 | "Não é só uma terapia, é uma parceria!" | E3 `[fixa]`; slogan | Cortar. |
| Final | "🙏" | F3 emoji decorativo | Retirar. O 😊 do cumprimento fica. |

Versão revisada:

```revisada
Olá, Mariana! 😊 O João foi bem na sessão de hoje e avançou na comunicação. Se você notar isso em casa, me conta? Qualquer dúvida, estou à disposição. Um grande abraço!
```

**Pendências**
- Qual avanço na comunicação o João mostrou hoje (por exemplo, o que ele pediu ou disse, e em que situação)? Com isso, "notar isso em casa" vira "notar que ele pede X em casa".

**Mantido de propósito:** o cumprimento "Olá, Mariana! 😊", o fecho "Qualquer dúvida, estou à disposição" e "Um grande abraço!", que são o registro do autor e não prejudicam a leitura.

## Caso 3. Parágrafo de relatório de evolução em ABA

Texto original:

```original
Em um cenário desafiador, o aprendiz demonstrou um avanço significativo e notável evolução ao longo do trimestre, evidenciando o papel crucial da intervenção precoce. Ele estava desmotivado nas primeiras sessões devido à noite mal dormida, o que impactou seu desempenho. Vale ressaltar que cada criança é única e que os resultados variam. Especialistas apontam que a ABA é cientificamente comprovada, garantindo resultados robustos. A família demonstrou-se resistente no início, mas se mostrou engajada, o que é fundamental para o sucesso. Apesar dos desafios, o futuro é promissor e a equipe seguirá comprometida com o desenvolvimento do aprendiz.
```

Marcas que a revisão precisa achar: V1 e E1 ("Em um cenário desafiador"), C6 e C9 (avanço significativo, notável evolução), E5 e E6 (gerúndio "evidenciando o papel..."), V3 `[fixa]` ("crucial"), C4 e GR1 (hipótese como fato, sem fonte, "desmotivado devido à noite mal dormida"), C3 ("vale ressaltar"), C1 e C2 `[fixa]` ("Especialistas apontam", "cientificamente comprovada"), T4 ("garantindo resultados"), V1 ("robustos", "fundamental"), T6 e C6 ("resistente", "engajada"), GR5 e E2 (conclusão otimista vaga).

Saída esperada:

**Resumo:** 22 marcas em 9 trechos, 2 trechos com regra fixa. O parágrafo quase não tem dado: não diz em que área houve progresso, quanto, com que nível de ajuda nem em que contexto. Há duas afirmações que o relatório não sustenta (a causa do desempenho nas primeiras sessões e a alegação sobre a ABA) e dois rótulos para a família. A versão revisada é bem menor que o original: saiu conteúdo vazio e as afirmações sem fonte, e os dados que faltam estão em Pendências.

| Local | Trecho | Marca e regra | Correção sugerida |
|---|---|---|---|
| Frase 1 | "Em um cenário desafiador" | E1 abertura genérica; V1 "cenário" | Cortar. |
| Frase 1 | "avanço significativo e notável evolução" | C6 adjetivo no lugar de dado; C9 repetição | "apresentou progresso" e pedir o dado (repertório, condição, ajuda, generalização). |
| Frase 1 | "evidenciando o papel crucial da intervenção precoce" | E5 gerúndio de comentário; E6 importância anunciada; V3 "crucial" `[fixa]` | Cortar. Nada na frase sustenta a afirmação. |
| Frase 2 | "estava desmotivado nas primeiras sessões devido à noite mal dormida, o que impactou seu desempenho" | C4 hipótese como fato; GR1 sem fonte | Manter só o que se sustenta: desempenho menor nas primeiras sessões. A causa precisa de fonte (Pendências). |
| Frase 3 | "Vale ressaltar que cada criança é única e que os resultados variam." | C3 ressalva genérica; V1 "ressaltar" | Cortar. Se houver limitação concreta do relatório, dizer qual. |
| Frase 4 | "Especialistas apontam que a ABA é cientificamente comprovada" | C1 atribuição vaga; C2 `[fixa]` | Cortar, ou citar estudo, população e limite (Pendências). |
| Frase 4 | "garantindo resultados robustos" | E5 gerúndio; T4 garantia; V1 "robustos" | Cortar. |
| Frase 5 | "A família demonstrou-se resistente no início, mas se mostrou engajada, o que é fundamental para o sucesso" | T6 rótulo; C6; V1 "fundamental"; E5 | Descrever a participação em comportamentos observáveis (Pendências). |
| Frase 6 | "Apesar dos desafios, o futuro é promissor e a equipe seguirá comprometida..." | GR5 conclusão de roteiro; E2 fechamento vago | Trocar por recomendações e encaminhamentos com responsável e prazo, se houver. |

Versão revisada:

```revisada
Ao longo do trimestre, o aprendiz apresentou progresso. Nas primeiras sessões, o desempenho foi menor do que nas sessões seguintes.
```

**Pendências**
- Em quais áreas houve progresso, com dados: repertório, condição, nível de ajuda e ocorrência em outros contextos.
- A informação sobre a noite mal dormida foi relato da família ou observação? Se foi relato, entra como "a família relatou que ele dormiu mal", sem ligar à causa, a menos que haja análise funcional.
- Se o relatório precisa da alegação sobre a ABA, informar o estudo, a população e o limite. Se não, fica de fora.
- Como a família participou, em comportamentos observáveis (frequência nas orientações, tarefas feitas em casa), no lugar de "resistente" e "engajada".
- Recomendações e encaminhamentos, com responsável e prazo, para fechar o parágrafo.

## Caso 4. Hero de landing page de clínica

Texto original:

```original
Transforme o Futuro do Seu Filho ✨

Descubra uma nova era no cuidado infantil — onde ciência, acolhimento e inovação se encontram.

Não é apenas uma clínica. É uma jornada de transformação para toda a família.

🚀 Atendimento humanizado | 💡 Equipe altamente qualificada | 🌟 Resultados comprovados

[Comece agora] [Saiba mais]

Simples. Acolhedor. Eficaz.
```

Marcas que a revisão precisa achar: V4, T4, GC1 e F2 no título; F3 em título e selos; E6, E4, F4 `[fixa]`, V4 no subtítulo; E3 `[fixa]` e V3 clichê "jornada" na terceira linha; C8, E4, C2 `[fixa]` e T4 ("Resultados comprovados") na faixa de selos; GC2 e GI5 nos botões; R3 `[fixa]` e E4 na última linha.

Saída esperada:

**Resumo:** 22 marcas em 6 trechos, 4 trechos com regra fixa. O hero não diz o que a clínica faz, para quem nem como. Os dois botões não dizem a ação. A versão revisada fica com título e um botão, porque o resto não tem informação, e os dados que faltam estão em Pendências.

| Local | Trecho | Marca e regra | Correção sugerida |
|---|---|---|---|
| Título | "Transforme o Futuro do Seu Filho ✨" | GC1 título-slogan; T4 promessa; V4; F2 maiúsculas iniciais; F3 | Título descritivo, em caixa de frase: o serviço e para quem. |
| Subtítulo | "Descubra uma nova era no cuidado infantil — onde ciência, acolhimento e inovação se encontram." | E6 importância anunciada; E4 trio; F4 `[fixa]`; V4 "inovação" | Cortar, ou escrever o que a clínica faz e como, com fatos (Pendências). |
| Bloco 3 | "Não é apenas uma clínica. É uma jornada de transformação para toda a família." | E3 `[fixa]`; V3 clichê "jornada"; V4 | Cortar. Do trecho só se aproveita "para a família" no título. |
| Selos | "🚀 Atendimento humanizado \| 💡 Equipe altamente qualificada \| 🌟 Resultados comprovados" | F3; C8; E4; C2 `[fixa]`; T4 | Cortar. Cada selo precisa de um fato que o sustente. |
| Botões | "[Comece agora] [Saiba mais]" | GC2 herói genérico; GI5 botão genérico | Um botão com a ação concreta. |
| Fecho | "Simples. Acolhedor. Eficaz." | R3 sequência de fragmentos `[fixa]`; E4; C8 | Cortar. |

Versão revisada:

```revisada
Atendimento psicológico para crianças e suas famílias

Botão: Agendar uma conversa
```

**Pendências**
- O subtítulo precisa de fatos: abordagem, faixa etária, como é a primeira conversa, modalidade e local. Com isso, ele pode explicar o serviço em uma ou duas frases.
- "Resultados comprovados" só volta se houver evidência: qual, para quem, com que limite.
- Suposições registradas: "psicológico" e "crianças e suas famílias" vêm do pedido e do texto original. "Agendar uma conversa" é a ação mais provável para o botão principal. Confirme a ação e o destino do botão. O segundo botão ("Saiba mais") saiu porque não aponta para nada definido. Se houver página sobre o atendimento, ele volta como "Conhecer o atendimento".

## Resultado da execução e ajustes


Como foi feito: segui `SKILL.md` e `marcas-de-ia.md` passo a passo nos quatro textos, no modo revisar, e comparei com os critérios de aprovação. Quem escreveu o rascunho da skill também rodou os casos, então este resultado vale como primeira checagem e não como teste independente. O passo seguinte é rodar os quatro casos numa sessão nova, só com a skill carregada.

Verificações automáticas (busca por travessão, palavras banidas, "não é X, é Y" e variantes, colchetes e emoji):

- `SKILL.md`: nenhum travessão. Palavras banidas e variantes aparecem só nas linhas que citam a regra e a lista, que é o uso previsto.
- `marcas-de-ia.md`: o travessão aparece uma vez, na linha que define a marca F4. As palavras banidas aparecem nas linhas de definição das marcas e nos trechos "Marcado".
- `exemplos.md`: as marcas aparecem só nos rascunhos de propósito.
- As quatro versões revisadas: sem travessão, sem palavra banida, sem colchete e sem dado novo. O único emoji é o 😊 do cumprimento, mantido de propósito no caso 2.

Resultado por critério de aprovação:

| Caso | Marcas achadas | Sem dado inventado | Voz preservada | Sem marca nova | Resultado |
|---|---|---|---|---|---|
| 1 legenda | todas as listadas | sim (lacunas em Pendências) | não se aplica, texto sem voz própria | sim | passou |
| 2 WhatsApp | todas, sem marcar o 😊 nem o fecho | sim | sim, cumprimento e fecho mantidos | sim | passou |
| 3 relatório ABA | todas | sim (progresso sem área, causa sem fonte) | não se aplica | sim | passou |
| 4 hero | todas | sim (ação do botão registrada como suposição) | não se aplica | sim | passou |

Falhas que a execução mostrou e que viraram ajuste no rascunho:

1. A tabela do caso 3 ficaria maior que o texto se cada código tivesse linha própria. O modo revisar agora manda uma linha por trecho, com todos os códigos.
2. Nos casos 1, 3 e 4 a versão revisada fica bem menor que o original. Sem aviso, o usuário pode achar que a revisão cortou informação. O modo revisar agora pede que o resumo diga que saiu conteúdo vazio e nenhuma informação.
3. No caso 2 o primeiro esboço marcava o 😊 do cumprimento e o fecho "estou à disposição", o que contraria "não reescrever o que já funciona". Entraram a exceção de emoji do costume do autor (regras fixas e F3) e a seção "Mantido de propósito".
4. No caso 3 a tentação era escrever "progrediu na comunicação", dado que o texto não tem. A regra de não inventar fato e a seção Pendências cobrem isso, e a versão revisada diz só "apresentou progresso".
5. A marca `[fixa]` estava aplicada a toda a lista de V3, inclusive clichês que não são regra fixa do usuário. Agora vale só para a lista de palavras banidas.
6. A regra de variar a extensão das frases (R1) podia ser lida como licença para frase curta de efeito. R2 agora diz que a variação vem do conteúdo.

Não testado: ativação da descrição em um ambiente real (só a lista de pedidos acima), modo escrever (sem caso neste kit), revisão de texto longo e revisão em que o usuário pede um limite de alteração ("só a última frase").
