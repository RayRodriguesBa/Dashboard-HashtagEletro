# 📊 Case de Análise de Dados – Análise de Vendas e Devoluções (Power BI) HashtagEletro

Este projeto apresenta um dashboard executivo desenvolvido em **Power BI**, com foco na análise de desempenho comercial e impacto de devoluções nas vendas.

O objetivo é demonstrar habilidades em **análise de indicadores de negócio, visualização estratégica e construção de painéis interativos**, apoiando a tomada de decisão baseada em dados.

---

## 🎯 Objetivo do Projeto

Analisar a performance comercial considerando:

- 💰 Faturamento  
- 📈 Lucro  
- 📦 Total de Vendas  
- 📊 Margem  
- 🔁 Devoluções  
- 🌍 Continentes e Países  
- 🏷️ Categorias e Marcas  

O foco foi avaliar não apenas o crescimento das vendas, mas também o impacto das devoluções na rentabilidade da empresa.

---

## 🗃️ Conjunto de Dados e Modelagem

O projeto foi estruturado a partir de um conjunto de dados transacional contendo informações de:

- Vendas  
- Devoluções  
- Clientes  
- Produtos  
- Lojas  
- Calendário  

Para garantir organização, performance e boas práticas de BI, foi adotado o **modelo dimensional no formato Estrela (Star Schema)**.

---

## ⭐ Modelo Estrela (Star Schema)

A modelagem foi estruturada com:

### 🔹 Tabelas Fato
- **fVendas** → Registros transacionais de vendas (quantidade, data, cliente, loja, produto)
- **fDevoluções** → Registros de devoluções (quantidade devolvida, motivo, loja, produto)

Essas tabelas concentram as métricas quantitativas analisadas no dashboard.

---

### 🔹 Tabelas Dimensão
- **dClientes** → Informações demográficas dos clientes
- **dProdutos** → Detalhes de produtos (marca, cor, custo, preço)
- **dLojas** → Informações geográficas e gerenciais das lojas
- **dCalendario** → Estrutura temporal (ano, mês, datas)

As dimensões permitem segmentação, filtros e análises comparativas.

---

## 🔗 Relacionamentos

- Relacionamentos 1:N entre dimensões e fatos  
- Direção de filtro controlada  
- Separação clara entre dados descritivos (dimensão) e dados numéricos (fato)  

A estrutura em estrela proporciona:

✔ Melhor desempenho  
✔ Modelo mais organizado  
✔ Facilidade na criação de medidas  
✔ Escalabilidade do projeto  
✔ Boas práticas de modelagem em Power BI  

## 🗂️ Estrutura da Análise

O dashboard foi organizado em **duas páginas principais**:

---

# 📌 1️⃣ Análise de Vendas

### 💰 Indicadores Principais
- Faturamento Total  
- Lucro Total  
- Total de Vendas  
- Margem (%)  
- Comparativo com ano anterior  

> ⚠️ Todos os indicadores são dinâmicos e variam conforme os filtros aplicados.

---

### 📈 Faturamento Atual vs Ano Anterior
- Comparação mensal entre períodos  
- Identificação de crescimento ou retração  
- Avaliação de tendência ao longo do ano  

---

### 🏬 Total de Vendas por Tipo de Loja
- Comparação entre loja física e online  
- Identificação do canal com maior participação  

---

### 🖥️ Faturamento por Produto
- Ranking de produtos mais relevantes  
- Identificação de concentração de receita  

---

### 🌎 Performance por Continente
- Faturamento  
- Lucro  
- Volume de vendas  
- Comparação regional consolidada  

---

# 📌 2️⃣ Análise de Devoluções

### 🔁 Indicadores de Devolução
- Faturamento Perdido  
- Total de Devoluções  
- % do Faturamento Perdido  
- % de Devoluções sobre Vendas  

---

### 📉 % de Devoluções Mensal
- Identificação de sazonalidade  
- Meses com maior impacto negativo  
- Avaliação de estabilidade operacional  

---

### 🌍 % Devoluções por Continente
- Comparação regional  
- Identificação de mercados com maior índice de devolução  

---

### 🏷️ Devoluções por Marca
- Análise percentual por fabricante  
- Identificação de possíveis problemas de qualidade  
- Avaliação de impacto na rentabilidade  

---

## 🎛️ Interatividade

O dashboard permite:

- Seleção de período personalizado  
- Filtro por continente  
- Filtro por país  
- Filtro por categoria  
- Comparação entre anos  

Todas as análises são dinâmicas e se ajustam conforme as segmentações aplicadas.

---

## 💡 Principais Insights

- O crescimento do faturamento pode ser analisado em conjunto com a evolução da margem.  
- A comparação com o ano anterior permite avaliar consistência do crescimento.  
- O canal físico apresenta maior participação nas vendas, porém o canal online contribui de forma estratégica.  
- As devoluções impactam diretamente a margem e o faturamento líquido.  
- Algumas marcas apresentam maior índice de devolução, indicando oportunidade de melhoria operacional ou comercial.  
- A análise integrada de vendas e devoluções fornece visão mais realista da performance financeira.

---

## 📈 Resultado Final

O projeto resultou em um **dashboard executivo interativo**, com:

✔ Indicadores financeiros consolidados  
✔ Comparativo anual  
✔ Análise por canal de venda  
✔ Análise regional  
✔ Monitoramento de devoluções  
✔ Avaliação de impacto na rentabilidade  

O foco foi construir uma visão estratégica completa, conectando crescimento, eficiência e qualidade operacional.


## 🔗 Acesse o Dashboard

[![Dashboard Power BI](visao_geral.png)](https://app.powerbi.com/view?r=eyJrIjoiZDA0ZDk0YzQtYzE4MS00NWVlLWI5N2QtODIxNDFhMWVjMmYwIiwidCI6IjFjMzhiNzI5LWYyYzItNDdkNS05MmRmLTUyNWI5YTY1Y2RkOCJ9)
