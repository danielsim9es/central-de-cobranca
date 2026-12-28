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

## Recebimentos

- O pagamento quita primeiro os aportes mais antigos.
- Data futura é recusada: o que ainda não entrou é previsão ou promessa.
- Um valor repetido na mesma data ou acima do saldo só é aceito com confirmação. Acima do saldo, também exige justificativa.
- O estorno devolve o saldo e mantém o registro original.

## Previsão e probabilidade

- Cada projeto recebe uma faixa de prazo e uma probabilidade, conforme sua situação: pagamento programado, promessa ativa, negociação, previsão informada ou sem retorno.
- `valor ponderado = saldo em aberto × probabilidade`
- Valores em processo judicial nunca contam como caixa garantido e são zerados no cenário pessimista.
- Fundo perdido continua na carteira nominal; o definitivo sai da previsão.

## Score de risco

O score vai de 0 a 100 e é a soma de fatores mostrados na tela: atraso, valor, falta de resposta, promessas descumpridas, falta de previsão, dependência de outro projeto, classificação e perfil de pagamento do proponente. Um score manual exige justificativa e pode voltar ao automático.

## Previsão semanal

```
saldo projetado = saldo inicial + recebimentos previstos − pagamentos previstos
```

- O que foi pago ou recebido até a data do saldo bancário já está nele. O que ocorreu depois é ajustado uma única vez.
- Receitas de projetos em cobrança são **condicionais** e aparecem separadas, com um saldo que as desconsidera.
- Não é possível enviar à previsão mais do que o saldo em aberto do projeto.
- Despesas sem data ficam fora das semanas e são mostradas à parte.
- De um empréstimo entram as parcelas, nunca o saldo devedor inteiro.

## Princípios

1. Previsão não é recebimento, e promessa não é confirmação.
2. Dado ausente é sinalizado, não inventado.
3. O dado original é preservado, e toda alteração financeira é auditada.
4. Todo indicador abre a composição que explica o seu valor.
