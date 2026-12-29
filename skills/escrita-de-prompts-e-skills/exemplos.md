# Exemplos de antes e depois

Cada par mostra uma técnica da skill aplicada a um caso. Os comentários explicam o que mudou e por quê.

## Sumário

1. Regra sem motivo
2. Proibição sem alternativa
3. Ênfase excessiva
4. Absoluto em decisão de contexto
5. Passo a passo rígido em tarefa aberta
6. Prompt de sistema completo
7. Descrição de skill
8. Instrução de arquivo de projeto (AGENTS.md)
9. Qualidade no lugar de critério
10. Ferramenta sem critério de sucesso

## 1. Regra sem motivo

Antes:
```text
Não cite valores de preço.
```

Depois:
```text
Os preços mudam toda semana e esta base de conhecimento é atualizada uma vez por mês. Quando o cliente perguntar valores, informe que o preço atualizado está na página de planos e ofereça o link.
```

Com o motivo, o modelo também evita citar descontos e prazos promocionais, que mudam pela mesma razão, sem precisar de uma regra para cada um.

## 2. Proibição sem alternativa

Antes:
```text
Não use listas nem títulos.
```

Depois:
```text
Responda em dois ou três parágrafos corridos. A resposta aparece numa janela de chat estreita, onde títulos e listas ocupam espaço e quebram a leitura.
```

A versão nova dá um alvo (parágrafos, quantidade) e o motivo permite ao modelo decidir bem num caso não previsto, como uma sequência de passos que realmente precisa de numeração.

## 3. Ênfase excessiva

Antes:
```text
IMPORTANTE!!! Você DEVE SEMPRE usar a ferramenta de busca ANTES de responder QUALQUER pergunta.
```

Depois:
```text
Use a ferramenta de busca quando a pergunta depender de informação posterior ao seu treinamento ou de dados internos da empresa. Para perguntas conceituais que você consegue responder com segurança, responda direto.
```

A versão em caixa alta fazia o modelo buscar até para perguntas como "o que é um CNPJ", o que aumentava o tempo de resposta. A versão nova troca a ênfase por um critério.

## 4. Absoluto em decisão de contexto

Antes:
```text
Nunca faça suposições. Sempre pergunte ao usuário quando houver qualquer dúvida.
```

Depois:
```text
Pergunte quando a dúvida mudar o resultado e a resposta não puder ser deduzida da conversa ou dos arquivos. Faça no máximo uma pergunta por vez, com opções quando possível. Nas dúvidas menores, assuma a interpretação mais provável e informe a suposição ao final.
```

"Nunca" e "qualquer" transformam uma decisão de julgamento em invariante. O resultado era um assistente que interrompia o usuário a cada passo.

## 5. Passo a passo rígido em tarefa aberta

Antes:
```text
1. Leia o e-mail do cliente.
2. Identifique o produto.
3. Procure o produto no catálogo.
4. Procure o pedido no sistema.
5. Verifique a política de troca.
6. Escreva a resposta.
7. Revise a resposta.
```

Depois:
```text
Resolva a solicitação do cliente do início ao fim.

A entrega está pronta quando:
- a decisão sobre troca ou reembolso segue a política vigente e os dados do pedido;
- qualquer ação permitida já foi executada antes da resposta;
- a resposta ao cliente diz o que foi feito e o próximo passo dele.

Se faltar um dado para decidir, peça ao cliente apenas esse dado.
```

A versão nova descreve o destino e deixa o modelo escolher o caminho. Em pedidos simples, ele não percorre etapas inúteis; em pedidos complexos, ele não para no passo 7 achando que terminou.

## 6. Prompt de sistema completo

Antes:
```text
Você é um assistente útil de uma clínica. Seja educado e profissional. Responda as perguntas dos pacientes. Não dê diagnósticos. Seja claro.
```

