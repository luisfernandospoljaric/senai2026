# Atividade prática – Desenvolvimento Full Stack

**Projeto:** Sistema de Cadastro de Alunos  
**Nível:** Iniciante  
**Formato:** Individual ou em dupla

## 1. Situação-problema

Uma instituição de ensino precisa de um sistema simples para cadastrar e organizar as informações dos alunos. Atualmente, os dados são registrados manualmente, dificultando a consulta, alteração e exclusão de informações.

Sua missão é desenvolver um sistema web que permita realizar o gerenciamento dos alunos utilizando tecnologias Front-end e Back-end.

## 2. Objetivo

Construir uma aplicação Full Stack com operações de cadastro, consulta, edição e exclusão (CRUD), integrando uma interface web, uma API e um banco de dados relacional.

## 3. Requisitos funcionais

### Cadastro de alunos

O formulário deverá possuir os campos:

- Nome completo;
- E-mail;
- Idade;
- Curso;
- Data de matrícula.

### Listagem de alunos

O sistema deverá apresentar uma tabela contendo:

- ID;
- Nome;
- E-mail;
- Idade;
- Curso;
- Data de matrícula;
- Ações para editar e excluir.

### Operações obrigatórias

| Operação | Descrição |
|---|---|
| Cadastrar | Adicionar um novo aluno |
| Listar | Mostrar todos os alunos cadastrados |
| Buscar por ID | Consultar um aluno específico |
| Editar | Alterar os dados de um aluno |
| Excluir | Remover um aluno do sistema |

## 4. Tecnologias obrigatórias

| Tecnologia | Utilização |
|---|---|
| HTML5 | Estrutura da página |
| CSS3 | Estilização |
| JavaScript | Interatividade e requisições |
| Node.js | Ambiente de execução do servidor |
| Express | Criação da API |
| MySQL | Armazenamento dos dados |

## 5. Estrutura sugerida

Organize o projeto utilizando a arquitetura MVC:

```text
sistema-alunos/
├── config/
│   └── database.js
├── controllers/
│   └── alunoController.js
├── models/
│   └── alunoModel.js
├── routes/
│   └── alunoRoutes.js
├── public/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   └── index.html
├── database/
│   └── escola.sql
├── .env
├── .env.example
├── package.json
└── server.js
```

## 6. Banco de dados

Crie um banco de dados chamado `escola` e uma tabela chamada `alunos`, utilizando o SQL abaixo:

```sql
CREATE DATABASE escola;

USE escola;

CREATE TABLE alunos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL,
    idade INT NOT NULL,
    curso VARCHAR(100) NOT NULL,
    data_matricula DATE NOT NULL
);
```

## 7. Rotas da API

Implemente as seguintes rotas:

| Método HTTP | Rota | Função |
|---|---|---|
| GET | `/alunos` | Listar todos os alunos |
| GET | `/alunos/:id` | Buscar um aluno pelo ID |
| POST | `/alunos` | Cadastrar um aluno |
| PUT | `/alunos/:id` | Atualizar um aluno |
| DELETE | `/alunos/:id` | Excluir um aluno |

## 8. Regras e orientações

- Desenvolva o projeto utilizando MVC.
- Organize os arquivos em suas respectivas pastas.
- Comente os principais trechos do código.
- Não utilize `localStorage` para armazenar os alunos.
- Os dados devem ser persistidos no MySQL.
- O Front-end deverá consumir a API utilizando `fetch()`.
- Valide os campos obrigatórios antes de salvar.
- Exiba mensagens para operações realizadas e erros.
- O sistema deverá funcionar localmente.

---

## https://forms.cloud.microsoft/r/ZXaa9jmT9j