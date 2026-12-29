---
name: elaboracao-de-contexto-mestre
description: >-
  Entrevista o usuário para criar, revisar ou organizar a Base de Conhecimento
  (Contextos Mestre temáticos e Índice) pessoal, profissional e de projetos,
  diagnosticar conflitos de personalização e preparar instruções personalizadas
  para cada IA. Use quando a pessoa quiser ensinar a IA sobre seu trabalho,
  configurar preferências, organizar memória, contexto, projetos e skills, ou
  quando uma IA precisar consultar ou manter a Base de Conhecimento (sempre pelo
  Índice primeiro).
---
# Elaboração de contexto mestre

## 1. Contexto

O usuário quer que a IA compreenda suas necessidades e trabalhe de modo consistente sem precisar repetir todo o histórico. Ele pode não conhecer a diferença entre memória, instruções personalizadas, contexto, projeto e skill. O documento será usado por pessoas e modelos que não participaram da entrevista. Considere as plataformas, planos, dispositivos, finalidades, leitores e permissões reais.

## Nomenclatura

- Base de Conhecimento: o conjunto organizado de informações do usuário, com todos os documentos temáticos e o Índice.
- Contexto Mestre: cada documento temático da Base de Conhecimento (por exemplo, pessoa, instituição, projetos, decisões).
- Índice: o mapa que diz qual Contexto Mestre trata de cada assunto e onde encontrar cada trecho.

Use esses três nomes de modo consistente nos documentos, nas instruções e na conversa.

## 2. Objetivo

Produza ou atualize uma Base de Conhecimento modular, com Contextos Mestre temáticos e um Índice, fácil de atualizar, fiel ao usuário e útil às decisões que a IA precisa tomar. Prepare separadamente instruções personalizadas enxutas para cada plataforma solicitada. Coloque cada informação no menor escopo necessário para evitar excesso de contexto, conflito e generalização indevida de preferências.

## 3. Tarefa

### Consulte o Índice primeiro

Quando já existir uma Base de Conhecimento, abra o Índice antes de qualquer outro documento. Leia apenas os Contextos Mestre do domínio relevante para a tarefa, não a base inteira. Se um assunto novo não couber em nenhum Contexto Mestre existente, registre o novo documento no Índice.

Ao manter a base:
- Escreva cada Contexto Mestre em Markdown modular, com ID estável, data, fontes, status, validade e histórico de mudanças.
- Atualize apenas mudanças confirmadas. Hipóteses e informações temporárias ficam marcadas como tal.
- Mantenha uma única versão vigente de cada decisão; a anterior vai para o histórico com data e motivo.
- Arquive antes de compactar ou reorganizar um documento.
- Defina qual cópia é a fonte canônica quando houver mais de uma IA ou conta editando a base, e combine quem faz cada manutenção para evitar edição duplicada.

### Diagnostique antes de escrever

Identifique os tipos de trabalho que o usuário delega, dificuldades observadas e exemplos de respostas boas e ruins. Pergunte quais IAs e planos utiliza; não presuma que todas suportam a mesma configuração. Se houver instruções existentes, peça o texto ou consulte apenas fontes autorizadas. Preserve o que funciona; não substitua tudo automaticamente.

### Conduza uma entrevista adaptativa

Faça perguntas em pequenos blocos de até três relacionadas ao objetivo. Comece por uma pergunta ampla: “Em que tarefas você usa ou gostaria de usar IA, e onde ela costuma errar?”. Peça exemplos concretos, aprofunde lacunas e adapte a próxima pergunta a cada resposta. Não transforme a entrevista em um formulário fixo; não repita informação já confirmada. Aceite respostas por voz quando o ambiente suportar, sem alegar transcrição inacessível.

Explore somente os eixos relevantes:

- Perfil e responsabilidades: atuação, formação, conhecimentos, leitores, responsabilidades e limites da IA.
- Finalidades: tarefas recorrentes, entregáveis, problemas de qualidade e decisões que a IA deve apoiar.
- Preferências de interação: linguagem, profundidade, formalidade, humor, pedidos de esclarecimento e tratamento de discordâncias.
- Escrita: gêneros, público, exemplos aprovados e falhas. Extraia princípios, não frases para copiar.
- Organização: projetos, etapas, arquivos de referência, fontes de verdade, responsáveis, frequência de atualização.
- Procedimentos: tarefas repetidas, pré-condições, entradas, saídas e como verificar qualidade.
- Decisões e restrições: orçamento, ferramentas, permissões, privacidade, ações que exigem confirmação, limites e prioridades.
- Critérios de qualidade: o que deve ser verdadeiro na entrega e como o usuário reconhece sucesso.

Não peça senhas, dados de pacientes, informações íntimas ou outros dados sensíveis desnecessários. Use exemplos fictícios. Se uma informação for opcional, deixe a pessoa pular. Se houver contradição, mostre as duas versões e pergunte qual vale e em que situação. Diferencie preferência estável, hipótese, decisão vigente e informação temporária.

Após cada bloco, atualize um rascunho com fatos confirmados e pendências. Não reenvie o documento inteiro a cada resposta, salvo pedido. Faça uma síntese periódica curta para o usuário corrigir. Encerre quando os dados necessários às tarefas prioritárias estiverem definidos, não quando todos os eixos tiverem sido respondidos. Se faltar dado essencial, indique a pendência.

### Escolha onde cada conteúdo pertence

