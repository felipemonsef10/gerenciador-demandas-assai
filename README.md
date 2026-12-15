# Gerenciador de Demandas

> App em Streamlit que consulta a API do portal de pedidos de um cliente varejista, consolida as demandas de entrega de todas as lojas e permite filtrar por loja e status.

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

## Problema

A equipe comercial precisava entrar no portal do cliente, abrir página por página e conferir quais pedidos ainda estavam pendentes de recebimento em cada loja. O app faz essa consulta de uma vez e mostra tudo em uma tabela filtrável.

## Como funciona

```mermaid
flowchart LR
    A[Botão Atualizar Demandas] --> B[API do portal: 4 páginas]
    B --> C[Tratamento com pandas]
    C --> D[data/demandas.csv]
    D --> E[Tabela no Streamlit com filtros por loja e status]
```

- `src/processamento_demandas.py`: busca as páginas na API com `requests`, extrai loja, número da demanda, status, data sugerida, id de agendamento e data efetiva, e salva em CSV.
- `app.py`: interface em Streamlit com cache (`st.cache_data`), botão de atualização e filtros na barra lateral.

## Como rodar

```bash
uv sync                # ou: pip install -r requirements.txt
cp .env.example .env   # preencha URL e token da API
uv run streamlit run app.py
```

Variáveis de ambiente:

| Variável | Descrição |
|---|---|
| `URL_TRIZY` | Endereço da API de demandas do portal |
| `TOKEN` | Token de acesso (Bearer) |
| `PATH_SAVE_DEMANDAS` | Pasta onde o CSV é salvo (ex.: `data`) |

## Estrutura

```
├── app.py                       # Interface Streamlit
├── src/processamento_demandas.py # Coleta e tratamento dos dados
├── .env.example
└── pyproject.toml / requirements.txt
```

## Próximos passos

- Paginação automática (hoje são 4 páginas fixas)
- Indicadores de atraso por loja (data sugerida x data efetiva)
- Agendar a atualização em vez de depender do botão
