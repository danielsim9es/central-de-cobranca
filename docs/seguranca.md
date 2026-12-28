# Segurança

[Voltar ao início](../README.md)

## Autenticação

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

## Link da diretoria

- Token aleatório de 256 bits. A conferência é feita pelo hash.
- Validade definida na criação, senha opcional e revogação com efeito imediato.
- Somente leitura, em servidor separado do sistema administrativo.
- Quem cria o link escolhe quais seções aparecem, e cada acesso é registrado.

## Dados

- O banco fica no computador da empresa, e a atualização automática só baixa arquivos, sem enviar dados.
- Backup automático diário e cópia extra antes de importações e de versões novas.
- Auditoria somente leitura, com autor, data, valores e justificativa.

## O que este repositório não contém

Código-fonte, banco de dados, planilhas, instaladores, chaves, endereços internos, nomes de clientes, valores ou percentuais praticados. As imagens usam dados fictícios.
