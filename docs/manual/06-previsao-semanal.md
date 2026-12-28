# 6. Previsão Financeira Semanal

[Início](../../README.md) · [Manual](README.md)

O módulo responde a uma pergunta: **o dinheiro em banco cobre as próximas semanas?** Ele junta saldos bancários, receitas, despesas, empréstimos e projetos em cobrança. O acesso é dos perfis Administrador e Financeiro.

```
saldo projetado = saldo inicial + recebimentos previstos − pagamentos previstos
```

## Rotina da semana

1. Atualize os saldos bancários.
2. Confira as despesas e registre os pagamentos feitos.
3. Envie para a previsão os projetos com chance de receber.
4. Analise o Panorama e os cenários.
5. Gere o relatório semanal.
6. Feche a semana.
7. Compartilhe com a diretoria.

## Panorama Financeiro

![Panorama Financeiro](../../imagens/09-previsao-semanal.png)

**Indicadores.** Saldo bancário atual, receitas de projetos, outras receitas, receitas confirmadas, total de entradas, despesas da semana, despesas em aberto, pagamentos programados, resultado da semana e saldo final projetado. Há também a projeção para 30, 60 e 90 dias. Clicar em um valor abre os lançamentos que o formam.

**Consolidado semanal.** Uma coluna por semana, do saldo inicial ao final. A última linha mostra o **saldo sem receitas condicionais**, isto é, o que acontece se nenhum projeto pagar.

**Análise gerencial.** O sistema aponta:

- semanas com saldo negativo e a semana de maior pressão;
- dependência de receitas condicionais;
- concentração de despesas por categoria ou por dia;
- previsões e despesas vencidas;
- compromissos sem data;
- saldos bancários desatualizados;
- variação em relação ao último fechamento.

**Gráficos.** Saldo projetado, entradas e saídas, resultado, receitas condicionais, composição de receitas e despesas, saldo por empresa e por banco, cenários e previsto × realizado. Cada um pode ser baixado como imagem ou dados.

**Filtros.** Cenário, empresa, tipo, categoria, número de semanas (até 26) e outros em *Mais filtros*. Uma combinação usada com frequência pode ser guardada em *Visualizações*.

## Receitas de Projetos

![Receitas de Projetos](../../imagens/24-receitas-projetos.png)

Mostra os valores de projetos em cobrança levados à previsão. São sempre **receitas condicionais**: não são dinheiro recebido, e o envio não muda o saldo do projeto.

**Enviar um projeto**

1. Clique em **Enviar projeto para a previsão**. A mesma ação existe na ficha do projeto e na Central de Cobrança.
2. Escolha o saldo integral, uma parte ou um valor manual.
3. Informe data estimada, cenário, probabilidade e empresa que recebe.
4. Se quiser, divida em parcelas.

O sistema não aceita enviar mais do que o saldo ainda não previsto.

| Status | Significado |
|---|---|
| Ativa | Aguarda o recebimento |
| Parcialmente cumprida | Parte já entrou |
| Cumprida | O valor foi recebido |
| Retirada | Saiu da previsão, com o motivo registrado |
| Não cumprida | A data passou sem pagamento |
| Sem saldo em aberto | O projeto não tem mais valor pendente |

É possível reprogramar, mudar o valor, retirar e enviar de novo. O valor e a data originais são preservados.

## Outras Receitas

![Outras Receitas](../../imagens/25-outras-receitas.png)

Registra o que não vem de projetos: serviços, reembolsos e receitas eventuais. Aceita parcelas e recorrência semanal, mensal, trimestral, anual ou a cada número de dias.

Os status são estimada, prevista, confirmada, parcialmente recebida, recebida, cancelada e suspensa. Uma receita sem data não entra nas semanas.

## Despesas e Pagamentos

![Despesas e Pagamentos](../../imagens/26-despesas.png)

| Ação | Efeito |
|---|---|
| **Nova despesa** | Cadastra vencimento, fornecedor, categoria, empresa, centro de custo, parcelas e recorrência |
| **Registrar pagamento** | Baixa o valor total ou parcial |
| **Editar / reprogramar** | Muda a data ou o valor e guarda os originais |
| **Gerar mais ocorrências** | Estende uma recorrência sem repetir datas |
| **Estornar pagamento** | Devolve a despesa à previsão, com justificativa |
| **Cancelar despesa** | Retira da previsão e mantém o registro |

Uma despesa vencida sem pagamento aparece na semana atual, marcada, até ser paga, reprogramada ou cancelada.

## Despesas em Aberto

![Despesas em Aberto](../../imagens/27-despesas-em-aberto.png)

