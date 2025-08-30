# Desafio Node.js

Uma API REST para gerenciamento de cursos e usuários, desenvolvida com Node.js, TypeScript e Fastify.

## 📋 Visão Geral

Este projeto é uma API para um sistema de gerenciamento de cursos onde:

- **Usuários** podem se cadastrar como estudantes ou gerentes
- **Gerentes** podem criar e gerenciar cursos
- **Estudantes** podem visualizar cursos disponíveis e se inscrever
- Sistema de autenticação JWT stateless
- Documentação automática da API com Swagger/Scalar

## 🚀 Tecnologias Utilizadas

### Backend

- **Node.js** - Runtime JavaScript
- **TypeScript** - Superset tipado do JavaScript
- **Fastify** - Framework web rápido e eficiente
- **Zod** - Validação de schemas e tipagem
- **JWT** - Autenticação stateless com JSON Web Tokens
- **Argon2** - Hash seguro de senhas

### Banco de Dados

- **PostgreSQL** - Banco de dados relacional
- **Drizzle ORM** - ORM moderno com excelente DX
- **Drizzle Kit** - Ferramenta para migrations e studio

### Documentação

- **Swagger/OpenAPI** - Especificação da API
- **Scalar API Reference** - Interface moderna para documentação

### Testes

- **Vitest** - Framework de testes rápido
- **Supertest** - Testes de integração HTTP
- **@faker-js/faker** - Geração de dados fictícios

### DevOps

- **Docker** - Containerização
- **Docker Compose** - Orquestração de containers

## 📁 Estrutura do Projeto

```
src/
├── @types/           # Definições de tipos TypeScript
├── database/         # Configuração do banco e schemas
├── routes/           # Rotas da API
│   └── hooks/        # Middlewares de autenticação
├── tests/            # Utilitários para testes
│   └── factories/    # Factories para criação de dados
├── utils/            # Funções utilitárias
├── app.ts           # Configuração do Fastify
└── server.ts        # Inicialização do servidor
```

## 🛠️ Como Rodar Localmente

### Pré-requisitos

- Node.js 22+
- Docker e Docker Compose
- Git

### 1. Clone o repositório

```bash
git clone <url-do-repositorio>
cd desafio_node
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Configure as variáveis de ambiente

Copie o arquivo `.env` e ajuste se necessário:

```bash
NODE_ENV="development"
DATABASE_URL="postgres://postgres:postgres@localhost:5432/desafio"
JWT_SECRET="281c247b-1f7b-4c10-9984-a614710d6bd3"
```

### 4. Inicie o banco de dados

```bash
docker-compose up -d
```

### 5. Execute as migrations

```bash
npm run db:migrate
```

### 6. (Opcional) Popule o banco com dados fictícios

```bash
npm run db:seed
```

### 7. Inicie o servidor de desenvolvimento

```bash
npm run dev
```

A API estará disponível em `http://localhost:3333`

## 📚 Documentação da API

Com o servidor rodando, acesse:

- **Documentação Interativa**: `http://localhost:3333/docs`
- **Drizzle Studio**: Execute `npm run db:studio` e acesse `https://local.drizzle.studio`

## 🧪 Executando Testes

```bash
# Executar todos os testes com coverage
npm test

# Executar testes em modo watch
npx vitest

# Ver relatório de coverage
npx vitest --coverage
```

## 📝 Scripts Disponíveis

```bash
npm run dev          # Inicia servidor em modo desenvolvimento
npm run db:generate  # Gera migrations do Drizzle
npm run db:migrate   # Executa migrations
npm run db:studio    # Abre Drizzle Studio
npm run db:seed      # Popula banco com dados fictícios
npm test            # Executa testes com coverage
```

## 🐳 Docker

### Construir a imagem

```bash
docker build -t desafio-node .
```

### Executar com Docker Compose

```bash
docker-compose up
```

## 🔐 Autenticação

A API utiliza JWT para autenticação. Para acessar rotas protegidas:

1. Faça login via `POST /sessions`
2. Use o token retornado no header `Authorization: Bearer <token>`

## 👥 Tipos de Usuário

- **student**: Pode visualizar cursos e se inscrever
- **manager**: Pode criar e gerenciar cursos (além das permissões de student)

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença ISC.
