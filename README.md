# Central Inteligente de Cobrança e Recebíveis

Sistema web de gestão de cobrança, recebíveis e previsão de caixa, feito para uma empresa que capta recursos para projetos por leis de incentivo e recebe comissão sobre os aportes.

![Dashboard Executivo](imagens/02-dashboard.png)

> **Este repositório é um portfólio.** O sistema é privado e está em uso interno. Aqui estão a documentação e as telas; o código-fonte, os instaladores e os dados não são publicados.
> **Todas as imagens usam uma base fictícia.** Nomes, empresas, valores e percentuais foram inventados para a demonstração.

## O problema

A cobrança era feita em planilhas, com muitos aportes, percentuais diferentes por lei de incentivo e um histórico de contatos espalhado em células de observação. Era difícil responder a perguntas simples: quanto há a receber, quem cobrar hoje e quanto deve entrar no caixa.

## O que o sistema faz

- **Mostra a carteira em um painel:** saldo a cobrar, recebido, vencido, com e sem previsão, judicial e fundo perdido. Cada indicador abre a lista que o compõe.
- **Organiza a cobrança do dia:** fila por prioridade, agenda, promessas de pagamento e memória de cada contato.
- **Gera a cobrança pronta para envio:** documento por proponente em PDF ou Excel, individual ou em lote.
- **Prevê o caixa:** previsão por prazo e probabilidade, e uma previsão semanal com saldos bancários, receitas, despesas, empréstimos e três cenários.
- **Presta contas à diretoria:** link somente leitura, com validade, senha opcional e revogação imediata.
- **Lê as planilhas que a empresa já usa:** simula a importação, mostra o que vai mudar e só então grava.

## Telas

| | |
|---|---|
| ![Projetos](imagens/03-projetos.png) **Projetos** | ![Ficha do projeto](imagens/04-ficha-projeto.png) **Ficha do projeto** |
| ![Central de Cobrança](imagens/06-central-cobranca.png) **Central de Cobrança** | ![Previsão semanal](imagens/09-previsao-semanal.png) **Previsão financeira semanal** |
| ![Cenários](imagens/11-cenarios.png) **Cenários** | ![Página da diretoria](imagens/13-diretoria.png) **Página da diretoria** |

As 45 imagens estão na [galeria](docs/telas.md), e o [manual de uso](docs/manual/README.md) explica cada módulo.

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Interface | React 18, TypeScript, Vite, Tailwind CSS, Recharts |
| Servidor | Node.js 22, Express, TypeScript |
| Banco de dados | SQLite, pelo módulo nativo do Node.js |
| Documentos | pdfmake (PDF), ExcelJS e SheetJS (Excel) |
| Testes | Vitest e Supertest, com 140 testes automatizados |
| Distribuição | Instalador para Windows (NSIS) e atualização automática assinada |

## Documentação

**Para usar**

| Documento | Conteúdo |
|---|---|
| [Manual de uso](docs/manual/README.md) | 11 capítulos, do primeiro acesso às dúvidas comuns |
| [Telas](docs/telas.md) | Galeria com a base fictícia |
| [Glossário](docs/glossario.md) | Termos usados no sistema |

**Para entender e manter**

| Documento | Conteúdo |
|---|---|
| [Arquitetura](docs/arquitetura.md) | Componentes, decisões técnicas e limites |
| [Regras de negócio](docs/regras-de-negocio.md) | Cálculos, previsão, risco e integridade |
| [Modelo de dados](docs/modelo-de-dados.md) | Entidades, relacionamentos e dicionário de dados |
| [API](docs/api.md) | Rotas, permissões e códigos de erro |
| [Segurança](docs/seguranca.md) | Autenticação, matriz de permissões e proteção dos dados |
| [Instalação e operação](docs/instalacao-e-operacao.md) | Instalar, atualizar, copiar e mudar de computador |
| [Acesso e atualizações](docs/acesso-e-atualizacoes.md) | Chave de acesso renovável e entrega de versões |
| [Testes e qualidade](docs/testes-e-qualidade.md) | O que é testado e como |
| [Histórico de versões](docs/historico-de-versoes.md) | Evolução do produto |

## Acesso ao sistema

O programa fica em um repositório privado, lido com uma chave de acesso que tem prazo de validade e pode ser renovada ou revogada. Este repositório público não contém nem distribui chaves. Veja [Acesso e atualizações](docs/acesso-e-atualizacoes.md).

## Direitos

© 2026 Connectehcode. Todos os direitos reservados. Consulte [LICENSE](LICENSE).
