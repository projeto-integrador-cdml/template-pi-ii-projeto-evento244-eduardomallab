# DOCUMENTAÇÃO DO PROJETO
## Modelo de Inteligência de Eventos (MIE) — 244Productions

---

## 1. VISÃO GERAL

Este projeto foi desenvolvido a partir da necessidade de melhorar o planejamento e a gestão de eventos culturais independentes. A experiência da 244Productions evidenciou dificuldades na tomada de decisão devido à ausência de dados estruturados, especialmente em relação a público, investimento e marketing.

O MIE surge como uma solução orientada por dados, com o objetivo de reduzir incertezas e aumentar a eficiência operacional de eventos independentes em Brasília.

---

## 2. OBJETIVO

Desenvolver um sistema de Business Intelligence capaz de:
- Apoiar decisões estratégicas sobre data, local e gênero musical
- Melhorar a previsão de público e comportamento de compra
- Otimizar o uso de recursos financeiros (orçamento, bar, equipe)
- Aumentar a rentabilidade dos eventos
- Garantir conformidade com requisitos legais obrigatórios

---

## 3. PROBLEMA

A produção de eventos independentes enfrenta desafios como:
- Falta de dados estruturados sobre o público
- Dificuldade em entender perfis e comportamentos de compra
- Marketing pouco eficiente (sem saber quando e para quem divulgar)
- Decisões financeiras baseadas em tentativa e erro
- Desconhecimento dos requisitos legais obrigatórios

---

## 4. SOLUÇÃO PROPOSTA

O MIE integra três pilares:

### 4.1 Engenharia de Dados
Pipeline Medallion com três camadas:
- **Bronze:** dados brutos extraídos do Sympla via scraper Selenium
- **Silver:** dados limpos e padronizados via ETL (Pentaho)
- **Gold:** dados prontos para análise, disponíveis em PostgreSQL e CSV

### 4.2 Business Intelligence
Dashboard interativo com 9 seções analíticas desenvolvido em Streamlit + Plotly, acessível via navegador sem necessidade de instalação.

### 4.3 Machine Learning
Três modelos treinados com dados reais do Evento 244:

| Modelo | Algoritmo | Objetivo |
|--------|-----------|----------|
| Segmentação de público | K-Means (k=4) | Agrupar inscritos por comportamento |
| Previsão de pagantes | Regressão Logística | Estimar % de pagantes por preço e local |
| Recomendação de data/local | Score composto | Sugerir melhor combinação para o evento |

---

## 5. ARQUITETURA

```
Sympla (scraper) → ETL Pentaho → Bronze → Silver → Gold
                                                      ↓
                                              PostgreSQL DW
                                                      ↓
                                         Dashboard Streamlit
                                                      ↓
                                    Modelos ML (scikit-learn)
```

**Fallback offline:** quando o banco PostgreSQL não está disponível, o dashboard carrega automaticamente os CSVs da camada gold do repositório.

---

## 6. MODELOS DE MACHINE LEARNING

### 6.1 K-Means — Segmentação de Público

**Objetivo:** identificar perfis distintos de público sem rótulos predefinidos (aprendizado não supervisionado).

**Features utilizadas:**
- `dias_antes`: quantos dias antes do evento a pessoa se inscreveu
- `pago`: 1 se pagou ingresso, 0 se gratuito
- `idade`: idade do inscrito
- `regiao_num`: região geográfica convertida em valor ordinal (0, 1 ou 2)

**Por que é clustering e não classificação?**
O modelo usa `KMeans.fit_predict(X)` — sem variável `y`, sem rótulos de treinamento. Os grupos surgem da distância matemática entre os pontos no espaço das features. Os nomes dos perfis (ex: "Antecipado / Pago / Plano Piloto") são atribuídos **após** o agrupamento, como interpretação humana dos resultados — não são alvos de treinamento.

**Pré-processamento:** StandardScaler para normalizar as features antes do K-Means.

**Resultado:** 4 clusters com perfis distintos de comportamento de compra.

### 6.2 Regressão Logística — Previsão de Pagantes

**Objetivo:** estimar a probabilidade de cada pessoa pagar ingresso dado o preço e o local do evento.

**Features:** `valor` (preço do ingresso), `regiao_num` (localização), `dias_antes`.

**Métricas:** AUC avaliado por validação cruzada.

