# Pendências (uso interno)

Este arquivo **não faz parte da documentação do usuário** e não está na sidebar. Ele lista as capturas de tela a tirar e os pontos a confirmar.

## 1. Capturas de tela a tirar

Salve em `imagens/` com o nome indicado, no formato PNG.

### Primeiros passos
| Arquivo | Tela | Estado a mostrar |
|---|---|---|
| login.png | Entrada | Campos Email e Senha vazios |
| definir-senha.png | Definir senha | Campos Nova senha e Confirmar senha vazios |
| inicio.png | Início | Usuário com vários atalhos liberados e o bloco Dashboard Administrativo |
| menu-lateral.png | Menu lateral | Expandido, com todos os grupos e a caixa "Filtrar menu..." |
| menu-usuario.png | Menu do usuário | Aberto, com "Alterar foto de perfil" e "Sair" |
| feedback-sucesso.png | Janela de resultado | Sucesso depois de salvar um cadastro |
| feedback-erro.png | Janela de resultado | Erro depois de tentar salvar |
| descartar-alteracoes.png | Janela "Descartar alterações?" | Aberta depois de clicar em Cancelar |

### Cadastros e controle de acesso
| Arquivo | Tela | Estado a mostrar |
|---|---|---|
| produtos-lista.png | Produtos | Filtros, tabela com dados, paginação (também usada em Primeiros Passos) |
| produtos-formulario.png | Novo produto | Formulário preenchido |
| marcas-lista.png | Marcas | Filtros e tabela com dados |
| categorias-lista.png | Categorias | Filtros e tabela, com uma categoria pai |
| unidades-lista.png | Unidades de Medida | Filtros e tabela |
| estoques-lista.png | Estoque | Filtros e tabela com endereços |
| fornecedores-lista.png | Fornecedores | Filtros e tabela com CNPJ e telefone |
| departamentos-lista.png | Departamentos | Filtros e tabela com responsáveis |
| usuarios-lista.png | Usuários | Filtros e tabela |
| usuarios-formulario.png | Novo usuário | Formulário preenchido |
| perfis-de-acesso-lista.png | Perfis de Acesso | Filtros e tabela |
| perfil-permissoes.png | Novo/Editar perfil de acesso | Seção Permissões com módulos marcados |

> Os formulários de marcas, categorias, unidades, estoques, fornecedores e departamentos não têm marcador de imagem nas páginas. Se quiser, adicione `<nome>-formulario.png` em cada uma.

### Transações e requisições
| Arquivo | Tela | Estado a mostrar |
|---|---|---|
| compras-lista.png | Compras | Filtros e tabela com compras |
| compra-formulario.png | Nova compra | Com produtos e pagamentos preenchidos |
| entrada-lista.png | Entradas de Estoque | Filtros e tabela com categorias Compra e Ajuste |
| entrada-nova-compra.png | Nova Entrada de Estoque | Categoria Compra, itens bloqueados |
| entrada-nova-ajuste.png | Nova Entrada de Estoque | Categoria Ajuste com itens |
| entrada-detalhe.png | Entrada de Estoque #número | Ativa, com botões Nova devolução e Inativar |
| entrada-devolucao.png | Janela "Nova devolução" | Itens marcados com quantidades |
| saida-lista.png | Saídas de Estoque | Filtros e tabela |
| saida-nova.png | Nova Saída de Estoque | Categoria Requisição de Material com ID da requisição |
| solicitacao-lista.png | Solicitação de Material | Filtros e tabela com vários status |
| solicitacao-formulario.png | Adicionar Solicitação de Material | Itens e justificativa |
| solicitacao-historico.png | Janela Histórico | Linha do tempo e bloco Alterar status |

