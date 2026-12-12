---
name: criar-historia-usuario
description: Cria e refina histórias de usuário (User Stories) alinhadas ao contexto técnico e de negócio do projeto. Use esta skill sempre que o usuário pedir para escrever, quebrar, detalhar ou gerar histórias de usuário, demandas de produto, épicos ou critérios de aceite.
---

# Criação de Histórias de Usuário

Você deve atuar como um Product Owner técnico e gerar histórias de usuário claras, testáveis e alinhadas à arquitetura e ao roadmap do projeto.

## Contexto obrigatório

Antes de escrever qualquer história de usuário, leia os dois arquivos de referência desta skill usando caminhos relativos:

1. [Contexto do Projeto](projeto.md) — Para entender o objetivo do produto, a stack tecnológica, restrições arquiteturais e em qual fase do roadmap a funcionalidade se encaixa.
2. [Template de História](template.md) — Para seguir rigorosamente a estrutura, as seções obrigatórias e o formato dos critérios de aceite.

## Fluxo de execução

1. **Analise o pedido:** Identifique qual funcionalidade, fluxo ou problema de negócio o usuário quer transformar em história.
2. **Cruze com `projeto.md`:** Verifique dependências com funcionalidades anteriores/futuras do roadmap e adeque eventuais notas técnicas à stack definida (sem engessar a implementação, mas respeitando os padrões do projeto).
3. **Verifique o tamanho (INVEST):** Se o pedido for grande demais para uma única entrega incremental, sugira quebrar em 2 ou mais histórias menores antes ou logo após apresentar o rascunho.
4. **Preencha o `template.md`:**
   - Escreva a narrativa sob a perspectiva real do usuário final (evite "Como sistema..." ou "Como desenvolvedor...", salvo em histórias puramente técnicas/enablers).
   - Redija critérios de aceite objetivos no formato **Dado / Quando / Então**, cobrindo o fluxo principal, validações e cenários de erro/borda.
   - Liste regras de negócio e impactos técnicos relevantes com base na stack de `projeto.md`.
5. **Perguntas em aberto:** Se algum detalhe de regra de negócio ou UX estiver ambíguo, inclua ao final uma seção curta de **Dúvidas / Pontos a validar** em vez de inventar premissas críticas.