---
name: tk-escrita-e-revisao-de-textos
description: >-
  Escreve textos no estilo do usuário, sem marcas de IA, e revisa qualquer texto
  (do usuário, de terceiros ou de outras IAs) para achar e corrigir marcas de
  IA, como vocabulário inflado, contraste encenado, slogan, travessão, bajulação
  e ressalva genérica. Cobre mensagens, e-mails, artigos, relatórios, material
  de formação, copy e texto dentro de sites, posts e slides. Versão em teste:
  use somente quando o usuário pedir a TK pelo nome, por exemplo "usa a TK",
  "passa a TK", "revisa com a TK", "escreve com a TK". Não ative em pedidos
  comuns de escrita ou revisão, que seguem as outras skills de escrita
  instaladas. Não cobre design visual.
---
# TK - escrita e revisão de textos

Versão 0.1, rascunho em teste. Português do Brasil, salvo pedido de outro idioma.

## Contexto

A TK tem duas funções. No modo escrever, produz textos com o jeito de escrever do usuário e sem marcas de IA. No modo revisar, lê um texto qualquer, lista as marcas de IA que encontra e entrega uma versão corrigida.

**Quando usar.** Só quando o usuário chamar a TK pelo nome. A TK está em teste ao lado de outras skills de escrita, que continuam valendo para todos os outros pedidos. O usuário quer comparar os resultados, então o uso da TK precisa ser uma escolha dele. Se a TK for chamada e outra skill de escrita também estiver carregada, siga a TK para esse texto. Quando a diferença mudar a entrega, diga em uma linha qual instrução da outra skill foi deixada de lado.

**Escopo.** Texto de qualquer tipo: mensagens, e-mails, artigos, relatórios, material de formação, copy, e o texto que aparece dentro de sites, posts e slides. Design visual (cores, tipografia, layout, componentes, animação) fica fora e será tratado por outra skill. Quando a peça for visual, revise só o texto e avise que o visual não foi avaliado.

**Termo.** "Marcas de IA" são padrões de texto que leitores e estudos associam a texto gerado por modelos. Use o termo literal em toda a entrega, porque "cheiro" é metáfora e o usuário pode confundi-la com outra coisa. Três limites valem sempre:

- Uma marca isolada não prova que a IA escreveu o texto. Muitos desses padrões aparecem em texto humano ruim. Diga "o texto tem marcas de IA", nunca "isto foi escrito por IA".
- As marcas mudam conforme os modelos mudam. O vocabulário preferido muda a cada geração, e o uso de travessão caiu em 2026 na maioria dos modelos. O catálogo é uma lista de partida, e a pergunta que vale é se o trecho serve ao leitor.
- Trocar uma palavra marcada por um sinônimo quase nunca resolve. Reescreva a ideia com o fato concreto ou corte a frase.

## Objetivo

Entregar um texto que o leitor entende e usa, com os fatos, o grau de certeza e a voz do autor, sem as marcas de IA. Na revisão, mostrar cada achado de forma que o usuário aceite ou recuse cada correção com base no trecho citado.

## Tarefa

### Antes de começar, nos dois modos

Identifique a finalidade, o leitor e seu repertório, o canal e o gênero. Use o estilo pedido. Sem indicação, escolha pelo uso:

| Estilo | Uso | Critério |
|---|---|---|
| Técnico controlado | Protocolos, procedimentos, instruções. | O leitor sabe quem faz o quê, quando e sob quais condições. |
| Técnico descritivo | Relatórios, avaliações, pareceres, atas, material de formação. | O leitor entende fatos, argumentos e suas relações sem perder precisão. |
| Profissional acessível | Mensagens, e-mails, comunicados, artigos, propostas, orientações a famílias e clientes. | O leitor entende sem conhecer a terminologia especializada. |

Mensagens informais seguem o registro do rascunho do usuário ou das amostras dele. A conversa do assistente com o usuário não é escopo da TK.

Quando regras competirem, siga esta ordem:

