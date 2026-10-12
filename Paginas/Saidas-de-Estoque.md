# Saídas de Estoque

## 1. Para que serve esta tela
Registra os produtos que saem de um estoque e diminuem o saldo. A saída pode ter cinco categorias: Requisição de Material, Transferência entre Locais, Defeito / Avaria, Devolução e Ajuste de Estoque.

## 2. Quem pode acessar
Usuários com permissão para visualizar **Saídas de estoque**.

## 3. Como chegar até ela
- Menu lateral: **Transações** > **Saída de Estoque**.
- Tela [Dashboard](Paginas/Dashboard): link **Ver saídas**.

O título da lista é "Saída de Estoque".

## 4. Visão geral da tela
- **Lista** com filtros, tabela e paginação.
- **Nova Saída de Estoque**: formulário com o estoque de origem, a categoria e os itens.

![Lista de saídas de estoque](imagens/saida-lista.png)

Para o funcionamento comum das listas, veja [Primeiros Passos](Primeiros-Passos).

## 5. Campos e botões

### Filtros da lista

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Período | Escolhe um intervalo de datas ("Filtrar por data...") | Não | |
| Categoria | Escolhe a categoria ("Filtrar por categoria") | Não | |
| Ativo | Controla se inativos também aparecem | Não | Vem marcado |

### Colunas da tabela

| Coluna | O que mostra |
|---|---|
| ID | Número da saída |
| Data da Saída | Data da saída |
| Categoria | Nome da categoria |
| Itens | "Produto (quantidade)" se há um item, "N itens" se há vários, ou "-" |
| Requisição de Estoque | Número da requisição ligada, ou "-" |
| ativo | Chave para excluir a saída |

A lista não tem menu "…" nem tela de detalhe.

### Formulário (Nova Saída de Estoque)

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Local de Estoque (Origem) | Estoque de onde os produtos saem ("Selecione o local") | Sim | Já vem com o primeiro da lista |
| Categoria da Saída | Motivo da saída ("Selecione a categoria") | Sim | Opções: Requisição de Material, Transferência entre Locais, Defeito / Avaria, Devolução, Ajuste de Estoque |
| ID da Requisição Interna | Número da solicitação de material atendida | Sim, só na categoria Requisição de Material | Número a partir de 1 |
| Observações Internas (Opcional) | Anotações livres | Não | |
| Adicionar Item | Inclui uma linha | | |
| Produto | Escolhe o produto | Sim | Busca por nome. Aparecem apenas produtos ativos |
| Qtd. | Quantidade que sai | Sim | A partir de 1 |
| Custo Unit. | Custo de cada unidade | Sim | A partir de 0, com centavos |
| Lixeira | Remove a linha | | Só aparece quando há mais de um item |
| Cancelar / Salvar | Descarta ou grava | | |

**Escolher o produto:** clique no campo (aparece "Selecione o produto"), digite parte do nome em "Buscar produto por nome..." e clique no produto. Mensagens: "Buscando produtos..." e "Nenhum produto encontrado."

![Formulário de nova saída de estoque](imagens/saida-nova.png)

## 6. Passo a passo das ações principais

**Registrar uma saída**
1. Na lista, clique em **Adicionar**.
2. Confira o **Local de Estoque (Origem)**.
3. Escolha a **Categoria da Saída**. Se for "Requisição de Material", informe o **ID da Requisição Interna**.
4. Clique em **Adicionar Item** e preencha **Produto**, **Qtd.** e **Custo Unit.** Repita para cada produto.
5. Clique em **Salvar**. Aparece "Saída de estoque registrada com sucesso!" e o sistema volta à lista.

**Excluir uma saída**
Veja o fluxo [Inativar Entrada ou Excluir Saída](Fluxos/Inativar-Entrada-ou-Excluir-Saida).

## 7. Mensagens e erros comuns
- **"Saída de estoque registrada com sucesso!"**: tudo certo.
- **"Erro ao registrar saída de estoque. Verifique o saldo disponível."**: o saldo do produto pode ser menor que a quantidade pedida. Confira o saldo em [Posicionamento de Estoque](Paginas/Posicionamento-de-Estoque) e ajuste a quantidade.
- **"Saída excluída com sucesso. O saldo foi estornado."**: a saída foi excluída e as quantidades voltaram ao estoque.
- **"Erro ao excluir a saída."**: não foi possível excluir. Leia o texto do sistema.
- **"A reativação de saída de estoque não é suportada."**: uma saída excluída não pode ser reativada.

## 8. Dicas
> **Atenção:** a tela não mostra o saldo disponível nem calcula o total da saída. Consulte o saldo antes em [Posicionamento de Estoque](Paginas/Posicionamento-de-Estoque).

> **Atenção:** as categorias **Transferência entre Locais** e **Defeito / Avaria** não pedem estoque de destino. Para uma transferência, registre também a entrada no outro estoque. *(A confirmar.)*

> **Atenção:** a linha de uma saída excluída não fica riscada, como acontece nas outras listas.

> **Dica:** devoluções feitas pelo detalhe de uma [entrada](Paginas/Entradas-de-Estoque) aparecem aqui, na categoria **Devolução**.

## 9. Veja também
- [Registrar Saída de Estoque](Fluxos/Registrar-Saida-de-Estoque)
- [Inativar Entrada ou Excluir Saída](Fluxos/Inativar-Entrada-ou-Excluir-Saida)
- [Solicitações de Material](Paginas/Solicitacoes-de-Material)
- [Entradas de Estoque](Paginas/Entradas-de-Estoque)
