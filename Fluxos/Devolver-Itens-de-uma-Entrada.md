# Devolver Itens de uma Entrada

## 1. Objetivo do fluxo
Devolver ao fornecedor produtos de uma entrada de estoque, diminuindo o saldo do estoque que os recebeu.

## 2. Antes de começar
- Você precisa de permissão para visualizar Entradas de estoque.
- A entrada precisa estar **ativa**. Entradas inativas não têm o botão **Nova devolução**.
- Tenha em mãos os itens e as quantidades a devolver e, se houver, o número e a série da nota fiscal da devolução.

## 3. Passo a passo
1. Abra [Entradas de Estoque](Paginas/Entradas-de-Estoque).
2. Na linha da entrada, abra o menu "…" e clique em **Ver detalhes**.
3. Clique em **Nova devolução**.
4. Na janela, deixe marcados só os itens que serão devolvidos.
5. Em cada item marcado, informe a quantidade a devolver. Ela não pode passar da quantidade original ("Orig.").
6. Se quiser, preencha **NF Número (opcional)**, **NF Série (opcional)** e **Anotações internas (opcional)**.
7. Clique em **Confirmar devolução**.

## 4. Resultado esperado
Aparece "Devolução registrada com sucesso." O sistema grava uma **saída** da categoria **Devolução**, ligada ao estoque da entrada, e o saldo dos produtos diminui. Você pode ver a devolução em [Saídas de Estoque](Paginas/Saidas-de-Estoque).

## 5. Problemas comuns
- **"Selecione ao menos um item para devolver."**: marque pelo menos um item.
- **"Estoque de origem não encontrado na entrada."**: a devolução não pôde ser feita. Fale com o administrador.
- **"Erro ao registrar devolução."**: leia o texto do sistema. Pode ser falta de saldo ou a quantidade já devolvida.
- **O detalhe da entrada continua dizendo "Nenhuma devolução registrada."**: essa mensagem é fixa. Confira a devolução em [Saídas de Estoque](Paginas/Saidas-de-Estoque).
- **Devolvi a mais por engano**: o sistema limita a quantidade à da entrada original, mas não considera devoluções anteriores nessa conta. Confira o histórico antes. *(A confirmar.)*
- **Devolução errada**: exclua a saída. Veja [Inativar Entrada ou Excluir Saída](Fluxos/Inativar-Entrada-ou-Excluir-Saida).

## 6. Veja também
- [Entradas de Estoque](Paginas/Entradas-de-Estoque)
- [Saídas de Estoque](Paginas/Saidas-de-Estoque)
- [Rastreamento de Produto](Paginas/Rastreamento-de-Produto)