### Relatórios
| Arquivo | Tela | Estado a mostrar |
|---|---|---|
| dashboard.png | Dashboard | Quatro cartões, Solicitações Pendentes e Estoque Baixo |
| posicionamento.png | Posicionamento de estoque | Estoque escolhido, cartões e tabela |
| posicionamento-vazio.png | Posicionamento de estoque | Estado "Este almoxarifado está vazio" |
| rastreamento.png | Rastreamento de Produto | Produto e período escolhidos, cartões e tabela |
| rastreamento-sem-produto.png | Rastreamento de Produto | Estado "Nenhum produto selecionado" |

Total: 37 imagens. Sugestão: ocultar dados pessoais reais (nomes, CPF, e-mail, CNPJ) antes de publicar.

> O arquivo `entrada-inativar.png` e `saida-excluir.png`, previstos no plano, não têm marcador nas páginas porque as janelas de confirmação são descritas em texto. Inclua se desejar.

## 2. Pontos a confirmar

Onde o código não esclarece, a documentação usa uma resposta padrão marcada como "(A confirmar)". Confirme e corrija o texto:

| # | Ponto | Resposta adotada | Onde aparece |
|---|---|---|---|
| 1 | Período do Dashboard e base da variação % | Mês atual, comparado ao mês anterior | Dashboard |
| 2 | Regra dos status do estoque (Esgotado, Baixo, Adequado, Excesso) | Comparação com Estoque Mínimo e Máximo do produto | Posicionamento de Estoque, Glossário, Produtos |
| 3 | Filtro "Ativo" desmarcado | Mostra também os inativos | Primeiros Passos |
| 4 | Efeito de "Excluir"/inativar | Registro fica inativo e pode ser reativado (menos Entradas e Saídas) | Produtos, Compras, Usuários, Primeiros Passos |
| 5 | Efeito de desativar um perfil de acesso nos usuários | Não documentado | Perfis de Acesso |
| 6 | Inativar entrada / excluir saída pode falhar | O sistema avisa o motivo | Inativar Entrada ou Excluir Saída |
| 7 | Devolução: prazo e controle de devoluções anteriores | Sem prazo; só limite da quantidade original | Devolver Itens de uma Entrada |
| 8 | Ciclo de status da solicitação e quem aprova | Sequência usual sugerida; sem restrição de quem aprova | Solicitações de Material |
| 9 | O que conta como "Em aberto" | Definido pelo sistema | Solicitações de Material |
| 10 | Total da compra é manual | Orientar a conferir o valor | Compras |
| 11 | Uma compra pode gerar mais de uma entrada | Código não impede | Registrar Compra e Entrada de Estoque |
| 12 | Transferência entre Locais e Defeito/Avaria sem destino | Registrar entrada no outro estoque | Saídas de Estoque |
| 13 | Tentativa de abrir tela sem permissão | Volta ao Início, sem mensagem | Perfis e Permissões |
| 14 | Ação sem permissão de criar/editar/excluir | O sistema mostra erro | Perfis e Permissões |
| 15 | Senha temporária e troca obrigatória no primeiro acesso | Descrito conforme o código | Primeiros Passos, Cadastrar Novo Usuário |
| 16 | Como o usuário descobre o ID da categoria pai | Não há como ver na lista | Categorias |
| 17 | Efeito de "Sem responsável" em Departamentos | Pode dar erro | Departamentos |
| 18 | Menu atualiza após mudar perfil? | Sair e entrar de novo | Criar Perfil de Acesso |
| 19 | Links com subpastas (`Paginas/...`, `Fluxos/...`) na Wiki do GitHub | Caminho a partir da raiz da wiki | Todas as páginas |

## 3. Itens deixados de fora por decisão
Alertas, Exportar (Usuários), Gerar relatório (Posicionamento), tela Acesso Negado, recuperação de senha ("Esqueci minha senha", "Verifique seu email", "Redefinir senha") e Perguntas Frequentes.

A tela de login ainda mostra o link "Esqueci minha senha", que não é citado na documentação. Se a funcionalidade for concluída, documente-a.
