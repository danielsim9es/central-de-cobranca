# 9. Atualização das bases

[Início](../../README.md) · [Manual](README.md)

O sistema lê as planilhas que a empresa já usa. Só o Administrador importa dados, e **nada é gravado antes da simulação**.

## Atualizar Bases

![Atualizar Bases](../../imagens/20-atualizar-bases.png)

É o caminho do dia a dia.

| Quadro | O que atualiza |
|---|---|
| **Base de recebimentos** | Aportes, percentuais e valores recebidos |
| **Controle financeiro** | Previsões, histórico de cobrança, fundo perdido, judicial e fluxo de caixa |

1. Envie a versão nova da planilha.
2. Leia a simulação: aportes novos, valores alterados, recebimentos novos, previsões, erros e pontos para conferir.
3. Clique em **Aplicar atualização**. Um backup completo é feito antes.

### O que é preservado

- Só entra a diferença em relação ao que já existe, então nada é contado em dobro.
- Um pagamento registrado nunca é apagado.
- Percentuais, recebidos e previsões definidos à mão continuam valendo.
- Aportes que saíram da planilha são mantidos e listados. A opção **Substituir** permite removê-los.
- Aportes com recebimento lançado no sistema não são removidos.
- Se faltar uma parte grande da planilha, a remoção é recusada, para evitar perda por arquivo filtrado ou incompleto.

## Importação

![Importação](../../imagens/21-importacao.png)

Serve para arquivos com outro formato.

1. **Envie** o arquivo. São aceitos .xls, .xlsx e .csv.
2. **Escolha o tipo:** aportes e recebimentos, programação e previsões ou fluxo de caixa.
3. **Associe as colunas** da planilha aos campos do sistema. O sistema sugere a correspondência.
4. **Defina o tratamento** dos registros existentes: só adicionar, atualizar ou ignorar duplicados.
5. **Simule** e leia erros, divergências e avisos.
6. **Importe definitivamente.**

A aba **Importações anteriores** mostra data, arquivo, usuário, modo e resumo.

## Outras importações

| Planilha | Onde importar |
|---|---|
| Previsões semanais | [Histórico das Previsões](06-previsao-semanal.md#importar-a-planilha-de-previsões) |
| Vendas da operação sazonal | [Vendas estimadas](07-operacao-sazonal.md#vendas-estimadas) |
