<div align="center">

# 🏦 CVM Fund Data

**An ETL pipeline and REST API for the daily history of every investment fund registered with Brazil's securities regulator (CVM).**

[![Tests](https://github.com/RobsonRamos/CVMFundData/workflows/Tests/badge.svg?branch=master)](https://github.com/RobsonRamos/CVMFundData/actions)
[![Python](https://img.shields.io/badge/Python-3.7%20|%203.8%20|%203.9-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-REST_API-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![asyncio](https://img.shields.io/badge/asyncio-aiohttp-2C5BB4)](https://docs.aiohttp.org/)

[Overview](#-overview) •
[Why it's challenging](#-why-its-challenging) •
[Architecture](#-architecture) •
[Getting started](#-getting-started) •
[API](#-api) •
[Tests](#-tests)

</div>

---

## 🔎 Overview

The **CVM** (*Comissão de Valores Mobiliários*, Brazil's equivalent of the U.S. SEC) publishes the daily report of **every investment fund in the country** as open data: NAV, quota value, net worth, inflows, outflows and number of investors. The data comes as one large CSV per month, spread over years of history. That format is not something you can query.

**CVM Fund Data** turns that raw dump into a **queryable API**. It downloads every monthly file from January 2017 to today, parses and enriches it with **daily returns**, stores it in **MongoDB**, and serves it over HTTP, all with a single `docker-compose up`.

| | |
|---|---|
| **Field of study** | Data engineering · Financial data · Open government data · Backend development |
| **Data source** | [dados.cvm.gov.br, *Informe Diário de Fundos*](https://dados.cvm.gov.br/dataset/fi-doc-inf_diario) |
| **Scale** | Thousands of funds × business days × several years (millions of records) |
| **Stack** | Python · asyncio / aiohttp · Flask-RESTful · MongoDB · Docker Compose · GitHub Actions |

### ✨ Features

- ⚡ **Concurrent downloads.** `asyncio` + `aiohttp`, with a bounded semaphore (12 parallel jobs) and automatic retry.
- 🧮 **Data enrichment.** Daily return per fund, `quote(t) / quote(t-1) − 1`, carried correctly **across month boundaries**.
- 🗄️ **Indexed storage.** MongoDB collection indexed by CNPJ (the fund's tax ID) for fast lookups.
- 🔌 **REST API.** Query any fund by CNPJ with an optional date range.
- 🐳 **One-command setup.** Docker Compose starts the API and the database together.
- ✅ **CI on a 3 × 3 matrix.** Tests run on Ubuntu, macOS and Windows with Python 3.7, 3.8 and 3.9.

---

## 🧠 Why it's challenging

1. **Volume.** Each monthly file holds daily records for *every* fund in Brazil. Downloading years of history one file at a time is slow, so the loader uses **asynchronous I/O with back-pressure** (a bounded semaphore) to stay fast without overloading the public server.
2. **Unreliable networks.** Public government endpoints fail now and then. Each download is retried before the pipeline gives up.
3. **Stateful calculations across files.** A daily return needs *yesterday's* quota value. On the first day of a month, that value is in the **previous file**. The reader keeps the last record of each fund from one month to the next so the return series has no gaps.
4. **Real-world data modeling.** Funds are identified by CNPJ, values are in BRL, and the CSV layout comes from a regulator rather than a developer-friendly API.
5. **Production concerns.** Containerization, service dependencies, memory limits, cross-platform CI and test coverage.

---

## 🏗 Architecture

```mermaid
flowchart LR
    CVM[(dados.cvm.gov.br<br/>monthly CSV files)] -->|async download<br/>12 parallel jobs + retry| C[CVMFileDataClient]
    C --> FS[[Local CSV files]]
    FS --> R[FundFileReader<br/>parse + daily returns]
    R --> DB[(MongoDB<br/>FundsDailyData<br/>index: cnpj)]
    DB --> API[Flask-RESTful<br/>/FundsDataService]
    API --> U((Client))
```

```text
CVMFundData/
├── docker-compose.yml        # API + MongoDB
├── Dockerfile
└── src/
    ├── app.py                # Run ETL (2017 → today), then start the API
    ├── etl/
    │   ├── dataLoader.py     # Orchestration
    │   ├── loader/           # Async CVM downloader
    │   └── reader/           # CSV parser + return calculation
    ├── data/database.py      # MongoDB access layer
    ├── domain/               # Fund, FundDailyData, query objects
    ├── api/                  # Flask-RESTful resources
    └── tests/                # unittest suite + sample data
```

---

## 🚀 Getting started

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and Docker Compose

### Run

```bash
docker-compose build
docker-compose up
```

The ETL runs on startup. When it finishes, the API is available at `http://localhost:5000`.

> 💡 The first run downloads several years of data and can take a while.

---

## 🔌 API

`GET /FundsDataService`

| Parameter | Required | Format | Description |
|---|---|---|---|
| `cnpj` | ✅ | digits only | Fund's tax ID |
| `startDate` | ❌ | `YYYY-MM-DD` | Start of the date range |
| `endDate` | ❌ | `YYYY-MM-DD` | End of the date range |

**Example**

```http
GET http://localhost:5000/FundsDataService?cnpj=00017024000153&startDate=2017-02-02&endDate=2019-02-10
```

**Response fields** (inside `data`)

| Field | Description |
|---|---|
| `cnpj` | Fund's unique identifier |
| `quoteDate` | Reference date |
| `portfolioValue` | Total portfolio value (BRL) |
| `quoteValue` | Quota value |
| `fundNetWorth` | Fund net worth (BRL) |
| `investments` | Total inflows of the day (BRL) |
| `withdrawals` | Total outflows of the day (BRL) |
| `numberOfInvestors` | Number of investors |
| `dailyReturn` | `quote(t) / quote(t-1) − 1` |

---

## ✅ Tests

```bash
cd src
coverage run -m unittest discover -s ./tests && coverage report
```

Tests run automatically on every push and pull request through [GitHub Actions](.github/workflows/main.yml).

---

## 📄 License

Distributed under the [MIT License](LICENSE). © 2021 Robson Ramos

---

<div align="center">

Made with ☕ by [Robson Ramos](https://github.com/RobsonRamos) · If this project helped you, consider giving it a ⭐

</div>
