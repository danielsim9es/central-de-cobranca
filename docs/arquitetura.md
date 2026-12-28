# Arquitetura

[Voltar ao início](../README.md)

## Visão geral

```mermaid
flowchart LR
  U[Equipe financeira] --> W[Interface React]
  W -->|API JSON| S[Servidor Express]
  D[Diretoria] -->|link com token| P[Servidor somente leitura]
  S --> R[Motor de regras em TypeScript]
  P --> R
  S --> B[(SQLite)]
  P --> B
  S --> F[PDF e Excel]
  X[Planilhas da empresa] -->|simular e aplicar| S
```

O sistema roda no computador da empresa. A equipe usa o navegador, e os dados ficam guardados nessa máquina.

## Camadas

| Camada | Responsabilidade |
|---|---|
| **Interface** | Telas, filtros e gráficos. As páginas são carregadas sob demanda. |
| **Rotas** | Validam a entrada, conferem a permissão e abrem a transação. |
| **Motor de regras** | Funções puras de comissão, saldo, risco, previsão e cenários. |
| **Persistência** | Esquema, migrações, transações aninhadas e backup. |
| **Documentos** | PDF e Excel gerados a partir dos mesmos valores mostrados na tela. |

## Decisões técnicas

**Regras de negócio em funções puras.** O motor financeiro recebe os registros e devolve a carteira calculada, sem acessar o banco. A interface e o servidor usam o mesmo código, e cada regra pode ser testada isoladamente.

**Dinheiro em centavos inteiros.** Nenhum valor monetário é guardado como número decimal, o que evita erro de arredondamento acumulado.

**SQLite embutido.** O volume cabe em um arquivo, não há servidor de banco para administrar e o backup é uma cópia íntegra do arquivo. O acesso fica concentrado em uma camada, para facilitar uma migração futura para PostgreSQL.

**Dois servidores separados.** A página da diretoria tem servidor próprio, que só conhece as rotas de leitura. O sistema administrativo não existe nele, então não pode ser alcançado por ali.

**Dados fora da pasta do programa.** Uma versão nova substitui o programa sem tocar nos dados.

**Migrações que só acrescentam.** Versões novas criam tabelas e colunas e não removem as existentes. Migrações de versões maiores fazem uma cópia do banco antes.

## Organização do código

| Pasta | Conteúdo |
|---|---|
| `client` | Interface: páginas, componentes, gráficos e a página da diretoria |
| `server` | Rotas, autenticação, banco, importadores, documentos e atualização |
| `shared` | Regras de comissão, risco, previsão, cenários e permissões, usadas dos dois lados |
| `instalador` | Inicialização, instalação no Windows e empacotamento |
| `scripts` | Geração da versão de produção e publicação |
| `tests` | Testes automatizados |

## O que acontece ao registrar um pagamento

```mermaid
sequenceDiagram
  participant T as Tela
  participant A as API
  participant R as Regras
  participant B as Banco
  T->>A: Valor, data e forma
  A->>A: Confere sessão e permissão
  A->>B: Procura duplicidade e lê os saldos
  alt Precisa de confirmação
    A-->>T: Motivo do conflito
    T->>A: Confirmação e justificativa
  end
  A->>R: Distribui pelos aportes mais antigos
  A->>B: Grava lançamento, alocações e auditoria
  A-->>T: Situação atualizada
```

As gravações ocorrem em uma única transação. Se uma falha, nenhuma vale.

## Desempenho

- A carteira calculada fica em memória e só é refeita quando algum dado muda.
- As páginas são baixadas quando abertas, e as respostas são comprimidas.
- Buscas e filtros da carteira rodam no navegador, sem nova chamada ao servidor.

## Tolerância a falhas

- Um erro inesperado é registrado, e o servidor continua no ar.
- Se o servidor cair, a tela avisa e se reconecta quando ele voltar.
- Só uma instância é executada por vez.
- Uma versão nova que não abre é desfeita automaticamente.

## Limites conhecidos

- Foi feito para uso local. Para várias pessoas ao mesmo tempo, em lugares diferentes, precisa ser hospedado com HTTPS.
- O SQLite permite uma gravação por vez, o que atende a equipes pequenas.
- A página da diretoria depende do computador ligado.
- Não há integração com bancos: saldos e recebimentos são informados ou importados.

## Tamanho do projeto

- Cerca de 90 arquivos TypeScript de interface, servidor e regras.
- 5 arquivos de teste, com 140 testes.
- 16 áreas no menu principal, sendo duas delas módulos com subseções próprias.
