# 🏎️ Formula 1 API - Fastify

Uma API simples desenvolvida com **Fastify** que fornece informações sobre **equipes** e **pilotos** da temporada 2025 da Fórmula 1.

---

## 🚀 Tecnologias

- [Node.js](https://nodejs.org/)
- [Fastify](https://fastify.dev/)
- [@fastify/cors](https://github.com/fastify/fastify-cors)
- TypeScript (opcional)

---

## 📂 Estrutura do Projeto

```

formula1-api/
├── node_modules/
├── package.json
├── app.js (ou app.ts)
└── README.md

```

## ⚙️ Instalação e Execução

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/Sousa-gf/FAST-API-NODEJS-FASTIFY.git
   cd formula1-api
   ```

````

2. **Instale as dependências:**

   ```bash
   npm install
````

3. **Execute o servidor:**

   ```bash
   node app.js
   ```

   Ou, se estiver usando TypeScript:

   ```bash
   tsx app.ts
   ```

4. O servidor será iniciado em:

   ```
   http://localhost:3333
   ```

---

## 🌍 Endpoints

### 🔹 **GET /teams**

Retorna todas as equipes da Fórmula 1.

#### Exemplo de resposta:

```json
{
  "teams": [
    {
      "id": 1,
      "name": "Red Bull Racing",
      "base": "Milton Keynes, United Kingdom"
    },
    { "id": 2, "name": "Mercedes", "base": "Brackley, United Kingdom" },
    { "id": 3, "name": "Ferrari", "base": "Maranello, Italy" }
  ]
}
```

---

### 🔹 **GET /drivers**

Retorna todos os pilotos da Fórmula 1.

#### Exemplo de resposta:

```json
{
  "drivers": [
    { "id": 1, "name": "Max Verstappen", "team": "Red Bull Racing" },
    { "id": 2, "name": "Sergio Pérez", "team": "Red Bull Racing" },
    { "id": 3, "name": "Lewis Hamilton", "team": "Ferrari" }
  ]
}
```

---

### 🔹 **GET /drivers/:id**

Retorna informações de um piloto específico, filtrado por `id`.

#### Exemplo de requisição:

```
GET /drivers/1
```

#### Exemplo de resposta:

```json
{
  "driver": {
    "id": 1,
    "name": "Max Verstappen",
    "team": "Red Bull Racing"
  }
}
```

#### Caso o piloto não exista:

```json
{
  "message": "Driver Not Found"
}
```

---

## 🧩 Funcionalidades

✅ Listagem de todas as equipes
✅ Listagem de todos os pilotos
✅ Busca de piloto por ID
✅ Suporte a CORS para acesso livre a partir de qualquer front-end

---

## 🧠 Aprendizados

Este projeto demonstra como criar uma API simples e performática com **Fastify**, utilizando:

- Rotas dinâmicas com parâmetros
- Manipulação de respostas JSON
- Configuração de CORS
- Estrutura clara e escalável para futuras implementações (ex: banco de dados, autenticação, etc.)

---

## 💡 Melhorias Futuras

- Adicionar endpoint `/teams/:id`
- Integrar com banco de dados (PostgreSQL, MongoDB, etc.)
- Criar documentação com Swagger ou Redoc
- Adicionar testes automatizados

---

## 👨‍💻 Autor

**Gabriel Sousa**
🔗 [GitHub](https://github.com/Sousa-gf)
🔗 [LinkedIn](https://www.linkedin.com/in/gabriel-sousa-1381b91b0/)

---

🟢 _Projeto desenvolvido para fins de estudo e prática com Fastify e APIs REST._
