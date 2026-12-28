# Instalação e operação

[Voltar ao início](../README.md)

Esta página é para quem instala, mantém e publica versões do sistema. O instalador é de uso interno e não é distribuído aqui.

## Requisitos

| Item | Exigência |
|---|---|
| Sistema | Windows, com instalador. O pacote manual também atende macOS e Linux |
| Programas | Nenhum pelo instalador, que já traz o Node.js. No pacote manual, Node.js 22.13 ou superior |
| Navegador | Versão atual de Chrome, Edge, Firefox ou Safari |
| Internet | Só para buscar versões novas |

## Instalar no Windows

1. Execute o instalador. Ele não pede senha de administrador.
2. Abra o sistema pelo atalho criado.
3. No primeiro acesso, crie o administrador. Faça isso logo após instalar.
4. Em *Configurações › Atualizações*, cole a [chave de acesso](acesso-e-atualizacoes.md).
5. Cadastre os demais usuários e importe as planilhas.

O programa e os dados ficam em pastas diferentes. Reinstalar ou atualizar não toca nos dados.

## Pasta de dados

| Item | Conteúdo |
|---|---|
| Banco | Arquivo SQLite com todos os registros |
| Arquivos | Documentos gerados e comprovantes |
| Backups | Cópias diárias e cópias feitas antes de versões novas |
| Registros | Erros do servidor e histórico de atualizações |

## Atualizar

Ao abrir, o sistema procura uma versão nova, mostra as novidades e pergunta se deve atualizar. Sem resposta em 2 minutos, abre a versão atual. Com o sistema em uso, a busca se repete a cada 4 horas, e só o Administrador pode aplicar a versão pelo aviso da tela.

O banco é copiado antes de cada versão nova. Se ela não abrir, o sistema volta à versão e ao banco anteriores.

## Backup

| Tipo | Quando acontece |
|---|---|
| Diário | Automático, com as 14 cópias mais recentes |
| Antes de importar | Ao aplicar uma atualização das bases |
| Antes de versão nova | No processo de atualização |
| Antes de restaurar | Protege os dados que serão substituídos |
| Manual | Quando o Administrador quiser |

As cópias automáticas ficam no mesmo computador. Copie-as periodicamente para outro local e teste uma restauração de tempos em tempos.

## Mudar de computador

1. No computador atual, use **Exportar para outra máquina**, em *Configurações › Backup e restauração*.
2. Instale o sistema no computador novo.
3. Na tela de primeiro acesso, não crie usuário. Escolha **Trazer dados de outra máquina** e selecione o arquivo.
4. Entre com o e-mail e a senha de sempre.

Essa opção só existe enquanto não há usuários, para não substituir um sistema em uso.

## Página da diretoria na rede

A página roda em uma porta separada e pode ser aberta por aparelhos da mesma rede. O sistema administrativo continua restrito ao computador.

1. Mantenha marcada a opção **Permitir acesso pela rede local**, em *Configurações › Previsão semanal*.
2. Libere o programa no firewall para redes privadas.
3. Mantenha o computador ligado e o sistema aberto.

Para uso fora da rede, publique apenas a porta da diretoria, com HTTPS, e informe o endereço público nas configurações.

## Variáveis de ambiente

São opcionais. Os valores padrão atendem ao uso local.

| Variável | Uso |
|---|---|
| `PORT` e `HOST` | Porta e endereço do sistema administrativo |
| `PORTA_PUBLICA` e `HOST_PUBLICO` | Porta e endereço da página da diretoria. Porta `0` desliga a página |
| `DATA_DIR` | Local da pasta de dados |
| `SMTP_URL` e `SMTP_FROM` | Envio do e-mail de redefinição de senha |
| `APP_URL` | Endereço usado nos links de redefinição |
| `COOKIE_SECURE` | Exige HTTPS no cookie de sessão |
| `TRUST_PROXY` | Indica que há um proxy reverso à frente |

Em um servidor, use HTTPS e ative `COOKIE_SECURE` e `TRUST_PROXY`.

## Desenvolvimento

Para quem tem acesso ao código:

| Comando | Função |
|---|---|
| `npm install` | Instala as dependências |
| `npm run dev:server` | Sobe o servidor e recarrega a cada mudança |
| `npm run dev:client` | Sobe a interface em modo de desenvolvimento |
| `npm run typecheck` | Confere os tipos |
| `npm test` | Executa os testes |
| `npm run build` | Gera a versão de produção |

## Publicar uma versão

1. Aumente o número da versão e escreva as novidades.
2. Execute a conferência de tipos, os testes e a geração de produção.
3. Gere o pacote. O processo cifra os arquivos, assina a lista de versões e recusa bancos e planilhas.
4. Envie o resultado ao repositório privado.
5. Atualize o [histórico de versões](historico-de-versoes.md).

O instalador só precisa ser refeito para máquinas novas ou para trocar a versão do Node.js.
