# Marcas

## 1. Para que serve esta tela
Cadastra as marcas dos produtos. Cada [produto](Paginas/Produtos) precisa de uma marca.

## 2. Quem pode acessar
Usuários com permissão para visualizar **Marcas de produto**.

## 3. Como chegar até ela
Menu lateral: **Cadastros** > **Marca**. O título da tela é "Marcas".

## 4. Visão geral da tela
- **Filtros** no topo.
- **Tabela** com as marcas.
- **Botão Adicionar** e contador de registros.
- **Paginação** no rodapé.

![Lista de marcas com filtros e tabela](imagens/marcas-lista.png)

Para o funcionamento comum das listas, veja [Primeiros Passos](Primeiros-Passos).

## 5. Campos e botões

### Filtros

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Marca | Busca pelo nome ("Filtrar por nome") | Não | |
| Ativo | Controla se inativos também aparecem | Não | Vem marcado |

### Colunas da tabela

| Coluna | O que mostra |
|---|---|
| Nome | Nome da marca (permite ordenar) |
| Ativo | Chave para ativar ou inativar |
| Menu "…" | **Editar** |

### Formulário (Nova marca / Editar marca)

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Nome da marca | Nome da marca | Sim (o sistema recusa se estiver vazio) | |
| Ativo | Ativa ou inativa | Não | Só na edição |
| Log do registro | Mostra o histórico de alterações | Não | Só na edição |
| Cancelar / Salvar | Descarta ou grava | | |

## 6. Passo a passo das ações principais

**Cadastrar uma marca**
1. Clique em **Adicionar**.
2. Digite o **Nome da marca**.
3. Clique em **Salvar**. Aparece "Marca criada com sucesso!". Clique em **OK**.

**Alterar uma marca**
1. Na linha da marca, abra o menu "…" e clique em **Editar**.
2. Altere o nome e clique em **Salvar**. Aparece "Marca atualizada com sucesso!".

**Inativar uma marca**
1. Na lista, desligue a chave **Ativo** da linha.

## 7. Mensagens e erros comuns
- **"Marca criada com sucesso!"** / **"Marca atualizada com sucesso!"**: tudo certo.
- **Mensagem de erro ao salvar**: leia o texto, corrija e tente de novo. Se não houver explicação, aparece "Erro ao processar operação!".
- **"Marca não encontrada"**: o registro não existe mais. Volte à lista.
- **A chave Ativo voltou sozinha**: a alteração não foi feita. Tente de novo.

## 8. Dicas
> **Dica:** cadastre as marcas antes de cadastrar os produtos.

## 9. Veja também
- [Produtos](Paginas/Produtos)
- [Cadastrar um Produto](Fluxos/Cadastrar-um-Produto)
