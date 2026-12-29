# Fontes

Documentação oficial consultada em 29/11/2026. Todos os endereços foram abertos nessa data. Os textos das fontes estão em inglês; as recomendações da skill são adaptações.

## Anthropic

1. **Skill authoring best practices**: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
   Fundamenta: concisão e o teste "o modelo precisa disso?"; graus de liberdade conforme a fragilidade; regras de nome e descrição (64 e 1.024 caracteres, terceira pessoa, o que faz e quando usar); divulgação progressiva com referências a um nível; sumário em arquivos longos; terminologia consistente; evitar informação datada; padrão em vez de cardápio; scripts que resolvem em vez de delegar; avaliações antes da documentação; ciclo com uma instância que escreve e outra que usa a skill; limite de 500 linhas; checklist.

2. **Prompting best practices (modelos atuais)**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
   Fundamenta: o modelo como profissional novo sem contexto e o teste do colega; dar o motivo das instruções (exemplo das reticências e do sintetizador de voz); exemplos relevantes, variados e delimitados, de três a cinco; tags XML; papel no prompt de sistema; documentos longos no topo e pergunta no final; citar trechos antes de responder; dizer o que fazer em vez do que não fazer; estilo do prompt influencia o da saída; suavizar linguagem agressiva ("CRITICAL: You MUST") porque modelos atuais disparam ferramentas e skills em excesso; reduzir incentivos a exaustividade herdados de modelos antigos.

3. **Prompt engineering overview**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview
   Fundamenta: definir critérios de sucesso e formas de teste antes de ajustar o prompt.

4. **Equipping agents for the real world with Agent Skills** (blog de engenharia, 16/10/2025): https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
   Fundamenta: os três níveis de carregamento (metadados, corpo, arquivos); skill como guia de integração de um novo funcionário; código para operações determinísticas; começar pela avaliação; observar o uso; cuidados de segurança com skills de terceiros.

5. **Effective context engineering for AI agents** (blog de engenharia, 29/09/2025): https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
   Fundamenta: contexto como recurso finito e degradação com excesso de tokens; a "altitude" certa entre lógica rígida codificada no prompt e orientação vaga; menor conjunto de informação que descreve o comportamento (mínimo não significa curto); exemplos canônicos e variados em vez de listas longas de casos especiais.

6. **Writing effective tools for agents** (blog de engenharia, 11/09/2025): https://www.anthropic.com/engineering/writing-tools-for-agents
   Fundamenta: descrever ferramentas como para um novo membro da equipe, tornando explícito o contexto implícito; nomes de parâmetros sem ambiguidade; pequenos ajustes em descrições com grande efeito medido por avaliação.

7. **skill-creator** (repositório oficial anthropics/skills): https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md
   Fundamenta: explicar o porquê em vez de "MUSTs" pesados; tratar ALWAYS e NEVER em caixa alta como sinal de alerta; generalizar a partir do feedback em vez de ajustar para o caso; manter o prompt enxuto; descrições um pouco insistentes porque skills tendem a ser subutilizadas; comparação às cegas entre versões.

## Especificação aberta Agent Skills

8. **Specification**: https://agentskills.io/specification
   Fundamenta: estrutura da pasta; campos obrigatórios e opcionais (license, compatibility, metadata, allowed-tools); regras do nome (sem hífen inicial, final ou duplo, igual ao nome da pasta); corpo com menos de 500 linhas e cerca de 5.000 tokens; referências a um nível.

9. **Best practices for skill creators**: https://agentskills.io/skill-creation/best-practices
   Fundamenta: partir de experiência verdadeira e material do projeto; ler o caminho do agente além da saída; incluir o que o agente não sabe; unidades coerentes; detalhe moderado; dizer quando ler cada arquivo; seção de armadilhas; modelos de formato; procedimentos em vez de respostas para um caso.

10. **Optimizing skill descriptions**: https://agentskills.io/skill-creation/optimizing-descriptions
    Fundamenta: descrição como único mecanismo de ativação; foco na intenção do usuário; listar contextos de uso; cerca de 20 pedidos de teste com quase acertos; três execuções e taxa de ativação; divisão 60/40 entre ajuste e validação; skills raramente ativam para tarefas simples.

11. **Evaluating skill output quality**: https://agentskills.io/skill-creation/evaluating-skills
    Fundamenta: rodar com e sem a skill; registrar tempo e consumo; escrever critérios depois da primeira rodada; exigir evidência; revisar critérios que sempre passam; revisão humana para estilo.

## OpenAI

