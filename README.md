# 👤 Serviço de Usuário

Microsserviço de **cadastro e autenticação** do ecossistema *Agendador de Tarefas*. Ele é a fonte da verdade sobre quem é o usuário: guarda os dados em PostgreSQL, protege as senhas com BCrypt e emite os tokens JWT que os demais serviços aceitam.

> Faz parte de um sistema com 4 repositórios: [`usuario`](https://github.com/moronioliveira/usuario) (este) · [`agendador-tarefas`](https://github.com/moronioliveira/agendador-tarefas) · [`notificacao`](https://github.com/moronioliveira/notificacao) · [`bff-agendador-tarefas`](https://github.com/moronioliveira/bff-agendador-tarefas). A visão geral e o diagrama do sistema inteiro estão no README do BFF.

## Fluxo de autenticação

```mermaid
sequenceDiagram
    autonumber
    actor C as Cliente
    participant U as Serviço de Usuário :8080
    participant DB as PostgreSQL
    participant A as Agendador de Tarefas :8081

    C->>U: POST /usuario (nome, email, senha)
    U->>DB: existsByEmail?
    U->>DB: grava usuário (senha com BCrypt)
    U-->>C: 200 UsuarioDTO

    C->>U: POST /usuario/login
    U->>U: AuthenticationManager valida credenciais
    U-->>C: "Bearer <JWT HS256, 1h>"

    C->>A: POST /tarefas + Authorization: Bearer JWT
    A->>U: GET /usuario?email=... (Feign, repassa o token)
    U-->>A: dados do usuário
    A-->>C: tarefa criada
```

## Decisões de projeto (e por quê)

| Decisão | Motivo |
|---|---|
| **Serviço de usuário separado** | Identidade é o domínio mais sensível. Isolar permite proteger, escalar e evoluir a autenticação sem tocar nas tarefas. |
| **JWT stateless (HS256, validade de 1h)** | Sem sessão em memória: qualquer instância valida o token sozinha e o serviço de tarefas consegue ler o e-mail do usuário direto do token. |
| **BCrypt para senhas** | Hash adaptativo com salt; a senha nunca é gravada nem devolvida em texto puro. |
| **PostgreSQL + JPA** | Usuário, endereços e telefones são dados relacionais com integridade (1 usuário → N endereços/telefones, com cascade). |
| **Camadas `controller → business → infrastructure`** | Controller só trata HTTP, regra de negócio fica em `business`, entidades e repositórios em `infrastructure`. DTOs + converters impedem expor a entidade (e o hash da senha) na API. |
| **Exceções próprias (`ConflictException`, `ResourceNotFoundException`)** | E-mail duplicado e recurso inexistente viram erros claros, sem vazar stack trace. |
| **Gradle + Java 21** | Toolchain fixa o JDK 21 (LTS), com *wrapper* para qualquer máquina buildar igual. |

## Stack

Java 21 · Spring Boot 4 · Spring Security · Spring Data JPA · PostgreSQL · JJWT 0.13 · Lombok · Gradle · GitHub Actions (build + testes em PR)

## Endpoints

| Método | Rota | Auth | O que faz |
|---|---|---|---|
| POST | `/usuario` | pública | Cadastra usuário (409 se o e-mail já existe) |
| POST | `/usuario/login` | pública | Autentica e devolve `Bearer <token>` |
| GET | `/usuario?email=` | JWT | Busca usuário por e-mail |
| PUT | `/usuario` | JWT | Atualiza os dados do dono do token |
| DELETE | `/usuario/{email}` | JWT | Remove usuário |
| POST | `/usuario/endereco` · `/usuario/telefone` | JWT | Cadastra endereço / telefone |
| PUT | `/usuario/endereco?id=` · `/usuario/telefone?id=` | JWT | Atualiza endereço / telefone |

## Como rodar localmente

Pré-requisitos: **JDK 21** e **PostgreSQL** (ou Docker).

```bash
# 1. banco
docker run -d --name pg-usuario -p 5432:5432 \
  -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=db_usuario postgres:16

# 2. código
git clone https://github.com/moronioliveira/usuario.git
cd usuario

# 3. variáveis de ambiente (nada de segredo fica no código)
export JWT_SECRET="uma-chave-com-no-minimo-32-caracteres-aqui"   # obrigatória
export DB_PASSWORD=postgres                                       # obrigatória
# opcionais: DB_URL (padrão jdbc:postgresql://localhost:5432/db_usuario), DB_USER (padrão postgres)

./gradlew bootRun        # sobe em http://localhost:8080
```

Testando o fluxo:

```bash
curl -X POST localhost:8080/usuario -H "Content-Type: application/json" \
  -d '{"nome":"Ana","email":"ana@exemplo.com","senha":"123456","enderecos":[],"telefone":[]}'

curl -X POST localhost:8080/usuario/login -H "Content-Type: application/json" \
  -d '{"email":"ana@exemplo.com","senha":"123456"}'
```

## Estado atual e próximos passos

Projeto de estudo evoluído com foco em arquitetura de microsserviços. Pontos que eu mesmo mapeei para melhorar:

- [x] Chave JWT, senha e URL do banco lidas de variáveis de ambiente (`JWT_SECRET`, `DB_PASSWORD`, `DB_URL`, `DB_USER`); sem a chave o serviço nem sobe.
- [ ] Cadastro sem `enderecos`/`telefone` ainda lança `NullPointerException`, e a resposta do cadastro devolve o hash da senha: ajustar o DTO de saída.
- [ ] Testes automatizados (hoje o CI compila e roda `./gradlew test`, mas ainda não há testes de regra de negócio).
- [ ] Validação de entrada com Bean Validation e handler global (`@ControllerAdvice`).
- [ ] Autorização: garantir que cada usuário só altere os próprios endereços/telefones.
- [ ] Dockerfile + `docker-compose` para subir o ecossistema inteiro com um comando.
