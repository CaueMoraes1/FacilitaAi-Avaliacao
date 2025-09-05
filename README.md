# FacilitaAi

<p align="center">
  <img src="facilita-ai-project/assets/Logo.png" alt="Logo FacilitaAi" width="200"/>
</p>

Bem-vindo ao projeto **FacilitaAi**! Este repositório contém o código do sistema completo, incluindo o backend (Spring Boot), frontend (Vue.js) e configurações de infraestrutura via Docker Compose.

## Estrutura do Projeto

- **Backend:** Spring Boot (Java)
  - Localização: `facilita-ai-project/back-facilita_ai`
- **Frontend:** Vue.js
  - Localização: `FRONT-Facilita-ai`
- **Infraestrutura:** Docker Compose para orquestração dos serviços
  - Arquivo: `docker-compose.yml`

## Como executar o projeto

1. **Pré-requisitos:**
   - Docker e Docker Compose instalados

2. **Build e execução:**
   ```sh
   docker compose up --build
   ```
   Isso irá subir os serviços de banco de dados, backend e frontend.

3. **Acesso:**
   - **Frontend:** [http://localhost:8081](http://localhost:8081)
   - **Backend:** [http://localhost:9090](http://localhost:9090)
   - **Banco de Dados:** Porta 5432

## Tecnologias Utilizadas

- **Backend:** Java, Spring Boot, Maven
- **Frontend:** Vue.js, JavaScript
- **Banco de Dados:** PostgreSQL
- **Infraestrutura:** Docker, Docker Compose

## Organização dos Diretórios

```
facilita-ai-project/
  back-facilita_ai/   # Backend Spring Boot
  assets/             # Logo e outros arquivos
FRONT-Facilita-ai/    # Frontend Vue.js
```

## Contribuição

Sinta-se à vontade para abrir issues e pull requests!

> Projeto desenvolvido por PET-Sistemas - UFMS
