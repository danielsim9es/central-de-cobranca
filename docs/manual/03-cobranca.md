# 3. Cobrança

[Início](../../README.md) · [Manual](README.md)

O sistema prepara e registra a cobrança. **Quem envia é a pessoa:** nenhuma mensagem sai sozinha.

## Central de Cobrança

![Central de Cobrança](../../imagens/06-central-cobranca.png)

A fila lista os proponentes com saldo, por prioridade e depois por valor. Os filtros são: todos com saldo, com valor vencido, sem contato recente, saldo em mais de um projeto, com promessa ativa, com promessa vencida, com previsão, sem previsão e prioridade crítica ou alta.

### Preparar a cobrança de um proponente

![Cobrança consolidada](../../imagens/15-construtor-cobranca.png)

1. **Escolha os projetos.** Os que têm saldo já vêm marcados. Judicial e fundo perdido ficam de fora e são listados à parte.
2. **Defina as opções:**

   | Opção | Efeito |
   |---|---|
   | Detalhar aportes | Mostra cada aporte abaixo do projeto |
   | Ocultar percentual e comissão | Exibe apenas o valor pendente |
   | Ocultar pagamentos recebidos | Retira a coluna de recebidos |
   | Incluir observações dos projetos | Acrescenta as observações |
   | Incluir projetos já pagos | Mostra também os quitados |
   | Incluir judicial / fundo perdido | Acrescenta esses casos à cobrança |

3. **Revise o texto.** Ele pode ser editado só para este documento ou retirado. O padrão fica em Configurações.
4. **Confira a prévia.** Os valores são recalculados a cada mudança. **Visualizar PDF** abre o documento sem gravá-lo.
5. **Gere o arquivo.** O PDF e o Excel usam os mesmos valores e opções e ficam guardados no histórico.
6. **Registre o envio.** Depois de enviar, informe canal, data, tipo e em quantos dias quer verificar o retorno.

O registro do envio grava o contato em cada projeto, muda o status para *Cobrança enviada* e agenda o retorno.

### O documento em PDF

![Documento em PDF](../../imagens/43-documento-pdf.png)

### O documento em Excel

![Documento em Excel](../../imagens/44-documento-excel.png)

| Aba | Conteúdo |
|---|---|
| **Cobrança** | O documento pronto para imprimir, com os aportes agrupados |
| **Projetos** | Uma linha por projeto, com filtros e total |
| **Aportes** | Uma linha por aporte, boa para tabela dinâmica. Só existe com *Detalhar aportes* |
| **Informações** | Emissão, autor, versão dos dados, totais e opções usadas |

Uma coluna ocultada no documento não aparece em nenhuma aba.

### Cobrança em lote

1. Marque os proponentes na fila e clique em **Gerar em lote**.
2. Escolha PDF, Excel ou os dois e defina as opções.
3. O sistema gera um documento por proponente, reúne tudo em um arquivo ZIP e inclui um relatório de controle.

Proponentes sem projeto elegível são listados como não gerados, com o motivo. O envio de cada documento é registrado depois, em **Cobranças geradas**.

### Cobranças geradas

A aba guarda todos os documentos, com formato, valor, autor e situação do envio. É possível baixar de novo e registrar envios pendentes.

## Registrar um contato

| Campo | Opções |
|---|---|
| **Canal** | E-mail, WhatsApp, telefone, reunião, carta ou outros |
| **Tipo** | Cobrança inicial, reforço, negociação, promessa, confirmação, contestação, solicitação de documentos, encaminhamento jurídico, registro histórico ou retorno do proponente |
| **Resposta e resultado** | O que foi dito e o que ficou combinado |
| **Novo status** | Atualiza o projeto junto com o contato |
| **Próxima ação** | Data e descrição, com a opção de criar a atividade na agenda |

Um contato pode valer para vários projetos do mesmo proponente. Os horários seguem o fuso de Brasília.

## Status de cobrança

| Status | Quando usar |
|---|---|
| Não cobrado | Ainda não houve cobrança |
| Em captação | O projeto ainda capta recursos |
| Cobrança preparada | O documento foi gerado |
| Cobrança enviada | O envio foi registrado |
| Aguardando retorno | A resposta é esperada |
| Em negociação | Há conversa sobre valor ou prazo |
| Promessa de pagamento | O proponente se comprometeu com uma data |
| Pagamento programado | O pagamento foi confirmado para uma data |
| Pago parcialmente e Pago | Resultado dos recebimentos lançados |
| Sem previsão | Não há data possível no momento |
| Fundo perdido e Judicial | Classificam o projeto e exigem perfil financeiro |
| Suspenso | A cobrança está parada |

## Promessas

A promessa guarda valor, vencimento e parcelas. Ela **não reduz o saldo**: só o recebimento lançado reduz.

- Ao registrar, o sistema agenda a conferência no dia do vencimento.
- Quando o pagamento entra, a promessa passa a *cumprida* ou *parcial* automaticamente.
- Vencida sem pagamento, ela gera alerta, aumenta o risco e baixa a probabilidade.
- Também é possível marcá-la como descumprida, renegociada ou cancelada.
- Uma promessa feita para todos os projetos do proponente vale para cada um deles.

## Programação

![Programação](../../imagens/07-programacao.png)

O calendário reúne cobranças, retornos, promessas e demais compromissos. As visões são mês, semana, dia, agenda, próximos 7, 15 e 30 dias e atrasadas. É possível mostrar também as previsões de recebimento.

| Ação | Efeito |
|---|---|
| **Nova atividade** | Cria um compromisso com tipo, data, responsável e prioridade |
| **Concluir** | Registra o contato na memória e permite programar o próximo passo |
| **Reagendar** | Cria a nova data e mantém a anterior no histórico, com o motivo |
| **Cancelar** | Retira da agenda e preserva o registro |

Os tipos são cobrança, reforço, ligação, e-mail, WhatsApp, reunião, retorno, promessa, confirmação, jurídico e revisão.
