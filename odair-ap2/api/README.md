## Visão Geral

## Banco de Dados (PostgreSQL):
Armazena informações sobre produtos da Shein, incluindo nome, categoria, marca, preço, estoque e total de vendas.
É inicializado automaticamente com dados de exemplo via init.sql.

## API (FastAPI):
Fornece endpoints REST para consulta, inserção e análise de produtos.
Utiliza SQLAlchemy como ORM e Pydantic para validação e serialização de dados.

## Dashboard (Streamlit):
Interface web interativa para visualização de análises, gráficos e estatísticas de vendas, além de permitir inserção e monitoramento de produtos em tempo real, consumindo dados diretamente da API.

## Estrutura do Projeto
docker-compose.yml
init.sql
api/
  Dockerfile
  main.py
  requirements.txt
dashboard/
  app.py
  Dockerfile
  requirements.txt

## Como Executar
1. Pré-requisitos:

Docker e Docker Compose instalados.

2. Suba os serviços:
docker-compose up --build


Isso irá:

Criar o banco de dados e popular com os produtos iniciais (via init.sql);

Subir a API em FastAPI na porta 8000;

Subir o dashboard Streamlit na porta 8501.

3. Acesse:

Dashboard: http://localhost:8501

API (Swagger): http://localhost:8000/docs

Banco de Dados: localhost:5432

Usuário: postgres

Senha: postgres

Banco: sheindb

## Funcionalidades
Dashboard

Visualização de gráficos de vendas, categorias e marcas

Inserção de novos produtos

Filtros por categoria e faixa de preço

Monitoramento de estoque e desempenho de vendas

API

Listagem completa de produtos

Inserção via método POST

Análise por categoria (vendas totais, preço médio)

Análise por marca (vendas totais, ticket médio)

Banco de Dados

Estrutura relacional otimizada para consultas analíticas

Inicialização automática via init.sql

## Principais Tecnologias

Backend: FastAPI, SQLAlchemy, Pydantic, Uvicorn

Frontend: Streamlit, Plotly, Pandas

Banco de Dados: PostgreSQL

DevOps: Docker, Docker Compose

## Instalação Manual (opcional)

Se preferir rodar localmente sem Docker:

Suba um banco PostgreSQL local e execute o script init.sql.

Instale as dependências da API:

pip install -r api/requirements.txt


Instale as dependências do dashboard:

pip install -r dashboard/requirements.txt


Exporte as variáveis de ambiente necessárias e execute manualmente:

uvicorn main:app --reload
streamlit run app.py

## Créditos e Dados

Dados de produtos inspirados em categorias e estilos da Shein.

Projeto criado para fins educacionais e demonstração de práticas DevOps, integração de microsserviços e visualização de dados comerciais.

## Professor: Odair
## Alunos: Jadson Porto / Michael Silveira