# 10. Configurações

[Início](../../README.md) · [Manual](README.md)

![Configurações](../../imagens/22-configuracoes.png)

Só o Administrador altera as configurações. Toda mudança exige justificativa, vale na hora e fica na auditoria. Percentuais manuais e dados históricos não são modificados.

| Aba | O que define |
|---|---|
| **Geral** | Dados da empresa, vencimento padrão da comissão, duração da sessão e saldo inicial do fluxo |
| **Comissão** | Percentual padrão e regras por lei e artigo |
| **Documento de cobrança** | Título, texto, rodapé e detalhamento de aportes |
| **Previsão e probabilidades** | Faixas de prazo, matriz de probabilidade por cenário, atrasos e chance por etapa judicial |
| **Risco e alertas** | Limites de valor elevado, dias sem contato, dias sem resposta e responsáveis |
| **Previsão semanal** | Início da semana, semanas exibidas, reserva, acesso à página da diretoria, empresas, categorias e centros de custo |
| **Usuários** | Cadastro, perfil, situação e links de senha |
| **Backup e restauração** | Cópias, exportação e transferência |
| **Atualizações** | Versão em uso e chave de acesso |
| **Perfis de acesso** | Matriz de permissões, para consulta |

## Regras de comissão

Cada regra combina a lei e, se necessário, o artigo. A regra com artigo tem preferência sobre a regra geral. Sem regra correspondente, vale o percentual padrão.

## Usuários

![Usuários](../../imagens/23-usuarios.png)

| Tarefa | Como fazer |
|---|---|
| Cadastrar | **Novo usuário**, com nome, e-mail, perfil e senha inicial |
| Mudar o perfil | Escolha outro perfil na própria linha |
| Redefinir a senha | **Link de senha**, válido por 1 hora e para um único uso |
| Liberar após bloqueio | **Desbloquear** |
| Encerrar o acesso | **Desativar**. O histórico da pessoa é mantido |

![Perfis de acesso](../../imagens/41-permissoes.png)

## Backup e restauração

![Backup e restauração](../../imagens/42-backup.png)

| Opção | Resultado |
|---|---|
| **Gerar e baixar backup agora** | Cópia íntegra do banco |
| **Exportar todos os dados** | Planilha Excel com as tabelas |
| **Exportar para outra máquina** | Arquivo único com dados, documentos e backups |
| **Restaurar este backup** | Substitui os dados atuais. Uma cópia deles é feita antes |

O backup automático é diário e mantém as 14 cópias mais recentes. Guarde cópias também fora do computador.

## Atualizações

Mostra a versão em uso, a situação da chave de acesso e o vencimento dela.

### Renovar a chave

1. No GitHub, crie uma chave de acesso com prazo de validade.
2. Limite a chave ao repositório das versões, com permissão apenas de leitura.
3. Em *Configurações › Atualizações*, cole a chave e clique em **Conferir e guardar**.

O sistema testa a chave antes de guardá-la e não a mostra de novo. Mais detalhes em [Acesso e atualizações](../acesso-e-atualizacoes.md).
