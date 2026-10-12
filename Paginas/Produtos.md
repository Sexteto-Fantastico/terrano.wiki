# Produtos

## 1. Para que serve esta tela
Cadastra os produtos controlados no estoque, com nome, código interno, categoria, marca, unidade de medida e limites de estoque.

## 2. Quem pode acessar
Usuários com permissão para visualizar **Produtos**.

## 3. Como chegar até ela
- Menu lateral: **Cadastros** > **Produto**.
- Tela [Início](Paginas/Inicio): cartão **Cadastros**.

O título da tela é "Produtos".

## 4. Visão geral da tela
- **Filtros** no topo.
- **Tabela** com os produtos.
- **Botão Adicionar** e contador de registros.
- **Paginação** no rodapé.

![Lista de produtos com filtros e tabela](imagens/produtos-lista.png)

Para o funcionamento comum das listas, veja [Primeiros Passos](Primeiros-Passos).

## 5. Campos e botões

### Filtros

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Nome | Busca pelo nome ("Filtrar por nome") | Não | |
| Código | Busca pelo código ("Filtrar por código") | Não | |
| Categoria | Escolhe uma categoria ("Filtrar por categoria") | Não | |
| Marca | Escolhe uma marca ("Filtrar por marca") | Não | |
| Ativo | Controla se inativos também aparecem | Não | Vem marcado |

### Colunas da tabela

| Coluna | O que mostra |
|---|---|
| Nome | Nome do produto (permite ordenar) |
| Código | Código interno (permite ordenar) |
| Categoria | Categoria, ou "-" (permite ordenar) |
| Marca | Marca, ou "-" (permite ordenar) |
| Unid. Medida | Símbolo da unidade, ou "-" (permite ordenar) |
| Estoque Mín | Estoque mínimo, ou "-" (permite ordenar) |
| Estoque Máx | Estoque máximo, ou "-" (permite ordenar) |
| Ativo | Chave para ativar ou inativar |
| Menu "…" | **Editar** e **Excluir** |

### Formulário (Novo produto / Editar produto)

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Nome do produto | Nome do produto ("Digite o nome do produto") | Sim | |
| Código interno | Código usado pela empresa ("Digite o código interno") | Sim | |
| Categoria | Categoria do produto | Sim | Escolha na lista. Veja [Categorias](Paginas/Categorias) |
| Marca | Marca do produto | Sim | Escolha na lista. Veja [Marcas](Paginas/Marcas) |
| Unidade de medida | Como o produto é contado | Sim | Aparece como "Nome (SÍMBOLO)". Veja [Unidades de Medida](Paginas/Unidades-de-Medida) |
| Estoque mínimo | Quantidade mínima desejada ("Mínimo") | Não | Número, a partir de 0 |
| Estoque máximo | Quantidade máxima desejada ("Máximo") | Não | Número, a partir de 0 |
| Descrição | Texto livre ("Descreva o produto") | Não | |
| Ativo | Ativa ou inativa | Não | Só na edição |
| Log do registro | Mostra o histórico de alterações | Não | Só na edição |
| Cancelar / Salvar | Descarta ou grava | | |

## 6. Passo a passo das ações principais

**Cadastrar um produto**
1. Clique em **Adicionar**.
2. Preencha **Nome do produto** e **Código interno**.
3. Escolha a **Categoria**, a **Marca** e a **Unidade de medida**.
4. Se quiser, informe o **Estoque mínimo**, o **Estoque máximo** e a **Descrição**.
5. Clique em **Salvar**. Aparece "Produto criado com sucesso!". Clique em **OK**.

![Formulário de novo produto](imagens/produtos-formulario.png)

**Alterar um produto**
1. Na linha do produto, abra o menu "…" e clique em **Editar**.
2. Altere os campos e clique em **Salvar**. Aparece "Produto atualizado com sucesso!".

**Excluir (inativar) um produto**
1. Na linha do produto, abra o menu "…" e clique em **Excluir**.
2. Na pergunta "Excluir produto?", clique em **Excluir**. Para desistir, clique em **Cancelar**.
3. A linha fica riscada, porque o produto passa a ficar inativo. Para reativar, ligue a chave **Ativo** da linha.

## 7. Mensagens e erros comuns
- **"Produto criado com sucesso!"** / **"Produto atualizado com sucesso!"**: tudo certo.
- **Clicou em Salvar e nada aconteceu**: confira se **Categoria**, **Marca** e **Unidade de medida** foram escolhidas. Sem elas, o produto não é salvo e o sistema não avisa.
- **Mensagem de erro ao salvar**: leia o texto, corrija e tente de novo. Se não houver explicação, aparece "Erro ao processar operação!".
- **"Produto inválido"** ou **"Produto não encontrado"**: o endereço está incorreto ou o registro não existe.
- **A chave Ativo voltou sozinha**: a alteração não foi feita. Tente de novo.

## 8. Dicas
> **Atenção:** na pergunta de exclusão, o texto diz que a ação "não pode ser desfeita". Na prática, o produto apenas é inativado e pode ser reativado pela chave **Ativo**. *(A confirmar.)*

> **Dica:** informe o **Estoque mínimo** e o **Estoque máximo**. O sistema usa esses valores para indicar se o estoque está baixo ou em excesso no [Posicionamento de Estoque](Paginas/Posicionamento-de-Estoque).

> **Dica:** cadastre antes as [categorias](Paginas/Categorias), as [marcas](Paginas/Marcas) e as [unidades de medida](Paginas/Unidades-de-Medida).

## 9. Veja também
- [Cadastrar um Produto](Fluxos/Cadastrar-um-Produto)
- [Rastreamento de Produto](Paginas/Rastreamento-de-Produto)
- [Glossário](Glossario)
