# Perfis de Acesso

## 1. Para que serve esta tela
Cria e altera os perfis de acesso e define as permissões de cada um. O perfil determina quais telas e funções cada usuário pode usar.

## 2. Quem pode acessar
Usuários com permissão para visualizar **Usuários**. As telas Usuário e Perfil de Acesso usam a mesma permissão.

## 3. Como chegar até ela
Menu lateral: **Controle de Acesso** > **Perfil de Acesso**. O título da lista é "Perfis de Acesso".

## 4. Visão geral da tela
- **Filtros** no topo.
- **Tabela** com os perfis.
- **Botão Adicionar** e contador de registros.
- **Paginação** no rodapé.
- No formulário: dados do perfil e a seção **Permissões**.

![Lista de perfis de acesso](imagens/perfis-de-acesso-lista.png)

Para o funcionamento comum das listas, veja [Primeiros Passos](Primeiros-Passos).

## 5. Campos e botões

### Filtros

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Perfil | Busca pelo nome ("Filtrar por nome") | Não | |
| Ativo | Controla se inativos também aparecem | Não | Vem marcado |

### Colunas da tabela

| Coluna | O que mostra |
|---|---|
| Nome | Nome do perfil (permite ordenar) |
| Descrição | Descrição (permite ordenar) |
| Permissões | Quantidade de permissões do perfil |
| ativo | Chave para ativar ou inativar |
| Menu "…" | **Editar** |

### Formulário (Novo perfil de acesso / Editar perfil de acesso)

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Nome do perfil | Nome do perfil | Sim (o sistema recusa se estiver vazio) | |
| Descrição | Texto curto ("Breve descrição") | Não | |
| Selecionar todas as permissões | Marca ou desmarca todas | Não | |
| Caixa de cada módulo | Marca ou desmarca todas as permissões do módulo | Não | O título mostra "marcadas/total", por exemplo "(2/5)" |
| Caixa de cada permissão | Liga ou desliga uma permissão | Não | Mostra a descrição da permissão. Permissões sem módulo ficam em "Outros" |
| Ativo | Ativa ou inativa | Não | Só na edição |
| Log do registro | Mostra o histórico de alterações | Não | Só na edição |
| Cancelar / Salvar | Descarta ou grava | | |

Enquanto as permissões carregam, aparece "Carregando permissões...". Em um perfil inativo, as caixas de permissão ficam bloqueadas.

![Seleção de permissões por módulo](imagens/perfil-permissoes.png)

## 6. Passo a passo das ações principais

**Criar um perfil**
Veja o fluxo [Criar Perfil de Acesso](Fluxos/Criar-Perfil-de-Acesso).

**Alterar um perfil**
1. Na linha do perfil, abra o menu "…" e clique em **Editar**.
2. Altere o nome, a descrição ou as permissões.
3. Clique em **Salvar**. Aparece "Perfil de acesso atualizado com sucesso!". Clique em **OK**.

**Inativar um perfil**
1. Na lista, desligue a chave **ativo**. Aparece "Perfil de acesso desativado com sucesso!".
2. Para reativar, ligue a chave. Aparece "Perfil de acesso ativado com sucesso!".

## 7. Mensagens e erros comuns
- **"Perfil de acesso criado com sucesso!"** / **"Perfil de acesso atualizado com sucesso!"**: tudo certo.
- **Mensagem de erro ao salvar**: leia o texto, corrija e tente de novo. Sem explicação, aparece "Erro ao processar operação!".
- **"Perfil inválido"**, **"Carregando..."**, **"Perfil não encontrado"**: o endereço está incorreto, os dados ainda carregam ou o registro não existe.

## 8. Dicas
> **Atenção:** na edição, o nome e a descrição são salvos primeiro e as permissões depois. Se aparecer erro, abra o perfil de novo e confira o que foi gravado.

> **Atenção:** o sistema não pede confirmação ao desativar um perfil. Confira se há usuários usando o perfil antes de inativá-lo. *(A confirmar o efeito sobre os usuários.)*

> **Dica:** cada pessoa só vê no menu as telas liberadas pelo perfil. Veja [Perfis e Permissões](Perfis-e-Permissoes).

## 9. Veja também
- [Criar Perfil de Acesso](Fluxos/Criar-Perfil-de-Acesso)
- [Usuários](Paginas/Usuarios)
- [Perfis e Permissões](Perfis-e-Permissoes)
