# 📌 API de Gestão de Funcionários (Spring Boot + Docker + MySQL)

## 📖 Sobre o Projeto

Este projeto consiste em uma aplicação completa de **gestão de funcionários**, desenvolvida com:

- Java + Spring Boot
- Spring Data JPA
- MySQL
- Docker + Docker Compose
- Deploy em máquina virtual (Azure)

A aplicação permite realizar operações completas de CRUD (Create, Read, Update, Delete) sobre funcionários, com interface web integrada.

---

## 🚀 Funcionalidades

- ✅ Cadastro de funcionários  
- ✅ Listagem de funcionários  
- ✅ Edição de dados  
- ✅ Exclusão de registros  
- ✅ Integração com banco MySQL  
- ✅ Interface web simples (HTML + Bootstrap)  
- ✅ API REST completa  
- ✅ Containerização com Docker  
- ✅ Deploy em nuvem  

---

## 🧱 Estrutura do Projeto

src/
├── main/
│ ├── java/com/checkpoint/api/
│ │ ├── controller/
│ │ ├── repository/
│ │ ├── model/
│ │ └── ApiApplication.java
│ └── resources/
│ ├── static/
│ │ └── index.html
│ └── application.properties


---

## 🐳 Docker

A aplicação roda com dois containers:

- `mysql-db` → Banco de dados MySQL  
- `checkpoint-api` → Aplicação Spring Boot  

### ▶️ Subir o projeto

```bash
docker compose up --build -d

# API de Gestão de Funcionários

## 📌 Sobre

Projeto desenvolvido com Spring Boot para gerenciamento de funcionários, permitindo operações básicas de cadastro, consulta, edição e exclusão.

---

## 🌐 Acesso à aplicação

Interface Web:

http://102.37.100.166:8080

---

## 🔗 Endpoints disponíveis

### Listar funcionários

GET  
http://102.37.100.166:8080/funcionarios

---

### Criar funcionário

POST  
http://102.37.100.166:8080/funcionarios

Body (JSON):

```json
{
  "nome": "João",
  "cargo": "Desenvolvedor",
  "salario": 3000
}
Atualizar funcionário

PUT
http://102.37.100.166:8080/funcionarios/{id}

Body (JSON):

{
  "nome": "João Silva",
  "cargo": "Desenvolvedor Senior",
  "salario": 5000
}
Deletar funcionário

DELETE
http://102.37.100.166:8080/funcionarios/{id}

⚙️ Tecnologias
Java
Spring Boot
MySQL
Docker
👨‍💻 Autor

Murillo Fernandes Carapia
