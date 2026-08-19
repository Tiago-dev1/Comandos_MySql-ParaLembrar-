
# 🐬 Comandos MySQL — Cheat Sheet

Um guia rápido e prático com os principais comandos do MySQL para consulta no dia a dia.

---

## 🔌 1. Conexão e Inspeção

| Comando | Descrição |
| :--- | :--- |
| `mysql -u root` | Inicia o terminal do MySQL como usuário *root* |
| `SHOW DATABASES;` | Lista todos os bancos de dados existentes no servidor |
| `USE nome_banco;` | Seleciona e ativa o banco de dados especificado |
| `SHOW TABLES;` | Lista todas as tabelas do banco selecionado |
| `DESCRIBE tabela;` *(ou `DESC tabela;`)* | Exibe a estrutura, colunas e tipos de dados de uma tabela |

---

## 🗄️ 2. Gerenciamento de Banco de Dados

| Comando | Descrição |
| :--- | :--- |
| `CREATE DATABASE nome_banco;` | Cria um novo banco de dados |
| `DROP DATABASE nome_banco;` | Exclui um banco de dados e todo o seu conteúdo |

---

## 📊 3. Gerenciamento de Tabelas

| Comando | Descrição |
| :--- | :--- |
| `CREATE TABLE tabela (coluna tipo);` | Cria uma nova tabela com suas colunas e tipos |
| `DROP TABLE tabela;` | Apaga uma tabela permanentemente |

---

## ✏️ 4. Manipulação e Consulta de Dados

| Comando | Descrição |
| :--- | :--- |
| `SELECT colunas FROM tabela;` | Consulta e exibe dados da tabela |
| `INSERT INTO tabela (colunas) VALUES (valores);` | Insere novos registros |
| `UPDATE tabela SET coluna = valor WHERE condicao;` | Atualiza dados existentes com base em uma condição |

---

> 💡 **Dica:** Não se esqueça de sempre finalizar os comandos no terminal do MySQL com ponto e vírgula `;`.
>
## 🚀 5. Comandos Avançados e Utilitários

### 🛠️ Modificação de Estrutura (ALTER & INDEX)
| Comando | Descrição |
| :--- | :--- |
| `ALTER TABLE tabela ADD coluna tipo;` | Adiciona uma nova coluna a uma tabela existente |
| `ALTER TABLE tabela DROP COLUMN coluna;` | Remove uma coluna de uma tabela |
| `ALTER TABLE tabela MODIFY COLUMN coluna novo_tipo;` | Modifica o tipo de dado ou atributos de uma coluna |
| `CREATE INDEX idx_nome ON tabela(coluna);` | Cria um índice para acelerar consultas na coluna |

### 🗑️ Remoção e Limpeza de Dados
| Comando | Descrição |
| :--- | :--- |
| `DELETE FROM tabela WHERE condicao;` | Apaga registros específicos sem apagar a tabela |
| `TRUNCATE TABLE tabela;` | Apaga todos os registros rapidamente e reseta o contador do ID |

### 🔍 Consultas Avançadas (JOINs, Agrupamento e Filtros)
| Comando | Descrição |
| :--- | :--- |
| `SELECT * FROM t1 INNER JOIN t2 ON t1.id = t2.id_t1;` | Combina registros de duas tabelas onde há correspondência |
| `SELECT * FROM t1 LEFT JOIN t2 ON t1.id = t2.id_t1;` | Retorna todos os dados da primeira tabela e os correspondentes da segunda |
| `SELECT coluna, COUNT(*) FROM tabela GROUP BY coluna;` | Agrupa dados e realiza contagem/agregação |
| `SELECT * FROM tabela ORDER BY coluna DESC LIMIT 10;` | Ordena do maior para o menor e limita a 10 resultados |

### 🔐 Gestão de Usuários, Permissões e Backup
| Comando | Descrição |
| :--- | :--- |
| `CREATE USER 'user'@'localhost' IDENTIFIED BY 'senha';` | Cria um novo usuário no banco |
| `GRANT ALL PRIVILEGES ON banco.* TO 'user'@'localhost';` | Concede todas as permissões de um banco ao usuário |
| `FLUSH PRIVILEGES;` | Recarrega as permissões do sistema |
| `mysqldump -u root -p nome_banco > backup.sql` | *(Executar no terminal do SO)* Exporta o banco para um arquivo SQL |
| `mysql -u root -p nome_banco < backup.sql` | *(Executar no terminal do SO)* Importa um arquivo SQL para o banco |
