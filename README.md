# Biblioteca API

API REST para gerenciamento de biblioteca, desenvolvida com **Spring Boot**.

---

## 🛠️ Tecnologias Utilizadas

- Java 21
- Maven
- Spring Boot
- Spring Web
- Spring Data JPA
- Spring Validation
- Spring Boot DevTools

---

## ▶️ Como Executar

### Pré-requisitos

- Java 21 instalado
- Maven (ou utilizar o wrapper `./mvnw`)

### Execução

```bash
./mvnw spring-boot:run
```

A aplicação estará disponível em: `http://localhost:8080`

---

## 🔗 Endpoints da API

**Base URL:** `http://localhost:8080`

### 📖 Livros

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/api/livros` | Lista todos os livros |
| GET | `/api/livros/{id}` | Busca livro por ID |
| GET | `/api/livros/buscar?titulo=xxx` | Busca livros por título |
| POST | `/api/livros` | Cadastra um novo livro |
| DELETE | `/api/livros/{id}` | Remove livro por ID |

**Exemplo de requisição** — `POST /api/livros`:
```json
{
  "titulo": "Clean Code",
  "autor": "Robert C. Martin",
  "anoPublicacao": 2008,
  "isbn": "9780132350884",
  "disponivel": true
}
```

---

### 🧑‍💼 Autores

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/api/autores` | Lista todos os autores |
| GET | `/api/autores/{id}` | Busca autor por ID |
| POST | `/api/autores` | Cadastra um novo autor |
| DELETE | `/api/autores/{id}` | Remove autor por ID |

**Exemplo de requisição** — `POST /api/autores`:
```json
{
  "nome": "J.R.R. Tolkien",
  "nacionalidade": "Britânico",
  "dataNascimento": "1892-01-03"
}
```

---

## 🗂️ Dados de Exemplo Pré-cadastrados

### Livros

| # | Título |
|---|--------|
| 1 | Dom Casmurro |
| 2 | O Senhor dos Anéis |
| 3 | 1984 |

### Autores

| # | Nome |
|---|------|
| 1 | Machado de Assis |
| 2 | George Orwell |