# Unidades de Medida

## 1. Para que serve esta tela
Cadastra as formas de contar os produtos, como unidade, quilograma, litro ou caixa. Cada [produto](Paginas/Produtos) precisa de uma unidade de medida.

## 2. Quem pode acessar
Usuários com permissão para visualizar **Unidades de medida**.

## 3. Como chegar até ela
Menu lateral: **Cadastros** > **Unidade de Medida**. O título da tela é "Unidades de Medida".

## 4. Visão geral da tela
- **Filtros** no topo, com os botões **Filtrar** e **Limpar filtros**.
- **Tabela** com as unidades cadastradas.
- **Botão Adicionar** e contador de registros.
- **Paginação** no rodapé.

![Lista de unidades de medida com filtros e tabela](imagens/unidades-lista.png)

Para entender o funcionamento comum das listas, veja [Primeiros Passos](Primeiros-Passos).

## 5. Campos e botões

### Filtros

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Nome | Busca pelo nome ("Filtrar por nome") | Não | |
| Ativo | Controla se inativos também aparecem | Não | Vem marcado |

### Colunas da tabela

| Coluna | O que mostra |
|---|---|
| Nome | Nome da unidade (permite ordenar) |
| Conformidade | Tipo de medida |
| Ativo | Chave para ativar ou inativar |
| Menu "…" | **Editar** |

### Formulário (Nova unidade de medida / Editar unidade de medida)

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Nome | Nome da unidade ("Nome da unidade de medida") | Sim | |
| Conformidade | Tipo de medida | Sim | Opções: Unidade (un), Quilograma (kg), Litro (L), Metro (m), Caixa (cx), Pacote (pct), Outros. Começa em "Unidade (un)" |
| Ativo | Ativa ou inativa | Não | Só na edição |
| Log do registro | Mostra o histórico de alterações | Não | Só na edição |
| Cancelar / Salvar | Descarta ou grava | | |

## 6. Passo a passo das ações principais

**Cadastrar uma unidade**
1. Clique em **Adicionar**.
2. Digite o **Nome**.
3. Escolha a **Conformidade**.
4. Clique em **Salvar**. Aparece "Unidade de medida criada com sucesso!". Clique em **OK**.

**Alterar uma unidade**
1. Na linha da unidade, abra o menu "…" e clique em **Editar**.
2. Altere os campos e clique em **Salvar**. Aparece "Unidade de medida atualizada com sucesso!".

**Inativar uma unidade**
1. Na lista, desligue a chave **Ativo** da linha.

## 7. Mensagens e erros comuns
- **"Unidade de medida criada com sucesso!"** / **"Unidade de medida atualizada com sucesso!"**: tudo certo.
- **"Erro ao processar operação!"** ou outra mensagem de erro: leia a mensagem, corrija e tente de novo.
- **"Unidade de medida inválida"**, **"Carregando..."**, **"Unidade de medida não encontrada"**: aparecem ao abrir a edição quando o endereço está incorreto, os dados ainda carregam ou o registro não existe. Volte à lista e abra a unidade novamente.
- **"Sem resultados."**: nenhum registro com esses filtros.

## 8. Dicas
> **Dica:** escolha a conformidade que melhor representa a medida. O sistema usa essa escolha para classificar a unidade.

> **Atenção:** nas telas de produto, a unidade aparece como "Nome (símbolo)", por exemplo "Quilo (KG)".

## 9. Veja também
- [Produtos](Paginas/Produtos)
- [Cadastrar um Produto](Fluxos/Cadastrar-um-Produto)
- [Glossário](Glossario)
