# Entradas de Estoque

## 1. Para que serve esta tela
Registra os produtos que chegam a um estoque e aumentam o saldo. A entrada pode ser baseada em uma [compra](Paginas/Compras) (categoria **Compra**) ou ser um acerto de saldo (categoria **Ajuste**). Também é aqui que você vê o detalhe de uma entrada, registra uma **devolução** ou **inativa** a entrada.

## 2. Quem pode acessar
Usuários com permissão para visualizar **Entradas de estoque**.

## 3. Como chegar até ela
- Menu lateral: **Transações** > **Entrada de Estoque**.
- Tela [Dashboard](Paginas/Dashboard): link **Ver entradas**.
- Tela [Posicionamento de Estoque](Paginas/Posicionamento-de-Estoque): botão **Realizar entrada de estoque** (quando o estoque está vazio).

O título da lista é "Entradas de Estoque".

## 4. Visão geral da tela
- **Lista** com filtros, tabela e paginação.
- **Nova Entrada de Estoque**: formulário com as seções "Tipo de entrada", "Dados gerais" e "Itens da entrada".
- **Entrada de Estoque #número**: tela de detalhe.

![Lista de entradas de estoque](imagens/entrada-lista.png)

Para o funcionamento comum das listas, veja [Primeiros Passos](Primeiros-Passos).

## 5. Campos e botões

### Filtros da lista

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Estoque | Escolhe um estoque ("Filtrar por estoque") | Não | |
| Fornecedor | Escolhe um fornecedor ("Filtrar por fornecedor") | Não | |
| Número da NF | Busca pelo número ("Número da nota fiscal") | Não | |
| Série da NF | Busca pela série ("Série da nota fiscal") | Não | |
| Ativo | Controla se inativos também aparecem | Não | Vem marcado |

### Colunas da tabela

| Coluna | O que mostra |
|---|---|
| ID | Número da entrada |
| Data de entrega | Data da entrada |
| Categoria | Selo **Compra** (azul) ou **Ajuste** (âmbar) |
| Estoque de destino | Estoque que recebeu os produtos |
| Fornecedor | Fornecedor da compra ligada, ou "-" |
| NF | "número / série", ou "-" |
| Total | Soma de quantidade × custo unitário dos itens, ou "-" |
| Ativo | Chave para inativar |
| Menu "…" | **Ver detalhes** |

### Formulário (Nova Entrada de Estoque)

**Tipo de entrada**

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Categoria | Escolhe entre Compra e Ajuste ("Selecione a categoria") | Sim | |
| Compra | Escolhe a compra de origem ("Selecione a compra") | Sim, se a categoria for Compra | Lista as compras ativas, no formato "#número — NF número (fornecedor)" ou "Sem NF" |

**Dados gerais**

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Data de entrega | Data em que os produtos chegaram | Sim | Começa com a data de hoje. Não aceita data futura |
| Estoque de destino | Estoque que recebe os produtos ("Selecione o estoque") | Sim | Já vem com o primeiro estoque da lista |
| Fornecedor, Número da NF, Série da NF | Mostram os dados da compra | Não | Só aparecem com a categoria Compra. São preenchidos pela compra e não podem ser editados |
| Anotações internas (opcional) | Anotações livres | Não | |

**Itens da entrada**

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Adicionar item | Inclui uma linha | | Só na categoria Ajuste |
| Produto | Escolhe o produto | Sim | Busca por nome. Veja abaixo |
| Qtd. | Quantidade que entrou | Sim | A partir de 1 |
| Custo unit. | Custo de cada unidade | Sim | A partir de 0, com centavos |
| Total | Quantidade × custo | | Calculado, não pode ser editado |
| Lixeira | Remove a linha | | Fica desabilitada se só existe uma linha |
| Valor total da entrada | Soma dos totais, em reais | | |

**Escolher o produto:** clique no campo (aparece "Selecione o produto"), digite parte do nome em "Buscar produto por nome..." e clique no produto. Aparecem apenas produtos ativos. Mensagens: "Buscando produtos..." e "Nenhum produto encontrado."

### Tela de detalhe (Entrada de Estoque #número)

| Bloco | O que mostra |
|---|---|
| Selos | Situação (Ativo ou Inativo) e categoria |
| Botões | **Nova devolução** e **Inativar** (só aparecem se a entrada está ativa) |
| Dados gerais | Data de entrega, Estoque de destino, Fornecedor, NF, Compra vinculada e Anotações internas |
| Itens da entrada | Tabela com Produto, Quantidade, Custo unitário e Total, com o valor total no rodapé |
| Devoluções | Texto fixo "Nenhuma devolução registrada." |

