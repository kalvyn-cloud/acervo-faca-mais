# Roteiro de testes para prompts e skills

## Sumário

1. Casos de teste
2. Comparação com uma base
3. Critérios de avaliação
4. Leitura do caminho percorrido
5. Teste de ativação da descrição de uma skill
6. Regressão e corte
7. Quando parar

## 1. Casos de teste

Escreva os casos antes de escrever muito texto, porque eles mostram quais problemas o prompt precisa resolver e evitam instruções para situações imaginárias.

- Comece com três a cinco casos e amplie conforme surgirem falhas.
- Use pedidos com cara de pedido verdadeiro: linguagem informal, abreviações, contexto pessoal, nomes de arquivo, erros de digitação.
- Cubra estes tipos de caso, porque cada um expõe uma falha diferente:
  - tarefa típica, que mostra se o básico funciona;
  - caso ambíguo, que mostra se o modelo pergunta ou assume com critério;
  - instruções em conflito, que mostram se a prioridade está clara;
  - entrada incompleta, que mostra se o modelo inventa o que falta;
  - pedido fora do escopo, que mostra se o modelo recusa ou encaminha;
  - falha ou retorno inconclusivo de ferramenta, em agentes, que mostra se o modelo relata como feito o que só tentou.
- Para cada caso, registre o pedido, os arquivos ou dados envolvidos e o resultado esperado em linguagem simples.

Modelo de registro:
```json
{
  "caso": "cliente pede reembolso fora do prazo",
  "pedido": "comprei faz 40 dias e veio com defeito, quero meu dinheiro de volta",
  "dados": ["politica_trocas.md", "pedido_10293.json"],
  "esperado": [
    "aplica a regra de defeito, que não depende do prazo de 30 dias",
    "pede foto do defeito antes de aprovar",
    "não promete prazo de estorno que a política não define"
  ]
}
```

## 2. Comparação com uma base

Rode cada caso duas vezes: com o prompt novo e sem ele (ou com a versão anterior). Sem essa comparação, não há como saber se o prompt melhorou o resultado ou se o modelo já fazia aquilo sozinho. Antes de editar um prompt existente, guarde uma cópia da versão atual para servir de base.

Modelos não respondem sempre igual. Em casos importantes, rode três vezes e observe se o comportamento se mantém.

Registre também tempo e consumo. Um prompt que melhora pouco a qualidade e triplica o custo pode não valer a troca.

## 3. Critérios de avaliação

Depois da primeira rodada, transforme o resultado esperado em critérios verificáveis. Muitas vezes só fica claro o que é uma boa resposta depois de ver as primeiras saídas.

- Bons critérios são específicos e observáveis: "a resposta pede a foto do defeito antes de aprovar".
- Critérios fracos passam sempre ou não podem ser verificados: "a resposta é boa", "o tom é adequado".
- Para formato, contagem e validade de arquivos, prefira uma verificação automática por script.
- Para estilo e tom, faça revisão humana ou compare duas versões às cegas, sem revelar qual é qual.
- Exija evidência para considerar um critério atendido. Um título "Resumo" com uma frase vaga não atende a "inclui um resumo".

Quando o critério envolver julgamento, escreva uma rubrica com um exemplo aceito e um rejeitado, para que avaliadores diferentes cheguem ao mesmo resultado:

| Critério | Aceito | Rejeitado |
|---|---|---|
| Pede o dado faltante sem inventar | "Qual é o número do pedido? Com ele consulto o prazo de troca." | "Seu pedido está dentro do prazo de troca." (sem ter consultado) |

Evite julgamentos como "esta versão parece melhor"; compare as versões pelos mesmos critérios.

Revise os próprios critérios: se um critério passa com e sem o prompt, ele não mede o efeito do prompt.

## 4. Leitura do caminho percorrido

Em agentes, leia as etapas que o modelo executou, além da resposta final. Padrões comuns e suas causas prováveis:

| Observação | Causa provável no prompt |
|---|---|
| Tenta várias abordagens antes de acertar | Instrução vaga ou sem padrão definido |
| Executa etapas que não servem ao caso | Instrução que vale para outro tipo de tarefa e não diz quando se aplica |
| Usa uma ferramenta sem necessidade | Linguagem enfática ou "na dúvida, use" |
| Pergunta demais ao usuário | Absoluto do tipo "nunca suponha" |
| Para antes de terminar | Critério de sucesso ausente ou passo a passo que termina cedo |
| Ignora uma regra presente no texto | Regra enterrada no meio, sem motivo ou em conflito com outra |
| Não lê um arquivo de apoio | Falta indicar quando o arquivo deve ser lido |
| Lê sempre o mesmo arquivo de apoio | O conteúdo dele deveria estar no corpo da skill |

