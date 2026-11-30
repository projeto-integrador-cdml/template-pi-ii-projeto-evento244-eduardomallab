[![Open in Codespaces](https://classroom.github.com/assets/launch-codespace-2972f46106e565e64193e422d61a12cf1da4916b45550586e14ef0a7c637dd04.svg)](https://classroom.github.com/open-in-codespaces?assignment_repo_id=23313325)

# Modelo de Inteligência de Eventos (MIE) — 244Productions

Dashboard de analytics e simulação para eventos culturais independentes, desenvolvido como Projeto Integrador III – CEUB 2025.

---

## 👥 Integrantes

- Eduardo Mallab
- Hugo Galvão

---

## 🎯 Problema resolvido

Produtores de eventos independentes tomam decisões baseadas em tentativa e erro, sem dados estruturados sobre público, marketing e viabilidade financeira. O MIE transforma dados reais de um evento (Evento 244) em insights acionáveis para planejar o próximo.

---

## 📦 Fonte dos dados

- **Sympla** — inscrições do Evento 244 (público próprio)
- **Sympla** — eventos de Funk/Trap e outros gêneros em Brasília (mercado)
- **Planilha de custos do bar** — dados reais do evento (custo_bar_evento.csv)
- **ViaCEP API** — enriquecimento de bairros via CEP

---

## 🏗️ Arquitetura

**Pipeline Medallion:**
- 🥉 Bronze: dados brutos extraídos do Sympla via scraper
- 🥈 Silver: dados limpos e padronizados (ETL via Pentaho)
- 🥇 Gold: dados prontos para análise (camadagoldtexto.csv / PostgreSQL DW)

**Infraestrutura:**
- Data Lake + Data Warehouse (PostgreSQL)
- Dashboard interativo (Streamlit + Plotly)
- Modelos de ML (scikit-learn)

---

## 🤖 Modelos de Machine Learning

| Modelo | Objetivo | Algoritmo |
|--------|----------|-----------|
| Segmentação de público | Agrupar inscritos por comportamento | K-Means (4 clusters) |
| Previsão de pagantes | Estimar % de pagantes por preço e local | Regressão Logística |
| Recomendação de data/local | Sugerir melhor combinação para o evento | Score composto (mercado Sympla) |

---

## 📊 Seções do Dashboard

1. **Visão Geral** — métricas totais do evento
2. **Quem é o público?** — perfil demográfico, bairros, gênero, faixa etária
3. **Quando divulgar?** — comportamento de compra ao longo do tempo
4. **Qual gênero apostar?** — análise de mercado Funk/Trap em Brasília
5. **Concorrência** — Pagode, Sertanejo e Rock no calendário
6. **Quanto cobrar?** — segmentação K-Means por perfil de público
7. **Mapa de Oportunidade** — cruzamento perfis × gêneros por região
8. **Simulador de Evento** — previsão de viabilidade financeira + cardápio de bar + perfil de público
9. **Requisitos Legais** — o que a legislação exige para realizar o evento

---

## 📂 Estrutura do repositório

```
├── Dashboard/
│   ├── dashboard.py          # App principal Streamlit
│   ├── modelo_kmeans.py      # Segmentação K-Means
│   ├── modelo_previsao.py    # Regressão Logística + recomendação
│   ├── custo_bar_evento.csv  # Dados reais do bar
│   ├── camadagoldtexto.csv   # Camada gold (fallback sem banco)
│   ├── cache_bairros.csv     # Cache ViaCEP
│   └── requirements.txt
├── data/
│   └── eventos_funk_trap_brasilia.csv
├── Docs/
└── README.md
```

---

## ✅ Etapas do Projeto

- [x] Definição do problema
- [x] Obtenção e coleta dos dados
- [x] Tratamento e limpeza
- [x] Análise exploratória
- [x] Modelagem (K-Means + Regressão Logística)
- [x] Comunicação de resultados (Dashboard interativo)

---

## ▶️ Como rodar

```bash
cd Dashboard
source venv/bin/activate
python3 -m streamlit run dashboard.py
```

---

## ⚖️ Requisitos legais considerados

Lei 7.102/1983 · IT-17 CBMDF · NR-24 · ABNT NBR 9050 · Lei 10.098/2000 · Resolução CFM 1.671/2003 · Lei 9.610/1998
