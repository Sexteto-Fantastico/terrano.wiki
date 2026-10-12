# Posicionamento de Estoque

## 1. Para que serve esta tela
Mostra a situação atual dos produtos em cada estoque: quantidade e status (Esgotado, Baixo, Adequado ou Excesso).

## 2. Quem pode acessar
Usuários com permissão para visualizar **Posição de estoque**.

## 3. Como chegar até ela
- Menu lateral: **Relatórios** > **Posicionamento de estoque**.
- Tela [Dashboard](Paginas/Dashboard): link **Ver mais**, no bloco "Estoque Baixo".
- Tela [Início](Paginas/Inicio): cartão **Relatórios**.

O título da tela é "Posicionamento de estoque".

## 4. Visão geral da tela
- **Seletor de estoque** no topo.
- **Quatro cartões** com totais.
- **Campo de busca** e botão **Limpar filtros**.
- **Tabela** com os produtos.

![Posicionamento de estoque com cartões e tabela](imagens/posicionamento.png)

## 5. Campos e botões

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Seletor de estoque | Escolhe o estoque ("Selecione o local de estoque") | Sim | O primeiro estoque é escolhido automaticamente. A tela só carrega depois disso |
| Buscar por código ou nome... | Procura produtos | Não | A busca é feita ao pressionar **Enter** |
| Limpar filtros | Limpa a busca | Não | Não troca o estoque |

### Cartões

| Cartão | Descrição na tela |
|---|---|
| Total de itens | Total de itens em estoque |
| Baixo estoque | Número de itens com baixo estoque |
| Estoque em excesso | Número de itens em excesso no estoque |
| Esgotados | Quantidade de itens esgotados atualmente |

### Colunas da tabela

| Coluna | O que mostra |
|---|---|
| CÓDIGO DO PRODUTO | Código interno do produto |
| NOME | Nome do produto |
| UN. MEDIDA | Unidade de medida |
| QUANTIDADE | Saldo atual |
| STATUS | Esgotado (vermelho), Baixo (laranja), Adequado (verde) ou Excesso (azul) |
| AÇÕES | Ícone de histórico (dica "Ver rastreamento do produto") |

## 6. Passo a passo das ações principais

**Consultar o saldo de um produto**
1. Escolha o estoque no seletor.
2. Digite o código ou o nome do produto em **Buscar por código ou nome...** e pressione **Enter**.
3. Leia a **QUANTIDADE** e o **STATUS**.

**Ver as movimentações de um produto**
1. Na linha do produto, clique no ícone de histórico (**Ver rastreamento do produto**).
2. O sistema abre o [Rastreamento de Produto](Paginas/Rastreamento-de-Produto) com o produto já escolhido.

## 7. Mensagens e erros comuns
- **"Nenhum produto encontrado"**: "Não encontramos nenhum resultado para a sua busca. Tente verificar a ortografia ou usar o código do produto." Use o botão **Limpar busca**.
- **"Este almoxarifado está vazio"**: "Ainda não há produtos alocados para cá. Faça uma entrada de estoque ou cadastre novos itens para começar." O botão **Realizar entrada de estoque** abre [Entradas de Estoque](Paginas/Entradas-de-Estoque).

![Estoque sem produtos](imagens/posicionamento-vazio.png)

## 8. Dicas
> **Dica:** os status são calculados pelo sistema, comparando a quantidade com o estoque mínimo e o máximo cadastrados no [produto](Paginas/Produtos). *(A confirmar.)*

> **Dica:** a tela não tem filtro por status. Para ver só os produtos com estoque baixo, use o bloco "Estoque Baixo" do [Dashboard](Paginas/Dashboard).

## 9. Veja também
- [Consultar Saldo e Histórico de um Produto](Fluxos/Consultar-Saldo-e-Historico-de-um-Produto)
- [Rastreamento de Produto](Paginas/Rastreamento-de-Produto)
- [Entradas de Estoque](Paginas/Entradas-de-Estoque)
- [Estoques](Paginas/Estoques)