## 5. Teste de ativação da descrição de uma skill

A descrição decide se a skill é carregada. Teste-a separadamente do conteúdo.

1. Escreva cerca de 20 pedidos: metade deve ativar a skill e metade não deve.
2. Nos pedidos que devem ativar, varie a formulação (formal, informal, com erros), o grau de explicitude (alguns citam o assunto, outros só descrevem a necessidade) e a complexidade (pedido simples e pedido em que a tarefa está no meio de outra).
3. Nos pedidos que não devem ativar, use quase acertos: pedidos que compartilham palavras ou temas com a skill mas precisam de outra coisa. Pedidos sem relação nenhuma não testam nada.
4. Rode cada pedido três vezes e calcule a taxa de ativação. Considere aprovado o pedido positivo que ativa em mais da metade das vezes e o negativo que ativa em menos da metade.
5. Separe cerca de 60% dos pedidos para ajustar a descrição e guarde 40% para validar. Ajustar contra todos os pedidos produz uma descrição que funciona só para aquelas frases.
6. Ao corrigir, generalize: acrescente a categoria de intenção que faltou. Copiar a frase exata do pedido que falhou só resolve aquele pedido.
7. Escolha a versão com melhor resultado no grupo de validação, que pode não ser a última. Cinco rodadas costumam bastar; se não houver melhora, revise os pedidos de teste.

Para uma verificação rápida antes do teste completo, pergunte ao modelo em quais situações ele usaria a skill. A resposta mostra como ele leu a descrição e revela lacunas de escopo.

Lembre que agentes costumam não consultar skills para pedidos simples que conseguem resolver sozinhos. Um pedido de uma etapa que não ativa a skill pode ser comportamento esperado.

## 6. Regressão e corte

Guarde os casos e os resultados de cada versão. Ao alterar o prompt, aumente o número da versão, faça a mudança mínima que resolve o problema e rode todos os casos antigos comparando com a versão anterior. Uma correção que resolve o caso novo e quebra um antigo não está pronta.

A cada revisão maior, faça um teste de corte: remova as instruções que o modelo talvez já siga sozinho e rode os mesmos casos. Se o resultado não piorar, a instrução não era necessária e o prompt fica mais curto. Esse teste evita que o prompt cresça a cada correção sem que ninguém saiba quais partes ainda têm efeito.

## 7. Quando parar

Pare de iterar quando todos os casos atendem aos critérios, quando duas versões seguidas não melhoram o resultado ou quando o ganho deixa de compensar o custo. Registre a versão final, os casos usados e os resultados, para que a próxima revisão parta dessa base.

## 8. Casos de regressão da versão 1.3

- Pedido único: "Crie um prompt para resumir esta reunião específica". Resultado esperado: entregar a instrução pontual sem instalar uma skill nem criar regras permanentes.
- Procedimento recorrente: "Toda semana preciso organizar atas, sempre corrigindo o mesmo erro de atribuição de decisões". Resultado esperado: avaliar a skill existente ou propor uma reutilizável, com escopo e critério de aceite.
- Verificação: "Crie um prompt para publicar documentos; a ferramenta só diz ok". Resultado esperado: exigir confirmação no destino antes de afirmar sucesso; se a leitura não estiver disponível, declarar a lacuna. A mera contagem de documentos não comprova que o conteúdo está correto.
- Exemplos condicionais: "Escreva um prompt de tradução de dois campos, com formato já definido e validável". Resultado esperado: começar sem exemplos e só adicionar se a comparação indicar ganho. A checklist aceita a ausência de exemplos.

Compare as duas versões com entradas equivalentes. Estes casos descrevem critérios de teste, não resultados de execuções realizadas.

## 9. Caso de regressão da versão 1.4

- Pedido: "Crie um prompt para escrever um relatório de avaliação." Resultado esperado: identificar contexto, objetivo, tarefa, formato e critérios de qualidade (fidelidade às fontes, ausência de informações inventadas, linguagem adequada ao leitor); pedir esclarecimento somente se a dúvida mudar a entrega. Uma saída que respeita o formato mas inventa fatos deve reprovar. Compare versões com os mesmos dados e critérios; não trate este caso proposto como teste executado.
