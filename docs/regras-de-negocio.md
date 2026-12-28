# Regras de negócio

[Voltar ao início](../README.md)

Os percentuais e limites usados pela empresa não são divulgados. Esta página descreve a lógica.

## Comissão

```
base     = aporte × (1 − retenção)
comissão = base × percentual
saldo    = comissão − recebido
```

- O percentual padrão depende da lei de incentivo e do artigo, e pode ser alterado nas configurações.
- A base pode ser o captado líquido, o captado bruto, o contratado, o liberado ou um valor manual. Se a base escolhida não foi informada, o resultado é zero: o sistema não estima.
- Um percentual manual exige justificativa e não é substituído por importações.

### Ordem para definir o percentual

1. Percentual manual do aporte.
2. Percentual que veio da planilha.
3. Regra da lei com o artigo.
4. Regra geral da lei.
5. Percentual padrão.

### Exemplo com números inventados

Um aporte de 1.000,00 com retenção de um quinto tem base de 800,00. Se o percentual fosse de um décimo, a comissão seria 80,00. Após um pagamento de 30,00, o saldo seria 50,00.

## Vencimento e aging

- O vencimento é a data do aporte mais o prazo configurado, salvo quando informado à mão. O vencimento calculado é marcado como estimado.
- O atraso é contado pelo vencimento mais antigo que ainda tem saldo.
- As faixas são: a vencer, 1 a 30, 31 a 60, 61 a 90, 91 a 180 e acima de 180 dias.

## Recebimentos

- O pagamento quita primeiro os aportes mais antigos.
- Data futura é recusada: o que ainda não entrou é previsão ou promessa.
- Um valor repetido na mesma data ou acima do saldo só é aceito com confirmação. Acima do saldo, também exige justificativa.
- O estorno devolve o saldo e mantém o registro original.

## Saldos da carteira

| Situação | Carteira nominal | Saldo a cobrar | Previsão |
|---|:---:|:---:|:---:|
| Normal | Sim | Sim | Sim |
| Em captação | Sim | Não | Conforme a data informada |
| Judicial | Sim | Não | Separada, sem garantia |
| Fundo perdido potencial | Sim | Não | Probabilidade crítica |
| Fundo perdido definitivo | Sim | Não | Não |

Saldos negativos não abatem a carteira. Eles aparecem como crédito a conciliar.

## Promessas

- Uma promessa não reduz o saldo.
- Vencida sem pagamento, passa a contar no risco e nos alertas.
- O histórico de promessas pesa no perfil de pagamento do proponente.

## Previsão e probabilidade

- Cada projeto recebe uma faixa de prazo e uma probabilidade, conforme sua situação: pagamento programado, promessa ativa, negociação, previsão informada ou sem retorno.
- A probabilidade segue esta ordem: valor manual, fundo perdido, pagamento programado, promessa ativa, negociação, promessa vencida, previsão informada, falta de retorno e sem estimativa.
- `valor ponderado = saldo em aberto × probabilidade`
- Valores em processo judicial nunca contam como caixa garantido e são zerados no cenário pessimista.
- Fundo perdido continua na carteira nominal; o definitivo sai da previsão.

## Score de risco

O score vai de 0 a 100 e é a soma de fatores mostrados na tela: atraso, valor, falta de resposta, promessas descumpridas, falta de previsão, dependência de outro projeto, classificação e perfil de pagamento do proponente. Um score manual exige justificativa e pode voltar ao automático.

| Fator | Pontos |
|---|---|
| Atraso | De 4 a 30, em cinco degraus: mais de 0, 30, 90, 180 e 365 dias |
| Valor elevado | 5 ou 10 |
| Sem contato registrado | 10, ou de 4 a 8 conforme o tempo |
| Falta de resposta | 10 |
| Promessas descumpridas | 8 por promessa, até 16 |
| Sem previsão | 10 |
| Dependência de outro projeto | 6 |
| Judicial | 15 |
| Fundo perdido | 20 se potencial, 30 se definitivo |
| Perfil de pagamento | De −15 a +18 |

| Nível | Score |
|---|---|
| Baixo | Até 20 |
| Atenção | 21 a 40 |
| Médio | 41 a 60 |
| Alto | 61 a 80 |
| Crítico | Acima de 80 |

## Prioridade da cobrança

| Prioridade | Quando ocorre |
|---|---|
| **Crítica** | Promessa vencida, atraso acima de 90 dias, valor elevado vencido, risco crítico ou prazo judicial próximo |
| **Alta** | Saldo vencido, ação atrasada ou cobrança marcada para hoje |
| **Média** | Aguardando retorno, em negociação ou com contato próximo |
| **Baixa** | Demais casos |

A prioridade também pode ser definida à mão.

## Previsão semanal

```
saldo projetado = saldo inicial + recebimentos previstos − pagamentos previstos
```

- O que foi pago ou recebido até a data do saldo bancário já está nele. O que ocorreu depois é ajustado uma única vez.
- Receitas de projetos em cobrança são **condicionais** e aparecem separadas, com um saldo que as desconsidera.
- Não é possível enviar à previsão mais do que o saldo em aberto do projeto.
- Despesas sem data ficam fora das semanas e são mostradas à parte.
- De um empréstimo entram as parcelas, nunca o saldo devedor inteiro.

## Operação sazonal

- Cada venda mantém a própria regra de valor, que nunca é padronizada pelas demais.
- Uma venda tem uma única previsão correspondente no financeiro.
- Um movimento entra no caixa uma vez. Se o dinheiro já estava lançado, ele é apenas vinculado.
- Receber acima do previsto, ou encerrar abaixo dele, exige justificativa.
- Conta e lançamento devem ser da mesma empresa.

## Importações

- Sempre há simulação antes da gravação.
- Percentual, recebido e previsão manuais prevalecem sobre a planilha de aportes.
- Na planilha de previsões, a planilha prevalece, exceto em lançamentos com pagamento ou recebimento.
- Linhas retiradas são sinalizadas ou canceladas, e o histórico é mantido.
- Reenviar o mesmo arquivo não duplica registros.

## Princípios

1. Previsão não é recebimento, e promessa não é confirmação.
2. Dado ausente é sinalizado, não inventado.
3. O dado original é preservado, e toda alteração financeira é auditada.
4. Todo indicador abre a composição que explica o seu valor.
