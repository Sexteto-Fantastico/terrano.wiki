# Cadastrar um Produto

## 1. Objetivo do fluxo
Cadastrar um produto novo, com todos os dados de que o sistema precisa para ele ser usado em compras, entradas, saídas e relatórios.

## 2. Antes de começar
- Você precisa de permissão para visualizar Produtos, Marcas, Categorias e Unidades de medida.
- O produto exige **categoria**, **marca** e **unidade de medida** já cadastradas. Se faltar alguma, cadastre antes.

## 3. Passo a passo
1. **Unidade de medida.** Em [Unidades de Medida](Paginas/Unidades-de-Medida), confira se a unidade que você precisa existe (por exemplo, Quilograma). Se não existir, clique em **Adicionar**, informe o **Nome**, escolha a **Conformidade** e clique em **Salvar**.
2. **Marca.** Em [Marcas](Paginas/Marcas), confira se a marca existe. Se não, clique em **Adicionar**, informe o **Nome da marca** e salve.
3. **Categoria.** Em [Categorias](Paginas/Categorias), confira se a categoria existe. Se não, clique em **Adicionar**, informe o **Nome da categoria** e salve.
4. **Produto.** Em [Produtos](Paginas/Produtos), clique em **Adicionar**.
5. Preencha **Nome do produto** e **Código interno**.
6. Escolha a **Categoria**, a **Marca** e a **Unidade de medida**.
7. Informe o **Estoque mínimo** e o **Estoque máximo**, se a sua empresa usa esses limites.
8. Escreva a **Descrição**, se quiser.
9. Clique em **Salvar** e depois em **OK**.

## 4. Resultado esperado
Aparece "Produto criado com sucesso!". O produto surge na lista de [Produtos](Paginas/Produtos), ativo, e pode ser escolhido em compras, entradas, saídas e solicitações.

## 5. Problemas comuns
- **Salvar não faz nada**: confira se **Categoria**, **Marca** e **Unidade de medida** foram escolhidas.
- **Mensagem de erro**: pode ser, por exemplo, um código interno já usado. Leia o texto e corrija.
- **O produto não aparece nas entradas ou saídas**: confira se ele está **ativo**.

## 6. Veja também
- [Produtos](Paginas/Produtos)
- [Marcas](Paginas/Marcas)
- [Categorias](Paginas/Categorias)
- [Unidades de Medida](Paginas/Unidades-de-Medida)
- [Registrar Compra e Entrada de Estoque](Fluxos/Registrar-Compra-e-Entrada-de-Estoque)
