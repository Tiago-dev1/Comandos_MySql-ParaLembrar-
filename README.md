# Comandos_MySql-ParaLembrar-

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
