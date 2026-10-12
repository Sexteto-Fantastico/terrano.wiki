# Estoques

## 1. Para que serve esta tela
Cadastra os **locais de estoque** (como almoxarifados), com nome, descrição e endereço. As [entradas](Paginas/Entradas-de-Estoque), [saídas](Paginas/Saidas-de-Estoque) e o [posicionamento](Paginas/Posicionamento-de-Estoque) usam esses locais.

## 2. Quem pode acessar
Usuários com permissão para visualizar **Locais de estoque**.

## 3. Como chegar até ela
Menu lateral: **Cadastros** > **Estoque**. O título da tela é "Estoque".

## 4. Visão geral da tela
- **Filtros** no topo.
- **Tabela** com os locais.
- **Botão Adicionar** e contador de registros.
- **Paginação** no rodapé.

![Lista de locais de estoque com filtros e tabela](imagens/estoques-lista.png)

Para o funcionamento comum das listas, veja [Primeiros Passos](Primeiros-Passos).

## 5. Campos e botões

### Filtros

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Nome | Busca pelo nome ("Filtrar por nome") | Não | |
| Ativo | Controla se inativos também aparecem | Não | Vem marcado |

### Colunas da tabela

| Coluna | O que mostra |
|---|---|
| Nome | Nome do estoque (permite ordenar) |
| Descrição | Descrição, ou "-" (permite ordenar) |
| Endereço | Rua, número, bairro, cidade e estado, ou "-" |
| Ativo | Chave para ativar ou inativar |
| Menu "…" | **Editar** |

### Formulário (Novo estoque / Editar estoque)

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Nome | Nome do estoque ("Nome do estoque") | Sim | |
| Descrição | Descrição curta ("Breve descrição do estoque") | Não | |
| Rua | Endereço | Sim | |
| Número | Endereço | Sim | |
| Bairro | Endereço | Sim | |
| Cidade | Endereço | Sim | |
| Estado | Endereço | Sim | Texto livre |
| País | Endereço | Sim | Texto livre |
| Complemento | Endereço | Não | |
| Ativo | Ativa ou inativa | Não | Só na edição |
| Cancelar / Salvar | Descarta ou grava | | |

O bloco de endereço tem o texto "Preencha o endereço completo do estoque."

## 6. Passo a passo das ações principais

**Cadastrar um estoque**
1. Clique em **Adicionar**.
2. Preencha o **Nome** e, se quiser, a **Descrição**.
3. Preencha o endereço (Rua, Número, Bairro, Cidade, Estado e País).
4. Clique em **Salvar**. Aparece "Estoque criado com sucesso!". Clique em **OK**.

**Alterar um estoque**
1. Na linha do estoque, abra o menu "…" e clique em **Editar**.
2. Altere os campos e clique em **Salvar**. Aparece "Estoque atualizado com sucesso!".

## 7. Mensagens e erros comuns
- **"Estoque criado com sucesso!"** / **"Estoque atualizado com sucesso!"**: tudo certo.
- **Aviso do navegador sobre campo obrigatório**: preencha o campo indicado.
- **"Estoque inválido"**, **"Carregando..."**, **"Estoque não encontrado"**: o endereço da tela está incorreto, os dados ainda carregam ou o registro não existe.

## 8. Dicas
> **Dica:** ao registrar uma entrada ou uma saída, o sistema já escolhe o primeiro estoque da lista. Confira se é o estoque certo.

## 9. Veja também
- [Entradas de Estoque](Paginas/Entradas-de-Estoque)
- [Saídas de Estoque](Paginas/Saidas-de-Estoque)
- [Posicionamento de Estoque](Paginas/Posicionamento-de-Estoque)