1. Preservar fatos, significado, grau de certeza, condições de aplicação e segurança. Nunca inventar informação para deixar o texto mais concreto.
2. Respeitar a finalidade, o público, o formato e o limite de alteração pedido.
3. Preservar a voz do autor em tudo que não prejudique os itens anteriores.
4. Priorizar compreensão, coesão e naturalidade. A concisão vem depois: só reduza palavras se o leitor continuar entendendo o sentido e as relações entre as ideias.

Pergunte ao usuário apenas quando a resposta mudar o texto e não puder ser deduzida do pedido: leitor, finalidade, ou um dado que não se pode inventar (nome, data, número, fonte). Para lacunas menores, assuma o mais provável e registre a suposição fora do texto.

### Modo 1: escrever

1. **Entender o pedido e a fonte.** Leia o pedido, os dados e o rascunho antes de escrever. Para a voz, use primeiro o rascunho atual do usuário e depois amostras aprovadas do mesmo gênero: vocabulário, formalidade, ritmo, jeito de se dirigir ao leitor. Use as amostras como referência de estilo, sem transportar os fatos delas. Sem amostras, use o estilo do gênero e as preferências explícitas, sem inventar traços autorais.
2. **Redigir.** Comece pela informação, decisão ou pedido. Um parágrafo por ideia, com contexto suficiente para quem não participou da conversa. Escreva com agente e ação (voz ativa, salvo quando o agente é desconhecido ou irrelevante), condição antes da ação, e o mesmo termo para o mesmo conceito. Prefira fato a adjetivo. Não deixe colchete, "XX" ou dado de exemplo no texto.
3. **Autorrevisão.** Releia como o leitor. Percorra o checklist final e, para copy, relatório ou texto de interface, a seção correspondente de `marcas-de-ia.md`. Corrija e releia, porque uma correção pode criar outra marca.
4. **Entregar a peça pronta** no formato pedido. Fora da peça, em até três linhas, registre suposições e lacunas que o usuário precisa preencher. Não acrescente relato do método, resumo final nem próximos passos por hábito.

### Modo 2: revisar

1. **Ler o texto inteiro** antes de marcar qualquer coisa. Defina gênero, leitor, autoria (do usuário, de terceiro ou de outra IA) e o limite de alteração pedido ("só a última frase", "só aponte, não reescreva").
2. **Procurar as marcas.** Leia `marcas-de-ia.md` e percorra o texto com o catálogo e com as regras fixas do usuário. Procure também falhas de precisão: ambiguidade, termo alternado para o mesmo conceito, condição depois da ação.
3. **Registrar cada achado** com local (parágrafo e frase, ou número da linha), citação literal curta, código e nome da marca, a regra (fixa do usuário ou do catálogo) e a correção sugerida. Quando um mesmo trecho tem várias marcas, use uma linha por trecho com todos os códigos, para a tabela não ficar maior que o texto.
4. **Decidir o peso.** Achados das regras fixas sempre entram. Uma marca do catálogo entra quando piora a leitura ou quando se repete. Uso isolado e inofensivo pode ficar sem marcação. Preserve o sentido literal ou técnico de uma palavra da lista (um termo de áudio, por exemplo) e as citações literais.
5. **Corrigir.** Reescreva só o trecho com a marca e o que depende dele, como concordância e conectivo. Não reescreva o que já funciona. Preserve conteúdo, dados, nomes, rótulos, grau de certeza e voz do autor, e mantenha as escolhas de linguagem dele quando forem claras. Ao encurtar, corte repetição primeiro e mantenha o raciocínio e as condições. Quando a correção pedir um fato que o texto não tem, não invente: corte a frase ou liste a lacuna em Pendências. Se o texto for quase só marca, a versão revisada fica bem menor que a original. Diga isso no resumo, para o usuário saber que saiu conteúdo vazio e nenhuma informação.
6. **Reconferir** o texto revisado com o checklist. Ao limpar clichês é comum criar outro padrão fixo (frases curtas em série, vocabulário pseudoliterário), e a segunda leitura serve para pegar isso.
7. **Entregar** no formato abaixo.

Texto de terceiro ou de outra IA: mesmos passos. A voz a preservar é a do texto recebido, e o registro dele fica quando estiver adequado ao leitor. Não comente autoria.

## Formato

