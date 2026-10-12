# Usuários

## 1. Para que serve esta tela
Cadastra as pessoas que acessam o Terrano, com o perfil de acesso e o departamento de cada uma.

## 2. Quem pode acessar
Usuários com permissão para visualizar **Usuários**.

## 3. Como chegar até ela
- Menu lateral: **Controle de Acesso** > **Usuário**.
- Tela [Início](Paginas/Inicio): cartão **Controle de Acesso**.

O título da lista é "Usuários".

## 4. Visão geral da tela
- **Filtros** no topo.
- **Tabela** com os usuários.
- **Botão Adicionar** e contador de registros.
- **Paginação** no rodapé.

![Lista de usuários com filtros e tabela](imagens/usuarios-lista.png)

Para o funcionamento comum das listas, veja [Primeiros Passos](Primeiros-Passos).

## 5. Campos e botões

### Filtros

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Nome | Busca pelo nome ("Filtrar por nome") | Não | |
| CPF | Busca pelo CPF ("Filtrar por CPF") | Não | |
| Departamento | Escolhe um departamento ("Selecione um departamento") | Não | |
| Perfil | Escolhe um perfil de acesso ("Selecione um perfil") | Não | |

Esta lista não tem o filtro **Ativo**.

### Colunas da tabela

| Coluna | O que mostra |
|---|---|
| nome | Nome do usuário (permite ordenar) |
| CPF | CPF, ou "-" |
| departamento | Departamento, ou "-" |
| perfil de usuario | Perfil de acesso |
| ativo | Chave para ativar ou inativar |
| Menu "…" | **Editar** e **Excluir** |

### Formulário (Usuário / Editar usuário)

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Nome | Nome da pessoa ("Nome do usuário") | Sim | |
| E-mail | E-mail da pessoa ("email@exemplo.com") | Sim | Precisa ser válido. É o e-mail usado para entrar |
| Usuário | Nome de usuário ("Nome de usuário") | Sim | |
| Perfil de acesso | Define o que a pessoa pode ver | Sim | Escolha na lista ("Selecione um perfil") |
| Departamento | Departamento da pessoa | Sim | Escolha na lista ("Selecione um departamento") |
| Senha temporária | Senha inicial ("Senha inicial do usuário") | Sim, ao criar | Só aparece na criação |
| CPF | CPF ("000.000.000-00") | Não | Sem formatação automática |
| Telefone | Telefone ("(00) 00000-0000") | Não | Sem formatação automática |
| Ativo | Ativa ou inativa | Não | Só na edição |
| Log do registro | Mostra o histórico de alterações | Não | Só na edição |
| Cancelar / Salvar | Descarta ou grava | | |

![Formulário de novo usuário](imagens/usuarios-formulario.png)

## 6. Passo a passo das ações principais

**Cadastrar um usuário**
Veja o fluxo [Cadastrar Novo Usuário](Fluxos/Cadastrar-Novo-Usuario).

**Alterar um usuário**
1. Na linha do usuário, abra o menu "…" e clique em **Editar**.
2. Altere os campos e clique em **Salvar**. Aparece "Usuário atualizado com sucesso!".

**Inativar um usuário**
1. Na linha do usuário, desligue a chave **ativo** ou abra o menu "…" e clique em **Excluir**.
2. A inativação acontece na hora, sem pedir confirmação.

## 7. Mensagens e erros comuns
- **"Usuário criado com sucesso!"** / **"Usuário atualizado com sucesso!"**: tudo certo.
- **Mensagem de erro ao salvar**: pode ser, por exemplo, e-mail já usado. Leia o texto, corrija e tente de novo.
- **"Usuário inválido"**, **"Carregando..."**, **"Usuário não encontrado"**: o endereço está incorreto, os dados ainda carregam ou o registro não existe.

## 8. Dicas
> **Atenção:** **Excluir** não pede confirmação e inativa o usuário imediatamente. Para reativar, ligue a chave **ativo**.

> **Dica:** nesta lista, uma linha inativa não fica riscada. Confira a chave **ativo**.

> **Dica:** cadastre antes os [departamentos](Paginas/Departamentos) e os [perfis de acesso](Paginas/Perfis-de-Acesso).

## 9. Veja também
- [Cadastrar Novo Usuário](Fluxos/Cadastrar-Novo-Usuario)
- [Perfis de Acesso](Paginas/Perfis-de-Acesso)
- [Perfis e Permissões](Perfis-e-Permissoes)
- [Departamentos](Paginas/Departamentos)
