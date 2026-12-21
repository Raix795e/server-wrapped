# Retrospectiva Customizada · PixelDock

Template web em arquivo único (`index.html`) para gerar uma retrospectiva interativa da sua comunidade do Discord, com resumo geral, ranking de mensagens, gráficos e retrospectiva individual em slides estilo Wrapped.

## Funcionalidades

- **Personalização antes de carregar os dados:** defina o nome do site, destaque/ano, subtítulo e um símbolo/logo opcional direto na tela inicial.
- **Interface limpa após o carregamento:** os campos de personalização e upload somem automaticamente assim que os dados são carregados.
- **Carregamento automático:** lê o arquivo `./dados.csv` automaticamente na hospedagem (ex: Vercel) ou permite envio manual pelo navegador.
- **Persistência local:** salva a personalização e os dados enviados no `localStorage`.
- **Retrospectiva individual:** busca por nome de exibição, `@username` ou ID do Discord, abrindo slides interativos com posição, mensagens, tempo em voz, dias ativos, melhor mês e canal mais movimentado.
- **Modo claro e escuro:** alternância automática conforme o sistema e botão manual no topo.

## Como usar

1. Baixe ou clone este repositório.
2. Suba o `index.html` na Vercel, GitHub Pages ou abra direto no navegador.
3. Na tela inicial:
   - Preencha o nome do site, destaque/ano e subtítulo.
   - Se quiser, envie uma imagem para usar como símbolo (opcional).
   - Arraste ou escolha o arquivo `dados.csv`.
4. Se preferir carregar automaticamente sem upload manual, coloque o arquivo `dados.csv` na mesma pasta do `index.html`.

## Formato do `dados.csv`

O leitor aceita separador por vírgula (`,`), ponto e vírgula (`;`) ou tabulação (`\t`), em dois formatos:

- **Agregado (uma linha por usuário):** colunas como `usuario`, `nome`, `id`, `mensagens`, `voz_min`, `dias_ativos`, `melhor_mes` e colunas mensais (`jan`, `fev`, `2026_01`, etc.).
- **Detalhado (uma linha por mensagem):** colunas como `usuario`, `nome`, `id`, `canal` e `data`.

## Licença

© 2026 PixelDock. All rights reserved.

yourbot-verify-8d66a74567a3a1d8
