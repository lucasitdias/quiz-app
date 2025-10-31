
---

# 📚 Quiz App — Sistema de Perguntas e Respostas com Pontuação

Este projeto é uma API REST desenvolvida com Node.js, TypeScript e PostgreSQL (via Docker), que permite cadastrar perguntas, executar quizzes e registrar pontuação de usuários. Todos os testes foram validados com sucesso via Insomnia.

---

## 🎯 Objetivo do Projeto

A aplicação tem o propósito de:

- Criar um sistema de perguntas e respostas com pontuação
- Cadastrar perguntas e respostas
- Executar quizzes e validar respostas
- Registrar nome e pontuação do usuário
- Persistir dados com PostgreSQL via Docker
- Testar endpoints com Insomnia

---

## 📦 Pré-requisitos

Antes de iniciar, você precisa ter instalado:

- [Node.js](https://nodejs.org/)
- [Docker](https://www.docker.com/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop) (Windows/Linux)
- [Insomnia](https://insomnia.rest/download)
- Git (opcional, para clonar o projeto)

---

## 📂 Estrutura do Projeto

Ao clonar ou descompactar o projeto, você encontrará algo semelhante a:

```
QUIZ-APP/
├── src/
│   ├── controllers/
│   │   ├── QuestionController.ts
│   │   ├── QuizController.ts
│   │   └── UserController.ts
│   ├── database/
│   │   └── data-source.ts
│   ├── models/
│   │   ├── Question.ts
│   │   └── User.ts
│   ├── routes/
│   │   └── index.ts
│   ├── services/
│   │   └── QuizService.ts
├── .env
├── docker-compose.yml
├── package.json
├── tsconfig.json
├── README.md
```

---

## 📥 Instalação das Dependências

Navegue até a pasta do projeto e execute:

```bash
npm install
```

---

## ⚙️ Configuração do TypeScript

Certifique-se de que o arquivo `tsconfig.json` contenha:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "CommonJS",
    "rootDir": "./src",
    "outDir": "./dist",
    "strict": true,
    "esModuleInterop": true,
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

---

## 🐳 Instalação do Docker e PostgreSQL

### Linux Mint

```bash
sudo apt update
sudo apt install docker.io
sudo systemctl start docker
sudo systemctl enable docker
```

### Windows

1. Baixe e instale o [Docker Desktop](https://www.docker.com/products/docker-desktop)
2. Reinicie o sistema se necessário
3. Verifique com `docker --version`

### Subir o banco PostgreSQL

Você pode usar o comando abaixo ou o arquivo `docker-compose.yml`:

```bash
docker run -d \
  --name quiz-db \
  -e POSTGRES_USER=quizuser \
  -e POSTGRES_PASSWORD=123@Mudar \
  -e POSTGRES_DB=quizdb \
  -p 5432:5432 \
  postgres:latest
```

---

## 📄 Arquivos de Configuração

### `.env`

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=quizuser
DB_PASSWORD=123@Mudar
DB_NAME=quizdb
```

### `docker-compose.yml`

```yaml
version: "3.8"

services:
  postgres:
    image: postgres:latest
    container_name: quiz-db
    restart: always
    environment:
      POSTGRES_USER: quizuser
      POSTGRES_PASSWORD: 123@Mudar
      POSTGRES_DB: quizdb
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

### `package.json`

```json
{
  "name": "quiz-app",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "description": "",
  "dependencies": {
    "dotenv": "^17.2.3",
    "express": "^5.1.0",
    "pg": "^8.16.3",
    "reflect-metadata": "^0.2.2",
    "typeorm": "^0.3.27"
  },
  "devDependencies": {
    "@types/express": "^5.0.5",
    "@types/node": "^24.9.2",
    "ts-node-dev": "^2.0.0",
    "typescript": "^5.9.3"
  }
}
```

---

## 🚀 Como Executar o Projeto

1. Clone o repositório:

```bash
git clone https://github.com/seu-usuario/quiz-app.git
cd quiz-app
```

2. Configure o `.env` conforme acima

3. Inicie o servidor:

```bash
npx ts-node-dev src/index.ts
```

---

## 🧾 Verificando os Dados no Banco

Acesse o contêiner PostgreSQL:

```bash
docker exec -it quiz-db psql -U quizuser -d quizdb
```

Comandos úteis:

```sql
SELECT * FROM question;
SELECT * FROM user;
```

---

## ✅ Testes Manuais com Insomnia

### Instalação

- Baixe em: [https://insomnia.rest/download](https://insomnia.rest/download)

### Endpoints para testar

| Método | Endpoint     | Descrição                        |
|--------|--------------|----------------------------------|
| POST   | `/questions` | Cadastra pergunta                |
| GET    | `/questions` | Lista perguntas                  |
| POST   | `/users`     | Cadastra usuário com pontuação   |
| GET    | `/users`     | Lista usuários                   |
| POST   | `/quiz`      | Executa quiz e calcula pontuação |

### Exemplos de requisição

**Cadastrar pergunta:**

```json
{
  "text": "Qual a capital do Brasil?",
  "answer": "Brasília",
  "points": 10
}
```

**Executar quiz:**

```json
{
  "name": "Lucas",
  "answers": [
    { "id": 1, "answer": "Brasília" },
    { "id": 2, "answer": "Maurício" }
  ]
}
```

<img width="1901" height="1077" alt="image" src="https://github.com/user-attachments/assets/8e2749a7-698f-4af4-86b4-8756809fa59b" />

---

## 📌 Observações

- Certifique-se de que o contêiner PostgreSQL esteja ativo antes de iniciar o servidor
- O projeto utiliza TypeORM para abstração do banco
- Os testes foram realizados com sucesso e validados via Insomnia
- As imagens dos testes estão incluídas no repositório para referência

---

## 🔗 Repositório

https://github.com/lucasitdias/quiz-app

---

## 👥 Autores

- RA: 2502913 — Allan Keiji Kimura
- RA: 2500298 — Evillyn Ghiovana de Oliveira Galvão
- RA: 2502267 — Lucas Luigi Dias Custodio
- RA: 2411833 — Luiz Diego Pavan
- RA: 2502501 — Gustavo Nascimento Teixeira

---