Guarda compromissos sem data definida. Sem data, eles ficam fora das semanas. Com **data estimada**, entram na semana correspondente, conforme a configuração. **Programar data de pagamento** transforma o compromisso em despesa programada.

## Saldos Bancários

![Saldos Bancários](../../imagens/10-saldos.png)

**Atualizar saldos bancários** recebe o saldo de todas as contas em uma data de referência. Uma conta em branco mantém o último saldo. Cada atualização é um registro novo, com variação, data e responsável.

Para cada conta existem três valores: **disponível**, **bloqueado** e **reserva**. A projeção parte do disponível. Somar a reserva é opcional.

O **Cadastro de contas** guarda banco, nome, empresa, agência, conta e tipo.

> O que foi pago ou recebido até a data de referência já está no saldo informado. O que ocorreu depois é ajustado uma única vez.

## Empréstimos e Compromissos

![Empréstimos](../../imagens/28-emprestimos.png)

Cadastre instituição, valor contratado, saldo devedor, parcela, vencimento e quantidade de parcelas. **Projetar parcelas futuras** cria as despesas correspondentes, sem duplicar as existentes.

Só as parcelas entram nas semanas. O saldo devedor é informativo.

## Cenários Financeiros

![Cenários](../../imagens/11-cenarios.png)

| Cenário | Conteúdo |
|---|---|
| **1. Base** | Somente os dados oficiais |
| **2. Alternativo** | Base, lançamentos marcados como alternativos e simulações |
| **3. Otimista** | Base, recebimentos adicionais e, se escolhido, o alternativo |

Nos cenários 2 e 3 é possível incluir, alterar ou excluir lançamentos e ponderar as receitas condicionais pela probabilidade. **As simulações nunca alteram os dados oficiais.**

## Relatórios Semanais

![Relatórios Semanais](../../imagens/29-relatorios-semanais.png)

- **Gerar relatório semanal:** cria um PDF executivo ou um Excel com o cenário e os filtros escolhidos.
- **Fechamentos semanais:** guardam uma fotografia da previsão. O relatório de um fechamento pode ser emitido de novo com os mesmos números.
- **Previsto × realizado:** compara o que era esperado com o que entrou e saiu, pela data original.

![Relatório semanal em PDF](../../imagens/45-relatorio-semanal.png)

## Compartilhamento com a Diretoria

![Compartilhamentos](../../imagens/30-compartilhamentos.png)

### Criar um link

1. Clique em **Compartilhar com a diretoria**.
2. Escolha o tipo:
   - **Relatório fechado:** congela os números do momento.
   - **Painel atualizado:** mostra sempre a posição mais recente.
3. Defina cenário, empresas, semanas e validade.
4. Se quiser, crie uma senha e envie-a por outro canal.
5. Marque as seções e os detalhes que podem aparecer.
6. Copie o link ou abra a mensagem pronta no WhatsApp ou no e-mail. O envio só acontece quando você confirmar.

| Grupo | Itens que podem ser ligados |
|---|---|
| **Seções** | Saldos por conta, receitas, despesas, empréstimos, cenários, análises e operação sazonal |
| **Detalhes** | Nome do projeto, nome do proponente, fornecedores e centros de custo |
| **Downloads** | PDF e Excel |

Comentários internos, observações, responsáveis e documentos de identificação **nunca aparecem**. Os totais continuam completos mesmo com os detalhes ocultos.

### O que a diretoria vê

![Página da diretoria](../../imagens/13-diretoria.png)

A página abre em computador e celular, sem login. Todo indicador abre a composição que fecha exatamente com o valor mostrado.

### Controlar os links

A lista mostra status, validade, último acesso e número de acessos. Para cada link é possível copiar, ver como o diretor, mudar a validade, gerar nova versão com os dados atuais ou **revogar**, com efeito imediato.

## Histórico das Previsões

![Histórico das Previsões](../../imagens/31-historico-previsoes.png)

Registra envio, reprogramação, ajuste, retirada, pagamento, saldo, cenário, relatório e link, com usuário, data e motivo.

### Importar a planilha de previsões

1. Clique em **Importar planilha de previsões** e escolha o arquivo.
2. Confira os totais, as fórmulas com erro e as abas que não entram.
3. Leia o quadro **O que muda na base**.
4. Clique em **Importar**.

A base passa a espelhar a planilha:

- Linhas novas entram, e valores, datas e categorias alterados são atualizados com histórico.
- O que saiu da planilha é cancelado, sem ser apagado, e volta se reaparecer.
- Lançamentos com pagamento ou recebimento registrado não são alterados.
- O que foi criado no próprio sistema não é afetado.
- Enviar a mesma planilha de novo não duplica nada.