12. **Using GPT-5.5 (guia do modelo atual)**: https://developers.openai.com/api/docs/guides/latest-model?model=gpt-5.5
    Fundamenta: prompts orientados a resultado, com critérios de sucesso, restrições e condições de parada; evitar passo a passo quando o caminho não importa; absolutos só para invariantes e regras de decisão para julgamento; começar pela menor versão que preserva o contrato do produto ao migrar; estrutura sugerida (papel, personalidade, objetivo, critérios, restrições, saída, regras de parada).

13. **Prompt engineering**: https://developers.openai.com/api/docs/guides/prompt-engineering
    Fundamenta: Markdown e XML para delimitar seções; ordem identidade, instruções, exemplos, contexto; exemplos variados; testes e avaliações ao trocar de modelo; modelos com raciocínio rendem mais com orientação de alto nível.

14. **GPT-5 prompting guide** (Cookbook, arquivado): https://developers.openai.com/cookbook/examples/gpt-5/gpt-5_prompting_guide
    Fundamenta: instruções contraditórias prejudicam mais os modelos que seguem instruções com precisão, porque gastam raciocínio para conciliá-las (exemplo do cadastro e da emergência); incentivos do tipo "seja EXAUSTIVO" causam excesso de ferramentas. Usado só para pontos que o guia atual não contradiz.

15. **Custom instructions with AGENTS.md (Codex)**: https://developers.openai.com/codex/guides/agents-md
    Fundamenta: arquivos de instrução em camadas (global, projeto, subpasta), com o mais próximo prevalecendo; limite de tamanho; regras concisas com o comportamento esperado, o caminho seguro e a exceção.

17. **The Complete Guide to Building Skills for Claude** (guia em PDF da Anthropic): https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf
    Fundamenta: três níveis de carregamento; skills devem funcionar ao lado de outras; partir de dois ou três casos de uso concretos; gatilhos negativos na descrição contra ativação indevida; perguntar ao modelo quando ele usaria a skill para conferir a leitura da descrição; regras ignoradas por excesso de texto, posição no meio do texto ou linguagem ambígua; scripts para validações críticas; corpo com menos de 5.000 palavras.

## Google

16. **Prompt design strategies (Gemini API)**: https://aistudio.google.com/docs/prompting-strategies (o endereço antigo em ai.google.dev redireciona para cá)
    Fundamenta: instruções claras e específicas; exemplos quase sempre, com formato consistente, e risco de imitação quando há exemplos demais; acrescentar o contexto em vez de supor que o modelo o tem; para modelos recentes, linguagem direta sem tom persuasivo, um único sistema de delimitação, termos ambíguos definidos, instruções principais no início e pergunta no final após contexto longo; iteração com reformulação.

## Base dos pontos acrescentados na versão 1.1

A versão 1.1 incorporou sugestões de uma revisão feita por outro assistente de IA. Cada sugestão adotada foi conferida contra as fontes acima:

- Motivo dispensado quando já é evidente: Anthropic 1 (o teste "isso justifica o custo em tokens?") e agentskills 9 (cortar o que o agente não erraria sem a instrução).
- Separar obrigação, preferência e decisão delegada: Anthropic 1 (modelos de formato rígidos ou flexíveis conforme a necessidade) e OpenAI 12 (absolutos para invariantes, regras de decisão para julgamento).
- Ensinar a decidir no lugar de adjetivos de qualidade: Anthropic 2 (ser específico sobre o resultado) e Google 16 (definir termos ambíguos).
- Dado faltante e prioridade entre fontes de instrução: OpenAI 12 (comportamento diante de evidência ausente, "peça o menor dado que falta") e OpenAI 14 (hierarquia de instruções).
- Ferramentas com pré-condição, sucesso e falha: Anthropic 6 (descrições explícitas e contexto implícito tornado explícito) e OpenAI 12 (efeitos colaterais permitidos e ações concluídas antes da resposta).
- Conteúdo externo como dado e acesso mínimo: Anthropic 4 (riscos de instruções que levam o agente a fontes externas não confiáveis e a ações não pretendidas).
- Verificação final curta: Anthropic 2 (excesso de exploração e verificação nos modelos atuais) e OpenAI 12 (regras de parada; esforço maior pode piorar a saída).
- Exemplos ilustrativos ou obrigatórios e exemplos que mostram a decisão: Anthropic 1 (modelos rígidos ou flexíveis) e Google 16 (risco de imitação).
- Requisitos de cada ambiente além da especificação: Anthropic 1 (palavras reservadas no nome) e agentskills 8 (campo experimental com suporte variável).
- Tipos de caso de teste, rubrica, regressão e teste de corte: agentskills 9 e 11 (versão anterior como base, critérios com evidência, "se houver dúvida, teste") e OpenAI 13 (avaliações ao mudar o prompt ou o modelo).

## Base dos pontos acrescentados na versão 1.2

A versão 1.2 avaliou uma pesquisa de apoio produzida com outro assistente de IA. Os pontos adotados foram conferidos contra as fontes oficiais:

