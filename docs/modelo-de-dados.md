# Modelo de dados

[Voltar ao início](../README.md)

Visão simplificada das entidades principais. Nenhum registro real aparece aqui.

## Carteira e cobrança

```mermaid
erDiagram
  PROPONENTE ||--o{ PROJETO : possui
  PROJETO ||--o{ APORTE : recebe
  EMPRESA ||--o{ APORTE : realiza
  PROJETO ||--o{ LANCAMENTO : registra
  LANCAMENTO ||--|{ ALOCACAO : divide
  APORTE ||--o{ ALOCACAO : quita
  PROPONENTE ||--o{ INTERACAO : historico
  PROPONENTE ||--o{ PROMESSA : assume
  PROPONENTE ||--o{ AGENDA : programa
  PROJETO ||--o| JUDICIAL : processo
  PROJETO ||--o{ CLASSIFICACAO : muda
```

| Entidade | Papel |
|---|---|
| **Proponente** | Quem responde pelo projeto e paga a comissão |
| **Projeto** | Unidade de cobrança, com status, previsão, risco e classificação |
| **Aporte** | Valor investido por uma empresa, com lei, percentual e base de cálculo |
| **Lançamento** e **alocação** | Um pagamento e a divisão dele entre os aportes |
| **Interação** | Memória de contatos e respostas |
| **Promessa** | Compromisso de pagamento, que não reduz o saldo |

## Previsão financeira

```mermaid
erDiagram
  CONTA ||--o{ SALDO : historico
  CONTA ||--o{ RECEITA : recebe
  CONTA ||--o{ DESPESA : paga
  EMPRESTIMO ||--o{ DESPESA : gera_parcelas
  PROJETO ||--o{ PREVISAO_PROJETO : envia
  COMPARTILHAMENTO ||--o{ ACESSO : registra
```

| Entidade | Papel |
|---|---|
| **Saldo** | Cada atualização é um registro novo; nada é sobrescrito |
| **Receita** e **despesa** | Guardam o valor e a data originais, além dos atuais |
| **Previsão de projeto** | Parte do saldo de um projeto enviada para uma data |
| **Cenário** | Simulações aplicadas sobre uma cópia dos dados |
| **Fechamento** | Fotografia da semana, usada no comparativo entre previsto e realizado |
| **Compartilhamento** | Link da diretoria, com validade, senha e registro de acessos |

## Apoio

Usuários, sessões, auditoria, documentos, importações e configurações completam o modelo. A auditoria guarda quem alterou, quando, o valor anterior, o novo e a justificativa.

## Operação sazonal

```mermaid
erDiagram
  VENDA ||--|| RECEITA : prevista_em
  VENDA ||--o{ MOVIMENTO : baixada_por
  RECEITA ||--o{ MOVIMENTO : baixada_por
  DESPESA ||--o{ MOVIMENTO : paga_por
  CONTA ||--o{ MOVIMENTO : entra_ou_sai
```

A venda gera uma única receita prevista no financeiro. As receitas, despesas e contas são as mesmas da previsão semanal.

## Convenções

| Regra | Aplicação |
|---|---|
| Dinheiro | Inteiro em centavos, em campos terminados em `_cents` |
| Percentual da operação sazonal | Inteiro em pontos-base, em campos terminados em `_bp` |
| Data | Texto `AAAA-MM-DD` |
| Instante | Texto ISO 8601 em UTC, mostrado no horário de Brasília |
| Autoria | `criado_em`, `criado_por` e `atualizado_em` |
| Nome normalizado | `nome_norm`, sem acentos e em maiúsculas, para evitar cadastro repetido |
| Exclusão financeira | Substituída por estorno, cancelamento ou retirada |

## Dicionário de dados

Os campos de autoria foram omitidos. Nas tabelas da operação sazonal, o nome publicado é genérico.

### Cadastros e carteira

**`proponentes`**: responsáveis pelos projetos.

| Campo | Conteúdo |
|---|---|
| `nome`, `nome_norm` | Nome e nome normalizado, único |
| `cnpj`, `email`, `telefone`, `contatos`, `endereco` | Dados cadastrais |
| `responsavel` | Quem cuida da cobrança |
| `relacionamento_manual` | Avaliação informada à mão |
| `obs`, `origem` | Observações e origem do cadastro |

**`empresas`**: incentivadoras. Campos `nome`, `nome_norm`, `grupo` e `cnpj`.

**`projetos`**: unidade de cobrança.

