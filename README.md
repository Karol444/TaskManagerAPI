# Task Manager API

API REST desenvolvida em **C# com ASP.NET Core** para gerenciamento de tarefas.

Este é um projeto de estudo que criei a partir de um bootcamp da **DIO (Digital Innovation One)** e que revisitei depois para organizar melhor o código e a documentação. A ideia foi praticar, na prática, como estruturar uma API back-end em camadas, separando as responsabilidades de cada parte do projeto.

## 🚀 Tecnologias utilizadas

* C#
* ASP.NET Core Web API
* Entity Framework Core
* SQL Server / SQLite
* AutoMapper (mapeamento entre entidades e DTOs)
* Swagger (documentação e teste dos endpoints)
* Injeção de Dependência

## 📁 Estrutura do projeto

O projeto segue uma arquitetura em camadas:

```
TaskManagerAPI
│
├── Controllers   → recebem as requisições HTTP e retornam as respostas
├── Services      → concentram as regras de negócio
├── Repositories  → acesso aos dados (com suas interfaces)
├── DTOs          → objetos de transferência de dados
├── Models        → entidades do domínio
├── Data          → contexto do Entity Framework Core
└── Middlewares   → tratamento de requisições e exceções
```

Essa separação ajuda a manter o código mais organizado e fácil de manter: cada camada tem um papel bem definido, e os DTOs evitam expor as entidades diretamente nas respostas da API.

## ▶️ Como executar o projeto

Pré-requisito: ter o **.NET SDK** instalado.

```bash
git clone https://github.com/Karol444/TaskManagerAPI.git
cd TaskManagerAPI
dotnet run
```

Depois de subir a aplicação, a documentação interativa fica disponível no Swagger:

```
http://localhost:5261/swagger
```

## 🎯 Objetivo do projeto

Praticar conceitos importantes do desenvolvimento back-end com .NET:

* Arquitetura em camadas (Controller, Service e Repository)
* Entity Framework Core e acesso a banco de dados
* DTOs e AutoMapper
* Middlewares e tratamento de exceções
* Injeção de dependência
* Documentação de API com Swagger

## 📚 O que eu aprendi

Com este projeto, aprendi a organizar uma API de forma mais profissional, entendendo o papel de cada camada e como elas se comunicam. Também pratiquei o uso de DTOs para controlar o que a API recebe e devolve, o mapeamento com AutoMapper e a configuração de middlewares para tratar erros de forma centralizada. Revisitar o projeto depois do bootcamp foi importante para enxergar o que podia ser melhorado e deixar o código e a documentação mais claros.

## 👩‍💻 Autora

**Karolina Pereira**

* GitHub: [@Karol444](https://github.com/Karol444)
* LinkedIn: [karolina-pereira](https://www.linkedin.com/in/karolina-pereira-1662881a9/)

---

*Projeto de estudo desenvolvido durante bootcamp da DIO e revisitado para melhorias de organização e documentação.*
