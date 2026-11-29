# 📊 Análise de Vendas de E-commerce com MySQL

Projeto de banco de dados e análise de dados usando o dataset público da [Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), um e-commerce brasileiro. O objetivo é modelar o banco, escrever consultas SQL que respondam perguntas de negócio e apresentar os resultados em um dashboard.

## 🎯 Objetivos
- Modelar um banco relacional a partir de dados reais
- Aplicar SQL intermediário e avançado (JOINs, CTEs, window functions)
- Criar views e stored procedures
- Transformar dados em conclusões úteis para o negócio

## 🛠️ Tecnologias
- MySQL
- MySQL Workbench / dbdiagram.io (modelagem)
- Power BI ou Metabase (dashboard)
- Git e GitHub

## 🗂️ Estrutura do projeto
- `sql/` → scripts SQL (schema, carga, consultas, views, procedures)
- `docs/` → DER e documentação
- `dashboard/` → arquivos e prints do dashboard

## 🧩 Modelo do banco
*(inserir imagem do DER em `docs/der.png`)*

## ❓ Perguntas de negócio
- [ ] Qual o faturamento total e a evolução mês a mês?
- [ ] Quais as 10 categorias mais vendidas?
- [ ] Qual o ticket médio por estado?
- [ ] Quais as formas de pagamento mais usadas?
- [ ] Qual o tempo médio de entrega e o % de atrasos por estado?
- [ ] Quem são os melhores vendedores por categoria?
- [ ] Qual a proporção de clientes recorrentes?
- [ ] Atraso na entrega afeta a nota de avaliação?

## 📈 Principais conclusões
*(preencher ao final do projeto)*

## ✅ Progresso
- [ ] Etapa 1: Preparação (repositório, dataset, DER)
- [ ] Etapa 2: Modelagem e carga dos dados
- [ ] Etapa 3: Consultas básicas
- [ ] Etapa 4: Consultas avançadas
- [ ] Etapa 5: Views, stored procedure e índices
- [ ] Etapa 6: Dashboard e conclusões

## ▶️ Como executar
1. Baixe o dataset da Olist no Kaggle e coloque os CSVs em uma pasta local
2. Execute `sql/01_schema.sql` para criar o banco e as tabelas
3. Importe os dados conforme `sql/02_carga.sql`
4. Execute as consultas em `sql/03_consultas.sql`

## 👤 Autor
**Samuel Rezende Oliveira**
[GitHub](https://github.com/Samuel40406) · [LinkedIn](https://linkedin.com/in/SamuelRezende06)
