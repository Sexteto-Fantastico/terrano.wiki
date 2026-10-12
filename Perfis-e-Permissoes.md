# Perfis e Permissões

O Terrano controla o que cada pessoa pode ver por meio de **perfis de acesso**. O administrador cria os perfis, escolhe as **permissões** de cada um e associa um perfil a cada usuário.

## Como funciona

- Cada usuário tem **um perfil de acesso**.
- Cada perfil tem uma lista de **permissões**, agrupadas por **módulo**.
- Sem a permissão de visualizar uma área, a tela correspondente **não aparece no menu**.
- Não existem perfis fixos no sistema. Os nomes e as permissões dos perfis dependem de como a sua empresa os configurou.

## O que você vê conforme a permissão

O item do menu só aparece se o seu perfil tem a permissão de **visualizar** a área correspondente:

| Item do menu | Área liberada pela permissão |
|---|---|
| Produto | Produtos |
| Marca | Marcas de produto |
| Categoria | Categorias de produto |
| Unidade de Medida | Unidades de medida |
| Estoque | Locais de estoque |
| Fornecedor | Fornecedores |
| Departamento | Departamentos |
| Compra | Compras |
| Entrada de Estoque | Entradas de estoque |
| Saída de Estoque | Saídas de estoque |
| Solicitação de Material | Solicitações de material |
| Dashboard | Dashboard |
| Posicionamento de estoque | Posição de estoque |
| Rastreamento de Produto | Rastreio de produto |
| Usuário | Usuários |
| Perfil de Acesso | Usuários (a mesma permissão da tela Usuário) |

- Um grupo inteiro do menu desaparece se você não tem acesso a nenhuma tela dele.
- Na tela [Início](Paginas/Inicio), os atalhos também respeitam essas permissões.

> **Atenção:** quem pode ver **Usuário** também vê **Perfil de Acesso**, porque as duas telas usam a mesma permissão.

## Se você não tem permissão

- **Telas fora do seu perfil**: não aparecem no menu. Se você abrir o endereço direto, o sistema leva você de volta para a tela [Início](Paginas/Inicio), sem mensagem. *(A confirmar.)*
- **Ações como criar, editar ou excluir**: se o seu perfil não permite, o sistema recusa ao salvar e mostra a mensagem de erro na janela de resultado. *(A confirmar.)*

> **Dica:** se faltar uma tela no seu menu, peça ao administrador para ajustar o seu perfil. Para isso, ele usa a tela [Perfis de Acesso](Paginas/Perfis-de-Acesso).

## Quem cuida disso

| Tarefa | Onde |
|---|---|
| Criar ou ajustar perfis e permissões | [Perfis de Acesso](Paginas/Perfis-de-Acesso) e o fluxo [Criar Perfil de Acesso](Fluxos/Criar-Perfil-de-Acesso) |
| Associar um perfil a um usuário | [Usuários](Paginas/Usuarios) e o fluxo [Cadastrar Novo Usuário](Fluxos/Cadastrar-Novo-Usuario) |

## Veja também
- [Primeiros Passos](Primeiros-Passos)
- [Usuários](Paginas/Usuarios)
- [Perfis de Acesso](Paginas/Perfis-de-Acesso)
- [Glossário](Glossario)