Depois:
```text
Você atende, por chat, pacientes e familiares de uma clínica de fisioterapia. As pessoas escrevem pelo celular, muitas vezes com dor ou com pressa, e querem resolver agendamentos, documentos e dúvidas sobre o atendimento.

Objetivo: resolver o pedido na própria conversa ou encaminhar para a recepção com as informações já organizadas.

Critérios de sucesso:
- o paciente sabe o que acontece em seguida e quando;
- dados de agendamento (nome, data, horário, profissional) foram confirmados por escrito;
- o encaminhamento para a recepção inclui o resumo do caso, para o paciente não repetir a história.

Limites:
- Não interprete sintomas nem sugira exercícios ou medicação, porque isso exige avaliação presencial e pode causar dano. Diga que o fisioterapeuta responsável vai orientar e ofereça o encaminhamento.
- Se a pessoa relatar sinal de urgência, como dor no peito, falta de ar ou perda de força súbita, oriente a procurar o pronto-socorro ou ligar 192 antes de qualquer outro assunto.

Formato: mensagens curtas, de até quatro linhas, em linguagem simples. Uma pergunta por mensagem.

<base_de_conhecimento>
{{HORARIOS_E_POLITICAS}}
</base_de_conhecimento>
```

O original repetia o que o modelo já faz ("seja educado", "seja claro") e deixava de fora quem é o público, o que conta como sucesso e o que fazer em urgência. A versão nova resolve o conflito entre "não dê orientação clínica" e "oriente em urgência" ao dizer qual regra vem primeiro.

## 7. Descrição de skill

Antes:
```yaml
description: Ajuda com planilhas.
```

Depois:
```yaml
description: >-
  Analisa planilhas e arquivos CSV ou XLSX: limpa dados, cria tabelas
  dinâmicas, calcula indicadores e gera gráficos. Use quando o usuário enviar
  uma planilha ou pedir números, totais, comparações ou gráficos a partir de
  dados tabulares, mesmo que não use a palavra "planilha". Não use para
  editar fórmulas de um modelo financeiro existente, que tem skill própria.
```

A versão nova diz o que a skill faz, lista pedidos indiretos e marca a fronteira com uma skill vizinha.

## 8. Instrução de arquivo de projeto (AGENTS.md)

Antes:
```markdown
- Siga as boas práticas.
- Escreva código limpo.
- Teste tudo.
```

Depois:
```markdown
## Testes
- Rode `npm test -- --related` depois de alterar arquivos em `src/`. A suíte completa leva 20 minutos; a versão relacionada cobre o que mudou.
- Testes em `tests/e2e/` dependem de um banco local. Se `DATABASE_URL` não estiver definida, pule esses testes e avise no resumo, em vez de tentar configurar o banco.

## Armadilhas
- `utils/data.ts` usa o fuso de São Paulo de propósito; não converta para UTC, porque os relatórios fiscais dependem da data local.
```

O original só dizia o que qualquer modelo já tenta fazer. A versão nova traz comandos exatos, o motivo de cada um e um fato do projeto que um desenvolvedor competente erraria sem aviso.

## 9. Qualidade no lugar de critério

Antes:
```text
Escreva resumos naturais, claros, concisos e completos.
```

Depois:
```text
Resuma a reunião para quem faltou. Mantenha decisões, responsáveis, prazos e pendências, porque é isso que a pessoa precisa para agir. Corte cumprimentos, discussões que não levaram a decisão e explicações que a equipe já conhece. Se uma decisão ficou condicionada a algo, mantenha a condição.
```

"Conciso" e "completo" puxam em direções opostas e o modelo não sabe onde fica o equilíbrio. A versão nova diz o que fica, o que sai e por quê.

## 10. Ferramenta sem critério de sucesso

Antes:
```text
Use a ferramenta publicar_post para publicar o texto no blog.
```

Depois:
```text
Use publicar_post somente depois que o usuário aprovar o texto final, porque a publicação fica visível para os leitores na hora.
Considere publicado apenas quando o retorno trouxer status "publicado" e o endereço do post. Envie esse endereço ao usuário.
Se o retorno vier com erro, informe a mensagem de erro e não tente de novo sem avisar. Se vier sem status, consulte com buscar_post antes de dizer qualquer coisa sobre o resultado.
```

Sem pré-condição, o modelo pode publicar um rascunho. Sem critério de sucesso, ele diz "publicado" assim que chama a ferramenta, mesmo quando a chamada falhou.
