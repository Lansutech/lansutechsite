---
name: lansu-revisao
description: "Revisar diffs e PRs em busca de regressões em lansutechsite."
---

# lansutechsite — revisao

Leia as instruções aplicáveis e confira src/pages/Index.tsx na raiz do repositório. Verifique navegação das seções, destino dos contatos e caminhos de assets em subdiretório. Confira as notas do site em ProjetosObisidian quando disponíveis.

## Revisar sem editar

Defina a base pelo pedido ou pelo destino do PR. Compare desde o ancestral comum quando houver branch de destino. Para trabalho local, confira separadamente índice, alterações fora do índice e arquivos novos. Informe a base e o escopo efetivamente lido.

Trace cada regra alterada até os consumidores. Tente demonstrar quebra de contrato, perda de dados, inconsistência após erro ou regressão de autorização. Em UI percorra estados de falha e recuperação. Em documentação teste o procedimento descrito contra os artefatos reais.

Ordene achados por impacto. Para cada um informe gravidade, arquivo e linha, condição reproduzível, comportamento observado ou inferido, consequência e teste que detectaria a falha. Separe problemas preexistentes e perguntas de produto. Se não houver achados, declare o que ficou sem cobertura. Não classifique preferência estética como bloqueio.

## Como verificar neste projeto

Na raiz execute npm run lint e npm run build. Verifique o fluxo descrito em tela estreita e desktop, inclusive foco por teclado e recuperação de erro. Sem script de testes, registre o roteiro manual e o resultado de cada passo.

Em revisão ou ticket, use estas verificações como referência para avaliar cobertura ou definir o aceite. Diferencie testes sugeridos dos executados.
