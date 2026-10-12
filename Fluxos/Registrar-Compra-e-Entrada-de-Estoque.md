# Registrar Compra e Entrada de Estoque

## 1. Objetivo do fluxo
Registrar uma compra feita a um fornecedor e, quando os produtos chegarem, dar entrada deles no estoque usando os dados da compra.

## 2. Antes de começar
- Você precisa de permissão para visualizar Compras e Entradas de estoque.
- O fornecedor, os produtos e o estoque de destino precisam estar cadastrados e ativos.

> **Atenção:** a compra não aumenta o saldo. Só a entrada de estoque aumenta o saldo.

## 3. Passo a passo
1. **Cadastre o fornecedor**, se ainda não existir, em [Fornecedores](Paginas/Fornecedores).
2. **Registre a compra.** Em [Compras](Paginas/Compras), clique em **Adicionar**.
3. Escolha o **Fornecedor**, informe a **Data da compra** e o **Total**, e preencha o **NF número** e o **NF série**, se houver.
4. Em **Produtos**, use **Adicionar produto** para incluir cada produto com **Quantidade** e **Preço unitário**.
5. Em **Pagamentos**, use **Adicionar pagamento** para informar a **Forma** e o **Total** de cada pagamento.
6. Clique em **Salvar** e depois em **OK**.
7. **Quando os produtos chegarem,** vá para [Entradas de Estoque](Paginas/Entradas-de-Estoque) e clique em **Adicionar**.
8. Em **Categoria**, escolha **Compra**.
9. Em **Compra**, escolha a compra que você registrou. O sistema preenche fornecedor, nota fiscal e todos os itens.
10. Confira a **Data de entrega** (não pode ser futura) e o **Estoque de destino**.
11. Clique em **Salvar**.

## 4. Resultado esperado
- A compra aparece em [Compras](Paginas/Compras).
- Aparece "Entrada registrada com sucesso!" e o detalhe da entrada abre, mostrando os itens e o link para a compra.
- O saldo dos produtos aumenta no estoque escolhido. Você pode conferir em [Posicionamento de Estoque](Paginas/Posicionamento-de-Estoque).

## 5. Problemas comuns
- **A compra não aparece na lista de compras da entrada**: só aparecem compras **ativas**. Confira se a compra não foi excluída.
- **Não consigo editar os itens da entrada**: com a categoria **Compra**, os itens vêm da compra e ficam bloqueados. Corrija a compra e refaça a entrada, ou use a categoria **Ajuste** (veja [Registrar Entrada de Ajuste](Fluxos/Registrar-Entrada-de-Ajuste)).
- **O total da compra não bate com os produtos**: o campo **Total** é digitado por você e não é conferido pelo sistema.
- **Entrada registrada por engano**: veja [Inativar Entrada ou Excluir Saída](Fluxos/Inativar-Entrada-ou-Excluir-Saida).
- **A mesma compra pode gerar mais de uma entrada?** O código não impede. Confira antes de registrar para não duplicar. *(A confirmar.)*

## 6. Veja também
- [Compras](Paginas/Compras)
- [Entradas de Estoque](Paginas/Entradas-de-Estoque)
- [Fornecedores](Paginas/Fornecedores)
- [Devolver Itens de uma Entrada](Fluxos/Devolver-Itens-de-uma-Entrada)
