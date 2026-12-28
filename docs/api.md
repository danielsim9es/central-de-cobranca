# API

[Voltar ao início](../README.md)

A interface conversa com o servidor por uma API JSON sob `/api`. Ela é interna: atende só o próprio sistema e não está aberta na internet.

## Convenções

- **Valores** são inteiros em centavos, em campos terminados em `_cents`.
- **Datas** usam `AAAA-MM-DD`, e instantes usam ISO 8601 em UTC.
- **Sessão** é mantida por cookie. As chamadas exigem também a proteção contra requisições forjadas.
- **Erros** trazem uma mensagem em português no campo `erro` e, quando a tela precisa pedir confirmação, um `codigo`.

```json
{ "erro": "Já existe um recebimento deste valor nesta data.", "codigo": "DUPLICIDADE" }
```

| Código | Significado |
|---:|---|
| 400 | Dados inválidos |
| 401 | Sem sessão ou senha incorreta |
| 403 | Perfil sem permissão |
| 404 | Registro não encontrado |
| 409 | Conflito: duplicidade, valor acima do saldo ou estado incompatível |
| 410 | Link ou arquivo expirado |
| 423 | Conta bloqueada temporariamente |
| 429 | Tentativas em excesso |
| 500 | Erro interno, com registro no servidor |

