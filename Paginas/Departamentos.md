# Departamentos

## 1. Para que serve esta tela
Cadastra os departamentos da empresa e define um usuário responsável por cada um. O departamento do usuário é usado nas [solicitações de material](Paginas/Solicitacoes-de-Material).

## 2. Quem pode acessar
Usuários com permissão para visualizar **Departamentos**.

## 3. Como chegar até ela
Menu lateral: **Cadastros** > **Departamento**. O título da tela é "Departamentos".

## 4. Visão geral da tela
- **Filtros** no topo.
- **Tabela** com os departamentos.
- **Botão Adicionar** e contador de registros.
- **Paginação** no rodapé.

![Lista de departamentos com filtros e tabela](imagens/departamentos-lista.png)

Para o funcionamento comum das listas, veja [Primeiros Passos](Primeiros-Passos).

## 5. Campos e botões

### Filtros

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Departamento | Busca pelo nome ("Filtrar por nome") | Não | |
| Ativo | Controla se inativos também aparecem | Não | Vem marcado |

### Colunas da tabela

| Coluna | O que mostra |
|---|---|
| Nome | Nome do departamento (permite ordenar) |
| Responsável | Nome do responsável, ou "-" (permite ordenar) |
| Ativo | Chave para ativar ou inativar |
| Menu "…" | **Editar** |

### Formulário (Novo departamento / Editar departamento)

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Nome | Nome do departamento ("Nome do departamento") | Sim | |
| Usuário responsável | Escolhe o responsável ("Selecione um responsável") | Não | A lista traz "Sem responsável" e os usuários cadastrados |
| Ativo | Ativa ou inativa | Não | Só na edição |
| Log do registro | Mostra o histórico de alterações | Não | Só na edição |
| Cancelar / Salvar | Descarta ou grava | | |

## 6. Passo a passo das ações principais

**Cadastrar um departamento**
1. Clique em **Adicionar**.
2. Digite o **Nome**.
3. Em **Usuário responsável**, escolha uma pessoa ou deixe "Sem responsável".
4. Clique em **Salvar**. Aparece "Departamento criado com sucesso!". Clique em **OK**.

**Alterar um departamento**
1. Na linha do departamento, abra o menu "…" e clique em **Editar**.
2. Altere os campos e clique em **Salvar**. Aparece "Departamento atualizado com sucesso!".

## 7. Mensagens e erros comuns
- **"Departamento criado com sucesso!"** / **"Departamento atualizado com sucesso!"**: tudo certo.
- **Mensagem de erro ao salvar**: leia o texto, corrija e tente de novo.
- **"Departamento inválido"** ou **"Departamento não encontrado"**: o endereço está incorreto ou o registro não existe.

## 8. Dicas
> **Dica:** cadastre os usuários antes se quiser indicar um responsável. Veja [Usuários](Paginas/Usuarios).

> **Atenção:** salvar com "Sem responsável" pode não funcionar como esperado. Se aparecer um erro, tente escolher um usuário. *(A confirmar.)*

## 9. Veja também
- [Usuários](Paginas/Usuarios)
- [Solicitações de Material](Paginas/Solicitacoes-de-Material)
