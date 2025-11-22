# Sistema de Gestão para Clínica Veterinária – SQL

## Descrição do Projeto

Este projeto implementa um **banco de dados relacional** para uma clínica veterinária, baseado no modelo lógico revisado (DER) com normalização 1FN, 2FN e 3FN.  
O sistema permite gerenciar **tutores, animais, veterinários, atendimentos, serviços e pagamentos**.  

O objetivo é fornecer **uma base de dados funcional**, possibilitando inserção, consulta, atualização e exclusão de dados de forma consistente e integrada.

---

## Tecnologias e Ferramentas

- **Banco de Dados:** MySQL (Workbench) ou PostgreSQL (PGAdmin)  
- **Linguagem:** SQL (DDL e DML)  
- **Controle de versão:** Git/GitHub  

---

## Organização do Repositório


---

## Pré-requisitos

1. MySQL Workbench ou PGAdmin instalado.  
2. Acesso a um servidor de banco de dados local ou remoto.  
3. Conhecimento básico de SQL.

---

## Instruções de Execução

### 1. Criar o banco de dados

```sql
CREATE DATABASE ClinicaVeterinaria;
USE ClinicaVeterinaria;
mysql -u [usuario] -p < create_tables.sql
mysql -u [usuario] -p < insert_data.sql
mysql -u [usuario] -p < select_queries.sql
mysql -u [usuario] -p < update_queries.sql
mysql -u [usuario] -p < delete_queries.sql
