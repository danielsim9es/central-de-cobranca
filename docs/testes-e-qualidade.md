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
