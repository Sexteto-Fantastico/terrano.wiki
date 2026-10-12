# Fornecedores

## 1. Para que serve esta tela
Cadastra os fornecedores de quem a empresa compra produtos, com razão social, CNPJ, contatos e endereço. Os fornecedores são usados em [Compras](Paginas/Compras) e [Entradas de Estoque](Paginas/Entradas-de-Estoque).

## 2. Quem pode acessar
Usuários com permissão para visualizar **Fornecedores**.

## 3. Como chegar até ela
Menu lateral: **Cadastros** > **Fornecedor**. O título da tela é "Fornecedores".

## 4. Visão geral da tela
- **Filtros** no topo.
- **Tabela** com os fornecedores.
- **Botão Adicionar** e contador de registros.
- **Paginação** no rodapé.

![Lista de fornecedores com filtros e tabela](imagens/fornecedores-lista.png)

Para o funcionamento comum das listas, veja [Primeiros Passos](Primeiros-Passos).

## 5. Campos e botões

### Filtros

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Razão Social | Busca pela razão social ("Filtrar por razão social") | Não | |
| Nome | Busca pelo nome fantasia ("Filtrar por nome") | Não | |
| CNPJ | Busca pelo CNPJ ("Filtrar por CNPJ") | Não | |
| Ativo | Controla se inativos também aparecem | Não | Vem marcado |

### Colunas da tabela

| Coluna | O que mostra |
|---|---|
| Razão Social | Razão social (permite ordenar) |
| Nome | Nome fantasia (permite ordenar) |
| CNPJ | CNPJ com pontos, barra e traço (permite ordenar) |
| E-mail | E-mail (permite ordenar) |
| Telefone | Telefone com máscara (permite ordenar) |
| Ativo | Chave para ativar ou inativar |
| Menu "…" | **Editar** |

### Formulário (Novo fornecedor / Editar fornecedor)

| Nome | O que faz | Obrigatório? | Observações |
|---|---|---|---|
| Razão Social | Nome jurídico da empresa | Sim | |
| Nome Fantasia | Nome comercial ("Nome") | Sim | |
| CNPJ | CNPJ da empresa | Sim | Formato `00.000.000/0000-00`. A máscara é aplicada ao digitar |
| E-mail | E-mail de contato | Sim | Precisa ser um e-mail válido |
| Telefone | Telefone de contato | Sim | Formato `(11) 99999-9999`. A máscara é aplicada ao digitar |
| Rua, Número, Bairro, Cidade, Estado, País | Endereço | Não | Bloco "Preencha o endereço completo do fornecedor (opcional)." |
| Complemento | Endereço | Não | |
| Ativo | Ativa ou inativa | Não | Só na edição |
| Cancelar / Salvar | Descarta ou grava | | |

## 6. Passo a passo das ações principais

**Cadastrar um fornecedor**
1. Clique em **Adicionar**.
2. Preencha **Razão Social**, **Nome Fantasia**, **CNPJ**, **E-mail** e **Telefone**.
3. Se quiser, preencha o endereço.
4. Clique em **Salvar**. Aparece "Fornecedor criado com sucesso!". Clique em **OK**.

**Alterar um fornecedor**
1. Na linha do fornecedor, abra o menu "…" e clique em **Editar**.
2. Altere os campos e clique em **Salvar**. Aparece "Fornecedor atualizado com sucesso!".

## 7. Mensagens e erros comuns
- **"Fornecedor criado com sucesso!"** / **"Fornecedor atualizado com sucesso!"**: tudo certo.
- **Aviso do navegador sobre campo obrigatório ou e-mail inválido**: corrija o campo indicado.
- **Mensagem de erro ao salvar**: pode ser, por exemplo, CNPJ já cadastrado ou inválido. Leia a mensagem e corrija.
- **"Fornecedor inválido"** ou **"Fornecedor não encontrado"**: o endereço está incorreto ou o registro não existe.

## 8. Dicas
> **Atenção:** o endereço só é gravado se pelo menos **Rua**, **Número** ou **Cidade** estiver preenchido. Se você preencher apenas Bairro, Estado ou País, o endereço é ignorado sem aviso.

> **Dica:** digite apenas os números do CNPJ e do telefone. O sistema coloca a pontuação.

## 9. Veja também
- [Compras](Paginas/Compras)
- [Entradas de Estoque](Paginas/Entradas-de-Estoque)
