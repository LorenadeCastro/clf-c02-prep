# Dia 7 · Planos de suporte e recursos AWS

> Domínio 4. Bloco de pura memorização — ótimo para revisar na véspera.

## 1. Os cinco planos de suporte

| Plano | A partir de | Suporte técnico | Resposta crítica | Trusted Advisor | TAM |
|---|---|---|---|---|---|
| **Basic** | **grátis** | ❌ só faturamento e conta | — | básico | ❌ |
| **Developer** | US$ 29/mês | **horário comercial**, e-mail | sistema comprometido **< 12 h** | básico | ❌ |
| **Business** | US$ 100/mês | **24/7** telefone, chat e e-mail | produção parada **< 1 h** | **completo** | ❌ |
| **Enterprise On-Ramp** | US$ 5.500/mês | 24/7 | **< 30 min** | completo | **compartilhado** |
| **Enterprise** | US$ 15.000/mês | 24/7 | **< 15 min** | completo | **dedicado** |

### Como a prova pergunta

| Enunciado | Resposta |
|---|---|
| *"apenas suporte a faturamento e verificações básicas"* | **Basic** |
| *"ambiente de teste e desenvolvimento, horário comercial"* | **Developer** |
| *"produção 24/7 com Trusted Advisor completo, sem TAM"* | **Business** |
| *"TAM compartilhado e resposta crítica em 30 minutos"* | **Enterprise On-Ramp** |
| *"TAM dedicado, resposta em 15 minutos, Concierge"* | **Enterprise** |
| *"acesso à AWS Support API"* | **Business** ou superior |
| *"revisões de arquitetura e apoio a event planning"* | **Enterprise On-Ramp** ou **Enterprise** |

!!! pegadinha "Os três cortes que decidem a questão"
    1. **Suporte técnico existe?** Não → **Basic**.
    2. **É 24/7?** Não → **Developer**. Sim → Business ou acima.
    3. **Tem TAM?** Não → **Business**. Compartilhado → **On-Ramp**. Dedicado → **Enterprise**.

!!! warning "Nomenclatura mais recente"
    A AWS vem reorganizando os planos para **Basic / Business+ / Enterprise / Unified Operations**.
    A CLF-C02 e a maioria dos simulados ainda usam o modelo de **5 planos** acima —
    priorize essa tabela, mas reconheça os dois nomes se aparecerem.

---

## 2. Serviços de apoio e recursos

| Recurso | O que é |
|---|---|
| **AWS Trusted Advisor** | recomendações automáticas em **5 categorias**: custo, performance, segurança, tolerância a falhas e **limites de serviço** |
| **AWS Health Dashboard** | eventos e manutenções da AWS que afetam **os seus recursos** |
| **AWS Support Center** | abertura e acompanhamento de casos técnicos |
| **AWS Professional Services** | equipe da própria AWS para projetos de consultoria e adoção |
| **AWS Partner Network (APN)** | rede de parceiros: **Consulting Partners** (serviços) e **Technology Partners** (software) |
| **AWS Marketplace** | loja de software de terceiros com cobrança na própria fatura AWS |
| **AWS IQ** | conecta a especialistas AWS certificados para trabalhos pontuais |
| **AWS Managed Services (AMS)** | a AWS opera a infraestrutura para o cliente |
| **AWS Training and Certification** | trilhas de aprendizado e certificações |
| **AWS Skill Builder** | plataforma de cursos online |
| **AWS re:Post** | comunidade oficial de perguntas e respostas (sucessora dos fóruns) |
| **Whitepapers e documentação** | disponíveis gratuitamente para todos os planos |
| **AWS Abuse** | canal para denunciar uso indevido de recursos AWS (spam, phishing, malware) |

!!! pegadinha "Marketplace x Partner Network x Professional Services"
    - Comprar **software de terceiros** já pronto → **AWS Marketplace**
    - Contratar uma **empresa parceira** para implementar → **APN / Consulting Partner**
    - Contratar a **própria AWS** para consultoria → **Professional Services**

---

## 3. Cotas de serviço (Service Quotas)

Todo serviço tem **limites** por conta e por Região (ex.: número de VPCs, de instâncias EC2).

- Muitos limites são **ajustáveis** — basta abrir um caso de suporte ou usar o **Service Quotas**.
- O **Trusted Advisor** monitora o quanto você já usou dos limites.

!!! pegadinha "Não confunda"
    **Service Quotas** = limite de recursos que você pode criar.
    **AWS Budgets** = limite de **gasto** que você define para receber alertas.

➡️ **[Resolver as questões de suporte e IA](questoes/suporte-ia.md)**
