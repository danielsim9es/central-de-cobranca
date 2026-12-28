# 1. Primeiros passos

[Início](../../README.md) · [Manual](README.md)

## Primeiro acesso

Na primeira abertura, o sistema mostra a tela **Primeiro acesso**. Há dois caminhos:

- **Criar o administrador:** informe nome, e-mail e senha. Esse usuário tem acesso total e cadastra os demais.
- **Trazer dados de outra máquina:** escolha o arquivo gerado em *Configurações › Backup e restauração › Exportar para outra máquina*. Usuários, histórico, documentos e backups vêm juntos.

A tela só existe enquanto não houver nenhum usuário. Depois disso, ninguém consegue substituir os dados por ela.

## Entrar

![Entrada](../../imagens/01-login.png)

Use o e-mail e a senha cadastrados. A senha precisa de pelo menos 10 caracteres, com letras e números.

- Depois de 5 senhas erradas, a conta fica bloqueada por 15 minutos. O administrador pode desbloquear antes.
- A sessão termina após um período sem uso e também tem duração máxima. Os dois prazos são configuráveis.

### Esqueci a senha

1. Na tela de entrada, abra a recuperação de senha e informe o e-mail. A resposta é igual para qualquer e-mail, para não revelar quem tem cadastro.
2. O administrador vê o pedido em *Configurações › Usuários* e gera um **link de senha**, que vale 1 hora e só pode ser usado uma vez.
3. Ao definir a senha nova, todas as sessões anteriores são encerradas.

Se o envio de e-mail estiver configurado na instalação, o link é enviado automaticamente.

## A tela principal

| Elemento | Uso |
|---|---|
| **Menu lateral** | Mostra as áreas permitidas ao seu perfil. Pode ser recolhido e vira um painel em telas pequenas. |
| **Busca** | Encontra projetos, proponentes, CNPJ e textos de contatos e observações. Funciona a partir de 2 letras. |
| **Sino** | Lista os alertas do dia. Cada alerta abre a tela correspondente. |
| **Seu nome** | Permite alterar a senha e sair. |
| **Aviso no topo** | Aparece quando a conexão com o sistema cai ou quando há versão nova. |

## Tabelas

As listas seguem o mesmo padrão:

- Clique no título de uma coluna para ordenar.
- Clique na linha para abrir o registro.
- Use **Exportar** para baixar o que está na tela em Excel, CSV ou PDF. A exportação depende do perfil.

## Alertas

O sistema avisa sobre:

- promessas vencidas e ações atrasadas;
- atividades programadas para hoje;
- projetos com saldo e sem contato recente;
- projetos executados e não pagos por completo;
- recebimentos acima da comissão, que viram crédito a conciliar;
- divergências entre as planilhas e possíveis duplicidades;
- alterações manuais de comissão nos últimos 30 dias;
- proponentes com saldo em mais de um projeto.

## Perfis de acesso

| Perfil | Para quem |
|---|---|
| **Administrador** | Quem cuida do sistema: regras, usuários, importação e backup |
| **Financeiro** | Quem cobra, lança recebimentos e faz a previsão |
| **Projetos** | Quem acompanha os projetos e registra contatos, sem mexer em valores |
| **Consulta** | Quem só precisa ver |

A matriz completa está em [Segurança](../seguranca.md#matriz-de-permissões).