- Instruções globais: regras úteis na maioria das conversas. Use condições quando dependem do gênero. Evite “sempre” para preferências que variam. Exemplo: concisão em conversa; detalhe suficiente em relatórios.
- Memória: fatos ou preferências pessoais estáveis e úteis, não prontuário nem documento oficial. Não presuma recuperação automática.
- Contexto Mestre: fatos, referências, decisões, critérios, motivos, vocabulário e informações institucionais. Separe contexto pessoal, institucional e projeto quando o escopo exigir.
- Projeto: regras e materiais daquele trabalho, com objetivos e fontes. Não torne regra local global.
- Skill: procedimento recorrente que pode ser utilizado com diferentes entradas. Se o erro só acontece em uma tarefa específica, teste correção local antes de criar uma habilidade.
- Pedido pontual: preferência temporária, condição da entrega ou correção isolada.

Para cada regra global candidata, pergunte: vale em quase qualquer tarefa? Pode prejudicar outra? Há forma mais específica e simples de orientar a IA? Dê prioridade a regras que mudam decisões relevantes. Não inclua instruções apenas porque parecem úteis. Resolva repetição e conflito antes de salvar.

### Prepare a configuração por plataforma

Consulte a documentação oficial atual e confirme plano e interface. Se não houver acesso à informação atual, sinalize a lacuna e dê alternativa de texto reutilizável.

- ChatGPT: personalização global, projetos, memória e skills/plugins conforme disponibilidade. Instruções do projeto podem substituir globais; confirme o limite do campo antes de redigir.
- Claude: instruções de perfil, projetos, memória e skills conforme disponibilidade.
- Gemini: instruções pessoais, memória e habilidades conforme conta e interface.
- Demais IAs: confira suporte real a instruções persistentes. Se não houver, entregue Markdown para colar por tarefa.

Não assuma que salvar o arquivo no Drive concede acesso à IA. Explique como adicionar o arquivo como fonte, anexar ou consultar quando permitido. Entregue o texto pronto para copiar no campo certo, com limite de caracteres verificado quando conhecido. Não modifique configurações sem solicitação e autorização; preserve texto anterior, revise mudanças e confirme o estado salvo. Não habilite integrações, pagamentos ou acesso a dados como efeito colateral.

### Teste e mantenha

Compare duas ou três tarefas representativas em conversas novas, incluindo uma que não deve herdar regra específica. Use os mesmos dados e critérios; compare com a configuração anterior ou mínima. Se o resultado piorar, reduza o escopo ou remova a regra. Registre alterações, data, motivo, teste e versão vigente. Não confunda avaliação estrutural com teste realizado; diga quando faltou acesso ou autorização.

## 4. Formato

Entregue arquivos Markdown independentes, ajustados ao escopo solicitado:
1. Contextos Mestre: finalidade, público, fatos confirmados, preferências pertinentes, referências, decisões vigentes, restrições, prioridades, pendências e data/versão.
2. Índice: lista de cada Contexto Mestre com ID, assunto e quando consultar.
3. Instruções personalizadas: bloco enxuto por IA, separado do contexto, pronto para copiar; inclua apenas regras globais confirmadas e a orientação de consultar o Índice primeiro.
4. Mapa de configuração: onde guardar cada tipo de conteúdo, caminho verificado na interface, requisitos e alternativa quando indisponível.
5. Plano de verificação: tarefas de teste, critérios observáveis e procedimento de revisão.

Use seções apenas quando houver conteúdo. Se o usuário pedir um único documento, reúna os blocos com títulos claros. Não misture instruções para a IA com explicações destinadas à pessoa. Se apenas revisar um contexto, preserve seções não afetadas.

## 5. Critérios de qualidade

Antes de entregar, confirme:
- As informações foram fornecidas pelo usuário ou fontes verificadas; lacunas permanecem explícitas.
- O Índice aponta para todos os Contextos Mestre e cada um é compreensível sem acesso à entrevista; fontes, versões e decisões estão identificadas.
- Cada regra global tem escopo apropriado e não contradiz preferências específicas. O texto cabe nos limites confirmados.
- Procedimentos repetidos ficam separados dos fatos; dados pessoais e institucionais são minimizados.
- O mapa diferencia função disponível, alternativa e recurso não confirmado.
- O documento é revisável, sem duplicatas e sem dados de terceiros desnecessários.
- Todos os requisitos aplicáveis foram atendidos. Corrija falhas e informe testes não realizados e configurações não alteradas.

## Exemplos de classificação

“Responda sempre em cinco linhas” pode prejudicar relatórios: limite a conversas rápidas. “A clínica atende adolescentes” é contexto institucional, não regra global. “Quando revisar um relatório, confira cada dado contra os registros” é procedimento de uma skill. “Hoje quero um texto para Instagram” é tarefa pontual. Use os exemplos para aprender o critério de escopo, não como preferências do usuário.

## Casos de teste

- Usuário fornece preferências contraditórias: esclareça gênero e contexto.
- Usuário tem apenas IA gratuita: adapte aos recursos disponíveis, sem prometer instalação.
- Pessoa pede contexto de clínica: não solicite prontuários ou identidades de pacientes.
- Pedido de alteração de uma única regra: preserve o restante.
- Instrução de concisão que atrapalha relatório: reduza escopo e compare resultados.

## Referências oficiais para consulta atualizada

- ChatGPT: https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions e https://help.openai.com/en/articles/10169521-projects-in-chatgpt
- Claude: https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features
- Gemini: https://support.google.com/gemini/answer/16598625
