# 📝 TODO List API

**Uma API REST robusta para gerenciamento de tarefas pessoais**

## 📋 **Descrição do Projeto**

Esta é uma aplicação backend completa para gerenciamento de tarefas (TODO List) desenvolvida com **Spring Boot**. O projeto demonstra a implementação de uma arquitetura REST bem estruturada, com autenticação JWT, validações, tratamento de erros e boas práticas de desenvolvimento.

O foco está em criar uma base sólida que pode ser expandida e serve como demonstração de competências técnicas em desenvolvimento Java backend.

---

## 🎯 **Objetivos de Aprendizado**

- ✅ Implementar **API REST** seguindo padrões RESTful
- ✅ Aplicar **autenticação e autorização** com Spring Security + JWT
- ✅ Trabalhar com **JPA/Hibernate** e banco de dados relacional
- ✅ Implementar **validações** e **tratamento de exceções**
- ✅ Criar **testes automatizados** (unitários e integração)
- ✅ **Documentar API** adequadamente
- ✅ **Containerizar** aplicação com Docker

---

## 📋 **Requisitos Funcionais**

### **👤 Gestão de Usuários**
- [ ] **RF01** - Usuário pode se cadastrar no sistema
- [ ] **RF02** - Usuário pode fazer login no sistema
- [ ] **RF03** - Sistema deve gerar e validar tokens JWT
- [ ] **RF04** - Usuário pode atualizar suas informações pessoais

### **📝 Gestão de Tarefas**
- [ ] **RF05** - Usuário pode criar uma nova tarefa
- [ ] **RF06** - Usuário pode listar suas tarefas
- [ ] **RF07** - Usuário pode visualizar detalhes de uma tarefa específica
- [ ] **RF08** - Usuário pode atualizar uma tarefa existente
- [ ] **RF09** - Usuário pode excluir uma tarefa
- [ ] **RF10** - Usuário pode marcar tarefa como concluída/pendente
- [ ] **RF11** - Usuário pode filtrar tarefas por status (pendente/concluída)
- [ ] **RF12** - Usuário pode buscar tarefas por título/descrição

---

## ⚙️ **Regras de Negócio**

### **🔐 Autenticação e Segurança**
- **RN01** - Email deve ser único no sistema
- **RN02** - Senha deve ter no mínimo 6 caracteres
- **RN03** - Token JWT deve expirar em 24 horas
- **RN04** - Usuário só pode acessar suas próprias tarefas
- **RN05** - Endpoints protegidos exigem token válido

### **📝 Tarefas**
- **RN06** - Título da tarefa é obrigatório (máx. 100 caracteres)
- **RN07** - Descrição é opcional (máx. 500 caracteres)
- **RN08** - Tarefa criada sempre inicia com status "PENDENTE"
- **RN09** - Data de criação é automaticamente definida
- **RN10** - Usuário não pode criar tarefas para outros usuários
- **RN11** - Tarefa excluída não pode ser recuperada

---

## 🗄️ **Modelo de Dados**

### **Entidade: User**
```
- id (Long) - PK, auto increment
- name (String) - nome completo, obrigatório
- email (String) - único, obrigatório
- password (String) - hash da senha, obrigatório
- createdAt (LocalDateTime) - data de criação
- updatedAt (LocalDateTime) - data de atualização
```

### **Entidade: Task**
```
- id (Long) - PK, auto increment
- title (String) - título, obrigatório, max 100 chars
- description (String) - opcional, max 500 chars
- status (TaskStatus) - PENDING/COMPLETED
- userId (Long) - FK para User, obrigatório
- createdAt (LocalDateTime) - data de criação
- updatedAt (LocalDateTime) - data de atualização
```

### **Enum: TaskStatus**
```
- PENDING
- COMPLETED
```

---

## 🛠️ **Stack Técnica**

### **Backend**
- **Java 17**
- **Spring Boot 3.x**
- **Spring Security** (JWT Authentication)
- **Spring Data JPA**
- **Hibernate**
- **Bean Validation**