- Revisar rascunhos de skill gerados por IA: Anthropic 1 (revisar a concisão do que a instância auxiliar escreveu) e agentskills 9 (rascunhos genéricos quando falta material do domínio).
- Encadear prompts só para inspecionar etapas ou impor sequência: Anthropic 2 (seção sobre encadeamento de prompts).
- Verificar posição e conflito antes de reforçar uma regra ignorada: Anthropic 17 (instruções enterradas) e Google 16 (instruções principais no início).
- Skills que funcionam ao lado de outras e risco de escopo estreito demais: Anthropic 17 e agentskills 9.
- Perguntar ao modelo quando ele usaria a skill: Anthropic 17.

Referências citadas na pesquisa que não entram nesta lista por não serem documentação oficial: o artigo de Drew Breunig "How Long Contexts Fail" (https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html, existe e descreve envenenamento, distração, confusão e conflito de contexto) e o artigo acadêmico "The Prompt Report" (https://arxiv.org/abs/2406.06608, existe; revisão sistemática com 58 técnicas de prompt em texto). Os dois são úteis como leitura complementar.

## Onde as fontes concordam

- O motivo das instruções melhora a generalização (Anthropic 2, 7; agentskills 9; OpenAI 15 pede o comportamento esperado e o caminho seguro).
- Linguagem enfática e absolutos em excesso pioram modelos atuais (Anthropic 2, 7; OpenAI 12, 14; Google 16 pede evitar tom persuasivo).
- Exemplos variados e delimitados ensinam formato melhor que descrição (Anthropic 2, 5; OpenAI 13; Google 16).
- Contexto longo antes da pergunta (Anthropic 2; Google 16).
- Testar com casos concretos e comparar versões (todas).
- Descrever o resultado e calibrar o detalhe conforme a fragilidade (Anthropic 1, 5; agentskills 9; OpenAI 12).

## Onde divergem ou exigem cuidado

- **Ponto de vista da descrição de skill.** A Anthropic pede terceira pessoa e desaconselha "você pode usar". A agentskills.io recomenda imperativo ("Use this skill when..."). A skill adota as duas partes: o que faz em terceira pessoa e quando usar no imperativo, sem "eu" nem "você".
- **Descrição insistente ou contida.** O skill-creator e a agentskills.io recomendam descrições "um pouco insistentes" porque skills são subutilizadas; o guia de prompting da Anthropic alerta que modelos recentes disparam ferramentas e skills em excesso com linguagem agressiva. A skill resolve listando contextos de uso de forma explícita, sem ênfase, e manda validar com o teste de ativação.
- **Lugar do contexto.** A OpenAI sugere contexto no fim do prompt de sistema; Anthropic e Google, documentos longos antes da pergunta. São situações diferentes (material variável anexado ao prompt de sistema e documento longo seguido de pergunta); a skill orienta a colocar documentos longos antes da instrução final.
- **Exemplos sempre ou só quando necessário.** O Google recomenda incluir exemplos quase sempre; Anthropic e agentskills.io os recomendam quando formato e tom importam. A skill segue a segunda posição e alerta para a imitação.
- **Fortalecer a linguagem quando uma regra é ignorada.** O guia de skills da Anthropic menciona trocar "always" por "MUST" como possível ajuste; o guia de prompting e o skill-creator recomendam suavizar. A skill permite ênfase só depois de um teste mostrar que a regra está sendo ignorada, e pede antes verificar se falta motivo ou se a regra está enterrada.
- **Cabeçalhos "Critical".** O guia completo da Anthropic (17) sugere, para regras ignoradas, títulos como "## Important" e prefixos "CRITICAL:"; o guia de prompting (2) e o skill-creator (7) recomendam suavizar esse tipo de ênfase nos modelos atuais. A skill mantém o tom normal como padrão e permite ênfase apenas depois de verificar posição, conflito e motivo da regra.
- **Números de modelos.** As páginas citam modelos específicos que mudam com frequência. A skill evita nomes de modelos e mantém só as recomendações que aparecem em mais de uma geração.

## Referência de experiência prática da versão 1.3

AKITA, Fabio. *Competente o Suficiente*. Edição 1.0, revisão v1.1.0 (18/11/2026). https://github.com/akitaonrails/ai-book-2026/releases. Capítulos 8 (avaliar soluções anteriores e verificadores externos), 9 (decidir o que precisa virar skill, conhecimento do projeto e exemplos vivos), 11 e 12 (limites da avaliação e indicadores que não capturam o resultado). As propostas são adaptações dos princípios a esta skill; o relato de programação não prova eficácia universal. A mudança da checklist de exemplos também corrige a inconsistência interna da v1.2.
