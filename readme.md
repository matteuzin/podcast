# Podcast Manager API

## Descrição

Este projeto consiste em uma API REST desenvolvida em Node.js com TypeScript, sem uso de frameworks, com o objetivo de gerenciar episódios de podcasts por categorias.

A aplicação permite listar episódios e filtrá-los por nome do podcast.

---

## Funcionalidades

* Listar todos os episódios cadastrados
* Filtrar episódios por nome do podcast
* Retornar dados em formato JSON

---

## Tecnologias Utilizadas

* Node.js
* TypeScript
* TSX
* TSUP

---

## Como executar o projeto

### 1. Clonar o repositório

```bash
git clone LINK_DO_REPOSITORIO
```

### 2. Instalar dependências

```bash
npm install
```

### 3. Executar em modo desenvolvimento

```bash
npm run start:dev
```

Servidor disponível em:

```bash
http://localhost:3333
```

---

## Endpoints

### Listar episódios

```http
GET /api/list
```

---

### Filtrar por podcast

```http
GET /api/podcasts?podcastName=flow
```

---

## Processo realizado

Durante a execução do projeto, foram realizadas correções de configuração TypeScript, padronização de imports e ajustes nas rotas para garantir funcionamento adequado da API.

Também foram validados os endpoints e testado o retorno correto em JSON.

---

## Links úteis

* TypeScript: https://www.typescriptlang.org/
* Node.js: https://nodejs.org/

---
