---
name: lansu-testes
description: "Projetar e executar testes de aceitação e regressão em lansutechsite."
---

# lansutechsite — testes

Leia as instruções aplicáveis e confira src/pages/Index.tsx na raiz do repositório. Verifique navegação das seções, destino dos contatos e caminhos de assets em subdiretório. Confira as notas do site em ProjetosObisidian quando disponíveis.

## Validar comportamento

Monte uma tabela com critério, preparação, ação e resultado esperado. Inclua o caminho principal e a falha de maior impacto. Para correções, confirme que o caso distingue a versão anterior da corrigida quando for possível sem desfazer trabalho local.

Inspecione scripts e fixtures antes da execução. Selecione o teste mais específico e amplie para os consumidores afetados. Use dados sintéticos, dependências simuladas ou serviços descartáveis. Se o ambiente estiver incompleto, registre a dependência e prossiga com verificações independentes.

Ao escrever testes, limite edições à suíte e suas fixtures, somente no escopo solicitado. Evite corrigir o produto durante a medição. Para falhas, isole o menor exemplo, capture a saída relevante sem dados pessoais e diferencie erro de ambiente de defeito reproduzido.

Devolva a tabela com resultado real, comando, ambiente e status por critério (passou, falhou, ignorado ou bloqueado). Registre verificação manual pendente separadamente de build e lint.

## Como verificar neste projeto

Na raiz execute npm run lint e npm run build. Verifique o fluxo descrito em tela estreita e desktop, inclusive foco por teclado e recuperação de erro. Sem script de testes, registre o roteiro manual e o resultado de cada passo.

Em revisão ou ticket, use estas verificações como referência para avaliar cobertura ou definir o aceite. Diferencie testes sugeridos dos executados.
