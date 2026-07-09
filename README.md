# Introdução
Este projeto consiste na construção de um **dashboard no Power BI** desenvolvido totalmente do zero, com o objetivo de aprimorar minhas habilidades, identificar dificuldades ao longo do processo e preencher lacunas de conhecimento.

# Passo a passo do projeto

## 1. Obtenção dos dados
- Download do arquivo CSV disponível em: [Superstore Dataset – Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final/data)

<img width="886" height="380" alt="image" src="https://github.com/user-attachments/assets/341e07a9-535f-430c-a052-24073a3c835f" />


## 2. Preparação da base no Power Query (linguagem M)
- Carregamento da fonte de dados CSV  
- Utilização da primeira linha como cabeçalho  
- Remoção da coluna **Country** (informação redundante, apenas uma categoria)  
- Correção dos tipos de dados (texto, inteiro, decimal no formato americano)  
- Padronização dos nomes das colunas em minúsculo com **underline** (preferência pessoal)  

<img width="886" height="615" alt="image" src="https://github.com/user-attachments/assets/d786858c-51ba-44dc-b734-53dc2129e956" />


## 3. Entendimento da estrutura
Cada linha da tabela representa a compra de uma quantidade de determinado produto em uma ordem específica.  
A partir disso, foram criadas métricas em **DAX** para apoiar as análises e construir visualizações.  

<img width="420" height="273" alt="image" src="https://github.com/user-attachments/assets/d75f22cc-6f8d-4531-815e-686d5264e61f" />

# 4. Criação das Visualizações

Durante a exploração, testei diferentes gráficos e selecionei aqueles que considerei mais relevantes para o negócio.

O dashboard foi organizado em **3 páginas principais**:
1. Visão Geral de Vendas  
2. Clientes e Produtos  
3. Operações e Logística  

Cada página contém:
- 4 visuais (gráficos ou tabelas)  
- Entre 2 e 4 KPIs  

---

# 5. Criação do Design e Ajustes Estéticos
- Criação dos planos de fundo no **PowerPoint**  
- Importação dos fundos para o Power BI  
- Ajustes finos: paleta de cores, formatos dos dados, descrições dos campos, legendas e títulos

# 6. Resultado Final
# Página ["Visão Geral de Vendas"]
<img width="1118" height="627" alt="image" src="https://github.com/user-attachments/assets/ae9aec89-baae-4f48-a7f7-f64615150a7a" />

# Página ["Clientes e Produtos"]
<img width="1118" height="627" alt="image" src="https://github.com/user-attachments/assets/faab4a55-662c-4d82-b71a-9c8c531c42d9" />

# Página ["Operações e Logística"]
<img width="1118" height="627" alt="image" src="https://github.com/user-attachments/assets/13dbfcec-0ecf-4414-8fbc-98506a4a5ad6" />
