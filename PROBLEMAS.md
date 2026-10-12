# Possíveis problemas do sistema (uso interno)

Este arquivo **não faz parte da documentação do usuário** e não está na sidebar. Ele lista comportamentos do sistema que parecem falhas, incompletudes ou inconsistências, encontrados na leitura do código. Nada foi alterado no sistema.

Gravidade: **Alta** (pode causar erro de dados ou confusão grave), **Média** (atrapalha o uso), **Baixa** (detalhe de acabamento).

| ID | Gravidade | Onde | Descrição | Impacto para o usuário | Sugestão |
|---|---|---|---|---|---|
| P-01 | Média | Menu, Início e Dashboard (Alertas) | O item "Alertas", o cartão em Início e o link "Ver alertas" apontam para uma página que não existe | Leva a "Página não encontrada" | Criar a tela ou esconder os atalhos |
| P-02 | Baixa | Tela "Acesso Negado" | O botão "Fazer Login" leva a um endereço inexistente, e nenhuma regra abre essa tela | Tela inútil e com link quebrado | Corrigir o link ou remover a tela |
| P-03 | Média | Login | Em caso de erro, o aviso usa o texto técnico do sistema em vez da mensagem do servidor, e o botão não indica carregamento | Mensagem pouco clara em login errado | Mostrar mensagem amigável, como "E-mail ou senha incorretos" |
| P-04 | Média | Login | Não há mostrar/ocultar senha; a regra de 8 caracteres só aparece como erro | Experiência pior | Adicionar dica e botão de olho |
| P-05 | Alta | Produtos (novo/editar) | Sem Categoria, Marca ou Unidade, o botão Salvar não faz nada e não avisa | Usuário acha que o sistema travou | Marcar os campos como obrigatórios e mostrar aviso |
| P-06 | Média | Produtos | A confirmação de "Excluir" diz "não pode ser desfeita", mas a ação só inativa | Texto engana | Ajustar o texto |
| P-07 | Média | Usuários | "Excluir" inativa na hora, sem confirmação | Inativação acidental | Pedir confirmação |
| P-08 | Média | Listas em geral | Se ativar/inativar falhar, a chave só volta ao estado anterior, sem mensagem. Na edição, a chave Ativo não dá retorno de sucesso nem erro | Usuário não sabe o que aconteceu | Mostrar aviso de sucesso e erro |
| P-09 | Média | Todas as listas | O componente de carregamento (skeleton) existe, mas não é usado; a tabela mantém dados antigos | Parece que nada acontece | Usar o indicador de carregamento |
| P-10 | Baixa | Filtro "Ativo" | Vem marcado, mas só é enviado ao servidor depois de clicar em Filtrar; o efeito de desmarcar depende do servidor | Comportamento confuso | Definir e documentar a regra |
| P-11 | Média | Categorias | A categoria pai é informada por número (ID), e a lista não mostra o ID | Difícil de usar, permite número inexistente | Trocar por lista de seleção |
| P-12 | Baixa | Marcas | O interruptor Ativo depende do campo "isActive" vindo do servidor, ao contrário de outros cadastros | Risco de inconsistência | Padronizar |
| P-13 | Média | Departamentos | "Sem responsável" é convertido em um número inválido (NaN) | Pode gerar erro ao salvar | Enviar vazio quando não houver responsável |
| P-14 | Baixa | Usuários | Botão "Exportar" sem ação | Botão que não funciona | Implementar ou remover |
| P-15 | Baixa | Usuários | Cabeçalho "perfil de usuario" sem acento; título "Usuário" na criação em vez de "Novo usuário"; sem filtro Ativo; linha inativa sem riscado | Inconsistência | Padronizar |
| P-16 | Baixa | Usuários | CPF e telefone com exemplo de formato, mas sem máscara nem validação | Dados fora de padrão | Aplicar máscara e validar |
| P-17 | Baixa | Estoque e Fornecedor | Edição sem botão "Log do registro" (outros cadastros têm) | Inconsistência | Habilitar o log |
| P-18 | Alta | Permissões | Só a permissão de visualizar é conferida no sistema. Criar, editar, excluir e ativar não escondem botões; as telas novo/editar, Entradas e Saídas não bloqueiam o acesso pelo endereço | Usuário vê botões que o servidor pode recusar | Conferir permissões por ação e esconder botões |
| P-19 | Baixa | Perfil de Acesso | Usa a permissão de "Usuário" em vez de uma própria | Quem vê Usuários vê Perfis | Criar permissão própria |
| P-20 | Média | Perfil de Acesso | Edição salva nome e depois as permissões; se a segunda etapa falhar, o perfil fica parcialmente atualizado. Nome sem validação de vazio | Perfil inconsistente | Salvar tudo junto e validar |
| P-21 | Média | Solicitação de Material | Troca de status sem mensagem de sucesso/erro, sem restrição de transição e sem controle de quem aprova; o histórico não mostra o autor | Falta de controle e de auditoria | Definir regras e mostrar o autor |
| P-22 | Baixa | Solicitação de Material | O campo "entregue" de cada item existe nos dados, mas não aparece em nenhuma tela | Sem controle de entrega parcial | Exibir ou remover |
| P-23 | Média | Solicitação → Saída | Não há ligação automática: o número da solicitação é digitado à mão na saída, e o status não muda sozinho | Erro de digitação e status desatualizado | Escolher a solicitação em uma lista e atualizar o status |
| P-24 | Média | Dashboard | O contador "N pendentes" mostra no máximo 10; a barra de estoque pode passar de 100%; o máximo é estimado quando o produto não tem estoque máximo | Números enganosos | Mostrar o total real e limitar a barra |
| P-25 | Média | Entrada (detalhe) | A seção "Devoluções" sempre mostra "Nenhuma devolução registrada." | Usuário acha que não houve devolução | Listar as devoluções |
| P-26 | Baixa | Entrada (devolução) | A quantidade máxima é a original, sem descontar devoluções anteriores | Possível devolução em excesso (o servidor pode barrar) | Descontar o que já foi devolvido |
| P-27 | Média | Saídas | "Transferência entre Locais" não pede estoque de destino; sem total, sem saldo exibido e sem tela de detalhe; linha excluída não fica riscada | Transferências incompletas | Incluir destino, saldo e detalhe |
| P-28 | Média | Compras | O Total é digitado e não é conferido com produtos e pagamentos; permite remover todas as linhas; não há status de recebimento | Valores inconsistentes | Calcular ou validar o total |
| P-29 | Baixa | Compras | Excluir/ativar sem confirmação nem aviso; falha só desfaz | Ação acidental | Confirmar e avisar |
| P-30 | Média | Seletores de produto | Limitados aos 50 ou 100 primeiros produtos ativos (Compras, Solicitações, Rastreamento); em Entradas e Saídas o nome escolhido pode sumir se a busca mudar | Produto não encontrado | Usar busca em todos os seletores |
| P-31 | Baixa | Posicionamento | "Limpar filtros" não troca o estoque; não há filtro por status | Menos praticidade | Incluir filtro por status |
| P-32 | Baixa | Posicionamento | O botão "Gerar relatório" informa sucesso, mas não entrega arquivo algum | Funcionalidade incompleta | Concluir ou ocultar |
| P-33 | Baixa | Log do registro | Os detalhes aparecem em formato técnico (chave e valor) | Difícil de ler | Traduzir os detalhes |
| P-34 | Média | Sessão | Sem renovação do acesso e sem aviso ao expirar; a saída acontece apenas quando o servidor recusa uma ação; sem opção de trocar a própria senha | Perda de trabalho ao expirar | Avisar e permitir trocar a senha |
| P-35 | Baixa | Tela de troca de senha | Não tem botão "Sair" | Usuário fica preso na tela | Adicionar saída |
| P-36 | Baixa | Recuperação de senha | O link "Esqueci minha senha" existe no login, mas a funcionalidade foi informada como não implementada | Link que pode não funcionar | Concluir ou ocultar |
| P-37 | Baixa | Código | Botões Importar e Filtros e a rotina de exportar CSV existem, mas não são usados; há arquivos sem conteúdo e dados de teste sem uso | Código morto | Remover |
| P-38 | Baixa | Visual | Não existe alternância de tema claro/escuro | Sem opção | Avaliar |

## Observação
Os itens P-32 e P-36 vêm de funcionalidades que você informou não estarem implementadas. A documentação do usuário não as cita.
