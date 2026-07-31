# Dia 7 · IA, machine learning e serviços finais

> Tema em **crescimento** na CLF-C02. As versões recentes da prova incluem IA generativa.

## 1. Serviços de IA prontos (não exigem conhecimento de ML)

| Serviço | O que faz | Gatilho na questão |
|---|---|---|
| **Amazon Comprehend** | NLP: **sentimento**, entidades, idioma, classificação de texto | *"analisar comentários de clientes"* |
| **Amazon Textract** | extrai **texto e tabelas de documentos e imagens** (OCR) | *"digitalizar formulários", "ler PDFs escaneados"* |
| **Amazon Translate** | tradução automática entre idiomas | *"traduzir o site"* |
| **Amazon Transcribe** | **áudio → texto** | *"transcrever ligações", "legendas"* |
| **Amazon Polly** | **texto → áudio** (voz sintetizada) | *"ler o texto em voz alta"* |
| **Amazon Lex** | **chatbots** com intents e slots (tecnologia da Alexa) | *"assistente virtual", "chatbot"* |
| **Amazon Rekognition** | análise de **imagem e vídeo**: rostos, objetos, moderação | *"identificar objetos em fotos"* |
| **Amazon Personalize** | motor de **recomendação** | *"recomendar produtos"* |
| **Amazon Forecast** | **previsão** de séries temporais | *"prever demanda de estoque"* |
| **Amazon Fraud Detector** | detecção de fraude online | *"identificar transações fraudulentas"* |
| **Amazon Kendra** | **busca inteligente** em documentos corporativos | *"pesquisar na base de conhecimento"* |

!!! frase "A frase que resolve metade das questões"
    *"Textract **lê** o documento · Comprehend **entende** o texto · Transcribe **ouve** ·
    Polly **fala** · Rekognition **enxerga** · Translate **traduz** · Lex **conversa**."*

---

## 2. Machine learning e IA generativa

| Serviço | O que faz |
|---|---|
| **Amazon SageMaker** | plataforma completa para **criar, treinar e implantar modelos próprios** de ML |
| **Amazon Bedrock** | acesso a **modelos de fundação (IA generativa)** de vários fornecedores via API, sem gerenciar infraestrutura |
| **Amazon Q** | assistente de IA generativa — **Q Business** (para a empresa) e **Q Developer** (para código) |
| **AWS Trainium / Inferentia** | chips próprios da AWS para **treinar** e **inferir** modelos com melhor custo |

!!! pegadinha "SageMaker x serviço pronto x Bedrock"
    - *"criar e treinar um modelo próprio", "cientista de dados"* → **SageMaker**
    - *"usar IA pronta sem experiência em ML"* → serviço específico (Comprehend, Rekognition…)
    - *"IA generativa", "modelo de fundação", "chatbot com LLM"* → **Bedrock**

!!! warning "Tema novo na prova"
    Relatos recentes de candidatos indicam **mais questões de IA generativa** (Bedrock, Amazon Q)
    do que nas versões antigas do exame. Não pule esta página.

---

## 3. Serviços diversos que aparecem em uma ou duas questões

| Serviço | Categoria | O que faz |
|---|---|---|
| **Amazon Connect** | contact center | central de atendimento na nuvem |
| **Amazon WorkSpaces** | desktop | **VDI** — desktop virtual gerenciado |
| **Amazon AppStream 2.0** | desktop | streaming de aplicações |
| **Amazon Chime / WorkMail** | produtividade | reunião e e-mail (exemplos de **SaaS**) |
| **AWS Amplify** | desenvolvimento | full-stack para web e mobile |
| **AWS AppSync** | desenvolvimento | API **GraphQL** gerenciada |
| **AWS AppFlow** | integração | integra SaaS (Salesforce, Slack) com a AWS |
| **AWS Device Farm** | teste | testar apps em dispositivos reais |
| **Amazon Pinpoint** | comunicação | campanhas de marketing multicanal |
| **AWS Ground Station** | especializado | antenas de satélite como serviço |
| **Amazon Braket** | especializado | computação quântica |
| **AWS IoT Core** | IoT | conecta dispositivos IoT |
| **Amazon Managed Blockchain** | blockchain | redes blockchain gerenciadas |
| **AWS Elastic Disaster Recovery** | DR | recuperação de desastre gerenciada |
| **AWS Backup** | backup | backup centralizado de vários serviços |

➡️ **[Resolver as questões de suporte e IA](questoes/suporte-ia.md)**
