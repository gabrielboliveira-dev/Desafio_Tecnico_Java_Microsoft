# Desafio Técnico: Microsoft - Autenticação JWT 🔐

## 📝 Contexto
Em APIs modernas (REST), o servidor não guarda sessão (Stateless). O usuário faz login uma vez e recebe um "crachá" digital (Token JWT). Para acessar rotas privadas, ele deve apresentar esse crachá no cabeçalho da requisição.

## 🚀 Requisitos Funcionais
1.  **Endpoint Público:** Qualquer um pode acessar (ex: `/welcome`, `/auth/login`).
2.  **Login:** Recebe usuário/senha e retorna um Token JWT assinado.
3.  **Endpoint Privado:** Só acessível com Token válido (ex: `/admin`).
4.  **Filtro de Segurança:** Interceptar todas as requisições para validar o token antes de chegar ao Controller.

## 🧠 Conceitos-Chave & Arquitetura
* **JWT (JSON Web Token):** Um padrão para transmitir informações de forma segura e compacta.
* **Spring Security Filter Chain:** A cadeia de filtros onde inserimos nossa lógica de verificação.
* **UserDetailsService:** Interface do Spring para carregar dados do usuário.

## 🛠️ Tecnologias
* Java 17 / Spring Boot 3 (Security 6)
* JJWT (Java JWT Library)

## 🔌 Endpoints
* `POST /auth/login`: Gera o token.
* `GET /public`: Aberto.
* `GET /private`: Requer Header `Authorization: Bearer <token>`.