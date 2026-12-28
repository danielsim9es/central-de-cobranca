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
