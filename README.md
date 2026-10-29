# MacroSeries Studio (Time Series & BCB Hub)

Uma plataforma moderna, ágil e flexível para **visualização, comparação, agregação e análise de séries temporais**, com integração nativa às APIs de Dados Abertos do **Banco Central do Brasil (SGS)** e suporte completo a múltiplos arquivos CSV locais e links da web.

---

## 🚀 Principais Funcionalidades

- **Adição Instantânea por Código SGS ou Link**:
  - Digite o código de qualquer série do SGS do Banco Central (ex: `432` para Selic, `4537` para DBGG, `25053` para Custo da DPF) ou cole uma URL direta de arquivo CSV na web.
  - Botões de atalho rápido (chips) com as séries macroeconômicas mais utilizadas (Selic, CDI, IPCA, Câmbio PTAX, DBGG, DLSP, IBC-Br, etc.).
- **Fatiamento e Cache Anti-Bloqueio**:
  - O backend Python particiona consultas longas em blocos seguros de 5 anos com pausas anti-throttling para proteger contra limites do BCB e armazena os dados em cache local (`.cache/`), tornando acessos posteriores instantâneos.
  - Fallback automático para modo client-side caso a página seja executada de forma estática (como no GitHub Pages ou duplo clique no arquivo HTML).
- **Gerenciador Avançado de Séries**:
  - Personalização de cor e rótulo de cada série em tempo real.
  - Suporte a **Eixo Y Duplo (Y1 / Y2)**: compare séries em escalas totalmente distintas (ex: Selic a ~10-14% no Eixo Esquerdo e Dívida Pública a ~80% do PIB no Eixo Direito) sem distorcer o gráfico.
  - Ocultar/exibir e remover séries individualmente.
- **Regras de Agregação e Frequência**:
  - Frequências: Original, Diária, Mensal, Trimestral e Anual.
  - Agregações: Média, Somatório, Último Valor (fechamento de período — essencial para variáveis de estoque e dívida), Primeiro Valor e 1ª Metade do Mês.
- **Modos de Operação**:
  - Séries Individuais.
  - Operações matemáticas entre séries: **Diferença (A - B)** e **Razão (A / B)**.
  - Normalização por **Base 100** (indexação no ponto inicial).
- **Controles de Eixos e Estilo**:
  - Formato flexível do Eixo X (Automático, Dia/Mês/Ano, Mês/Ano, Apenas Ano).
  - Controle de densidade dos rótulos (Otimizado, Todos os Pontos ou Pular a cada N pontos).
  - Linha contínua vs. pontos visíveis, suavização de curvas (spline) e preenchimento de área sombreada.
- **Exportação Completa**:
  - **Exportar CSV**: Consolida as séries visíveis no gráfico na frequência e período selecionados, com formatação padrão brasileira (delimitador `;` e vírgula decimal).
  - **Exportar Imagem PNG**: Exportação em alta resolução com fundo branco garantido (sem transparência indesejada) e legendas nítidas.
- **Integração Python & Matplotlib**:
  - Script Python (`app.py`) que serve a interface web local e também pode ser executado via linha de comando (`--cli`) para gerar figuras de qualidade de publicação diretamente no Matplotlib com eixos gêmeos (`twinx`).

---

## 🛠️ Como Utilizar

### Opção 1: Executando com o Backend Python (Recomendado)

O servidor Python integrado utiliza apenas a biblioteca padrão do Python para o servidor HTTP e gerencia o cache local do SGS e proxies de URL:

```bash
# Iniciar o servidor local (abre o navegador automaticamente em http://127.0.0.1:8000)
python3 app.py
```

#### Modo Linha de Comando (CLI Matplotlib)
Você também pode plotar diretamente via terminal com Matplotlib:

```bash
# Plotar Selic vs Custo Médio vs DBGG a partir de 2001
python3 app.py --cli --series 432,25053,4537 --start 01/01/2001

# Salvar o gráfico diretamente em arquivo de imagem
python3 app.py --cli --series 432,25053,4537 --start 01/01/2001 --output painel_macro.png
```

---

### Opção 2: Modo Web Standalone (Navegador Puro ou GitHub Pages)

Você pode simplesmente abrir o arquivo `index.html` em qualquer navegador moderno ou hospedá-lo no GitHub Pages.
- O aplicativo detectará que está em modo standalone e consultará a API de dados abertos do Banco Central diretamente do navegador via requisições assíncronas em lotes.

---

## 📊 Códigos SGS Úteis do Banco Central

| Código | Descrição | Periodicidade |
| :---: | :--- | :---: |
| **432** | Taxa Selic Meta (% a.a.) | Diária |
| **11** | Taxa Selic / CDI Diária (% a.a.) | Diária |
| **25053** | Custo Médio da DPF em 12 Meses (% a.a.) | Mensal |
| **4537** | Dívida Bruta do Governo Geral - DBGG (% PIB) | Mensal |
| **4504** | Dívida Líquida do Setor Público - DLSP (% PIB) | Mensal |
| **433** | IPCA - Variação Mensal (%) | Mensal |
| **189** | IGP-M - Variação Mensal (%) | Mensal |
| **1** | Taxa de Câmbio USD/BRL - PTAX Venda | Diária |
| **24363** | Índice de Atividade Econômica do BCB (IBC-Br) | Mensal |
| **13522** | Meta para a Inflação (% a.a.) | Anual |
| **4380** | PIB Acumulado em 12 Meses (R$ Milhões) | Mensal |

---

## 📄 Licença

Distribuído sob a licença MIT. Sinta-se livre para utilizar, modificar e integrar em seus projetos de pesquisa econômica e análise de dados.
