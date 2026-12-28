# 2. Dashboard e carteira

[Início](../../README.md) · [Manual](README.md)

## Dashboard Executivo

![Dashboard Executivo](../../imagens/02-dashboard.png)

É a posição da carteira no dia. Clicar em um indicador abre a lista que forma aquele número.

| Indicador | O que soma |
|---|---|
| **Carteira nominal** | Todo o saldo em aberto, inclusive judicial e fundo perdido |
| **Saldo a cobrar** | O saldo da carteira normal, sem os projetos ainda em captação |
| **Em captação** | Projetos que ainda captam recursos. Ficam na carteira nominal, mas não na cobrança |
| **Total recebido** | Tudo o que já foi recebido |
| **Sem cobrança** | Saldo que ainda não foi cobrado |
| **Em cobrança** | Saldo de projetos com cobrança preparada, enviada, em negociação, com promessa ou programada |
| **Com previsão** e **Sem previsão** | Saldo com e sem data esperada de recebimento |
| **Previsão ponderada** | Saldo multiplicado pela probabilidade de cada projeto |
| **Confirmado** | Saldo com pagamento programado |
| **Em promessa** | Saldo com promessa ativa |
| **Condicionado** | Saldo que depende da liberação de outro projeto |
| **Judicial** e **Fundo perdido** | Saldo separado da cobrança comum |

Abaixo dos indicadores ficam:

- **Agenda:** cobranças de hoje, ações atrasadas, promessas vencidas e próximas ações.
- **Gráficos:** saldo por dias de atraso, previsão por prazo, projeção por cenário, risco, status e comissão por lei.
- **Rankings:** os 10 maiores saldos por proponente e por projeto, os proponentes prioritários e os maiores saldos sem previsão.
- **Análises:** frases calculadas a partir dos dados, como a concentração da carteira em poucos proponentes. O sistema não escreve suposições.

## Projetos

![Projetos](../../imagens/03-projetos.png)

A lista mostra comissão, recebido, saldo, prazo de recebimento, atraso, status, probabilidade, risco, prioridade e contatos de cada projeto.

**Filtrar.** Use os filtros rápidos, a situação do contato e, em **Mais filtros**, critérios como lei, status, responsável e período dos aportes.

**Contato / envio.** A coluna mostra o que já foi feito no sistema:

| Etiqueta | Significado |
|---|---|
| Cobrança enviada | Há envio registrado, ou o status já indica cobrança |
| Contatado | Há contato registrado, sem cobrança |
| Comentado | Há apenas comentário |
| Histórico | O registro veio da planilha |
| Sem contato | Nada foi registrado |

**Alterar vários projetos.** Marque as linhas e clique em **Alterar selecionados**. Só é possível mudar em lote status, faixa de previsão, prioridade, responsável e situação de execução. Valores financeiros nunca são alterados em lote.

**Criar um projeto.** Em **Novo projeto**, informe o nome e escolha ou cadastre o proponente. Depois, inclua os aportes na ficha.

## Ficha do projeto

![Ficha do projeto](../../imagens/04-ficha-projeto.png)

| Aba | Conteúdo |
|---|---|
| **Resumo** | Prazo, dados operacionais, prioridade, probabilidade, risco e todos os comentários em ordem |
| **Aportes e comissão** | Cada aporte, com lei, base, percentual, comissão, recebido e saldo |
| **Recebimentos** | Lançamentos, divisão entre os aportes e estornos |
| **Memória de cobrança** | Linha do tempo de contatos e respostas |
| **Promessas** | Compromissos de pagamento e situação de cada um |
| **Programação** | Atividades agendadas |
| **Judicial** | Processo, etapa e prazos, quando o projeto está no jurídico |
| **Documentos** | Cobranças geradas e comprovantes |
| **Histórico de alterações** | Classificações e auditoria |

### Ações

| Ação | O que faz |
|---|---|
| **Registrar contato** | Grava canal, tipo, resposta e resultado. Pode mudar o status e agendar a próxima ação. |
| **Recebimento** | Lança um pagamento. Veja o [capítulo 4](04-recebimentos-e-casos-especiais.md). |
| **Registrar promessa** | Grava valor e vencimento, e agenda a conferência. |
| **Programar atividade** | Cria um compromisso na agenda. |
| **Definir previsão** | Informa a data esperada do pagamento. |
| **Enviar para previsão semanal** | Leva o saldo, inteiro ou em parte, ao planejamento de caixa. |
| **Excluir projeto** | Pede confirmação e justificativa. É recusado enquanto houver recebimento ativo. |

### Prazo de recebimento

Escolha uma faixa, contada a partir de hoje, ou informe uma data exata. Com o passar dos dias, o projeto avança sozinho para os períodos mais curtos. Se houver promessa ativa, vale a data da promessa.

### Aportes e comissão

Ao incluir um aporte, informe data, lei, empresa, valor, retenção, base de cálculo e, se houver, o vencimento.

- O percentual vem da regra da lei. Um valor diferente exige justificativa.
- **Percentual e base da comissão** aplica uma mudança a todos os aportes do projeto.
- **Corrigir valor recebido** ajusta o recebido de um aporte, com justificativa. A correção pode ser estornada.

### Risco e probabilidade

A ficha mostra cada fator que forma o score de risco. O botão **Ajustar** define um valor manual, com justificativa, sem esconder o automático. **Voltar ao automático** desfaz o ajuste.

## Proponentes

![Proponentes](../../imagens/05-proponentes.png)

Soma os projetos de cada proponente e mostra saldo, prioridade, relacionamento, promessas e contatos.

![Ficha do proponente](../../imagens/14-ficha-proponente.png)

A ficha traz um resumo em texto, gerado somente com dados registrados, e as abas de projetos, memória, promessas, programação, recebimentos e documentos.

### Relacionamento

O nível parte do percentual das comissões vencidas que o proponente já pagou. As promessas vencidas baixam o nível. A classificação pode ser definida à mão.

### Unificar cadastros

Quando o mesmo proponente está cadastrado duas vezes, o administrador usa **Unificar com outro cadastro**. Projetos, contatos, promessas e documentos passam para o cadastro mantido. Projetos com o mesmo nome são reunidos. A operação exige justificativa e fica na auditoria.
