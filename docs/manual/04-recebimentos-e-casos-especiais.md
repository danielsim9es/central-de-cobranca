# 4. Recebimentos e casos especiais

[Início](../../README.md) · [Manual](README.md)

## Recebimentos

![Recebimentos](../../imagens/16-recebimentos.png)

### Lançar um pagamento

1. Clique em **Registrar recebimento** e escolha o projeto.
2. Informe valor, data, forma de pagamento e observação.
3. Anexe o comprovante, se houver.
4. Confirme.

O valor quita primeiro os aportes mais antigos. Também é possível direcioná-lo a um aporte específico.

### O que o sistema confere

| Situação | O que acontece |
|---|---|
| Data futura | É recusada. Use uma promessa ou uma programação |
| Mesmo valor, data e projeto | Pede confirmação de que não é duplicidade |
| Valor acima do saldo | Pede confirmação e justificativa, e o excedente vira crédito a conciliar |
| Valor menor que o saldo | O restante continua em aberto |

Depois do lançamento, o saldo, o status, a promessa e a previsão semanal do projeto são atualizados juntos.

### Estornar

O estorno exige um motivo. O saldo volta ao projeto e o lançamento original continua visível, marcado como estornado.

### Valores vindos da planilha

A planilha de recebimentos informa o total recebido por aporte, sem a data do pagamento. Esses valores aparecem como **Importação (sem data)** e não entram no gráfico mensal.

## Fundo Perdido

![Fundo Perdido](../../imagens/17-fundo-perdido.png)

Reúne valores com pouca ou nenhuma chance de recuperação. Eles **continuam na carteira nominal**.

| Tipo | Efeito na previsão |
|---|---|
| **Potencial** | Entra com probabilidade crítica |
| **Definitivo** | Sai da previsão |

**Classificar.** Use **Classificar projeto** e informe tipo, motivo e possibilidade de recuperação. Escolher *Fundo perdido* no status do projeto também classifica, sempre como potencial.

**Candidatos para análise.** A aba lista saldos vencidos há mais de 365 dias e sem previsão. É uma sugestão: nada é classificado sozinho.

**Retirar.** Use **Reclassificar** ou escolha outro status na ficha. Um contato ou uma atividade não tira o projeto daqui, para evitar mudanças sem querer.

## Judicial

![Judicial](../../imagens/18-judicial.png)

Acompanha os projetos encaminhados ao jurídico.

| Campo | Uso |
|---|---|
| Processo, tribunal e advogado | Identificação |
| Etapa | Situação atual |
| Encaminhamento, atualização e prazo | Datas de controle. Um prazo próximo torna a prioridade crítica |
| Chance de recuperação | Se ficar em branco, vale o padrão da etapa |
| Valor atualizado e custos | Informativos, sem mudar o saldo original |
| Próxima ação e comentários | Acompanhamento |

As etapas são: análise jurídica, aguardando documentação, ajuizamento, processo em andamento, aguardando decisão, execução, acordo, aguardando pagamento, recebido, encerrado e sem perspectiva.

Valores judiciais **nunca contam como caixa garantido** e são zerados no cenário pessimista.

Colocar ou tirar projetos de Fundo Perdido e Judicial exige perfil Financeiro ou Administrador, em qualquer tela.
