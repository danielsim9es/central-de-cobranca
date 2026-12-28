# 7. Operação sazonal

[Início](../../README.md) · [Manual](README.md)

Controla uma campanha de fim de ano com **antecipação de comissão**: a venda é estimada, parte da comissão é adiantada e o recebimento é baixado depois. O módulo usa a mesma base financeira do sistema, sem contas nem lançamentos paralelos.

## Painel executivo

![Painel executivo](../../imagens/32-sazonal-painel.png)

Mostra aportes, comissões estimadas, recebido, pendente, próximos 30 dias, atrasados, receitas e despesas da operação, resultado realizado e projetado, saldo bancário e divergências. Os gráficos detalham por venda, mês, proponente, empresa, lei e categoria.

## Vendas estimadas

![Vendas estimadas](../../imagens/33-sazonal-vendas.png)

Cada venda recebe um código e guarda produtor, projeto, empresa incentivadora, lei, aporte, percentuais e data estimada.

**Regra do valor.** Cada linha mantém a sua:

| Regra | Cálculo |
|---|---|
| Combinado | Aporte × percentual combinado |
| Adiantado | Aporte × percentual adiantado |
| Manual | Valor informado, sem fórmula |

| Situação | Quando ocorre |
|---|---|
| Prevista | Aguarda a data |
| Sem data estimada | Fica fora das semanas |
| Vencida | A data passou sem recebimento |
| Parcialmente recebida | Parte entrou |
| Recebida integralmente | O valor fechou |
| Recebida acima do previsto | Entrou mais do que o estimado, com justificativa |
| Encerrada com diferença | Foi aceito um valor menor, com justificativa |
| Cancelada | Saiu dos totais, mas continua registrada |

**Editar.** Clique na linha ou em **Editar**. A alteração guarda o valor anterior, o novo e a justificativa.

**Importar.** O sistema lê a tabela de vendas da planilha, confere os totais, mostra a fórmula de cada linha e lista o que vai mudar. Vendas com recebimento ficam protegidas, e linhas retiradas da planilha são canceladas.

### Efeito na previsão semanal

Cada venda entra uma única vez, como receita condicional em linha própria. Ela não altera o saldo bancário nem o saldo sem condicionais.

## Recebimentos e baixas

![Recebimentos e baixas](../../imagens/34-sazonal-baixas.png)

A baixa é feita na venda, com duas opções:

| Opção | Quando usar |
|---|---|
| **Novo recebimento** | O dinheiro ainda não foi lançado. Entra na conta escolhida e no caixa |
| **Vincular a lançamento existente** | O dinheiro já está no financeiro. Reduz o saldo da venda sem contar de novo |

O sistema confere:

- valor igual em data próxima, para evitar duplicidade;
- conta de outra empresa;
- valor acima do previsto, que exige justificativa;
- data futura, que é recusada;
- vínculo repetido, que é bloqueado.

Cada movimento tem código próprio, pode ser marcado como **conciliado** com o extrato e pode ser estornado com justificativa.

## Receitas

![Receitas da operação](../../imagens/35-sazonal-receitas.png)

Registra receitas adicionais da campanha. **Trazer lançamento existente** inclui na operação algo que já estava no financeiro, sem duplicar.

## Despesas

![Despesas da operação](../../imagens/36-sazonal-despesas.png)

Registra os gastos da campanha por empresa, categoria e centro de custo. O pagamento confirmado sai da conta escolhida.

## Contas e saldos

![Contas e saldos](../../imagens/37-sazonal-contas.png)

```
saldo atual = saldo informado + entradas realizadas − saídas realizadas
```

Contam apenas os movimentos posteriores à data do saldo informado. Previsões não mudam o saldo. O extrato de cada conta mostra a origem de cada valor.

## Histórico

![Histórico da operação](../../imagens/38-sazonal-historico.png)

Lista toda inclusão, alteração, baixa, estorno, cancelamento, importação e exportação, com valores anteriores e novos.

## Relatórios e exportações

![Relatórios da operação](../../imagens/39-sazonal-relatorios.png)

São 10 relatórios em Excel e PDF: vendas estimadas, comissões previstas, recebimentos realizados, recebimentos pendentes, baixas parciais, receitas adicionais, despesas, resultado, movimentações bancárias e histórico de alterações. O cabeçalho traz empresa, período, emissão, filtros e totais.

## Administração

![Administração da operação](../../imagens/40-sazonal-administracao.png)

Disponível para o administrador:

- escolher em qual cenário as vendas entram, ou deixá-las fora da previsão;
- definir com quantos dias de antecedência alertar;
- restringir, por usuário, as empresas e as ações permitidas.

## Filtros

Todas as telas aceitam filtros combinados. Quando há filtro ativo, aparece o aviso **Recorte filtrado**, e totais, gráficos e exportações seguem a seleção.
