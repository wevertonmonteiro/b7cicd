# B7CI/CD — Laboratório de CI/CD

![Node.js](https://img.shields.io/badge/Node.js-22-339933?logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04_LTS-E95420?logo=ubuntu&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?logo=tailscale&logoColor=white)
![Deploy](https://github.com/wevertonmonteiro/b7cicd/actions/workflows/deploy.yml/badge.svg?branch=main)
![CI](https://github.com/wevertonmonteiro/b7cicd/actions/workflows/ci.yml/badge.svg?branch=main)

API REST de tarefas em **Express + TypeScript**, utilizada como projeto-base do curso **Fundamentos de CI/CD da B7Web** e como laboratório prático de integração contínua, deploy automatizado e infraestrutura Linux.

## Sobre o projeto

Além das atividades propostas pelo curso, configurei uma infraestrutura própria de hospedagem utilizando um **Mac mini M4 como hospedeiro de um servidor Linux virtualizado com Multipass**.

Para permitir que os runners do GitHub Actions acessassem o servidor local, implementei uma rede privada com Tailscale, autenticação OAuth e conexão SSH por chaves, sem necessidade de contratar uma VPS externa ou abrir portas no roteador para o deploy.

O fluxo de deploy automatizado foi validado com sucesso.

## Tecnologias e ferramentas

| Categoria | Tecnologias |
|---|---|
| Aplicação | Node.js 22, Express, TypeScript |
| Qualidade de código | Jest, ESLint, TypeScript |
| Versionamento e CI/CD | Git, GitHub, GitHub Actions |
| Infraestrutura | Mac mini M4 (ARM64), Multipass, Ubuntu 22.04 LTS |
| Rede e autenticação | Tailscale, OAuth 2.0, SSH, Ed25519 |
| Automação e processos | Bash, NVM, PM2, systemd |

## Arquitetura da infraestrutura

```mermaid
flowchart TD
    A[Ambiente de desenvolvimento] -->|Push na main| B[GitHub]
    B --> C[GitHub Actions]
    subgraph CI[Build automatizado]
        C --> D[Instalar dependencias]
        D --> E[Build TypeScript]
    end
    E --> F[Tailscale - OAuth]
    F -->|SSH - TCP 22| G
    subgraph HOST[Mac mini M4 - ARM64]
        subgraph VM[Multipass - Ubuntu 22.04 LTS]
            G[Usuario deploy] --> H[deploy.sh]
            H --> I[Atualizar repositorio]
            I --> J[Instalar dependencias]
            J --> K[Build TypeScript]
            K --> L[Reiniciar PM2]
            L --> M[API REST]
        end
    end
```

O Mac mini funciona como máquina hospedeira, enquanto a máquina virtual Ubuntu atua como servidor de aplicação. O Tailscale conecta temporariamente o runner hospedado pelo GitHub à rede privada do servidor.

## Pipeline de CI/CD

Os workflows estão disponíveis em `.github/workflows/`:

| Arquivo | Finalidade |
|---|---|
| `ci.yml` | Integração contínua e validação do projeto |
| `deploy.yml` | Build e deploy automatizado via Tailscale e SSH |
| `deploy.sh` (na raiz do repositório) | Script de atualização e reinicialização da aplicação no servidor |

### Continuous Integration (CI)

O projeto disponibiliza verificações de lint, tipos, testes automatizados e compilação. O workflow de deploy executa a instalação de dependências e o build antes de iniciar o deploy.

### Continuous Deployment (CD)

Após um push na branch `main` e a conclusão bem-sucedida do build do workflow de deploy:

1. O runner autentica-se no Tailscale utilizando OAuth.
2. A conexão privada com o servidor é estabelecida.
3. O runner autentica-se via SSH como usuário `deploy`.
4. O script `deploy.sh` é executado remotamente.
5. O repositório é atualizado e as dependências são instaladas.
6. A aplicação TypeScript é compilada.
7. O processo `api` é reiniciado pelo PM2.

## Configuração do servidor

| Recurso | Configuração |
|---|---|
| Hospedeiro | Mac mini M4 |
| Arquitetura | ARM64 |
| Virtualização | Multipass |
| Sistema operacional | Ubuntu 22.04 LTS |
| Usuário de deploy | `deploy` |
| Diretório da aplicação | `/home/deploy/app` |
| Runtime | Node.js 22 via NVM |
| Processo PM2 | `api` |
| Inicialização automática | PM2 e systemd |
| Rede privada | Tailscale |

O setup inicial inclui a criação do usuário dedicado, configuração das chaves SSH, instalação do Node.js e PM2, clonagem do repositório, build inicial e configuração da inicialização automática. O script de deploy precisa estar presente no servidor antes da primeira execução automatizada.

O servidor deve estar ligado, conectado à internet e à rede Tailscale para receber deployments.

## Segurança

- Usuário dedicado para deploy, sem necessidade de executar o pipeline como root.
- Autenticação SSH com chaves Ed25519.
- Credenciais armazenadas no GitHub Actions Secrets.
- Comunicação criptografada através do Tailscale.
- Credencial OAuth com escopo de criação de Auth Keys e tag `tag:ci`.
- Política de acesso que restringe os runners identificados pela tag `tag:ci` à porta TCP 22 do servidor.
- Sem necessidade de exposição pública da porta SSH para o deploy.

### GitHub Actions Secrets

| Secret | Finalidade |
|---|---|
| `SSH_HOST` | Endereço do servidor na rede Tailscale |
| `SSH_PORT` | Porta do serviço SSH |
| `SSH_USER` | Usuário responsável pelo deploy |
| `SSH_PRIVATE_KEY` | Chave privada de autenticação SSH |
| `TS_OAUTH_CLIENT_ID` | Identificador do cliente OAuth |
| `TS_OAUTH_SECRET` | Segredo do cliente OAuth |

Os valores das credenciais não devem ser versionados no repositório.

## Desafios técnicos e soluções

| Desafio | Solução implementada |
|---|---|
| Acesso de um runner na nuvem a um servidor local | Rede privada Tailscale, sem redirecionamento de portas |
| Autenticação automatizada e controle de acesso | OAuth com escopo limitado, tag dedicada e autenticação SSH por chave |
| Script de deploy ausente na cópia do servidor | Sincronização inicial do repositório e validação manual do script antes de reexecutar o workflow |
| Persistência da aplicação após reinicialização | Configuração do PM2 com systemd |

## Rodando localmente

### Pré-requisitos

- Git
- Node.js 22 e npm

```bash
# 1. Clone o repositório
git clone https://github.com/wevertonmonteiro/b7cicd.git
cd b7cicd

# 2. Instale as dependências
npm install

# 3. Copie o arquivo de variáveis de ambiente
cp .env.example .env

# 4. Suba em modo de desenvolvimento (com hot reload)
npm run dev
```

A API ficará disponível em `http://localhost:3000`.

## Scripts disponíveis

| Comando | O que faz |
|---|---|
| `npm start` | Compila e sobe a aplicação |
| `npm run dev` | Sobe em modo watch, sem build manual |
| `npm run build` | Compila o TypeScript para a pasta `dist/` |
| `npm test` | Roda os testes |
| `npm run lint` | Verifica o código com ESLint |
| `npm run typecheck` | Verifica os tipos sem compilar (`tsc --noEmit`) |

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| GET | `/tasks` | Lista todas as tarefas |
| GET | `/tasks/:id` | Busca uma tarefa pelo ID |
| POST | `/tasks` | Cria uma tarefa |
| PUT | `/tasks/:id` | Atualiza uma tarefa |
| DELETE | `/tasks/:id` | Remove uma tarefa |

### `GET /tasks`

Retorna todas as tarefas.

**Response `200`**

```json
[
  { "id": 1, "title": "Estudar CI/CD", "done": false }
]
```

### `GET /tasks/:id`

Retorna uma tarefa pelo ID.

**Response `200`**

```json
{ "id": 1, "title": "Estudar CI/CD", "done": false }
```

**Response `404`**

```json
{ "error": "Task not found" }
```

### `POST /tasks`

Cria uma nova tarefa.

**Body**

```json
{ "title": "Configurar pipeline" }
```

**Response `201`**

```json
{ "id": 2, "title": "Configurar pipeline", "done": false }
```

**Response `400`** (título ausente ou vazio)

```json
{ "error": "Title is required" }
```

### `PUT /tasks/:id`

Atualiza o título e/ou o status de uma tarefa.

**Body** (todos os campos são opcionais)

```json
{ "title": "Novo título", "done": true }
```

**Response `200`**

```json
{ "id": 2, "title": "Novo título", "done": true }
```

### `DELETE /tasks/:id`

Remove uma tarefa.

**Response `204`** — sem corpo.

**Response `404`**

```json
{ "error": "Task not found" }
```

## Resultados e aprendizados

- Configuração de um ambiente Linux virtualizado em ARM64.
- Integração entre infraestrutura local e runners hospedados na nuvem.
- Automação de build e deploy utilizando GitHub Actions.
- Configuração de autenticação, rede privada e controle de acesso.
- Gerenciamento de processos e serviços Linux.
- Diagnóstico e resolução de falhas de conectividade e execução do pipeline.
- Validação bem-sucedida do deploy manual e automatizado.

## Próximas melhorias

- [ ] Adicionar health checks após o deploy.
- [ ] Implementar rollback automático e controle de concorrência.
- [ ] Fixar e verificar previamente a chave de identificação SSH do servidor.
- [ ] Investigar vulnerabilidades identificadas pelo npm audit e integrar análise de segurança ao pipeline.
- [ ] Implementar monitoramento e observabilidade.
- [ ] Experimentar deploy com Docker.

## Créditos

API original disponibilizada como material didático do curso **Fundamentos de CI/CD — B7Web**.

Adaptação da infraestrutura local, integração com Tailscale, configuração do ambiente de deploy e documentação por [Weverton Monteiro](https://github.com/wevertonmonteiro).

Projeto de finalidade educacional, utilizado como laboratório de Engenharia de Software e DevOps. Não representa uma infraestrutura de produção com alta disponibilidade.
