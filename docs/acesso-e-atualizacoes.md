# Acesso e atualizações

[Voltar ao início](../README.md)

A apresentação é pública e o sistema é privado. São dois repositórios:

| Repositório | Visibilidade | Conteúdo |
|---|---|---|
| Este | Público | Documentação e imagens com dados fictícios |
| Versões do sistema | Privado | Pacotes criptografados de cada versão |

## Chave de acesso renovável

O sistema instalado busca as versões novas no repositório privado com uma **chave de acesso** do GitHub.

- **Só lê:** a chave não altera nada e vale para um único repositório.
- **Vence:** o prazo é definido na criação.
- **Avisa antes:** o sistema mostra um aviso nos 15 dias anteriores ao vencimento.
- **Pode ser renovada:** a pessoa responsável gera uma nova chave e a cola em Configurações. Ela é conferida na hora e só é guardada se funcionar.
- **Pode ser revogada:** ao apagar a chave no GitHub, ela deixa de funcionar.

A chave controla o recebimento de versões. Com ela vencida, o sistema instalado continua abrindo e os dados seguem disponíveis. O acesso às telas e aos dados é controlado pelo login e pelo perfil de cada usuário.

## Atualização automática

```mermaid
flowchart TD
  A[Abrir o sistema] --> B{Há versão nova?}
  B -->|Não ou sem internet| F[Abre normalmente]
  B -->|Sim| C[Mostra as novidades e pergunta]
  C -->|Depois| F
  C -->|Atualizar| D[Confere assinatura e baixa o pacote]
  D --> E[Copia o banco e inicia a versão nova]
  E -->|Abriu| G[Pronto]
  E -->|Não abriu| H[Volta à versão e ao banco anteriores]
```

- Os pacotes são criptografados (AES-256-GCM) e a lista de versões é assinada (Ed25519). Um pacote alterado é recusado.
- Os dados da empresa ficam fora da pasta do programa e não são substituídos.
- No Windows, a instalação não pede senha de administrador.
