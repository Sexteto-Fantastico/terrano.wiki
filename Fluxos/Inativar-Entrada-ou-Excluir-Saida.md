# Inativar Entrada ou Excluir Saída

## 1. Objetivo do fluxo
Desfazer uma entrada ou uma saída de estoque registrada por engano, voltando o saldo dos produtos ao que era antes.

## 2. Antes de começar
- Você precisa de permissão para visualizar Entradas ou Saídas de estoque.
- Saiba que a ação **não pode ser desfeita**: nem a entrada inativada nem a saída excluída podem ser reativadas. Para corrigir depois, será preciso registrar outra entrada ou saída.

## 3. Passo a passo

### Inativar uma entrada
1. Abra [Entradas de Estoque](Paginas/Entradas-de-Estoque).
2. Desligue a chave **Ativo** da entrada na lista. Também é possível abrir **Ver detalhes** e clicar em **Inativar**.
3. Na janela "Inativar Entrada de Estoque", leia o aviso: "Ao inativar esta entrada, o saldo dos produtos será revertido. Deseja continuar?"
4. Clique em **Confirmar**. Para desistir, clique em **Cancelar**.

### Excluir uma saída
1. Abra [Saídas de Estoque](Paginas/Saidas-de-Estoque).
2. Desligue a chave **ativo** da saída.
3. Na janela "Excluir Saída de Estoque", leia o aviso: "Tem certeza de que deseja excluir esta saída de estoque? Esta ação estornará as quantidades de volta para o estoque e não pode ser desfeita."
4. Clique em **Confirmar**. Para desistir, clique em **Cancelar**.

## 4. Resultado esperado
- Entrada: aparece "Entrada inativada com sucesso. O saldo foi revertido."
- Saída: aparece "Saída excluída com sucesso. O saldo foi estornado."
- O saldo dos produtos volta ao valor anterior. Confira em [Posicionamento de Estoque](Paginas/Posicionamento-de-Estoque).

## 5. Problemas comuns
- **"Erro ao inativar a entrada." ou "Erro ao excluir a saída."**: o sistema não conseguiu desfazer. Pode haver, por exemplo, saldo insuficiente depois de saídas já feitas com esses produtos. Leia a mensagem do sistema.
- **"A reativação de entrada de estoque não é suportada." / "A reativação de saída de estoque não é suportada."**: não é possível ligar a chave de novo. Registre uma nova entrada ou saída.
- **A linha da saída excluída não fica riscada**: isso é normal nesta lista.

> **Atenção:** se a entrada era baseada em uma compra, a compra continua ativa. Você pode registrar uma nova entrada a partir dela.

## 6. Veja também
- [Entradas de Estoque](Paginas/Entradas-de-Estoque)
- [Saídas de Estoque](Paginas/Saidas-de-Estoque)
- [Devolver Itens de uma Entrada](Fluxos/Devolver-Itens-de-uma-Entrada)
