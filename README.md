# Projeto Full-Stack: Lista de Tarefas

Este é um monorepo que contém uma aplicação completa de Lista de Tarefas (To-Do List).

## 🏛️ Arquitetura

O projeto é dividido em duas partes principais:

* **`/backend`**: Uma API RESTful desenvolvida com Java e Spring Boot.
* **`/frontend`**: Uma aplicação Single-Page Application (SPA) desenvolvida com Angular.

## 🚀 Como Executar

É necessário executar os dois projetos separadamente, em terminais diferentes.

### Para executar o Backend:
1. Navegue até a pasta `backend`.
2. Execute o comando `mvn spring-boot:run`.
3. A API estará disponível em `http://localhost:8080`.

### Para executar o Frontend:
1. Navegue até a pasta `frontend`.
2. Execute o comando `npm install` (apenas na primeira vez).
3. Execute o comando `ng serve`.
4. A aplicação estará disponível em `http://localhost:4200`.