# Compras

## 1. Para que serve esta tela
Registra as compras feitas a fornecedores: quais produtos, em que quantidade e preço, a nota fiscal e as formas de pagamento. Uma compra pode ser usada depois para gerar uma [entrada de estoque](Paginas/Entradas-de-Estoque) com os itens já preenchidos.

> **Atenção:** registrar uma compra **não** aumenta o saldo do estoque. O saldo só aumenta quando você registra a entrada de estoque.

## 2. Quem pode acessar
Usuários com permissão para visualizar **Compras**.

## 3. Como chegar até ela
- Menu lateral: **Transações** > **Compra**.
- Tela [Dashboard](Paginas/Dashboard): link **Ver compras**.
- Tela [Início](Paginas/Inicio): cartão **Transações**.

O título da tela é "Compras".

## 4. Visão geral da tela
- **Filtros** no topo.
- **Tabela** com as compras.
- **Botão Adicionar** e contador de registros.
- **Paginação** no rodapé.

![Lista de compras com filtros e tabela](imagens/compras-lista.png)

Para o funcionamento comum das listas, veja [Primeiros Passos](Primeiros-Passos).

## 5. Campos e botões

### Filtros

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Fornecedor | Escolhe um fornecedor ("Fornecedor") | Não | |
| Data da compra | Filtra pela data | Não | |
| Data prevista | Filtra pela data prevista | Não | |
| NF número | Busca pelo número da nota ("Número da nota fiscal") | Não | |
| NF série | Busca pela série da nota ("Série da nota fiscal") | Não | |
| Ativo | Controla se inativos também aparecem | Não | Vem marcado |

### Colunas da tabela

| Coluna | O que mostra |
|---|---|
| ID | Número da compra |
| Fornecedor | Nome do fornecedor (ou o nome fantasia), ou "-" |
| Data da compra | Data da compra |
| Data prevista | Data prevista |
| NF número | Número da nota fiscal |
| NF série | Série da nota fiscal |
| Total | Valor total em reais |
| ativo | Chave para ativar ou inativar |
| Menu "…" | **Editar** e **Excluir** |

### Formulário (Nova compra / Editar compra)

**Dados principais**

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Fornecedor | Escolhe o fornecedor ("Selecione um fornecedor") | Não | Opção "Sem fornecedor" |
| Data da compra | Data em que a compra foi feita | Sim | |
| Data prevista | Data prevista de chegada | Não | |
| Total | Valor total da compra | Sim | Número a partir de 0, com centavos |
| NF número | Número da nota fiscal | Não | |
| NF série | Série da nota fiscal | Não | |
| Usou XML da NF? | Indica se o XML da nota foi usado | Não | Chave liga/desliga |
| Observações internas | Anotações livres | Não | |

**Produtos** ("Adicione os produtos do pedido.")

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Adicionar produto | Inclui uma linha | | |
| Produto | Escolhe o produto ("Selecione um produto") | Não | Opção "Sem produto". Linhas sem produto são descartadas ao salvar |
| Quantidade | Quantidade comprada | Não | A partir de 0 |
| Preço unitário | Preço de cada unidade | Não | A partir de 0, com centavos |
| Total | Total da linha | Não | Calculado como quantidade × preço, mas pode ser alterado |
| Lixeira | Remove a linha | | |

**Pagamentos** ("Adicione as formas de pagamento do pedido.")

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Adicionar pagamento | Inclui uma linha | | |
| Forma | Forma de pagamento ("Forma de pagamento") | Não | Dinheiro, Cartão de crédito, Cartão de débito, Transferência bancária ou PIX. Começa em Dinheiro |
| Total | Valor pago nessa forma | Não | A partir de 0 |
| Lixeira | Remove a linha | | |

![Formulário de compra com produtos e pagamentos](imagens/compra-formulario.png)

## 6. Passo a passo das ações principais

**Registrar uma compra**
1. Clique em **Adicionar**.
2. Escolha o **Fornecedor** e informe a **Data da compra**.
3. Informe o **Total** da compra.
4. Preencha o **NF número** e o **NF série**, se houver.
5. Em **Produtos**, clique em **Adicionar produto**. Escolha o produto, a **Quantidade** e o **Preço unitário**. Repita para cada produto.
6. Em **Pagamentos**, clique em **Adicionar pagamento**. Escolha a **Forma** e o **Total**.
7. Clique em **Salvar**. Aparece "Compra criada com sucesso!". Clique em **OK**.

**Alterar uma compra**
1. Na linha da compra, abra o menu "…" e clique em **Editar**.
2. Altere o que for preciso e clique em **Salvar**. Aparece "Compra atualizada com sucesso!".

**Excluir (inativar) uma compra**
1. Na linha da compra, abra o menu "…" e clique em **Excluir**, ou desligue a chave **ativo**.
2. A linha fica riscada. O sistema não pede confirmação.

## 7. Mensagens e erros comuns
- **"Compra criada com sucesso!"** / **"Compra atualizada com sucesso!"**: tudo certo.
- **Mensagem de erro ao salvar**: leia o texto, corrija e tente de novo.
- **"Compra inválida"**, **"Carregando..."**, **"Compra não encontrada"**: o endereço está incorreto, os dados ainda carregam ou o registro não existe.
- **A linha voltou ao estado anterior depois de excluir**: a alteração não foi feita. Tente de novo.

## 8. Dicas
> **Atenção:** o **Total** da compra é digitado por você. O sistema não soma os produtos nem os pagamentos e não confere se os valores batem. Confira antes de salvar. *(A confirmar.)*

> **Dica:** a lista de produtos mostra apenas os primeiros 50 produtos cadastrados. Se não encontrar um produto, fale com o administrador.

> **Dica:** ao mudar a **Quantidade** ou o **Preço unitário**, o **Total** da linha é recalculado.

## 9. Veja também
- [Registrar Compra e Entrada de Estoque](Fluxos/Registrar-Compra-e-Entrada-de-Estoque)
- [Entradas de Estoque](Paginas/Entradas-de-Estoque)
- [Fornecedores](Paginas/Fornecedores)
- [Produtos](Paginas/Produtos)