| Campo | Conteúdo |
|---|---|
| `proponente_id` | Proponente do projeto |
| `nome`, `numero`, `responsavel` | Identificação |
| `situacao_execucao`, `data_execucao` | Andamento do projeto |
| `valor_contratado_cents` | Valor do contrato |
| `status_cobranca`, `classificacao` | Situação da cobrança e tipo de carteira |
| `risco_manual`, `risco_just` | Score manual e justificativa |
| `prob_classe_manual`, `prob_pct_manual`, `prob_just` | Probabilidade manual e justificativa |
| `previsao_data`, `previsao_faixa`, `previsao_origem` | Previsão de recebimento |
| `prioridade_manual` | Prioridade definida à mão |
| `forma_pagamento`, `parcelamento` | Condições combinadas |
| `projeto_vinculado_id`, `condicionado` | Dependência de outro projeto |
| `flags` | Divergências encontradas |

**`aportes`**: valores investidos.

| Campo | Conteúdo |
|---|---|
| `projeto_id`, `empresa_id` | Projeto e incentivadora |
| `data_aporte`, `lei`, `valor_cents` | Dados do aporte |
| `retencao_pct`, `base_tipo` | Formação da base de cálculo |
| `valor_contratado_cents`, `valor_liberado_cents`, `base_manual_cents` | Bases alternativas |
| `pct_aplicado`, `pct_origem` | Percentual e origem: padrão, planilha ou manual |
| `comissao_original_cents`, `recebido_original_cents` | Valores que vieram da planilha |
| `recebido_manual_cents`, `recebido_manual_just` | Correção do recebido |
| `consultor`, `vencimento_manual` | Consultor e vencimento informado |
| `import_key`, `import_linha`, `duplicado_flag` | Controle da importação |

**`lancamentos`** e **`alocacoes`**: pagamentos e sua divisão.

| Campo | Conteúdo |
|---|---|
| `projeto_id`, `data`, `valor_cents`, `forma` | Dados do pagamento |
| `comprovante_doc_id` | Comprovante anexado |
| `origem`, `responsavel` | Origem e responsável |
| `excecao_just` | Justificativa de valor acima do saldo |
| `estornado_em`, `estornado_por`, `estorno_motivo` | Estorno |
| `lancamento_id`, `aporte_id`, `valor_cents` | Alocação de cada parte |

### Cobrança

| Tabela | Conteúdo | Campos principais |
|---|---|---|
| **`interacoes`** | Contatos | `data_hora`, `canal`, `tipo`, `resposta`, `resultado`, `proxima_acao`, `proxima_data` |
| **`comentarios`** | Notas livres | `entidade`, `entidade_id`, `texto` |
| **`promessas`** | Compromissos | `valor_cents`, `vencimento`, `parcelas`, `status`, `descumprimento_registrado_em` |
| **`agenda`** | Atividades | `data`, `hora`, `tipo`, `responsavel`, `prioridade`, `status`, `resultado` |
| **`judicial`** | Processos | `processo`, `tribunal`, `advogado`, `etapa`, `prazo`, `chance_pct`, `custos_cents`, `valor_atualizado_cents` |
| **`classificacoes`** | Mudanças de carteira | `de`, `para`, `motivo`, `possibilidade_recuperacao`, `data` |
| **`documentos`** | Arquivos gerados e anexos | `tipo`, `nome`, `hash`, `versao_dados`, `opcoes`, `totais`, `enviado_em`, `enviado_canal` |
| **`lotes`** | Emissões em lote | `qtd`, `totais` |

### Previsão semanal

**`fin_contas`** e **`fin_saldos`**

| Campo | Conteúdo |
|---|---|
| `banco`, `nome`, `empresa`, `agencia`, `conta`, `tipo` | Identificação da conta |
| `reserva`, `ativa`, `ordem` | Conta de reserva, situação e posição |
| `data_ref` | Data a que o saldo se refere |
| `disponivel_cents`, `bloqueado_cents`, `reserva_cents` | Composição do saldo |
| `lote` | Agrupa contas atualizadas juntas |

**`fin_previsoes_projeto`**

| Campo | Conteúdo |
|---|---|
| `projeto_id` | Projeto de origem |
| `valor_cents`, `valor_original_cents` | Valor atual e original |
| `data_prevista`, `data_original` | Data atual e original |
| `modo` | Integral, parcial ou manual |
| `cenario`, `probabilidade`, `empresa` | Hipótese e empresa que recebe |
| `status`, `grupo`, `parcela_num`, `parcela_total` | Situação e parcelas |
| `retirado_em`, `retirado_motivo`, `reenviado_de` | Retirada e novo envio |

**`fin_receitas`** e **`fin_despesas`**