A coluna **Permissão** usa os nomes da [matriz](seguranca.md#matriz-de-permissões).

## Autenticação

| Método | Rota | Função |
|---|---|---|
| GET | `/auth/status` | Informa se há sessão e se falta o primeiro acesso |
| POST | `/auth/configurar` | Cria o primeiro administrador |
| POST | `/auth/importar-instalacao` | Traz os dados de outra máquina, só sem usuários |
| POST | `/auth/login` | Abre a sessão |
| POST | `/auth/logout` | Encerra a sessão |
| GET | `/auth/me` | Usuário atual |
| POST | `/auth/trocar-senha` | Troca a própria senha |
| POST | `/auth/esqueci` | Solicita redefinição |
| POST | `/auth/redefinir` | Define a senha com o link recebido |

## Carteira e projetos

| Método | Rota | Permissão | Função |
|---|---|---|---|
| GET | `/carteira` | ver | Carteira calculada |
| GET | `/resumo`, `/alertas` | ver | Indicadores e avisos |
| GET | `/busca` | ver | Pesquisa geral |
| GET | `/projetos/:id` | ver | Ficha completa |
| POST | `/projetos` | financeiro | Cria projeto |
| PATCH | `/projetos/:id` | operacional | Altera dados e situação |
| DELETE | `/projetos/:id` | excluir | Exclui projeto |
| POST | `/projetos/lote` | operacional | Altera vários projetos |
| POST | `/projetos/:id/aportes` | financeiro | Adiciona aporte |
| PATCH, DELETE | `/aportes/:id` | financeiro, excluir | Altera ou exclui aporte |
| POST | `/aportes/:id/recebido` | financeiro | Corrige o recebido, com justificativa |
| POST | `/projetos/:id/comissao` | financeiro | Altera percentual ou base |
| POST | `/projetos/:id/classificacao` | financeiro | Classifica a carteira |
| GET | `/classificacoes` | ver | Mudanças de classificação |
| GET | `/judicial` | ver | Lista de processos |
| PUT | `/projetos/:id/judicial` | financeiro | Dados do processo |
| GET | `/proponentes/:id` | ver | Ficha do proponente |
| POST | `/proponentes` | financeiro | Cria proponente |
| PATCH | `/proponentes/:id` | operacional | Altera proponente |
| POST | `/proponentes/:id/unificar` | config | Une cadastros repetidos |

## Recebimentos, contatos e agenda

| Método | Rota | Permissão | Função |
|---|---|---|---|
| GET | `/recebimentos` | ver | Lista de recebimentos |
| POST | `/projetos/:id/recebimentos` | financeiro | Registra pagamento |
| POST | `/lancamentos/:id/estornar` | financeiro | Estorna pagamento |
| POST | `/interacoes` | operacional | Registra contato |
| DELETE | `/interacoes/:id` | excluir | Exclui contato |
| POST, PATCH | `/promessas`, `/promessas/:id` | operacional | Registra ou altera promessa |
| GET, POST, PATCH | `/agenda`, `/agenda/:id` | ver, operacional | Consulta e programa atividades |
| POST | `/agenda/:id/concluir` | operacional | Conclui, gera o contato e a próxima ação |
| POST | `/comentarios` | operacional | Adiciona comentário |
| GET | `/historico` | ver | Linha do tempo |
| GET | `/auditoria` | auditoria | Registro de alterações |
| GET, PUT | `/fluxo` | ver, financeiro | Fluxo de caixa mensal |

## Documentos de cobrança

| Método | Rota | Permissão | Função |
|---|---|---|---|
| POST | `/cobranca/preview` | ver | Calcula a prévia |
| POST | `/cobranca/previa-pdf` | emitir_cobranca | Mostra o PDF sem gravar |
| POST | `/cobranca/gerar` | emitir_cobranca | Gera PDF ou Excel |
| POST | `/cobranca/lote` | emitir_cobranca | Gera para vários proponentes |
| GET | `/documentos`, `/documentos/:id/arquivo` | ver | Lista e baixa |
| POST | `/documentos/:id/envio` | emitir_cobranca | Registra o envio |

## Previsão financeira semanal

Todas as rotas exigem a permissão *previsão semanal*. As que gravam exigem *financeiro*, salvo indicação.

| Método | Rota | Função |
|---|---|---|
| GET | `/fin/pacote` | Conjunto de dados da projeção |
| GET, POST, PATCH | `/fin/contas` | Contas bancárias |
| GET, POST | `/fin/saldos`, `/fin/saldos/lote` | Histórico e atualização dos saldos |
| GET | `/fin/projetos/:id/disponivel` | Saldo ainda não enviado à previsão |
| GET, POST, PATCH | `/fin/previsoes-projeto` | Projetos na previsão |
| POST | `/fin/previsoes-projeto/:id/retirar`, `…/reenviar` | Retira ou envia de novo |
| GET, POST, PATCH | `/fin/receitas` | Outras receitas |
| POST | `/fin/receitas/:id/receber`, `…/estornar` | Baixa e estorno |
| GET, POST, PATCH | `/fin/despesas` | Despesas |
| POST | `/fin/despesas/:id/pagar`, `…/estornar` | Pagamento e estorno |
| POST | `/fin/despesas/recorrencia/:grupo/estender` | Mais ocorrências |
| GET, POST, PATCH | `/fin/emprestimos` | Empréstimos |
| POST | `/fin/emprestimos/:id/gerar-parcelas` | Projeta parcelas |
| GET, PUT | `/fin/cenarios` | Cenários e simulações |
| GET, POST | `/fin/fechamentos` | Fechamentos semanais |
| GET | `/fin/previsto-realizado` | Comparativo |
| POST | `/fin/relatorio/:formato` | Relatório em PDF ou Excel (*exportar*) |
| GET, POST | `/fin/compartilhamentos` | Links da diretoria |
| GET | `/fin/compartilhamentos/:id/acessos` | Registro de acessos |
| POST | `/fin/compartilhamentos/:id/revogar`, `…/renovar`, `…/nova-versao` | Controle do link |
| GET, POST, DELETE | `/fin/visoes` | Filtros guardados |
| GET | `/fin/historico`, `/fin/auditoria` | Histórico das previsões |
| POST | `/fin/importar/analisar`, `…/executar` | Planilha de previsões (*importar*) |

## Operação sazonal

As rotas seguem as [permissões do módulo](seguranca.md#permissões-da-operação-sazonal) e a restrição de empresas do usuário. O prefixo aparece aqui em versão genérica.

| Método | Rota | Função |
|---|---|---|
| GET | `/sazonal/dados`, `/sazonal/historico` | Dados e histórico do módulo |
| POST, PATCH, DELETE | `/sazonal/vendas` | Vendas estimadas |
| POST | `/sazonal/vendas/:id/cancelar`, `…/reativar` | Situação da venda |
| POST | `/sazonal/vendas/:id/baixas` | Baixa do recebimento |
| GET | `/sazonal/vinculaveis` | Lançamentos que podem ser vinculados |
| POST | `/sazonal/movimentos/:id/estornar`, `…/conciliar` | Estorno e conciliação |
| POST, PATCH | `/sazonal/lancamentos` | Receitas e despesas da operação |
| POST | `/sazonal/lancamentos/:tipo/:id/baixar`, `…/cancelar` | Baixa e cancelamento |
| GET, POST | `/sazonal/lancamentos/adotaveis`, `…/adotar` | Traz lançamento existente |
| GET | `/sazonal/contas/:id/extrato` | Extrato da conta |
| POST | `/sazonal/relatorio` | Relatórios do módulo |
| POST | `/sazonal/importar/analisar`, `…/executar` | Planilha de vendas |
| GET, PUT | `/sazonal/config`, `/sazonal/usuarios` | Administração |

## Administração

| Método | Rota | Permissão | Função |
|---|---|---|---|
| GET, PUT | `/config` | ver, config | Configurações |
| GET, POST, PATCH | `/usuarios` | usuarios | Usuários |
| POST | `/usuarios/:id/link-redefinicao` | usuarios | Link de senha |
| GET | `/bases` | importar | Situação das bases |
| POST | `/bases/simular`, `/bases/aplicar` | importar | Atualização das bases |
| POST | `/importacao/analisar`, `/importacao/executar` | importar | Importação avançada |
| GET | `/importacoes` | importar | Importações anteriores |
| GET | `/relatorios`, `/relatorios/:tipo` | ver | Relatórios gerenciais |
| POST | `/exportar/tabela` | exportar | Exporta uma lista |
| GET | `/exportar/completo` | backup | Todas as tabelas em Excel |
| GET | `/backup`, `/backups` | backup | Gera e lista backups |
| POST | `/backup/restaurar` | backup | Restaura |
| GET | `/exportar-instalacao` | backup | Pacote para outra máquina |
| GET, POST | `/atualizacao`, `…/chave`, `…/aplicar` | admin para gravar | Versões e chave de acesso |

## Página da diretoria

Única parte disponível no servidor separado. Não usa a sessão do sistema.

| Método | Rota | Função |
|---|---|---|
| POST | `/publico/:token/acesso` | Confere a senha, quando houver |
| GET | `/publico/:token` | Dados liberados para o link |
| GET | `/publico/:token/pdf`, `…/xlsx` | Downloads, se permitidos |

O filtro das seções e dos nomes ocultos é feito no servidor. O que não foi liberado não chega ao navegador.
