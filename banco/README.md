# Banco de Dados — Smart Loja Veículos

Este diretório contém os arquivos SQL responsáveis pela criação e evolução do banco de dados PostgreSQL do projeto.

## Ordem de execução

Os arquivos devem ser executados no SQL Editor do Supabase, respeitando a ordem numérica:

1. `001_criar_tabelas.sql` — criação das tabelas.
2. `002_dados_de_teste.sql` — inserção de dados fictícios.
3. `003_modelo_adiciona_placa.sql` — adiciona o campo de placa à tabela modelo.

## Regras

- Execute os arquivos na ordem indicada.
- Não edite arquivos SQL que já foram executados.
- Utilize somente dados fictícios nos testes.
- Crie um novo arquivo SQL para cada alteração estrutural.

**Banco de dados:** PostgreSQL  
**Plataforma:** Supabase