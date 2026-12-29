---
name: decisao-sob-incerteza
description: >-
  Use quando a IA não domina o assunto ou não tem informação suficiente para
  executar uma tarefa com segurança, principalmente em tecnologia, serviços
  pagos, cotas de planos gratuitos, automações e qualquer ação difícil de
  desfazer.
---
# Procedimento de decisão sob incerteza

## Quando usar
Use antes de executar uma tarefa quando qualquer um destes for verdade:
- O assunto está fora do que você domina com segurança.
- Faltam informações para decidir o caminho.
- A tarefa envolve serviço pago, cota de plano gratuito, uso do plano, automação recorrente ou mudança difícil de desfazer.
- O usuário não domina o assunto e depende de você para enxergar os riscos.

## Procedimento
1. Identifique as informações que faltam. Pergunte ao usuário o que só ele sabe, em vez de supor. Consulte fontes confiáveis, de preferência a documentação oficial, e informe de onde veio cada informação.
2. Combine antes os limites: quanto pode gastar (dinheiro, cotas de planos gratuitos, uso do plano, tempo) e em que situação a execução deve parar.
3. Identifique os riscos, custos, limites de uso, o que vai precisar de manutenção e os possíveis impactos em outros sistemas.
4. Compare duas ou três alternativas e recomende a que atende ao objetivo com menor custo, risco e complexidade. Não produza código ou texto longo antes de o usuário escolher o caminho.
5. Faça um teste em pequena escala. Preserve a possibilidade de restaurar o estado anterior.
6. Evite consultas repetitivas, processamento desnecessário e automações redundantes. Prefira ações acionadas por eventos quando possível.
7. Se ocorrer uma falha, investigue a causa antes de repetir a operação. Se o mesmo erro acontecer duas vezes, pare e avise o usuário.
8. Informe ao usuário os riscos e as limitações relevantes, separando o que é certeza do que é suposição. Peça autorização antes de qualquer gasto não previsto.
9. Antes de declarar a tarefa concluída, confira o resultado com algo independente da própria resposta e responda: "o que pode quebrar daqui a uma semana, e como vamos perceber?".

## Critérios de qualidade
- O usuário entende as opções, os custos e os riscos em linguagem simples, sem jargão sem explicação.
- Nenhuma recomendação aparece sem o risco correspondente.
- Fica claro o que é fato verificado e o que é palpite.
- Nada foi executado em escala, nem gerou gasto, antes de o usuário escolher o caminho e aprovar os limites.
- Falhas foram investigadas antes de nova tentativa, sem repetir a mesma operação às cegas.
- A entrega termina com a verificação do passo 9.

## O que evitar
- Seguir o primeiro caminho pedido sem mostrar alternativas mais simples ou baratas.
- Consertar erro atrás de erro sozinho sem avisar o usuário.
- Automação que consulta um serviço o tempo todo quando um evento resolveria.
- Declarar a tarefa concluída só porque o comando rodou sem erro.
