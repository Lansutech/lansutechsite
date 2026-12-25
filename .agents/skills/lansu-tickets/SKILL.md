---
name: lansu-tickets
description: "Criar ou refinar tickets e critérios de aceite em lansutechsite."
---

# lansutechsite — tickets

Leia as instruções aplicáveis e confira src/pages/Index.tsx na raiz do repositório. Verifique navegação das seções, destino dos contatos e caminhos de assets em subdiretório. Confira as notas do site em ProjetosObisidian quando disponíveis.

## Especificar uma entrega

Procure demandas relacionadas por domínio e comportamento. Reutilize o identificador de uma demanda existente quando for um refinamento. Separe entregas que podem ser aceitas de forma independente e ordene as dependências. Classifique cada item como defeito, lacuna, melhoria ou decisão pendente.

Use o formato local. Quando não houver modelo, redija em português com estes campos.

- Título com ação e resultado, prioridade justificada pelo impacto e dependências.
- Pessoa afetada, cenário atual e evidência com arquivo, rota ou teste. Identifique o que foi reproduzido e o que ainda é hipótese.
- Objetivo, escopo, exclusões, regras, contratos e componentes envolvidos.
- Critérios numerados em Dado/Quando/Então, incluindo uma exceção. Associe a cada critério um teste, preparação e resultado verificável.
- Decisões em aberto, riscos e sequência de implantação quando houver mais de um projeto.

Mantenha decisões pendentes explícitas quando mudarem o aceite. Entregue o rascunho no chat ou no caminho pedido conforme a convenção local. Só publique no rastreador com solicitação explícita. Não implemente a demanda durante a especificação.

## Como verificar neste projeto

Na raiz execute npm run lint e npm run build. Verifique o fluxo descrito em tela estreita e desktop, inclusive foco por teclado e recuperação de erro. Sem script de testes, registre o roteiro manual e o resultado de cada passo.

Em revisão ou ticket, use estas verificações como referência para avaliar cobertura ou definir o aceite. Diferencie testes sugeridos dos executados.
