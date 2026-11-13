# Quantilica: Infraestrutura de Dados Públicos Brasileiros

A Quantilica é uma organização focada na coleta, **preservação histórica de arquivos brutos**, normalização, exploração e publicação de dados públicos brasileiros (econômicos, estatísticos, meteorológicos, fiscais, trabalhistas, educacionais, societários, eleitorais e de saúde).

Este ecossistema é composto por um conjunto de projetos modulares que trabalham de forma coordenada para preservar de forma imutável os dados brutos das fontes oficiais ("nada se apaga") e transformá-los em ativos analíticos de alta qualidade.

---

## 📂 Visão Geral do Ecossistema

Os projetos estão organizados por domínios de dados e funções arquiteturais:

### Domínios de Dados
*   **IBGE/SIDRA:** `ibge-sidra-fetcher`, `sidra-sql`, `sidra-pipelines`
*   **DATASUS & INEP:** `datasus-fetcher`, `inep-fetcher`
*   **Fiscais e Tesouro:** `tesouro-direto-fetcher`, `rtn-fetcher`, `rfb-cnpj-fetcher`
*   **Banco Central:** `bcb-sgs-fetcher` (SGS — séries temporais)
*   **Infraestrutura e Energia:** `anp-fetcher` (Petróleo/Gás), `anac-fetcher` (Aviação Civil)
*   **Outros:** `comex-fetcher` (Comércio Exterior), `inmet-fetcher` (Meteorologia), `pdet-fetcher` (Trabalho/CAGED/RAIS)

### Infraestrutura Comum
*   **`quantilica-core`**: Base estável de utilitários domain-neutral (HTTP, Storage, Logging, Metadata).
*   **`quantilica-analytics`**: Camada de processamento analítico (Parquet, Polars, Schema).
*   **`quantilica-cli`**: Interface de linha de comando unificada com arquitetura de plugins via entry points.
*   **`docs` / [docs.quantilica.com](https://docs.quantilica.com)**: Documentação centralizada e portal da organização.

---

## 🏗️ Padrões Arquiteturais

Os projetos seguem três padrões principais de implementação:

1.  **Bibliotecas/CLIs de Coleta (Data Clients):** Pacotes enxutos focados em baixar, preservar todas as revisões históricas (`@timestamp`, sem nunca apagar ou sobrescrever versões anteriores) e padronizar dados brutos (`fetcher`, `reader`, `storage`).
2.  **Apps Web de Exploração:** Interfaces Flask para consulta de metadados e visualização de catálogos (`create_app`, `PostgreSQL`, `Redis`).
3.  **ETL Declarativo / Pipelines:** Motores Python que executam transformações baseadas em arquivos de configuração TOML/SQL.

---

## 🛠️ Stack Tecnológica Padronizada

Para garantir a manutenibilidade, todos os projetos novos e migrados seguem esta stack:

*   **Linguagem:** Python >= 3.12
*   **Gerenciamento:** `uv` para pacotes e ambientes virtuais.
*   **Build System:** `hatchling`.
*   **Qualidade:** `ruff` para linting/formatação e `pytest` para testes unitários.
*   **Infra:** `quantilica-core` para logging estruturado, resiliência HTTP e manifestos de proveniência.

---

## 🗺️ Roadmap de Integração

A Quantilica está em processo de unificação técnica seguindo estas camadas:
1.  **Data Clients:** Bibliotecas que falam com fontes oficiais (Em progresso/Finalizado).
2.  **Storage Layer:** Armazenamento atômico, imutável e *append-only* de versões históricas (`@timestamp`) com manifestos SHA256 — nada se apaga.
3.  **Metadata Registry:** Catálogo unificado de fontes e datasets.
4.  **Data Access Layer:** Abstração de acesso via Parquet e Polars.

---
*Para mais detalhes sobre a visão estratégica, consulte o [Roadmap Estratégico](https://docs.quantilica.com/roadmap).*
*Para detalhes técnicos e planos de infraestrutura, consulte [.github/ARCHITECTURE.md](ARCHITECTURE.md).*

*Atualizado em: 10 de agosto de 2026*
