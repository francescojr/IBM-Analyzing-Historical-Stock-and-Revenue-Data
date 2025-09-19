# 📊 Extração e Visualização de Dados de Ações

Este projeto demonstra técnicas de extração e visualização de dados financeiros de ações usando Python. O notebook analisa dados históricos de preços e receitas de duas empresas icônicas: **Tesla (TSLA)** e **GameStop (GME)**.

## 🎯 Objetivos

- Extrair dados históricos de preços de ações usando `yfinance`
- Realizar web scraping para obter dados de receita das empresas
- Criar visualizações comparativas entre preço das ações e receita
- Demonstrar técnicas de limpeza e processamento de dados financeiros
- Construir dashboards interativos com Plotly

## 📋 Conteúdo do Projeto

### � **Análises Realizadas:**

1. **Tesla (TSLA)** - Dados de preço e receita histórica
2. **GameStop (GME)** - Dados de preço e receita histórica
3. **Visualizações Comparativas** - Gráficos interativos preço vs receita
4. **Web Scraping** - Extração de dados de páginas web
5. **Limpeza de Dados** - Processamento de dados financeiros

### 🔧 **Técnicas Utilizadas:**

- **Extração de Dados:** yfinance API para preços, BeautifulSoup para web scraping
- **Processamento:** Pandas para manipulação de dados
- **Visualização:** Plotly para gráficos interativos
- **Limpeza:** Regex para tratamento de valores monetários

## 📖 Estrutura do Notebook

### **Question 1:** Extração de Dados da Tesla
- Uso da API yfinance para obter dados históricos de TSLA
- Criação do DataFrame `tesla_data` com período máximo
- Reset do índice e visualização inicial dos dados

### **Question 2:** Web Scraping da Receita Tesla
- Download da página web com dados de receita
- Parsing HTML com BeautifulSoup
- Extração da tabela de receita da Tesla
- Limpeza dos dados (remoção de $ e vírgulas)
- Criação do DataFrame `tesla_revenue`

### **Question 3:** Extração de Dados GameStop
- Uso da API yfinance para obter dados históricos de GME
- Criação do DataFrame `gme_data` com período máximo
- Reset do índice e visualização inicial dos dados

### **Question 4:** Web Scraping da Receita GameStop
- Download da página web com dados de receita
- Parsing HTML com BeautifulSoup
- Extração da tabela de receita da GameStop
- Limpeza dos dados (remoção de $ e vírgulas)
- Criação do DataFrame `gme_revenue`

### **Question 5:** Gráfico da Tesla
- Uso da função `make_graph` para visualizar dados da Tesla
- Gráfico comparativo: Preço histórico vs Receita
- Dados limitados até Junho 2021

### **Question 6:** Gráfico GameStop
- Uso da função `make_graph` para visualizar dados da GameStop
- Gráfico comparativo: Preço histórico vs Receita
- Dados limitados até Junho 2021

## � Estrutura dos Dados

### **Tesla Stock Data (`tesla_data`)**
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| Date | datetime | Data da negociação |
| Open | float | Preço de abertura |
| High | float | Preço máximo |
| Low | float | Preço mínimo |
| Close | float | Preço de fechamento |
| Volume | int | Volume de negociação |
| Dividends | float | Dividendos |
| Stock Splits | float | Desdobramentos |

### **Tesla Revenue Data (`tesla_revenue`)**
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| Date | string | Ano fiscal |
| Revenue | float | Receita em milhões USD |

### **GameStop Stock Data (`gme_data`)**
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| Date | datetime | Data da negociação |
| Open | float | Preço de abertura |
| High | float | Preço máximo |
| Low | float | Preço mínimo |
| Close | float | Preço de fechamento |
| Volume | int | Volume de negociação |
| Dividends | float | Dividendos |
| Stock Splits | float | Desdobramentos |

### **GameStop Revenue Data (`gme_revenue`)**
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| Date | string | Ano fiscal |
| Revenue | float | Receita em milhões USD |

## 🔧 Principais Funções

### `make_graph(stock_data, revenue_data, stock)`
Cria visualização comparativa entre preço das ações e receita.

**Parâmetros:**
- `stock_data`: DataFrame com dados de preço (colunas: Date, Close)
- `revenue_data`: DataFrame com dados de receita (colunas: Date, Revenue)
- `stock`: Nome da empresa para título do gráfico

**Características:**
- Dois subplots: Preço histórico e Receita histórica
- Eixo X compartilhado para comparação temporal
- Formatação em dólares americanos
- Range slider interativo
- Altura otimizada (900px)

## 📋 Pré-requisitos

```bash
pip install yfinance requests beautifulsoup4 pandas plotly nbformat
```

### **Dependências Específicas:**
- `yfinance`: Para dados de preços de ações
- `requests`: Para download de páginas web
- `beautifulsoup4`: Para parsing HTML
- `pandas`: Para manipulação de dados
- `plotly`: Para visualizações interativas
- `nbformat`: Para trabalhar com notebooks

## � Como Executar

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

4. **Verificação dos dados:**
   - Question 1-2: Tesla (preço e receita)
   - Question 3-4: GameStop (preço e receita)
   - Question 5-6: Visualizações comparativas

## 📊 Fontes de Dados

### **Dados de Preço:**
- **Fonte:** Yahoo Finance via yfinance API
- **Símbolos:** TSLA (Tesla), GME (GameStop)
- **Período:** Dados históricos máximos disponíveis
- **Frequência:** Dados diários

### **Dados de Receita:**
- **Tesla:** https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-PY0220EN-SkillsNetwork/labs/project/revenue.htm
- **GameStop:** https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-PY0220EN-SkillsNetwork/labs/project/stock.html
- **Formato:** Tabelas HTML com dados anuais
- **Moeda:** USD (dólares americanos)

## 🔍 Limitações

- Dados limitados até Junho 2021 (conforme especificado no projeto)
- Dependência de conectividade com Yahoo Finance
- Possíveis mudanças na estrutura das páginas web
- Dados históricos sujeitos a ajustes

## 📈 Resultados Esperados

Após executar o notebook completamente, você obterá:

1. **Dados históricos completos** de Tesla e GameStop
2. **Dois gráficos interativos** comparativos (preço vs receita)
3. **DataFrames limpos** prontos para análise adicional
4. **Visualizações com range slider** para exploração temporal

## 🎓 Contexto Educacional

Este projeto faz parte do curso **IBM Developer Skills Network** e demonstra:

- Técnicas de web scraping com BeautifulSoup
- Integração com APIs financeiras (yfinance)
- Processamento e limpeza de dados financeiros
- Criação de visualizações interativas com Plotly
- Boas práticas de análise de dados

## 🤝 Contribuição

Sinta-se à vontade para contribuir com:
- Melhorias na função `make_graph`
- Adição de outras empresas para análise
- Otimização do código de web scraping
- Novos tipos de visualização
- Melhorias na limpeza de dados

## � Licença

Este projeto é parte do curso IBM Developer Skills Network e é fornecido para fins educacionais.

---

**⏱️ Tempo Estimado:** 30 minutos
**💡 Dificuldade:** Intermediário
**🎯 Habilidades:** Web Scraping, Análise de Dados, Visualização</content>
<parameter name="filePath">e:\datajack\POS\IBM\README.md