| Campo | Conteúdo |
|---|---|
| `descricao`, `categoria`, `empresa`, `centro_custo` | Classificação |
| `pagador` ou `fornecedor` | A outra parte |
| `valor_previsto_cents` ou `valor_cents`, `valor_original_cents` | Valor atual e original |
| `valor_recebido_cents` ou `valor_pago_cents` | Total baixado |
| `data_prevista` ou `vencimento`, com a data original | Datas |
| `data_estimada` | Só em despesas sem vencimento |
| `data_efetiva` ou `data_pagamento` | Data da baixa |
| `conta_id`, `forma`, `status`, `cenario` | Conta, forma, situação e cenário |
| `recorrencia`, `recorrencia_grupo`, `grupo`, `parcela_num` | Repetição e parcelas |
| `emprestimo_id` | Só em despesas que são parcelas |
| `modulo` | Indica o que pertence à operação sazonal |
| `import_key`, `import_ref` | Controle da importação |

**Demais tabelas**

| Tabela | Conteúdo | Campos principais |
|---|---|---|
| **`fin_emprestimos`** | Empréstimos | `instituicao`, `saldo_devedor_cents`, `valor_parcela_cents`, `dia_vencimento`, `qtd_parcelas`, `parcelas_pagas`, `status` |
| **`fin_cenarios`** | Cenários | `nome`, `incluir_alternativo`, `ponderar`, `ajustes` |
| **`fin_fechamentos`** | Fechamentos | `semana_inicio`, `semana_fim`, `pacote`, `resumo` |
| **`fin_compartilhamentos`** | Links | `token_hash`, `modo`, `config`, `senha_hash`, `expira_em`, `revogado_em`, `acessos` |
| **`fin_acessos`** | Acessos aos links | `ts`, `acao`, `ip_hash`, `agente` |
| **`fin_visoes`** | Filtros guardados | `tela`, `nome`, `filtros` |

### Operação sazonal

**`sazonal_vendas`**

| Campo | Conteúdo |
|---|---|
| `codigo` | Código único |
| `proponente`, `projeto`, `empresa`, `empresa_grupo`, `lei` | Identificação |
| `valor_aporte_cents`, `pct_combinado_bp`, `pct_adiantado_bp` | Base do cálculo |
| `regra_calculo` | Combinado, adiantado ou manual |
| `valor_estimado_cents`, `data_estimada` | Resultado e data |
| `status`, `encerrada`, `encerrada_motivo` | Situação |
| `planilha_linha`, `planilha_formula` | Origem na planilha |
| `fin_receita_id` | Receita prevista no financeiro |

**`sazonal_movimentos`**

| Campo | Conteúdo |
|---|---|
| `codigo` | Código único |
| `tipo`, `origem_tipo` | Recebimento ou pagamento, e o que foi baixado |
| `valor_cents`, `data`, `conta_id`, `forma` | Dados do movimento |
| `modo` | Gerado, que entra no caixa, ou vinculado |
| `vinculo_tipo`, `vinculo_id` | Lançamento vinculado, usado uma única vez |
| `baixa_tipo`, `divergencia_cents` | Tipo da baixa e diferença aceita |
| `conciliado`, `status`, `estornado_motivo` | Conciliação e estorno |

### Sistema

| Tabela | Conteúdo | Campos principais |
|---|---|---|
| **`usuarios`** | Contas de acesso | `nome`, `email`, `senha_hash`, `perfil`, `ativo`, `bloqueado_ate` |
| **`sessoes`** | Sessões abertas | `usuario_id`, `expira_em`, `ultimo_uso` |
| **`tentativas_login`** | Controle de tentativas | `email`, `ts`, `sucesso` |
| **`auditoria`** | Alterações | `ts`, `usuario`, `entidade`, `acao`, `detalhes`, `justificativa` |
| **`importacoes`** | Importações | `arquivo`, `tipo`, `modo`, `teste`, `resumo` |
| **`fluxo_caixa`** | Fluxo mensal | `mes`, `tipo`, `descricao`, `previsto_cents`, `realizado_cents` |
| **`config`** | Configurações | `chave`, `valor` |
| **`meta`** | Versão dos dados e migrações | `chave`, `valor` |

## Integridade

- Cada venda e cada movimento têm código único.
- Um lançamento só pode ser vinculado a um movimento ativo, regra garantida por índice no banco.
- O mesmo projeto não se repete para um proponente.
- Senhas, sessões e tokens são guardados como hash. O link da diretoria também tem uma cópia cifrada, para que possa ser copiado de novo.

## Evolução do esquema

Ao abrir, o sistema cria as tabelas e colunas que faltam. As migrações maiores são registradas em `meta` e precedidas de uma cópia do banco. Um backup antigo pode ser restaurado em uma versão nova.
