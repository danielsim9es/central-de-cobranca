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

## Tamanho do projeto

- Cerca de 90 arquivos TypeScript de interface, servidor e regras.
- 5 arquivos de teste, com 140 testes.
- 16 áreas no menu principal, sendo duas delas módulos com subseções próprias.
