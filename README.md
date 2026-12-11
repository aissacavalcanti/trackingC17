# Ciclo 17 · Estoque e giro das ofertas

Painel com o estoque disponível e o giro de vendas dos itens em oferta do ciclo 17 (01/12 a 25/12/2026), com análise separada de **ofertas regulares** e **lançamentos**.

## Como publicar no GitHub Pages

1. Crie um repositório (de preferência **privado** ou da organização: o painel tem faturamento e estoque por loja).
2. Suba os arquivos desta pasta (`index.html`, `README.md` e `.nojekyll`) na raiz do repositório.
3. Em **Settings → Pages**, escolha *Deploy from a branch*, branch `main`, pasta `/ (root)` e salve.
4. Em alguns minutos o link aparece na mesma tela (`https://<organização>.github.io/<repositório>/`).

O painel é um arquivo só, sem dependências externas: também abre direto no navegador com dois cliques no `index.html`.

## O que tem no painel

- **Visão geral:** indicadores de ofertas regulares e lançamentos, giro por praça, itens que mais venderam, itens com mais sobra e itens com risco de ruptura.
- **Ofertas regulares** e **Lançamentos:** tabela por item (clique na linha para ver por praça e loja) e botão para baixar CSV. Todas as tabelas têm linha de total.
- **Kits:** os 47 kits de Natal do ciclo, com estoque do saldo de kits de 02/12, vendas desde 22/09 e giro por item, praça e loja.
- **Mais vendidos:** ranking dos itens por receita ou unidades vendidas no ciclo desde 01/12, com a venda de cada dia, a evolução em mini barras e a variação de posição no ranking.
- **Ranking geral:** tudo o que foi vendido nas lojas desde 01/12 (não só as campanhas), com categoria, subcategoria e marca da dSKU.
- **Rupturas:** SKUs das campanhas zerados nas top 30 lojas (por giro ou faturamento), demanda perdida por dia e perda de receita projetada até 25/12, com o estoque disponível na rede para transferência.
- **Potencial por praça:** cards com os totais (potencial total, ofertas, lançamentos, preço cheio, receita projetada e conversão) e potencial de receita do estoque disponível (preço com desconto) e receita projetada até 25/12, separando ofertas regulares, lançamentos e kits.
- **Lojas:** estoque, venda e giro por loja (todos os grupos juntos ou ofertas, lançamentos e kits separados), além da participação desses itens no faturamento da loja.
- Os filtros de praça, canal, loja, categoria e busca valem em todas as abas.

## Base dos dados (atualizado em 11/12/2026 às ~10h00)

- **Lojas:** PDVs da aba dCentros (dCentro atualizada), com praça e canal de lá.
- **Estoque atual:** saldo de estoque de 11/12 por loja (itens do ciclo em oferta e lançamentos). Giro = vendido ÷ (estoque atual + vendido).
- **Vendas:** relatório ABC de 01/12 a 11/12 (último dia parcial). Para os lançamentos também entra a venda antecipada de 23 a 30/11; para os kits de Natal, as vendas desde 22/09.
- **Descontos ativos:** ofertas regulares só com desconto de 15% ou mais, mais as exceções informadas: Malbec Des Col V7 (9%), The Blend EDP 100ml (10%), The Blend Amber Saffron (13%) e Lily Creme Acetinado 250g (20%, códigos 88203 e 48060). Mecânicas condicionadas (combo, compre e leve, compre 2+, progressiva, flash promo), boleto turbinado, live/in company e ações de revendedor não contam. Lançamentos: todos com desconto ativo (desconto da campanha de lançamento).
- **Situação do item:** Risco de ruptura = o estoque acaba antes de 25/12 no ritmo atual; Giro baixo = giro projetado até 25/12 abaixo de 50%; No ritmo = giro projetado de 50% ou mais sem faltar estoque.

Para atualizar, gere um novo `index.html` com os arquivos do dia e substitua o arquivo no repositório.
