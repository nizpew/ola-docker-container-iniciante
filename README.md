# Olá Docker / Hello Docker

## 🇧🇷 Português

Este é um projeto simples para aprender a criar e rodar containers Docker usando Python e Flask.  
O container exibe uma mensagem "Olá, Docker!" em um servidor web local.

### Estrutura do projeto

```

oladocker/
├── app.py           # Aplicação Python com Flask
├── requirements.txt # Dependências Python
└── Dockerfile       # Receita para construir a imagem Docker

````

### Pré-requisitos

- Docker instalado no sistema
- Conhecimentos básicos de terminal

### Como rodar

1. Construir a imagem Docker:

```bash
docker build -t oladocker:1.0 .
````

2. Rodar o container:

```bash
docker run -d -p 5000:5000 -m 100m oladocker:1.0
```

3. Abrir no navegador:

```
http://localhost:5000
```

---

## 🇺🇸 English

This is a simple project to learn how to create and run Docker containers using Python and Flask.
The container displays a "Olá, Docker!" message on a local web server.

### Project structure

```
oladocker/
├── app.py           # Python application using Flask
├── requirements.txt # Python dependencies
└── Dockerfile       # Recipe to build the Docker image
```

### Prerequisites

* Docker installed on your system
* Basic terminal knowledge

### How to run

1. Build the Docker image:

```bash
docker build -t oladocker:1.0 .
```

2. Run the container:

```bash
docker run -d -p 5000:5000 -m 100m oladocker:1.0
```

3. Open in your browser:

```
http://localhost:5000
```

```

---
