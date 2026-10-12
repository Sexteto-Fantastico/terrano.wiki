# Registrar Saída de Estoque

## 1. Objetivo do fluxo
Registrar a saída de produtos de um estoque, diminuindo o saldo. Inclui o caso de atender uma solicitação de material.

## 2. Antes de começar
- Você precisa de permissão para visualizar Saídas de estoque.
- Os produtos precisam ter saldo no estoque de origem. Consulte em [Posicionamento de Estoque](Paginas/Posicionamento-de-Estoque).
- Para atender uma solicitação, anote o **número da solicitação** (coluna "Solicitação" em [Solicitações de Material](Paginas/Solicitacoes-de-Material)).

## 3. Passo a passo
1. Abra [Saídas de Estoque](Paginas/Saidas-de-Estoque) e clique em **Adicionar**.
2. Confira o **Local de Estoque (Origem)**.
3. Escolha a **Categoria da Saída**:
   - **Requisição de Material**: para atender uma solicitação.
   - **Transferência entre Locais**, **Defeito / Avaria**, **Devolução** ou **Ajuste de Estoque**, conforme o motivo.
4. Se escolheu **Requisição de Material**, informe o número no campo **ID da Requisição Interna**.
5. Se quiser, escreva uma observação em **Observações Internas (Opcional)**.
6. Clique em **Adicionar Item**. Escolha o **Produto**, informe a **Qtd.** e o **Custo Unit.** Repita para cada produto.
7. Clique em **Salvar**.
8. Se atendeu uma solicitação, atualize o status dela. Veja [Solicitar e Acompanhar Material](Fluxos/Solicitar-e-Acompanhar-Material).

## 4. Resultado esperado
Aparece "Saída de estoque registrada com sucesso!" e o sistema volta à lista de saídas. O saldo dos produtos diminui no estoque de origem. Em saídas de requisição, a coluna **Requisição de Estoque** mostra o número da solicitação.

## 5. Problemas comuns
- **"Erro ao registrar saída de estoque. Verifique o saldo disponível."**: pode faltar saldo para algum produto. Confira o saldo e reduza a quantidade.
- **O campo ID da Requisição Interna não aparece**: ele só aparece com a categoria **Requisição de Material**.
- **Fiz uma transferência entre estoques**: a saída não pede o estoque de destino. Registre também a entrada no outro estoque (veja [Registrar Entrada de Ajuste](Fluxos/Registrar-Entrada-de-Ajuste)). *(A confirmar.)*
- **Registrei errado**: veja [Inativar Entrada ou Excluir Saída](Fluxos/Inativar-Entrada-ou-Excluir-Saida).

## 6. Veja também
- [Saídas de Estoque](Paginas/Saidas-de-Estoque)
- [Solicitações de Material](Paginas/Solicitacoes-de-Material)
- [Posicionamento de Estoque](Paginas/Posicionamento-de-Estoque)
