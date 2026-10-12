# Consultar Saldo e Histórico de um Produto

## 1. Objetivo do fluxo
Descobrir quanto existe de um produto em um estoque e entender como esse saldo chegou até ali, vendo as entradas e saídas.

## 2. Antes de começar
- Você precisa de permissão para visualizar Posição de estoque e Rastreio de produto.

## 3. Passo a passo
1. Abra [Posicionamento de Estoque](Paginas/Posicionamento-de-Estoque).
2. No seletor, escolha o estoque.
3. Digite o código ou o nome do produto em **Buscar por código ou nome...** e pressione **Enter**.
4. Leia a **QUANTIDADE** e o **STATUS** (Esgotado, Baixo, Adequado ou Excesso).
5. Na linha do produto, clique no ícone de histórico (**Ver rastreamento do produto**).
6. Em [Rastreamento de Produto](Paginas/Rastreamento-de-Produto), o produto já vem escolhido. Se quiser, clique em **Filtrar por período** e escolha as datas.
7. Leia os cartões **Custo Médio Histórico**, **Custo Médio Período**, **Total de Entradas** e **Total de Saídas**.
8. Na tabela, veja cada movimentação: data, tipo (Entrada ou Saída), finalidade, quantidade e valores.

## 4. Resultado esperado
Você sabe o saldo atual, o status do produto e o histórico de movimentações do período, com os custos médios.

## 5. Problemas comuns
- **O produto não aparece no posicionamento**: confira se escolheu o estoque certo e se o produto tem movimentações nele.
- **"Este almoxarifado está vazio"**: não há produtos nesse estoque. Registre uma entrada em [Entradas de Estoque](Paginas/Entradas-de-Estoque).
- **"Sem movimentações"**: o produto ainda não teve entradas ou saídas.
- **Não acho o produto no seletor do rastreamento**: ele mostra apenas produtos ativos, até 100. Chegue pelo ícone de histórico do posicionamento.
- **O saldo não bate com o esperado**: confira entradas e saídas inativadas ou excluídas e veja [Inativar Entrada ou Excluir Saída](Fluxos/Inativar-Entrada-ou-Excluir-Saida).

## 6. Veja também
- [Posicionamento de Estoque](Paginas/Posicionamento-de-Estoque)
- [Rastreamento de Produto](Paginas/Rastreamento-de-Produto)
- [Glossário](Glossario)