### 6.3 Score de Oportunidade — Recomendação de Data/Local

**Objetivo:** ranquear combinações de data, gênero e local com base em:
- Frequência histórica do gênero no mercado (Sympla Brasília)
- Dia da semana preferencial do gênero
- Concorrência (outros eventos no mesmo dia)
- Adequação do local ao gênero

---

## 7. DASHBOARD — SEÇÕES

| # | Seção | Descrição |
|---|-------|-----------|
| 1 | Visão Geral | Totais de inscritos, pagantes, gratuitos e receita |
| 2 | Quem é o público? | Perfil demográfico: bairros, gênero, faixa etária, método de pagamento |
| 3 | Quando divulgar? | Curva de inscrições ao longo do tempo |
| 4 | Qual gênero apostar? | Análise de mercado Funk/Trap em Brasília (Sympla) |
| 5 | Concorrência | Pagode, Sertanejo e Rock — sazonalidade e locais |
| 6 | Quanto cobrar? | Segmentação K-Means: perfis de público e política de preços |
| 7 | Mapa de Oportunidade | Cruzamento perfis × gêneros × regiões (heatmap) |
| 8 | Simulador de Evento | Viabilidade financeira + montador de cardápio de bar + previsão de público |
| 9 | Requisitos Legais | Exigências legais calculadas automaticamente pelo público esperado |

---

## 8. SEÇÃO 9 — REQUISITOS LEGAIS

Calcula automaticamente o mínimo legal exigido com base no público informado no simulador:

| Item | Regra | Base Legal |
|------|-------|-----------|
| Segurança privada | 1 agente a cada 75 pessoas | Lei 7.102/1983 |
| Brigadistas | 1 a cada 100 pessoas (mín. 2) | IT-17 Corpo de Bombeiros |
| Banheiros masculinos | 1 a cada 75 pessoas | NR-24 / ABNT NBR 9050 |
| Banheiros femininos | 1 a cada 50 pessoas | NR-24 / ABNT NBR 9050 |
| Banheiro PCD | Mín. 5% do total | Lei 10.098/2000 |
| Apoio médico | 1 equipe a cada 500 pessoas | Resolução CFM 1.671/2003 |
| Alvará de evento | Obrigatório | Código de Posturas DF |
| Licença sonora (ECAD) | Obrigatório | Lei 9.610/1998 |

---

## 9. DADOS DO BAR

Baseado nos custos reais do Evento 244 (custo_bar_evento.csv):

- **Custo total do bar:** R$ 7.706,55
  - Bebidas: R$ 4.959,28
  - Funcionários: R$ 950,00
  - Despesas extras: R$ 1.796,55
- **Bebidas vendidas:** ~580 unidades
- **Consumo por pessoa:** calculado automaticamente (bebidas vendidas / total de inscritos)

O Montador de Cardápio permite calcular o custo de cada drink com base nos insumos comprados e sugerir o preço de venda com markup de 2,5×.

---

## 10. TECNOLOGIAS UTILIZADAS

| Tecnologia | Uso |
|------------|-----|
| Python 3.9+ | Linguagem principal |
| Streamlit | Dashboard interativo |
| Plotly | Visualizações |
| scikit-learn | K-Means, Regressão Logística, StandardScaler |
| pandas / numpy | Manipulação de dados |
| psycopg2 | Conexão PostgreSQL |
| Selenium | Scraping Sympla |
| Pentaho | ETL |
| ViaCEP API | Enriquecimento de bairros |
| PostgreSQL | Data Warehouse |

---

## 11. COMO EXECUTAR

```bash
# 1. Clonar o repositório
git clone https://github.com/projeto-integrador-cdml/template-pi-ii-projeto-evento244-eduardomallab

# 2. Entrar na pasta do dashboard
cd Dashboard

# 3. Ativar o ambiente virtual
source venv/bin/activate

# 4. Instalar dependências
pip install -r requirements.txt

# 5. Configurar variáveis de ambiente (banco de dados)
cp .env.example .env
# editar .env com as credenciais do PostgreSQL

# 6. Rodar o dashboard
python3 -m streamlit run dashboard.py
```

> **Sem banco de dados:** o dashboard funciona automaticamente no modo offline, carregando os CSVs do repositório.

---

*Projeto Integrador III — Ciência de Dados e Machine Learning — CEUB 2025*
*Eduardo Mallab & Hugo Galvão*
