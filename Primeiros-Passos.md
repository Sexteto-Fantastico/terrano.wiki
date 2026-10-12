# Primeiros Passos

Esta página mostra como entrar no Terrano, conhecer a tela principal e entender como as listas e os formulários funcionam. Esse funcionamento é igual em quase todas as telas do sistema.

## Entrar no sistema

1. Abra o endereço do Terrano no navegador.
2. Preencha o campo **Email** com o seu e-mail (exemplo: `seu@email.com`).
3. Preencha o campo **Senha**. Ela precisa ter pelo menos 8 caracteres.
4. Clique em **Entrar**.

![Tela de login do Terrano com os campos Email e Senha](imagens/login.png)

Se algum dado estiver errado, o sistema mostra o aviso e você pode corrigir e tentar de novo.

> **Atenção:** em caso de dúvida sobre o seu e-mail ou a sua senha, fale com a pessoa que administra o sistema na sua empresa.

## Primeiro acesso: definir a sua senha

Quando o seu cadastro é criado, você recebe uma **senha temporária**. Se o sistema exigir a troca dela, depois do login aparece a tela **Definir senha**, com o texto "Você precisa definir uma nova senha para continuar."

1. Digite a **Nova senha** (mínimo de 8 caracteres).
2. Digite a mesma senha em **Confirmar senha**. Se os dois campos forem diferentes, aparece "As senhas não coincidem".
3. Clique em **Definir senha**.
4. O aviso "Senha atualizada com sucesso" aparece e você entra no sistema.

![Tela Definir senha com os campos Nova senha e Confirmar senha](imagens/definir-senha.png)

> **Atenção:** enquanto a senha não for definida, nenhuma outra tela do sistema abre. Você sempre volta para essa tela.

## Conhecer a tela

Depois de entrar, você vê a tela [Início](Paginas/Inicio) e, à esquerda, o **menu lateral**.

### Menu lateral

O menu lateral é organizado em grupos. Todos começam abertos:

| Grupo | Telas |
|---|---|
| Cadastros | [Produto](Paginas/Produtos), [Marca](Paginas/Marcas), [Categoria](Paginas/Categorias), [Unidade de Medida](Paginas/Unidades-de-Medida), [Estoque](Paginas/Estoques), [Fornecedor](Paginas/Fornecedores), [Departamento](Paginas/Departamentos) |
| Transações | [Compra](Paginas/Compras), [Entrada de Estoque](Paginas/Entradas-de-Estoque), [Saída de Estoque](Paginas/Saidas-de-Estoque) |
| Requisições | [Solicitação de Material](Paginas/Solicitacoes-de-Material) |
| Relatórios | [Dashboard](Paginas/Dashboard), [Posicionamento de estoque](Paginas/Posicionamento-de-Estoque), [Rastreamento de Produto](Paginas/Rastreamento-de-Produto) |
| Controle de Acesso | [Usuário](Paginas/Usuarios), [Perfil de Acesso](Paginas/Perfis-de-Acesso) |

![Menu lateral do Terrano com os grupos e a caixa Filtrar menu](imagens/menu-lateral.png)

> **Dica:** você só vê no menu as telas que o seu perfil permite. Veja mais em [Perfis e Permissões](Perfis-e-Permissoes).

**Como usar o menu:**
- **Filtrar menu...**: digite parte do nome de uma tela ou de um grupo para encontrá-lo mais rápido. Se nada for encontrado, aparece "Nenhum resultado encontrado".
- **Recolher o menu**: use o botão de recolher ou o atalho `Ctrl+B` (no Mac, `Cmd+B`). Recolhido, o menu mostra só os ícones. O sistema lembra a sua escolha.
- **No celular ou em telas pequenas**: o menu abre por cima da tela, como um painel.
- **Terrano** (no topo do menu): leva de volta à tela Início.

### Menu do usuário

Na parte de baixo do menu lateral aparecem a sua foto, o seu nome e o seu e-mail. Clique para abrir o menu do usuário:

