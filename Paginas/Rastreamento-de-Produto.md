# Rastreamento de Produto

## 1. Para que serve esta tela
Mostra o histórico de entradas e saídas de um produto, com datas, finalidades, quantidades e custos, além do custo médio.

## 2. Quem pode acessar
Usuários com permissão para visualizar **Rastreio de produto**.

## 3. Como chegar até ela
- Menu lateral: **Relatórios** > **Rastreamento de Produto**.
- Tela [Posicionamento de Estoque](Paginas/Posicionamento-de-Estoque): ícone de histórico na linha do produto (já abre com o produto escolhido).

O título da tela é "Rastreamento de Produto".

## 4. Visão geral da tela
- **Seletor de produto** e **seletor de período** no topo.
- **Campo de busca** e botão **Limpar filtros**.
- **Quatro cartões** de custos e totais.
- **Tabela** de movimentações.

![Rastreamento de produto com cartões e movimentações](imagens/rastreamento.png)

## 5. Campos e botões

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Selecione o produto | Escolhe o produto | Sim | Mostra "código - nome" dos produtos ativos (até 100). Enquanto carrega: "Carregando produtos..." |
| Filtrar por período | Escolhe datas inicial e final | Não | Depois de escolhido, mostra "dd/MM/aaaa - dd/MM/aaaa" ou "A partir de dd/MM/aaaa" |
| Buscar movimentação... | Procura nas movimentações já carregadas | Não | Pressione **Enter**. Procura por data, tipo ("entrada" ou "saída"), finalidade, quantidade e valores |
| Limpar filtros | Limpa a busca e o período | Não | |

### Cartões

| Cartão | Descrição na tela |
|---|---|
| Custo Médio Histórico | Custo médio ponderado geral do produto |
| Custo Médio Período | Custo médio das entradas no período |
| Total de Entradas | Quantidade de itens recebidos no período |
| Total de Saídas | Quantidade de itens expedidos no período |

### Colunas da tabela

| Coluna | O que mostra |
|---|---|
| DATA | Data da movimentação |
| TIPO | **Entrada** (verde) ou **Saída** (laranja) |
| FINALIDADE | Compra, Requisição de Estoque, Requisição de Material, Transferência entre Locais, Defeito / Avaria, Devolução, Ajuste ou Outro |
| QUANTIDADE | Quantidade movimentada |
| CUSTO UNITÁRIO | Custo de cada unidade |
| VALOR TOTAL | Quantidade × custo |

A tabela tem paginação (10 linhas por página, por padrão).

## 6. Passo a passo das ações principais

**Ver o histórico de um produto**
1. Clique em **Selecione o produto** e escolha o produto.
2. Se quiser, clique em **Filtrar por período** e escolha as datas.
3. Leia os cartões e a tabela.

**Procurar uma movimentação**
1. Digite o termo em **Buscar movimentação...** e pressione **Enter**.
2. Para voltar, clique em **Limpar filtros**.

## 7. Mensagens e erros comuns
- **"Nenhum produto selecionado"**: "Selecione um produto no menu superior para visualizar o histórico de rastreamento e movimentações."
- **"Nenhuma movimentação encontrada"**: "Não encontramos nenhum registro para os filtros aplicados. Tente ajustar o período ou o termo de busca." Use **Limpar filtros**.
- **"Sem movimentações"**: "Este produto ainda não possui movimentações registradas de entrada ou saída no estoque."

![Rastreamento sem produto selecionado](imagens/rastreamento-sem-produto.png)

## 8. Dicas
> **Dica:** os totais de entradas e saídas consideram todas as movimentações do período, mesmo que você tenha usado a busca de texto.

> **Dica:** a busca de texto procura somente nas movimentações já carregadas.

## 9. Veja também
- [Consultar Saldo e Histórico de um Produto](Fluxos/Consultar-Saldo-e-Historico-de-um-Produto)
- [Posicionamento de Estoque](Paginas/Posicionamento-de-Estoque)
- [Entradas de Estoque](Paginas/Entradas-de-Estoque)
- [Saídas de Estoque](Paginas/Saidas-de-Estoque)
