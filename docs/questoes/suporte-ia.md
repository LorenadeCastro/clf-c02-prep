# Questões · Dia 7 — Suporte, IA e diversos

15 questões sobre planos de suporte, recursos AWS e serviços de inteligência artificial.

---

??? question "1. Qual plano de suporte inclui um Technical Account Manager (TAM) dedicado?"
    A) Business
    B) Enterprise On-Ramp
    C) Enterprise
    D) Developer

    ??? success "Ver resposta"
        **C — Enterprise.** O **On-Ramp** tem TAM **compartilhado**;
        Business e Developer **não têm TAM**.

??? question "2. Qual plano de suporte é gratuito e não inclui suporte técnico?"
    A) Basic
    B) Developer
    C) Business
    D) Enterprise

    ??? success "Ver resposta"
        **A — Basic.** Inclui apenas suporte a **faturamento e conta**, documentação,
        whitepapers e verificações básicas do Trusted Advisor.

??? question "3. Uma empresa tem cargas em produção e precisa de suporte 24/7 por telefone, mas não precisa de TAM. Qual plano?"
    A) Developer
    B) Business
    C) Enterprise On-Ramp
    D) Enterprise

    ??? success "Ver resposta"
        **B — Business.** É o plano mais cobrado no exame: **24/7, Trusted Advisor
        completo, sem TAM**.

??? question "4. Qual plano oferece tempo de resposta de 15 minutos para casos de impacto crítico?"
    A) Business
    B) Enterprise On-Ramp
    C) Enterprise
    D) Developer

    ??? success "Ver resposta"
        **C — Enterprise.** On-Ramp responde em **30 minutos**; Business, em **1 hora**.

??? question "5. Onde comprar software de terceiros já pronto, com cobrança na própria fatura da AWS?"
    A) AWS Partner Network
    B) AWS Marketplace
    C) AWS Professional Services
    D) AWS Service Catalog

    ??? success "Ver resposta"
        **B — AWS Marketplace.** O **APN** é a rede de parceiros;
        **Professional Services** é consultoria da própria AWS.

??? question "6. Qual serviço analisa o sentimento de comentários de clientes em texto?"
    A) Amazon Textract
    B) Amazon Comprehend
    C) Amazon Translate
    D) Amazon Polly

    ??? success "Ver resposta"
        **B — Comprehend**, serviço de **NLP** que detecta sentimento, entidades,
        idioma e categorias.

??? question "7. Qual serviço extrai texto e tabelas de formulários digitalizados em PDF?"
    A) Amazon Comprehend
    B) Amazon Textract
    C) Amazon Rekognition
    D) Amazon Kendra

    ??? success "Ver resposta"
        **B — Textract.** Regra: **Textract lê o documento; Comprehend entende o texto**.

??? question "8. Qual serviço converte fala em texto?"
    A) Amazon Polly
    B) Amazon Transcribe
    C) Amazon Lex
    D) Amazon Translate

    ??? success "Ver resposta"
        **B — Transcribe** (áudio → texto).
        **Polly** faz o inverso: texto → áudio.

??? question "9. Qual serviço identifica objetos e rostos em imagens e vídeos?"
    A) Amazon Rekognition
    B) Amazon Textract
    C) Amazon Comprehend
    D) Amazon Personalize

    ??? success "Ver resposta"
        **A — Rekognition**, o serviço de **visão computacional** da AWS.

??? question "10. Uma equipe de cientistas de dados quer construir, treinar e implantar um modelo próprio de machine learning. Qual serviço?"
    A) Amazon Comprehend
    B) Amazon SageMaker
    C) Amazon Rekognition
    D) Amazon Bedrock

    ??? success "Ver resposta"
        **B — SageMaker.** O gatilho é **"criar e treinar um modelo próprio"**.
        Os demais são serviços de IA **prontos** ou acesso a modelos de fundação.

??? question "11. Qual serviço fornece acesso a modelos de fundação de IA generativa via API, sem gerenciar infraestrutura?"
    A) Amazon SageMaker
    B) Amazon Bedrock
    C) Amazon Lex
    D) Amazon Kendra

    ??? success "Ver resposta"
        **B — Bedrock.** Gatilhos: **"IA generativa", "modelo de fundação", "LLM"**.

??? question "12. Qual serviço permite criar um chatbot conversacional com intents e slots?"
    A) Amazon Polly
    B) Amazon Lex
    C) Amazon Connect
    D) Amazon Comprehend

    ??? success "Ver resposta"
        **B — Lex**, a mesma tecnologia por trás da Alexa.
        O **Connect** é a central de atendimento (contact center).

??? question "13. Qual serviço entrega desktops virtuais gerenciados aos funcionários?"
    A) Amazon AppStream 2.0
    B) Amazon WorkSpaces
    C) Amazon Lightsail
    D) AWS Outposts

    ??? success "Ver resposta"
        **B — WorkSpaces** (VDI). O **AppStream 2.0** faz streaming de **aplicações**
        individuais, não do desktop completo.

??? question "14. Qual canal deve ser usado para denunciar que um recurso da AWS está enviando spam ou hospedando malware?"
    A) AWS Support Center
    B) AWS Abuse
    C) AWS Trusted Advisor
    D) AWS Artifact

    ??? success "Ver resposta"
        **B — AWS Abuse**, o canal oficial para denúncias de uso indevido.

??? question "15. Qual recurso da AWS é uma comunidade oficial de perguntas e respostas, disponível gratuitamente?"
    A) AWS re:Post
    B) AWS IQ
    C) AWS Skill Builder
    D) AWS Managed Services

    ??? success "Ver resposta"
        **A — AWS re:Post**, sucessor dos fóruns oficiais.
        **AWS IQ** conecta a especialistas pagos; **Skill Builder** é a plataforma de cursos.

---

➡️ Hora do teste completo: **[Simulado final de 65 questões](simulado-final.md)**