- **Alterar foto de perfil**: escolha uma imagem nos formatos JPEG, PNG ou WebP. Quando der certo, aparece "Foto de perfil atualizada com sucesso!". Se falhar, aparece "Erro ao atualizar foto de perfil. Tente novamente."
- **Sair**: encerra a sessão e volta para a tela de login.

![Menu do usuário com as opções Alterar foto de perfil e Sair](imagens/menu-usuario.png)

### Título e caminho da página

No topo de cada tela aparece o título da página e o caminho percorrido até ela.

## Como as listas funcionam

As telas de cadastro e de transações têm uma lista com o mesmo comportamento.

![Exemplo de lista com filtros, tabela e paginação](imagens/produtos-lista.png)

- **Filtros**: ficam acima da tabela. Preencha o que quiser e clique em **Filtrar**. Para voltar ao início, clique em **Limpar filtros**. Ao filtrar, a lista volta para a página 1.
- **Filtro "Ativo"**: vem marcado por padrão. Veja [Ativo e Inativo](#ativo-e-inativo).
- **Contador**: acima da tabela aparece "1 registro encontrado" ou "N registros encontrados".
- **Adicionar**: botão que abre o formulário para criar um novo registro.
- **Ordenar**: clique no título de uma coluna que permita ordenar e escolha **Asc** (crescente) ou **Desc** (decrescente). **Reset** remove a ordenação.
- **Menu "…"**: no fim de cada linha, abre as ações da linha (por exemplo, **Editar**).
- **Paginação**: no rodapé, escolha **Linhas por página** (10, 20, 30, 40 ou 50) e use os botões para ir à primeira, anterior, próxima ou última página. O sistema mostra "Página X de Y".
- **Lista vazia**: quando nada é encontrado, aparece "Sem resultados.".

### Ativo e Inativo

Na maioria das listas existe uma chave **Ativo** em cada linha.

- Desligar a chave **inativa** o registro: a linha fica riscada e em cinza. Um registro inativo deixa de ser usado normalmente.
- Ligar a chave de novo **reativa** o registro.
- A chave age na hora, sem pedir confirmação.

> **Atenção:** se a chave voltar sozinha para a posição anterior, a alteração não foi feita. Tente de novo ou fale com o administrador.

> **Dica:** o filtro **Ativo** vem marcado. Desmarcá-lo e clicar em **Filtrar** faz a lista incluir também os registros inativos. *(A confirmar.)*

## Como os formulários funcionam

Ao clicar em **Adicionar** ou em **Editar**, abre um formulário.

- Os campos obrigatórios precisam ser preenchidos. Se faltar algum, o navegador avisa.
- No rodapé ficam os botões **Cancelar** e **Salvar**.
- Na **edição**, o rodapé também mostra a chave **Ativo** e, em alguns cadastros, o botão **Log do registro #número**. Ele mostra o histórico de alterações do registro: tipo (Criação, Alteração, Exclusão ou Restauração), data e hora, e quem fez.
- Ao clicar em **Cancelar**, aparece "Descartar alterações?" com o texto "As informações preenchidas ainda não foram salvas e serão perdidas." Escolha **Continuar editando** para voltar ou **Sim, cancelar** para sair sem salvar.
- Ao **Salvar**, aparece uma janela com o resultado:
  - **Sucesso**: uma mensagem como "Produto criado com sucesso!". Clique em **OK** para voltar à lista.
  - **Erro**: a mensagem explica o problema. Se o sistema não souber explicar, aparece "Erro ao processar operação!". Clique em **OK**, corrija e tente de novo.

![Janela de sucesso depois de salvar um cadastro](imagens/feedback-sucesso.png)

![Janela de erro depois de tentar salvar um cadastro](imagens/feedback-erro.png)

![Janela Descartar alterações perguntando se você quer sair sem salvar](imagens/descartar-alteracoes.png)

## Veja também
- [Home](Home)
- [Perfis e Permissões](Perfis-e-Permissoes)
- [Início](Paginas/Inicio)
- [Glossário](Glossario)
