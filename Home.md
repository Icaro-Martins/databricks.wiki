# 📊 Documentação Técnica

Bem-vindo(a) à **Wiki de documentação técnica** do meu portfólio de Engenharia de Dados.

Este espaço foi criado para documentar **arquiteturas, decisões técnicas, pipelines e boas práticas**
aplicadas em projetos práticos e reais do dia a dia, utilizando conceitos modernos de **Data Engineering, Cloud e Big Data**.

Aqui você encontrará desde a visão arquitetural até detalhes de implementação dos projetos.


## 🎯 Objetivo

- Documentar projetos de **Engenharia de Dados de ponta a ponta**
- Demonstrar **raciocínio arquitetural** e boas práticas
- Servir como material técnico
- Centralizar diagramas, fluxos e decisões técnicas


## 🏗️ Arquitetura de Referência

A maioria dos projetos documentados nesta Wiki segue uma **arquitetura Lakehouse moderna**, baseada em boas práticas amplamente adotadas no mercado.

> A imagem abaixo representa uma arquitetura usada utilizada como base para os projetos deste portfólio, nem todas ferramentas foram criadas.

### 📐 Diagrama de Arquitetura

[Arquitetura Lakehouse – Azure + Databricks](https://learn.microsoft.com/pt-br/azure/architecture/databases/architecture/azure-data-factory-on-azure-landing-zones-baseline)

![alt](https://learn.microsoft.com/pt-br/azure/architecture/databases/architecture/_images/azure-data-factory-baseline.png)

**Descrição da arquitetura:**
- Ingestão de dados batch e streaming
- Armazenamento em camadas **Bronze, Silver e Gold**
- Armazenamento em Dalta Lake
- Processamento distribuído com Apache Spark
- Governança, segurança e controle de acesso
- Disponibilização para consumo analítico