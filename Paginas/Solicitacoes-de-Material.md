# Solicitações de Material

## 1. Para que serve esta tela
Permite que um departamento peça produtos ao estoque, informando os itens, as quantidades e a justificativa. Cada solicitação passa por **status** (Pendente, Aprovada, Finalizada etc.), e o histórico de mudanças fica registrado.

## 2. Quem pode acessar
Usuários com permissão para visualizar **Solicitações de material**.

## 3. Como chegar até ela
- Menu lateral: **Requisições** > **Solicitação de Material**.
- Tela [Início](Paginas/Inicio): cartão **Requisições**.

O título da lista é "Solicitação de Material".

## 4. Visão geral da tela
- **Filtros** no topo.
- **Tabela** com as solicitações.
- **Botão Adicionar** e contador de registros.
- **Paginação** no rodapé.
- **Janela Histórico**, aberta pela linha da solicitação.

![Lista de solicitações de material](imagens/solicitacao-lista.png)

Para o funcionamento comum das listas, veja [Primeiros Passos](Primeiros-Passos).

## 5. Campos e botões

### Status das solicitações

| Status | Cor do selo |
|---|---|
| Pendente | Amarelo |
| Aprovada | Verde |
| Negada | Vermelho |
| Cancelada | Vermelho |
| Aguardando compra | Azul |
| Aguardando chegada | Índigo (azul-arroxeado) |
| Finalizada | Verde-esmeralda |

### Filtros

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Período | Intervalo de datas | Não | |
| Status | Escolhe um status | Não | Se escolher um status, o filtro "Em aberto" é ignorado |
| Em aberto | Mostra as solicitações em aberto | Não | Vem marcado. O que conta como "em aberto" é definido pelo sistema *(a confirmar)* |
| Ativo | Controla se inativos também aparecem | Não | Vem marcado |

### Colunas da tabela

| Coluna | O que mostra |
|---|---|
| Solicitação | Número da solicitação |
| Departamento | Departamento de quem pediu |
| Status | Selo colorido |
| Emissão | Data no formato dd/mm/aaaa |
| Ativo | Chave para ativar ou inativar |
| Menu "…" | **Histórico** e **Editar** |

### Formulário (Adicionar Solicitação de Material / Editar Solicitação de Material)

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Produto | Escolhe o produto ("Selecione um produto") | Sim, em pelo menos uma linha | Linhas sem produto são descartadas ao salvar. Só aparecem produtos ativos |
| Quantidade | Quantidade pedida | Sim | A partir de 1 |
| Ação (lixeira) | Remove a linha | | Fica desabilitada se só existe uma linha |
| Adicionar outro item | Inclui uma linha | | |
| Justificativa | Explica o motivo do pedido ("Adicione uma justificativa") | Sim | |
| Cancelar / Salvar | Descarta ou grava | | |

O departamento é preenchido sozinho com o seu departamento.

![Formulário de solicitação de material](imagens/solicitacao-formulario.png)

### Janela Histórico

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Alterar status | Escolhe o novo status ("Selecione o novo status") | Sim, para confirmar | Mostra todos os status, menos o atual |
| Justificativa (opcional) | Explica a mudança | Não | |
| Confirmar | Grava a mudança | | Fica desabilitado até escolher o status |
| Linha do tempo | Lista as mudanças, com status anterior e novo, data, hora e justificativa | | Se estiver vazia: "Nenhum histórico encontrado." |

O título da janela é "Histórico da solicitação #número" e a descrição é "Visualize e altere o status da solicitação."

![Janela de histórico com alteração de status](imagens/solicitacao-historico.png)

## 6. Passo a passo das ações principais

**Criar uma solicitação**
1. Clique em **Adicionar**.
2. Na primeira linha, escolha o **Produto** e informe a **Quantidade**. Para pedir mais produtos, clique em **Adicionar outro item**.
3. Preencha a **Justificativa**.
4. Clique em **Salvar**. Aparece "Solicitação criada com sucesso!". Clique em **OK**.

**Editar uma solicitação**
1. Na linha da solicitação, abra o menu "…" e clique em **Editar**.
2. Altere os itens ou a justificativa e clique em **Salvar**. Aparece "Solicitação atualizada com sucesso!".

**Mudar o status de uma solicitação**
1. Na linha da solicitação, abra o menu "…" e clique em **Histórico**.
2. Em **Alterar status**, escolha o novo status.
3. Se quiser, escreva uma **Justificativa (opcional)**.
4. Clique em **Confirmar**.
5. Confira o novo status na lista. O sistema não mostra mensagem de sucesso.

Para o caminho completo, veja [Solicitar e Acompanhar Material](Fluxos/Solicitar-e-Acompanhar-Material).

## 7. Mensagens e erros comuns
- **"Solicitação criada com sucesso!"** / **"Solicitação atualizada com sucesso!"**: tudo certo.
- **Mensagem de erro ao salvar**: leia o texto, corrija e tente de novo.
- **"Solicitação inválida"**, **"Carregando..."**, **"Solicitação não encontrada"**: o endereço está incorreto, os dados ainda carregam ou o registro não existe.
- **O status não mudou**: o sistema não mostra erro nessa janela. Confirme na lista e tente de novo.
- **"Sem resultados."**: nenhuma solicitação com esses filtros. Se o filtro "Em aberto" estiver marcado, desmarque-o para ver as finalizadas.

## 8. Dicas
> **Dica:** uma sequência comum de status é: Pendente → Aprovada (ou Negada/Cancelada) → Aguardando compra → Aguardando chegada → Finalizada. O sistema permite trocar para qualquer status. *(A confirmar.)*

> **Atenção:** o sistema não impede que qualquer pessoa com acesso à tela altere o status. Combine na sua empresa quem aprova ou nega.

> **Atenção:** registrar uma solicitação **não** retira produtos do estoque. Para isso, registre uma [saída](Paginas/Saidas-de-Estoque) da categoria "Requisição de Material" e informe o número da solicitação em **ID da Requisição Interna**.

> **Dica:** a lista de produtos mostra os primeiros 100 produtos ativos.

## 9. Veja também
- [Solicitar e Acompanhar Material](Fluxos/Solicitar-e-Acompanhar-Material)
- [Saídas de Estoque](Paginas/Saidas-de-Estoque)
- [Departamentos](Paginas/Departamentos)
- [Dashboard](Paginas/Dashboard)
