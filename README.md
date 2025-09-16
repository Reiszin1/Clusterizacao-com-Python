# Clusterização de Clientes (K‑Means)

Este projeto demonstra uma análise simples de **clusterização** (agrupamento) usando **K‑Means** em um conjunto de dados de clientes de shopping (`mall_customers.csv`).  
O objetivo é separar clientes com **padrões de renda anual** e **nível de gasto** semelhantes para apoiar estratégias de marketing.

---

## 📊 Pipeline resumido
1. **Carregamento do dataset** (`mall_customers.csv`).
2. **Seleção de features**: `Annual Income (k$)` e `Spending Score (1-100)`.
3. **Normalização** com `StandardScaler` (scikit‑learn).
4. **Treinamento** do **KMeans** (k = 5).
5. **Rotulagem** dos clusters na tabela.
6. **Visualização interativa** com **Plotly Express**.

---

## 🧾 Dataset
- **Arquivo**: `mall_customers.csv`
- **Colunas usadas**:
  - `Annual Income (k$)` — renda anual (em milhares de dólares).
  - `Spending Score (1-100)` — escore de gasto (0 a 100).

---

## 🔧 Requisitos
- Python 3.11+  
- Pacotes:
  ```bash
  pip install pandas scikit-learn plotly jupyter
  ```

> Se usar VS Code + Jupyter, e o Plotly não abrir, defina o renderer:
> ```python
> import plotly.io as pio
> pio.renderers.default = "vscode"   # ou "browser"
> ```

---

## ▶️ Como executar
1. **Crie e ative** um ambiente virtual (opcional, mas recomendado):
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```
2. **Instale as dependências**:
   ```bash
   pip install -r requirements.txt  # ou o comando acima de requisitos
   ```
3. **Abra o notebook** `main.ipynb` no VS Code (ou Jupyter) e execute as células na ordem.
4. Opcional: salve o gráfico em HTML com `fig.write_html("grafico.html", auto_open=True)`.

---

## 🗂️ Estrutura do projeto
```
.
├─ main.ipynb
├─ mall_customers.csv
├─ cluster_plot.png
└─ README.md
```

---

## 📈 Resultado
Visualização dos **clusters** gerados pelo K‑Means:

![Clusters de Clientes](images/cluster_plot.png)

---