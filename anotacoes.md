# 📚 Biblioteca da Escola — Relacionamento entre Tabelas (JOIN)

Atividade prática de banco de dados relacional utilizando **SQL** para gerenciar alunos e empréstimos de livros da biblioteca escolar por meio de chave estrangeira e consultas com `INNER JOIN` e `LEFT JOIN`.

## 🚀 Funcionalidades e Conceitos Praticados

- ✅ Criação de banco de dados e tabelas relacionadas (`alunos` e `emprestimos`)
- ✅ Uso de chave primária (`PRIMARY KEY`) e chave estrangeira (`FOREIGN KEY`)
- ✅ Inserção de 15 alunos e 10 empréstimos (deixando 5 alunos sem livros emprestados)
- ✅ Consulta geral das tabelas (`SELECT`)
- ✅ Relacionamento com `INNER JOIN` e `LEFT JOIN`
- ✅ Filtro de registros sem correspondência (`IS NULL`)
- ✅ Teste de integridade referencial com `FOREIGN KEY`

## 🛠️ Tecnologias utilizadas

- SQL (MySQL / MariaDB)
- Relacionamento entre Tabelas (`FOREIGN KEY`)
- Consultas com `JOIN` (`INNER JOIN` e `LEFT JOIN`)

## 📂 Estrutura do projeto

```text
biblioteca-join/
│
├── script.sql
└── README.md
```

---

# 🗄️ Parte 1 – Montar o Banco de Dados

Crie o banco de dados `biblioteca_escola`, as tabelas `alunos` e `emprestimos`, e insira os **15 alunos** e **10 empréstimos** (com 5 alunos sem nenhum livro):

```sql
CREATE DATABASE biblioteca_escola;
USE biblioteca_escola;

CREATE TABLE alunos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL
);

CREATE TABLE emprestimos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    livro VARCHAR(150) NOT NULL,
    id_aluno INT NOT NULL,
    FOREIGN KEY (id_aluno) REFERENCES alunos(id)
);

-- Inserindo 15 alunos
INSERT INTO alunos (nome) VALUES
('Ana Clara'),
('Bruno Silva'),
('Carlos Eduardo'),
('Daniela Souza'),
('Eduardo Lima'),
('Fernanda Alves'),
('Gabriel Santos'),
('Helena Costa'),
('Igor Pereira'),
('Juliana Rocha'),
('Lucas Martins'),
('Mariana Dias'),
('Nicolas Ferreira'),
('Olívia Gomes'),
('Pedro Henrique');

-- Inserindo 10 empréstimos (alunos de ID 11 a 15 ficam sem livros)
INSERT INTO emprestimos (livro, id_aluno) VALUES
('Dom Casmurro', 1),
('O Pequeno Príncipe', 2),
('Capitães da Areia', 3),
('Harry Potter e a Pedra Filosofal', 4),
('O Hobbit', 5),
('1984', 6),
('A Revolução dos Bichos', 7),
('Memórias Póstumas de Brás Cubas', 8),
('Vidas Secas', 9),
('Iracema', 10);
```

## 📋 Estrutura das Tabelas

### Tabela `alunos`

| Campo  | Tipo    | Descrição                                       |
| ------ | ------- | ----------------------------------------------- |
| `id`   | INT     | Identificador único do aluno (chave primária)   |
| `nome` | VARCHAR | Nome completo do aluno                          |

### Tabela `emprestimos`

| Campo      | Tipo    | Descrição                                                     |
| ---------- | ------- | ------------------------------------------------------------- |
| `id`       | INT     | Identificador único do empréstimo (chave primária)            |
| `livro`    | VARCHAR | Título do livro emprestado                                    |
| `id_aluno` | INT     | Número do aluno que pegou o livro (chave estrangeira)         |

---

# 🔎 Parte 2 – Consultas e Respostas

## 1) Mostrar todos os dados de cada tabela (uma consulta para cada)

```sql
-- Todos os alunos
SELECT * FROM alunos;

-- Todos os empréstimos
SELECT * FROM emprestimos;
```

---

## 2) Usando `INNER JOIN`, mostrar o nome do aluno e o livro que ele pegou

```sql
SELECT alunos.nome, emprestimos.livro
FROM alunos
INNER JOIN emprestimos ON alunos.id = emprestimos.id_aluno;
```

### 💬 Resposta: Quais alunos NÃO apareceram? Por quê?

Não apareceram os **5 alunos que não pegaram nenhum livro emprestado** (`Lucas Martins`, `Mariana Dias`, `Nicolas Ferreira`, `Olívia Gomes` e `Pedro Henrique` — IDs `11` a `15`).

**Por quê?** Porque o `INNER JOIN` retorna **apenas os registros que possuem correspondência nas duas tabelas** (ou seja, apenas alunos cujo `id` aparece na coluna `id_aluno` da tabela `emprestimos`).

---

## 3) Usando `LEFT JOIN`, mostrar TODOS os alunos e o livro de cada um

```sql
SELECT alunos.nome, emprestimos.livro
FROM alunos
LEFT JOIN emprestimos ON alunos.id = emprestimos.id_aluno;
```

### 💬 Resposta: O que apareceu na coluna `livro` para quem não pegou nenhum livro?

Para os alunos que não pegaram nenhum livro, apareceu o valor **`NULL`** na coluna `livro`, pois o `LEFT JOIN` mantém todos os registros da tabela da esquerda (`alunos`) mesmo quando não há empréstimo correspondente na tabela da direita (`emprestimos`).

---

## 4) Consulta para mostrar SÓ quem NUNCA pegou livro

```sql
SELECT alunos.id, alunos.nome
FROM alunos
LEFT JOIN emprestimos ON alunos.id = emprestimos.id_aluno
WHERE emprestimos.id_aluno IS NULL;
```

---

## 5) Tentar registrar um empréstimo para o aluno `50`

```sql
INSERT INTO emprestimos (livro, id_aluno) VALUES ('Turma da Mônica', 50);
```

### 💬 Resposta: O que aconteceu? Por quê?

O banco de dados **bloqueou a inserção e retornou um erro de violação de chave estrangeira** (`Cannot add or update a child row: a foreign key constraint fails`).

**Por quê?** Porque a coluna `id_aluno` possui uma restrição de chave estrangeira (`FOREIGN KEY`) vinculada à coluna `id` da tabela `alunos`, e **não existe nenhum aluno cadastrado com o `id = 50`**. Isso garante a integridade referencial do banco, impedindo empréstimos para alunos inexistentes.