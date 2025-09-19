# 📊 Análise de Dados da Tesla - Preço das Ações e Receita

Este notebook realiza uma análise completa dos dados da Tesla, incluindo preços históricos das ações e dados de receita anual.

## 🎯 Objetivos

- Baixar e analisar dados históricos de preços das ações da Tesla (TSLA)
- Extrair dados de receita anual da Tesla de páginas web
- Criar visualizações comparativas entre preço das ações e receita
- Demonstrar técnicas de web scraping com BeautifulSoup
- Mostrar integração com APIs financeiras (yfinance)

## 📋 Pré-requisitos

Antes de executar este notebook, certifique-se de ter instalado as seguintes bibliotecas:

```bash
pip install yfinance requests beautifulsoup4 pandas matplotlib
```

## 📖 Conteúdo do Notebook

### 1. 📥 **Obtenção de Dados**
- **Dados de Preço:** Usando `yfinance` para obter dados históricos do Yahoo Finance
- **Dados de Receita:** Web scraping da página de receita da Tesla
- **Tratamento de Erros:** Verificação de conectividade e dados válidos

### 2. 🔧 **Processamento de Dados**
- **Limpeza de Dados:** Remoção de caracteres especiais ($ e vírgulas)
- **Conversão de Tipos:** Transformação de strings em números
- **Filtragem:** Dados até Junho 2021 conforme solicitado

### 3. 📊 **Visualização**
- **Função `make_graph`:** Cria gráficos comparativos
- **Dois Subplots:**
  - Preço histórico das ações (linha)
  - Receita anual (barras)
- **Formatação:** Valores em dólar, títulos descritivos

### 4. 📈 **Análises Realizadas**
- Período de análise: 2010-2021
- Comparação entre crescimento do preço e receita
- Identificação de tendências e correlações

## 🚀 Como Usar

1. **Clone o repositório:**
   ```bash
   git clone <url-do-repositorio>
   cd <nome-do-projeto>
   ```

2. **Instale as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Execute o notebook:**
   - Abra o Jupyter Notebook
   - Execute as células em ordem sequencial
   - Os gráficos serão gerados automaticamente

4. **Personalização:**
   - Modifique o período de análise
   - Adicione outras empresas para comparação
   - Ajuste os parâmetros dos gráficos

## 📊 Estrutura dos Dados

### Tesla Stock Data (`tesla_data`)
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| Date | datetime | Data da negociação |
| Open | float | Preço de abertura |
| High | float | Preço máximo |
| Low | float | Preço mínimo |
| Close | float | Preço de fechamento |
| Volume | int | Volume de negociação |

### Tesla Revenue Data (`tesla_revenue`)
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| Date | string | Ano fiscal |
| Revenue | float | Receita em milhões USD |

## 🔧 Principais Funções

### `make_graph(stock_data, revenue_data, stock_name)`
Cria visualização comparativa entre preço e receita.

**Parâmetros:**
- `stock_data`: DataFrame com dados de preço
- `revenue_data`: DataFrame com dados de receita
- `stock_name`: Nome da empresa para títulos

**Retorno:** Gráfico matplotlib com dois subplots

## 📈 Resultados Esperados

Após executar o notebook, você obterá:

1. **Dados históricos** da Tesla de 2010-2021
2. **Gráfico comparativo** mostrando:
   - Evolução do preço das ações
   - Receita anual em barras
3. **Estatísticas resumidas** do período analisado

## ⚠️ Limitações

- Dados limitados até Junho 2021 (conforme solicitado)
- Dependência de conectividade com Yahoo Finance
- Possíveis mudanças na estrutura das páginas web
- Gráficos podem não renderizar em alguns ambientes online

## 🔍 Sobre os Dados

- **Fonte dos Preços:** Yahoo Finance via yfinance
- **Fonte da Receita:** Página web IBM Developer Skills Network
- **Frequência:** Dados diários para preços, anuais para receita
- **Moeda:** USD (dólares americanos)

## 🤝 Contribuição

Sinta-se à vontade para contribuir com:
- Melhorias na visualização
- Adição de outras métricas
- Comparação com outras empresas
- Otimização do código

## 📄 Licença

Este projeto é para fins educacionais e de demonstração.

---

## 🎯 **Por que os gráficos não funcionam no GitHub?**

### ❌ **Problema Principal:**
O GitHub **não executa código Python** nos notebooks. Ele apenas **renderiza o Markdown e a estrutura** do notebook, mas **não roda as células de código**.

### 🔍 **O que acontece no GitHub:**

1. **Renderização Estática:** O GitHub mostra apenas o resultado salvo da última execução
2. **Sem Execução:** As células de código não são executadas
3. **Sem matplotlib:** Os gráficos gerados por matplotlib não são exibidos
4. **Sem Interatividade:** Widgets e elementos interativos não funcionam

### ✅ **Soluções para mostrar gráficos no GitHub:**

#### **Opção 1: Salvar gráficos como imagens**
```python
# Salvar o gráfico como imagem
plt.savefig('tesla_analysis.png', dpi=300, bbox_inches='tight')
```

#### **Opção 2: Usar bibliotecas que geram HTML**
```python
# Usar plotly em vez de matplotlib
import plotly.express as px

fig = px.line(tesla_data, x=tesla_data.index, y='Close')
fig.write_html("tesla_chart.html")
```

#### **Opção 3: Incluir imagens no README**
- Salve os gráficos como PNG/JPG
- Faça upload para o repositório
- Referencie no README: `![Tesla Analysis](tesla_analysis.png)`

#### **Opção 4: Usar nbviewer**
- Hospede o notebook no [nbviewer](https://nbviewer.org/)
- O nbviewer executa notebooks e mostra gráficos

### 🎨 **Exemplo de como incluir gráficos no README:**

```markdown
## 📊 Análise Visual

### Preço das Ações da Tesla
![Tesla Stock Price](images/tesla_stock_price.png)

### Receita Anual da Tesla
![Tesla Revenue](images/tesla_revenue.png)
```

### 💡 **Dicas para GitHub:**

1. **Sempre execute o notebook** antes de fazer commit
2. **Salve os gráficos** como imagens na pasta `/images/`
3. **Inclua screenshots** dos resultados no README
4. **Use badges** para mostrar status da execução
5. **Documente dependências** no `requirements.txt`

### 🚀 **Alternativas para compartilhar notebooks com gráficos:**

- **Binder:** https://mybinder.org/
- **Google Colab:** https://colab.research.google.com/
- **Kaggle:** https://www.kaggle.com/
- **Deepnote:** https://deepnote.com/
- **nbviewer:** https://nbviewer.org/

---

**💻 Execute localmente para ver os gráficos interativos!**</content>
<parameter name="filePath">e:\datajack\POS\IBM\README.md