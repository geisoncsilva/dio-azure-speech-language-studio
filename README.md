# 🎙️🧠 Análise de Fala e Linguagem Natural com Azure AI (Speech & Language Studio)

![Azure](https://img.shields.io/badge/Microsoft%20Azure-0089D6?style=for-the-badge&logo=microsoft-azure&logoColor=white)
![AI-900](https://img.shields.io/badge/Certification-AI--900-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge)

## 📋 Sobre o Projeto
Este repositório documenta a aplicação prática dos serviços cognitivos do **Microsoft Azure AI**, explorando o **Azure Speech Studio** e o **Azure Language Studio**. 

O projeto simula um fluxo real de **Atendimento ao Cliente (SAC)** de uma empresa fictícia de telecomunicações (*NovaConnect Telecom*), onde chamadas de voz são transcritas para texto e posteriormente analisadas para extração de sentimentos, frases-chave e identificação de entidades.

---

## 🎯 Objetivos de Aprendizagem
* Configurar recursos de **Azure AI Services** no portal do Azure.
* Realizar transcrição de áudio para texto (*Speech-to-Text*) e síntese de voz (*Text-to-Speech*) no **Speech Studio**.
* Aplicar técnicas de Processamento de Linguagem Natural (NLP) no **Language Studio** (Análise de Sentimentos, Extração de Frases-Chave e Reconhecimento de Entidades Nomeadas - NER).
* Documentar arquitetura, resultados e *insights* técnicos de forma estruturada.

---

## 🏗️ Arquitetura do Fluxo Prático

```text
[Áudio de Atendimento (.wav)] 
       │
       ▼
┌─────────────────────────┐
│   Azure Speech Studio   │ ──► Speech-to-Text (Transcrição)
└─────────────────────────┘
       │
       ▼ (Texto Transcrito)
┌─────────────────────────┐
│  Azure Language Studio  │ ──► Sentiment Analysis + Key Phrases + NER
└─────────────────────────┘
       │
       ▼
[Insights de Negócio e Classificação de Chamados]
