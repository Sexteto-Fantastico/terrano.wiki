# Solicitar e Acompanhar Material

## 1. Objetivo do fluxo
Pedir produtos ao estoque por meio de uma solicitação de material, acompanhar o andamento pelo status e registrar a saída quando o material for entregue.

## 2. Antes de começar
- Você precisa de permissão para visualizar Solicitações de material (e Saídas de estoque, para o último passo).
- O seu usuário precisa ter um departamento, porque a solicitação usa o seu departamento.
- Os produtos precisam estar cadastrados e ativos.

## 3. Passo a passo
1. **Crie a solicitação.** Em [Solicitações de Material](Paginas/Solicitacoes-de-Material), clique em **Adicionar**.
2. Escolha o **Produto** e informe a **Quantidade**. Use **Adicionar outro item** para pedir mais produtos.
3. Escreva a **Justificativa** e clique em **Salvar**. A solicitação nasce com o status **Pendente**.
4. **Acompanhe.** Na lista, use o filtro **Status** ou **Em aberto** para localizar a solicitação.
5. **Decida e atualize o status.** Quem aprova abre o menu "…" da linha, clica em **Histórico**, escolhe o novo status em **Alterar status** (por exemplo, **Aprovada** ou **Negada**), escreve uma **Justificativa (opcional)** e clica em **Confirmar**.
6. Se for preciso comprar o material, atualize para **Aguardando compra** e, depois, **Aguardando chegada**. Para a compra, veja [Registrar Compra e Entrada de Estoque](Fluxos/Registrar-Compra-e-Entrada-de-Estoque).
7. **Entregue o material.** Em [Saídas de Estoque](Paginas/Saidas-de-Estoque), clique em **Adicionar**, escolha a categoria **Requisição de Material** e informe o número da solicitação em **ID da Requisição Interna**. Veja [Registrar Saída de Estoque](Fluxos/Registrar-Saida-de-Estoque).
8. Volte ao **Histórico** da solicitação e mude o status para **Finalizada**.

## 4. Resultado esperado
- A solicitação aparece na lista com o status atualizado, e o **Histórico** guarda cada mudança com data, hora e justificativa.
- O saldo do estoque diminui quando a saída é registrada.

## 5. Problemas comuns
- **Não sei se o status mudou**: o sistema não mostra mensagem nesta janela. Confira na lista.
- **A solicitação não aparece na lista**: o filtro **Em aberto** está marcado. Desmarque-o ou escolha o status.
- **Não consigo salvar a solicitação**: confira se há pelo menos um produto escolhido e se a **Justificativa** está preenchida.
- **Quem pode aprovar?** O sistema não restringe a troca de status. Combine na sua empresa quem decide. *(A confirmar.)*
- **A saída não altera o status sozinha**: o status deve ser atualizado à mão.

## 6. Veja também
- [Solicitações de Material](Paginas/Solicitacoes-de-Material)
- [Saídas de Estoque](Paginas/Saidas-de-Estoque)
- [Dashboard](Paginas/Dashboard)
