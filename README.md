Construção de tabelas e querries para projeto back-end utilizando MySql para linguagem SQL.

# SGP - Sistema Gerenciador de Projetos | Project Management System

Este repositório contém o script SQL responsável pela modelagem do banco de dados do **SGP (Sistema Gerenciador de Projetos)**.

The repository contains the SQL script responsible for modeling the database of the **SGP (Project Management System)**.

---

# 🇧🇷 Português

## Sobre o projeto

Este projeto apresenta a modelagem de banco de dados de um **Sistema Gerenciador de Projetos (SGP)**.

O objetivo é simular a **camada de dados de uma aplicação fullstack**, permitindo o gerenciamento de:

- usuários
- projetos
- tarefas

O banco foi desenvolvido utilizando **MySQL** e inclui:

- criação das tabelas
- definição de chaves primárias e estrangeiras
- inserção de dados de teste
- queries de consulta

---

## Tecnologias

- SQL
- MySQL
- Modelagem de Banco de Dados Relacional

---

## Estrutura do Banco de Dados

O banco de dados criado se chama:

BD_SGP

Ele é composto por três entidades principais:

- **usuarios**
- **projetos**
- **tarefas**

---

## Tabela: usuarios

Armazena os usuários do sistema.

Campos:

- id_usuario (Primary Key)
- nome
- cpf
- email
- data_nascimento
- status_usuario

Status possíveis:

- ATIVO
- INATIVO
- BLOQUEADO

---

## Tabela: projetos

Representa os projetos criados no sistema.

Campos:

- id_projeto (Primary Key)
- nome
- descricao
- data_inicio
- data_conclusao
- status_projeto
- responsavel (Foreign Key → usuarios)

Status possíveis:

- ATIVO
- CONCLUIDO
- CANCELADO

Cada projeto possui um **usuário responsável**.

---

## Tabela: tarefas

Representa as tarefas associadas aos projetos.

Campos:

- id_tarefa (Primary Key)
- titulo
- descricao
- data_criacao
- data_conclusao
- prioridade_tarefa
- status_tarefa
- id_projeto (Foreign Key → projetos)
- id_usuario (Foreign Key → usuarios)

Prioridades:

- BAIXA
- MEDIA
- ALTA

Status da tarefa:

- PENDENTE
- FAZENDO
- CONCLUIDA

Cada tarefa pertence a:

- um projeto
- um usuário

---

## Relacionamentos

Estrutura do banco:

Usuarios → Projetos → Tarefas

- Um usuário pode ser responsável por vários projetos
- Um projeto pode possuir várias tarefas
- Cada tarefa pertence a um projeto e a um usuário

---

## Queries de exemplo

Algumas consultas incluídas no script:

### Listar todos os usuários

```sql
SELECT * FROM usuarios;


Ver tarefas com nome do usuário e do projeto
SELECT t.id_tarefa, t.titulo, t.status_tarefa, t.prioridade_tarefa, 
u.nome AS Responsavel, 
p.nome AS Projeto
FROM tarefas t
JOIN usuarios u ON t.id_usuario = u.id_usuario
JOIN projetos p ON t.id_projeto = p.id_projeto;
Ver tarefas de um projeto específico
SELECT t.titulo, t.status_tarefa, t.prioridade_tarefa
FROM tarefas t
JOIN projetos p ON p.id_projeto = t.id_projeto
WHERE p.nome = 'Sistema financeiro';
```

