# Segurança

[Voltar ao início](../README.md)

## Autenticação

- Senhas de no mínimo 10 caracteres, com letras e números.
- Senhas guardadas apenas como hash scrypt, com sal individual.
- Sessão em cookie HttpOnly e SameSite=Strict, com expiração por inatividade e limite total.
- Bloqueio temporário da conta após senhas erradas e limite de tentativas por endereço.
- Proteção contra requisições forjadas (CSRF) nas operações que alteram dados.

## Perfis

| Perfil | Pode |
|---|---|
| **Administrador** | Tudo, inclusive usuários, regras, importação e backup |
| **Financeiro** | Cobrança, recebimentos, previsão, relatórios e auditoria |
| **Projetos** | Consulta e atualizações operacionais, sem alterar valores |
| **Consulta** | Somente visualização |

As permissões são verificadas no servidor, e não apenas escondidas na tela.

### Matriz de permissões

| Permissão | O que libera | Administrador | Financeiro | Projetos | Consulta |
|---|---|:---:|:---:|:---:|:---:|
| **ver** | Carteira, fichas, relatórios na tela e documentos | Sim | Sim | Sim | Sim |
| **operacional** | Contatos, promessas, agenda, situação e comentários | Sim | Sim | Sim | Não |
| **financeiro** | Aportes, percentuais, pagamentos, estornos, classificação e judicial | Sim | Sim | Não | Não |
| **emitir_cobranca** | Gerar documentos e registrar envios | Sim | Sim | Não | Não |
| **previsão semanal** | Módulo de previsão financeira | Sim | Sim | Não | Não |
| **excluir** | Projetos, aportes e contatos | Sim | Sim | Não | Não |
| **exportar** | Excel, CSV e PDF | Sim | Sim | Não | Não |
| **auditoria** | Registro completo de alterações | Sim | Sim | Não | Não |
| **importar** | Atualizar as bases | Sim | Não | Não | Não |
| **config** | Regras, comissão e textos | Sim | Não | Não | Não |
| **usuarios** | Cadastro e senhas | Sim | Não | Não | Não |
| **backup** | Backup, restauração e transferência | Sim | Não | Não | Não |

### Permissões da operação sazonal

O módulo separa visualização, inclusão, edição, baixa de recebimentos, baixa de despesas, cancelamento e estorno, exportação e administração. O Administrador tem todas, e o Financeiro tem todas menos a administração. O Administrador ainda pode restringir empresas e ações por usuário.

## Link da diretoria

- Token aleatório de 256 bits. A conferência é feita pelo hash.
- Validade definida na criação, senha opcional e revogação com efeito imediato.
- Somente leitura, em servidor separado do sistema administrativo.
- Quem cria o link escolhe quais seções aparecem, e cada acesso é registrado.

## Dados

- O banco fica no computador da empresa, e a atualização automática só baixa arquivos, sem enviar dados.
- Backup automático diário e cópia extra antes de importações e de versões novas.
- Auditoria somente leitura, com autor, data, valores e justificativa.

## Navegador e servidor

- Política de segurança de conteúdo (CSP), bloqueio de exibição em outros sites e proteção contra leitura incorreta de tipos de arquivo.
- A página da diretoria não é indexada por buscadores nem guardada em cache.
- Por padrão, o sistema administrativo só aceita conexões do próprio computador.

## Responsabilidades de quem usa

- Proteja o computador com senha e **criptografia de disco**.
- Guarde cópias de backup fora do computador, em local seguro.
- Use um usuário por pessoa e desative quem saiu.
- Envie a senha de um link por um canal diferente do link.
- Não publique o sistema na internet sem HTTPS.
- Se suspeitar que a chave de acesso foi copiada, apague-a no GitHub e crie outra.

## O que este repositório não contém

Código-fonte, banco de dados, planilhas, instaladores, chaves, endereços internos, nomes de clientes, valores ou percentuais praticados. As imagens usam dados fictícios.