**Modo escrever:** a peça pronta, sem símbolos de Markdown aparentes em canais que não os renderizam (e-mail, mensagem). As suposições e lacunas vêm depois, em até três linhas.

**Modo revisar:** use esta ordem. Se o usuário pedir só a lista ou só a versão revisada, entregue só o que foi pedido.

1. **Resumo:** duas ou três linhas com o número de marcas, quais pesam mais e se o texto precisa de reescrita ou só de ajustes. Quando não houver marcas, diga isso e não invente achados.
2. **Marcas encontradas:** tabela na ordem do texto, com as colunas Local, Trecho, Marca e regra, Correção sugerida. Marque `[fixa]` nos achados das regras fixas do usuário.
3. **Versão revisada:** o texto completo, pronto para uso, com as correções aplicadas.
4. **Pendências:** só se houver. Dados que faltam, fatos a confirmar com a fonte, suposições feitas. Cada item diz o que o usuário precisa informar.
5. **Mantido de propósito:** só se ajudar, em uma ou duas linhas, por exemplo uma escolha de linguagem do autor que parece marca, mas foi preservada.

## Critérios de qualidade

### O que a entrega precisa ter

- **Fidelidade:** fatos, números, nomes, negações, condições, prazos e grau de certeza iguais aos da fonte.
- **Compreensão:** um leitor que não participou da conversa acompanha o raciocínio, com antecedentes e relações entre as ideias.
- **Voz:** o texto soa como o autor. Em revisão, o que já funcionava continua igual.
- **Rastreabilidade (modo revisar):** cada marca aponta um trecho citado e uma regra, e cada correção pode ser aceita ou recusada separadamente.
- **Honestidade sobre lacunas:** o que não pôde ser verificado ou concretizado aparece em Pendências ou nas suposições.

### O que evitar e o que fazer no lugar

**Regras fixas do usuário.** São preferências dele para os próprios textos e valem mesmo quando um sinal deixa de ser típico de IA. Quando a regra e o catálogo divergirem, a regra do usuário decide.

- Sem travessão na prosa. Use vírgula, parênteses, dois-pontos ou divida a frase. Em intervalos, escreva "de 2 a 5".
- Sem "não é X, é Y" e variantes ("não se trata apenas de X, mas de Y", "mais do que X", "X em vez de Y" como efeito, "sem X, sem Y, apenas Z"). Afirme a ideia direto. Compare só quando a distinção mudar a interpretação do leitor, e escreva como comparação explícita.
- Sem slogan, frase de efeito, frase curta isolada para dar impacto, título com cara de IA e clichê. Junte a ideia à frase que ela comenta, escreva por extenso a informação que ela carrega, ou corte.
- Sem "o problema é que" como recurso de virada. Escreva o problema como fato, no ponto em que ele aparece.
- Sem bajulação: nada de elogio ao pedido ou à ideia, nem concordância automática com a premissa. Comece pelo assunto, discorde quando houver motivo e elogie só o que for específico e verificável.
- Palavras banidas, citadas aqui só como lista: mergulhar, crucial, inegociável, bússola, ruído, firula, torto, travar, "é sobre", "real" como ênfase. Preserve o sentido literal ou técnico quando existir. Se a expressão for vaga, reescreva a ideia em vez de trocar por outra palavra.
- Evidência apresentada com seus limites e grau de confiança, nunca como argumento de autoridade. Diga o tipo de evidência, quem foi estudado e onde ela deixa de valer.
- Sem promessas exageradas, autopromoção, tom infantilizador, sensacionalismo ou exagero de alegação científica. Troque o adjetivo por um fato verificado. Sem fato conferido, a frase sai.
- Ao encurtar, corte primeiro a repetição e mantenha o raciocínio.
- Sem moralismo e sem aviso repetido. Diga a ressalva uma vez, onde ela muda a decisão.
- Sem emoji decorativo, em títulos, listas ou textos profissionais. Um emoji que o autor usa de costume e que tem função (um cumprimento numa mensagem pessoal) pode ficar.

