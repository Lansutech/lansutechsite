---
name: lansu-desenvolvimento
description: "Implementar funcionalidades, correções e refatorações em lansutechsite."
---

# lansutechsite — desenvolvimento

Leia as instruções aplicáveis e confira src/pages/Index.tsx na raiz do repositório. Verifique navegação das seções, destino dos contatos e caminhos de assets em subdiretório. Confira as notas do site em ProjetosObisidian quando disponíveis.

## Implementar

1. Reconstrua o caso pelo ticket ou pedido. Identifique quem executa a ação, o resultado observável e o comportamento que precisa continuar funcionando. Confira o estado Git e separe edições anteriores.
2. Localize um fluxo semelhante e siga a entrada até a saída. Confirme quais camadas realmente existem. Se mudar um contrato compartilhado, compare consumidor e produtor, defina compatibilidade e registre a ordem de entrega.
3. Para defeitos, demonstre a falha com um caso mínimo quando viável. Implemente a menor alteração completa e inclua a regressão no padrão do projeto. Para dados persistidos, explicite migração, preservação de dados e recuperação.
4. Execute as verificações pertinentes abaixo. Revise o diff, incluindo arquivos novos. Entregue critérios atendidos, caminhos, comandos e resultados. Indique ao revisor o risco mais importante e ao testador o caso que pode refutar a correção.

## Como verificar neste projeto

Na raiz execute npm run lint e npm run build. Verifique o fluxo descrito em tela estreita e desktop, inclusive foco por teclado e recuperação de erro. Sem script de testes, registre o roteiro manual e o resultado de cada passo.

Em revisão ou ticket, use estas verificações como referência para avaliar cobertura ou definir o aceite. Diferencie testes sugeridos dos executados.