![Detalhe de uma entrada de estoque](imagens/entrada-detalhe.png)

### Janela "Nova devolução"

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Caixa de marcação de cada item | Escolhe quais itens serão devolvidos | Pelo menos um | Todos vêm marcados |
| Quantidade | Quantidade a devolver | Sim | A partir de 1, no máximo a quantidade original ("Orig.: número") |
| NF Número (opcional) | Número da nota da devolução ("Ex: 123456") | Não | |
| NF Série (opcional) | Série da nota ("Ex: 1") | Não | |
| Anotações internas (opcional) | Anotações livres | Não | |
| Cancelar / Confirmar devolução | Fecha ou grava | | |

![Janela de devolução](imagens/entrada-devolucao.png)

## 6. Passo a passo das ações principais

**Registrar uma entrada a partir de uma compra**
1. Na lista, clique em **Adicionar**.
2. Em **Categoria**, escolha **Compra**.
3. Em **Compra**, escolha a compra. O sistema preenche fornecedor, nota fiscal e todos os itens.
4. Confira a **Data de entrega** e o **Estoque de destino**.
5. Clique em **Salvar**. Aparece "Entrada registrada com sucesso!" e o sistema abre o detalhe da entrada.

![Nova entrada baseada em compra, com itens bloqueados](imagens/entrada-nova-compra.png)

**Registrar uma entrada de ajuste**
1. Clique em **Adicionar** e escolha a categoria **Ajuste**.
2. Informe a **Data de entrega** e o **Estoque de destino**.
3. Clique em **Adicionar item** e preencha **Produto**, **Qtd.** e **Custo unit.** Repita para cada produto.
4. Clique em **Salvar**.

![Nova entrada de ajuste com itens](imagens/entrada-nova-ajuste.png)

**Ver o detalhe de uma entrada**
1. Na linha da entrada, abra o menu "…" e clique em **Ver detalhes**.

**Registrar uma devolução**
Veja o fluxo [Devolver Itens de uma Entrada](Fluxos/Devolver-Itens-de-uma-Entrada).

**Inativar uma entrada**
Veja o fluxo [Inativar Entrada ou Excluir Saída](Fluxos/Inativar-Entrada-ou-Excluir-Saida).

## 7. Mensagens e erros comuns
- **"Entrada registrada com sucesso!"**: tudo certo.
- **"Erro ao registrar entrada de estoque."** ou mensagem específica: leia o texto, corrija e tente de novo.
- **"Entrada inativada com sucesso. O saldo foi revertido."**: a entrada foi inativada e o saldo dos produtos voltou ao que era.
- **"Erro ao inativar a entrada."** ou mensagem específica: não foi possível inativar. Leia o texto do sistema.
- **"A reativação de entrada de estoque não é suportada."**: uma entrada inativada não pode ser reativada.
- **"Devolução registrada com sucesso."**: a devolução foi gravada.
- **"Selecione ao menos um item para devolver."**: marque pelo menos um item.
- **"Estoque de origem não encontrado na entrada."**: a devolução não pôde ser feita. Fale com o administrador.
- **"Erro ao registrar devolução."**: leia o texto e tente de novo.
- **"Entrada não encontrada."**: o registro não existe.

## 8. Dicas
> **Atenção:** ao inativar uma entrada, o saldo dos produtos é revertido. Uma entrada inativada não volta a ficar ativa.

> **Atenção:** a seção **Devoluções** do detalhe sempre mostra "Nenhuma devolução registrada.", mesmo que já existam devoluções. Confira as devoluções em [Saídas de Estoque](Paginas/Saidas-de-Estoque), na categoria **Devolução**.

> **Dica:** escolhendo a categoria **Compra**, os itens vêm da compra e não podem ser alterados. Se precisar mudar algo, corrija a [compra](Paginas/Compras) antes. Se trocar para **Ajuste**, os campos são limpos.

## 9. Veja também
- [Registrar Compra e Entrada de Estoque](Fluxos/Registrar-Compra-e-Entrada-de-Estoque)
- [Registrar Entrada de Ajuste](Fluxos/Registrar-Entrada-de-Ajuste)
- [Devolver Itens de uma Entrada](Fluxos/Devolver-Itens-de-uma-Entrada)
- [Inativar Entrada ou Excluir Saída](Fluxos/Inativar-Entrada-ou-Excluir-Saida)
- [Compras](Paginas/Compras)
- [Saídas de Estoque](Paginas/Saidas-de-Estoque)