### **Banco de Dados**
- **PostgreSQL** (produção)
- **H2** (testes)

### **Testes**
- **JUnit 5**
- **Mockito**
- **TestContainers** (testes de integração)

### **Documentação**
- **SpringDoc OpenAPI** (Swagger)

### **DevOps**
- **Docker** & **Docker Compose**
- **Maven**

---

## 🌐 **Endpoints da API**

### **🔐 Autenticação**
```
POST   /api/auth/register     - Cadastrar usuário
POST   /api/auth/login        - Login do usuário
POST   /api/auth/refresh      - Renovar token
```

### **👤 Usuários**
```
GET    /api/users/me          - Dados do usuário logado
PUT    /api/users/me          - Atualizar dados do usuário
```

### **📝 Tarefas**
```
GET    /api/tasks             - Listar tarefas (com filtros)
POST   /api/tasks             - Criar nova tarefa
GET    /api/tasks/{id}        - Buscar tarefa por ID
PUT    /api/tasks/{id}        - Atualizar tarefa
DELETE /api/tasks/{id}        - Excluir tarefa
PATCH  /api/tasks/{id}/toggle - Alternar status da tarefa
```

### **📊 Parâmetros de Consulta**
```
GET /api/tasks?status=PENDING          - Filtrar por status
GET /api/tasks?search=estudar          - Buscar por texto
GET /api/tasks?page=0&size=10          - Paginação
```

---

## 🚀 **Como Executar**

### **Pré-requisitos**
- Java 17+
- Docker & Docker Compose
- Maven 3.8+

### **1. Clonar o repositório**
```bash
git clone https://github.com/seu-usuario/todo-list-api.git
cd todo-list-api
```

### **2. Executar com Docker**
```bash
docker-compose up -d
```

### **3. Executar localmente**
```bash
mvn clean install
mvn spring-boot:run
```

### **4. Acessar a aplicação**
- **API:** http://localhost:8080
- **Swagger UI:** http://localhost:8080/swagger-ui.html
- **H2 Console:** http://localhost:8080/h2-console (perfil dev)

---

## 🧪 **Executar Testes**

```bash
# Todos os testes
mvn test

# Apenas testes unitários
mvn test -Dtest="**/*UnitTest"

# Apenas testes de integração
mvn test -Dtest="**/*IntegrationTest"

# Com relatório de cobertura
mvn test jacoco:report
```

---

## 📚 **Documentação da API**

A documentação completa da API está disponível via **Swagger UI** quando a aplicação estiver rodando:

👉 **http://localhost:8080/swagger-ui.html**

---

## 🏗️ **Arquitetura do Projeto**

```
src/main/java/
├── config/           # Configurações (Security, CORS, etc.)
├── controller/       # Controllers REST
├── dto/              # DTOs (Request/Response)
├── entity/           # Entidades JPA
├── exception/        # Tratamento de exceções
├── repository/       # Repositories (Spring Data)
├── security/         # JWT, UserDetails, etc.
├── service/          # Regras de negócio
└── util/             # Utilitários

src/test/java/
├── integration/      # Testes de integração
├── unit/             # Testes unitários
└── util/             # Utilitários para testes
```

---

## 🚧 **Status do Desenvolvimento**

- [ ] **Fase 1:** Estrutura básica + Autenticação JWT
- [ ] **Fase 2:** CRUD de tarefas + Validações
- [ ] **Fase 3:** Filtros e buscas + Paginação
- [ ] **Fase 4:** Testes automatizados + Documentação
- [ ] **Fase 5:** Docker + Deploy

---

## 🎯 **Próximas Melhorias**

- [ ] Notificações por email
- [ ] Categorias de tarefas
- [ ] Lembretes/alertas
- [ ] API de estatísticas
- [ ] Upload de anexos
- [ ] Integração com calendário

---
## 📄 **Licença**

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.