# Registrar Entrada de Ajuste

## 1. Objetivo do fluxo
Aumentar o saldo de produtos no estoque sem usar uma compra, por exemplo para corrigir uma contagem ou registrar produtos que chegaram sem pedido.

## 2. Antes de começar
- Você precisa de permissão para visualizar Entradas de estoque.
- Os produtos e o estoque de destino precisam estar cadastrados e ativos. Veja [Cadastrar um Produto](Fluxos/Cadastrar-um-Produto).

## 3. Passo a passo
1. Abra [Entradas de Estoque](Paginas/Entradas-de-Estoque) e clique em **Adicionar**.
2. Em **Categoria**, escolha **Ajuste**.
3. Confira a **Data de entrega** (não pode ser futura) e o **Estoque de destino**.
4. Se quiser, escreva uma observação em **Anotações internas (opcional)**.
5. Em **Itens da entrada**, clique em **Adicionar item**.
6. Clique no campo do produto, digite parte do nome em "Buscar produto por nome..." e escolha o produto.
7. Informe a **Qtd.** e o **Custo unit.** O **Total** da linha é calculado sozinho.
8. Repita os passos 5 a 7 para cada produto. Para remover uma linha, clique na lixeira.
9. Confira o **Valor total da entrada** no rodapé.
10. Clique em **Salvar**.

## 4. Resultado esperado
Aparece "Entrada registrada com sucesso!" e o detalhe da entrada abre. O saldo dos produtos aumenta no estoque escolhido.

## 5. Problemas comuns
- **"Nenhum produto encontrado."**: o produto pode estar inativo ou o nome digitado está diferente. Tente outra parte do nome.
- **Não consigo remover a única linha**: a lixeira fica desabilitada quando há só um item.
- **Mensagem de erro ao salvar**: leia o texto, corrija e tente de novo. Sem explicação, aparece "Erro ao registrar entrada de estoque."
- **Registrei errado**: veja [Inativar Entrada ou Excluir Saída](Fluxos/Inativar-Entrada-ou-Excluir-Saida).

## 6. Veja também
- [Entradas de Estoque](Paginas/Entradas-de-Estoque)
- [Registrar Compra e Entrada de Estoque](Fluxos/Registrar-Compra-e-Entrada-de-Estoque)
- [Posicionamento de Estoque](Paginas/Posicionamento-de-Estoque)