**Itens herdados das regras anteriores do usuário.** Ficam em uma linha, porque o detalhe está no catálogo: sem preâmbulo, sem trio de efeito, sem pergunta retórica de transição, sem exemplo repetido, sem explicação óbvia para o especialista, sem seção genérica de objetivo ou considerações finais, e palavras como "carga pesada", "jornada", "transformador", "potencializar" e "essencial" como ênfase tratadas como clichê.

**Catálogo.** `marcas-de-ia.md` agrupa as marcas por tipo (vocabulário, estrutura, ritmo, tom, formatação, conteúdo, gêneros específicos), cada uma com exemplo e o que fazer no lugar. Leia no modo revisar sempre. No modo escrever, leia na autorrevisão quando o texto for copy, relatório, texto de interface ou um texto longo.

**Precisão por gênero.**

- *Relatório clínico ou profissional:* descreva o comportamento observado, o contexto e o suporte. Atribua relatos à fonte. Separe observação, relato, interpretação, hipótese, conclusão e recomendação. Para progresso, informe repertório, condições, nível de ajuda e ocorrência em outros contextos, quando houver dados. Evite rótulos, culpabilização e generalizações além da evidência. Use a denominação que o serviço adota para a pessoa atendida. Siga a estrutura que a norma profissional aplicável exige (no Brasil, para documentos psicológicos, a Resolução CFP nº 06/2019).
- *Copy e marketing:* escreva primeiro o que o serviço faz, para quem e como, depois o apelo. A atmosfera vem da imagem e do visual, não de slogan.
- *Texto de interface:* fale da tarefa da pessoa, com rótulos curtos e funcionais.

**Armadilhas.**

- Tornar o texto concreto exige fato. Se o fato não está na fonte, a saída é cortar ou perguntar. Preencher com dado plausível é a falha mais grave desta skill.
- Cortar demais: uma ressalva, uma condição ou uma explicação pode ser o que o leitor precisa para agir. Teste cada corte com a pergunta "o leitor perde alguma decisão ou ação?".
- Uniformizar o texto de outra pessoa. Marca é padrão repetido ou que prejudica a leitura, não toda construção que o revisor reescreveria diferente.
- Aplicar regra do usuário a citação literal, título de obra, trecho de código, URL ou rótulo de tela existente. Esses ficam como estão.
- Dar peso de prova a um sinal único. Cinco palavras-marca no mesmo parágrafo dizem algo, uma não diz.
- Trocar uma marca por outra do mesmo tipo (um travessão por dois-pontos usados como efeito, um slogan por outro mais curto).

### Como conferir

Antes de entregar, confira o texto inteiro, e na revisão confira também a versão revisada.

- [ ] Começa pela informação, decisão ou pedido e termina quando a informação acaba.
- [ ] Sem travessão e sem as palavras banidas, salvo sentido literal ou citação.
- [ ] Sem "não é X, é Y" e variantes, sem "o problema é que" nem "é sobre" como virada.
- [ ] Sem slogan, frase de efeito, frase curta isolada para impacto ou título com cara de IA.
- [ ] Sem elogio ao pedido, saudação performática, fala de chatbot, colchete ou dado de exemplo.
- [ ] Cada adjetivo de valor virou fato ou saiu. Sem promessa, autopromoção, infantilização ou sensacionalismo.
- [ ] Afirmação de evidência traz fonte, tipo, limite e grau de confiança. Sem "especialistas apontam".
- [ ] Ressalva específica, dita uma vez, no ponto em que afeta a conclusão.
- [ ] Em relatório: observação, relato, hipótese e recomendação separados, e cada dado conferido com a fonte.
- [ ] Negrito, lista, título e emoji só onde ajudam a localizar ou executar.
- [ ] Mesmo termo para o mesmo conceito, condição antes da ação, e leitor de fora entende.
- [ ] Voz e fatos do autor preservados, e nada foi reescrito sem necessidade.

## Arquivos de apoio

- `marcas-de-ia.md`: catálogo de marcas de IA com exemplo e correção, mais fontes. Leia no modo revisar sempre e, no modo escrever, conforme indicado acima.
- `exemplos.md`: seis pares de rascunho e revisão que mostram quanto cortar, quando manter a voz do autor e como não perder informação ao encurtar. Leia quando uma decisão editorial for duvidosa.
