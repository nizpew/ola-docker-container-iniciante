# Olá Docker / Hello Docker

---

## 🇧🇷 Português

Este projeto é um exemplo prático de como criar e rodar **containers Docker** usando **Python** e **Flask**.  
Ele serve como base para aprender conceitos de containers, Dockerfile e Docker Compose.

### Estrutura do projeto

```

oladocker/
├── app.py           # Aplicação Python com Flask
├── requirements.txt # Dependências Python
├── Dockerfile       # Receita para construir a imagem Docker
└── docker-compose.yml # Orquestração do container

````

### Pré-requisitos

- Docker instalado no sistema
- Docker Compose instalado
- Conhecimentos básicos de terminal

### Como rodar

1. Construir a imagem e iniciar o container via Docker Compose:

```bash
docker-compose up -d
````

2. Verificar se o container está rodando:

```bash
docker ps
```

3. Abrir no navegador:

```
http://localhost:5000
```

Você verá a mensagem **"Olá, Docker!"**.

### Parar e remover containers

```bash
docker-compose down
```

---

## 🇺🇸 English

This project is a practical example of how to create and run **Docker containers** using **Python** and **Flask**.
It serves as a base for learning container concepts, Dockerfile, and Docker Compose.

### Project structure

```
oladocker/
├── app.py           # Python application using Flask
├── requirements.txt # Python dependencies
├── Dockerfile       # Recipe to build the Docker image
└── docker-compose.yml # Container orchestration
```

### Prerequisites

* Docker installed on your system
* Docker Compose installed
* Basic terminal knowledge

### How to run

1. Build the image and start the container using Docker Compose:

```bash
docker-compose up -d
```

2. Check if the container is running:

```bash
docker ps
```

3. Open in your browser:

```
http://localhost:5000
```

You will see the message **"Olá, Docker!"**.

### Stop and remove containers

```bash
docker-compose down
```

```

