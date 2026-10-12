# Dashboard

## 1. Para que serve esta tela
Mostra, de forma resumida, os números do mês: compras, entradas, saídas e alertas, além das solicitações de material pendentes e dos produtos com estoque baixo.

## 2. Quem pode acessar
Usuários com permissão para visualizar o **Dashboard**.

## 3. Como chegar até ela
- Menu lateral: **Relatórios** > **Dashboard**.
- Tela [Início](Paginas/Inicio): botão **Acessar** em "Dashboard Administrativo".

## 4. Visão geral da tela
- No topo, à direita: "Resumo de" seguido do mês e do ano atuais.
- Quatro cartões de indicadores.
- **Solicitações Pendentes**: tabela.
- **Estoque Baixo**: lista de produtos.

![Dashboard com cartões de indicadores, solicitações pendentes e estoque baixo](imagens/dashboard.png)

## 5. Campos e botões

### Cartões de indicadores

| Cartão | O que mostra | Link | Observações |
|---|---|---|---|
| Compras Registradas | Valor total das compras, em reais, e a variação em % | Ver compras | Verde se a variação é positiva ou zero, vermelho se é negativa |
| Entradas | Total de entradas e a variação em % | Ver entradas | Mesma regra de cores |
| Saídas | Total de saídas e a variação em % | Ver saídas | Mesma regra de cores |
| Alertas | Total de alertas e a quantidade de "novos" | Ver alertas | Esta área ainda não está disponível no sistema. O link "Ver alertas" leva a "Página não encontrada" |

> **Atenção:** o período do cálculo e a base da variação em % são definidos pelo sistema. O texto "Resumo de [mês]" indica o mês atual, e a variação deve ser comparada ao mês anterior. *(A confirmar.)*

### Solicitações Pendentes
Mostra um selo azul com "N pendentes" e uma tabela com as colunas:

| Coluna | O que mostra |
|---|---|
| Solicitação | Número da solicitação |
| Departamento | Departamento que pediu (ou "—") |
| Status | Situação da solicitação |
| Emissão | Data no formato dd/mm/aaaa |

Aparecem no máximo as 10 primeiras pendentes. A tabela não tem links nem páginas. Para trabalhar uma solicitação, use [Solicitações de Material](Paginas/Solicitacoes-de-Material).

### Estoque Baixo
- Lista os produtos com status **Baixo**, 5 por página, com "Página X de Y" e botões para trocar de página.
- Cada linha mostra o nome do produto, "quantidade atual / máximo" e uma barra de progresso:
  - menos de 25%: vermelha.
  - de 25% a menos de 50%: laranja.
  - 50% ou mais: verde.
- O link **Ver mais** abre [Posicionamento de Estoque](Paginas/Posicionamento-de-Estoque).
- Sem produtos nessa situação: "Nenhum item com estoque baixo."

## 6. Passo a passo das ações principais
**Ver os números do mês**
1. Abra o Dashboard.
2. Leia os quatro cartões. Aguarde o carregamento, pois os cartões aparecem como retângulos cinzas enquanto os dados chegam.

**Descobrir o que está com estoque baixo**
1. Veja o bloco **Estoque Baixo**.
2. Use os botões de página para ver mais produtos.
3. Clique em **Ver mais** para abrir o [Posicionamento de Estoque](Paginas/Posicionamento-de-Estoque).

## 7. Mensagens e erros comuns
- **Tabela de pendentes com "Sem resultados."**: não há solicitações pendentes.
- **"Nenhum item com estoque baixo."**: nenhum produto está com status Baixo.
- **Você voltou para o Início**: seu perfil não tem permissão para o Dashboard.

## 8. Dicas
> **Dica:** o contador "N pendentes" mostra no máximo 10. Para ver o total real, abra [Solicitações de Material](Paginas/Solicitacoes-de-Material) e filtre pelo status **Pendente**.

## 9. Veja também
- [Posicionamento de Estoque](Paginas/Posicionamento-de-Estoque)
- [Solicitações de Material](Paginas/Solicitacoes-de-Material)
- [Compras](Paginas/Compras)
- [Entradas de Estoque](Paginas/Entradas-de-Estoque)
- [Saídas de Estoque](Paginas/Saidas-de-Estoque)
