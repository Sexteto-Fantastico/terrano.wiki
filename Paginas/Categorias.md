# Categorias

## 1. Para que serve esta tela
Cadastra as categorias que agrupam os produtos. Uma categoria pode ter uma **categoria pai**, o que permite organizar em níveis.

## 2. Quem pode acessar
Usuários com permissão para visualizar **Categorias de produto**.

## 3. Como chegar até ela
Menu lateral: **Cadastros** > **Categoria**. O título da tela é "Categorias".

## 4. Visão geral da tela
- **Filtros** no topo.
- **Tabela** com as categorias.
- **Botão Adicionar** e contador de registros.
- **Paginação** no rodapé.

![Lista de categorias com filtros e tabela](imagens/categorias-lista.png)

Para o funcionamento comum das listas, veja [Primeiros Passos](Primeiros-Passos).

## 5. Campos e botões

### Filtros

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Categoria | Busca pelo nome ("Filtrar por nome") | Não | |
| Ativo | Controla se inativos também aparecem | Não | Vem marcado |

### Colunas da tabela

| Coluna | O que mostra |
|---|---|
| Nome | Nome da categoria (permite ordenar) |
| Descrição | Descrição (permite ordenar) |
| Categoria Pai | Nome da categoria pai, ou "-" (permite ordenar) |
| Ativo | Chave para ativar ou inativar |
| Menu "…" | **Editar** |

### Formulário (Nova categoria / Editar categoria)

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Nome da categoria | Nome da categoria | Sim (o sistema recusa se estiver vazio) | |
| Descrição | Texto curto ("Breve descrição") | Não | |
| ID Categoria Pai (Opcional) | Número (ID) da categoria pai ("Ex: 1") | Não | Deixe vazio se a categoria não tem pai |
| Ativo | Ativa ou inativa | Não | Só na edição |
| Log do registro | Mostra o histórico de alterações | Não | Só na edição |
| Cancelar / Salvar | Descarta ou grava | | |

## 6. Passo a passo das ações principais

**Cadastrar uma categoria**
1. Clique em **Adicionar**.
2. Digite o **Nome da categoria** e, se quiser, a **Descrição**.
3. Se a categoria pertence a outra, digite o número dela em **ID Categoria Pai (Opcional)**.
4. Clique em **Salvar**. Aparece "Categoria criada com sucesso!". Clique em **OK**.

**Alterar uma categoria**
1. Na linha da categoria, abra o menu "…" e clique em **Editar**.
2. Altere os campos e clique em **Salvar**. Aparece "Categoria atualizada com sucesso!".

## 7. Mensagens e erros comuns
- **"Categoria criada com sucesso!"** / **"Categoria atualizada com sucesso!"**: tudo certo.
- **Mensagem de erro ao salvar**: por exemplo, se o número da categoria pai não existir. Corrija e tente de novo.
- **"Categoria não encontrada"**: o registro não existe mais.

## 8. Dicas
> **Atenção:** o campo da categoria pai pede o **número (ID)** da categoria, e não o nome. A tela de lista não mostra esse número. Confirme com o administrador qual é o número da categoria pai. *(A confirmar.)*

> **Dica:** se a categoria não tem pai, deixe o campo vazio.

## 9. Veja também
- [Produtos](Paginas/Produtos)
- [Cadastrar um Produto](Fluxos/Cadastrar-um-Produto)
