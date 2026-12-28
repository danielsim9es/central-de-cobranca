# Testes e qualidade

[Voltar ao início](../README.md)

Na versão 2.3.1, os **140 testes automatizados** passam.

| Área | Testes | Exemplos do que é conferido |
|---|---:|---|
| Regras de domínio | 26 | Comissão por lei, base de cálculo, distribuição de pagamentos, risco, fuso horário |
| API e cobrança | 53 | Login, permissões, recebimentos, promessas, PDF e Excel, importação, backup |
| Previsão financeira | 30 | Saldos, dupla contagem, cenários, links da diretoria, fechamento semanal |
| Operação sazonal | 23 | Vendas estimadas, baixas parciais, vínculos, estornos |
| Atualização | 8 | Pacote alterado, chave errada, chave vencida, volta à versão anterior |

## Como o sistema é validado

- **Regras isoladas:** o motor financeiro é testado sem banco nem interface.
- **API completa:** os testes sobem o servidor com um banco temporário e fazem as mesmas chamadas da tela.
- **Casos de recusa:** duplicidade, valor acima do saldo, data futura e falta de permissão têm testes próprios.
- **Migração:** bancos de versões anteriores são abertos para confirmar que nada se perde.
- **Mesmos totais:** o Excel da cobrança é comparado com o PDF.

## Ferramentas

| Ferramenta | Uso |
|---|---|
| **Vitest** | Executa os testes |
| **Supertest** | Faz as chamadas à API |
| **TypeScript** | Confere os tipos da interface, do servidor e das regras |

## Riscos e como são testados

| Risco | Verificação |
|---|---|
| Contar o mesmo dinheiro duas vezes | Saldo bancário com pagamentos anteriores e posteriores à data de referência, e vínculo repetido |
| Perder dados ao atualizar | Abertura de bancos antigos e volta à versão anterior |
| Importação errada | Reenvio do mesmo arquivo, linhas corrigidas e linhas removidas |
| Acesso indevido | Perfis sem permissão, link vencido, revogado e protegido por senha |
| Vazamento pelo link | Conferência de que dados internos não aparecem na resposta |
| Pacote adulterado | Arquivo alterado e chave diferente |

## Antes de publicar uma versão

1. Conferência de tipos sem erros.
2. Todos os testes aprovados.
3. Geração de produção e abertura do pacote final.
4. Conferência visual das telas alteradas.
5. Backup da versão anterior.

## O que não é coberto

Os testes automatizados não abrem as telas em um navegador. A conferência visual é manual.
