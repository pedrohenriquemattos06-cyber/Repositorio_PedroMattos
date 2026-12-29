# 🚀 Portfólio de Data Analytics - Pedro Mattos

Analista de Sistemas focado em modelagem e performance Oracle (PL/SQL), integração com Python e visualização estratégica.

---

## 🚛 Projeto 1: Gestão de Frota de Veículos
Sistema de controle de frota desenvolvido para portfólio técnico.

* **Relatórios:** SAP Crystal Reports 2020 com layouts profissionais.
* **Backend:** Scripts complexos de PL/SQL para gestão de KM e manutenção.

---

## 🏎️ Projeto 2: Dashboard de Performance F1
Integração ponta a ponta para análise de performance dos 5 primeiros GPs de 2024.

* **Extração:** Python (API OpenF1) integrando dados de pilotos e posições.
* **Processamento:** Oracle XE com Procedures PL/SQL para saneamento de dados.
* **Insights:** KPIs de liderança e saldo de ultrapassagens (Ganhos de Posição).

---

## ☁️ Projeto 3: Pipeline de Dados com Databricks (Engenharia de Dados)
Implementação de Arquitetura Medallion para análise escalável.

* **Processamento:** Uso de PySpark para criação das camadas Bronze, Silver e Gold.
* **Armazenamento:** Utilização de Delta Lake para garantir a integridade e versionamento dos dados.
* **Destaque:** Automação do saneamento de dados (Silver) e criação de agregados de negócio (Gold) para análise de frota e performance.

---

## ⚡ Projeto 4: Oracle Performance Tuning & Health Monitor
Laboratório prático e reproduzível de tuning de SQL e monitoramento de saúde em Oracle Database, com ambiente 100% em Docker e massa de dados realista de ERP (3,65 milhões de linhas).

* **Banco & Monitoramento (PL/SQL):** Modelagem de ERP com gargalos propositais e package `PKG_DBA_HEALTH_MONITOR` para detecção de locks e sessões bloqueadoras, uso de tablespaces, Top SQL e registro de alertas em transação autônoma (`PRAGMA AUTONOMOUS_TRANSACTION`).
* **Tuning de SQL:** Otimização de queries críticas aplicando SARGability, reescrita com `EXISTS`, criação de índices compostos/covering, coleta de estatísticas (`DBMS_STATS`) e análise comparativa de planos de execução (`EXPLAIN PLAN` / `DBMS_XPLAN`).
* **Automação (Python & Docker):** Ambiente containerizado com `benchmark_runner.py` (execução comparativa antes x depois medindo tempo, CPU e logical/physical reads) e `health_monitor.py` (diagnóstico em tempo real, simulação de lock e exportação de relatórios em `.md` e `.json`).
