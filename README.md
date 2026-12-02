# Ciclo 17 · Estoque e giro das ofertas

Painel com o estoque disponível e o giro de vendas dos itens em oferta do ciclo 17 (01/12 a 25/12/2026), com análise separada de **ofertas regulares** e **lançamentos**.

## Como publicar no GitHub Pages

1. Crie um repositório (de preferência **privado** ou da organização: o painel tem faturamento e estoque por loja).
2. Suba os arquivos desta pasta na raiz do repositório: `index.html` e `dados1.js` a `dados5.js` (o painel precisa de todos juntos, na mesma pasta). Pode subir um ou dois por vez.
3. Em **Settings → Pages**, escolha *Deploy from a branch*, branch `main`, pasta `/ (root)` e salve.
4. Em alguns minutos o link aparece na mesma tela (`https://<organização>.github.io/<repositório>/`).

O painel não tem dependências externas: também abre direto no navegador com dois cliques no `index.html`, desde que os arquivos `dados*.js` estejam na mesma pasta.

## O que tem no painel

- **Visão geral:** indicadores de ofertas regulares e lançamentos, giro por praça, itens que mais venderam, itens com mais sobra e itens com risco de ruptura.
- **Ofertas regulares** e **Lançamentos:** tabela por item (clique na linha para ver por praça e loja) e botão para baixar CSV. Todas as tabelas têm linha de total.
- **Kits:** os 47 kits de Natal do ciclo, com estoque do saldo de kits de 02/12, vendas desde 22/09 e giro por item, praça e loja.
- **Potencial por praça:** cards com os totais (potencial total, ofertas, lançamentos, preço cheio, receita projetada e conversão) e potencial de receita do estoque disponível (preço com desconto) e receita projetada até 25/12, separando ofertas regulares, lançamentos e kits.
- **Lojas:** estoque, venda e giro por loja (todos os grupos juntos ou ofertas, lançamentos e kits separados), além da participação desses itens no faturamento da loja.
- Os filtros de praça, canal, loja, categoria e busca valem em todas as abas.

## Base dos dados (atualizado em 02/12/2026)

- **Lojas:** PDVs da aba dCentros (dCentro atualizada), com praça e canal de lá.
- **Estoque atual:** saldo de estoque de 02/12 por loja (itens do ciclo em oferta e lançamentos). Giro = vendido ÷ (estoque atual + vendido).
- **Vendas:** relatório ABC de 01/12 e de 02/12 (até ~14h). Para os lançamentos também entra a venda antecipada de 23 a 30/11; para os kits de Natal, as vendas desde 22/09.
- **Descontos ativos:** ofertas regulares só com desconto de 15% ou mais, mais o Malbec Des Col V7 (9%). Mecânicas condicionadas (combo, compre e leve, compre 2+, progressiva, flash promo), boleto turbinado, live/in company e ações de revendedor não contam. Lançamentos: todos com desconto ativo (desconto da campanha de lançamento).
- **Situação do item:** Risco de ruptura = o estoque acaba antes de 25/12 no ritmo atual; Giro baixo = giro projetado até 25/12 abaixo de 50%; No ritmo = giro projetado de 50% ou mais sem faltar estoque.

Para atualizar, gere novos `index.html` e `dados*.js` com os arquivos do dia e substitua todos no repositório.
