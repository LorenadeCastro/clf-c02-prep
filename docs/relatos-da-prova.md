# Relatos da prova — o que colegas encontraram

Compilado dos relatos da turma no WhatsApp, de quem **já fez a prova**.

!!! warning "Leia isto antes"
    Estes relatos valem ouro para calibrar prioridade, mas **não são o edital**.
    A AWS sorteia questões de um banco grande: o que não caiu para um colega
    **pode cair para você**. Use a lista de "não caiu" para decidir onde gastar
    a **última hora** de estudo, nunca para pular um assunto inteiro.

---

## O padrão que todos apontaram

Quatro assuntos aparecem em **praticamente todos** os relatos. Se você só tiver tempo para
quatro coisas, sejam estas:

1. **AWS CAF** (Cloud Adoption Framework) — apareceu em quase todos, um relato menciona ~3 questões
2. **Well-Architected Framework** — os 6 pilares, com pergunta do tipo "qual pilar?"
3. **Modelo de Responsabilidade Compartilhada** — citado como "o que mais eu vi na prova"
4. **Políticas de IAM** e **políticas do Organizations** (SCP)

Depois desses, na ordem em que foram citados: **EC2**, **RDS e banco não relacional**,
**S3**, **CloudWatch**, **alta disponibilidade** e **migração de on-premises para a AWS**.

---

## CAF — as 6 perspectivas

Um relato trouxe a lista organizada assim:

| Perspectiva | Do que trata |
|---|---|
| **Business** | garantir que a TI gere valor para o negócio (ROI, estratégia) |
| **People** | gestão de pessoas, cultura e capacitação para a mudança |
| **Governance** | gerenciar riscos, compliance e orçamento de TI |
| **Platform** | arquitetura, design e implementação das soluções na nuvem |
| **Security** | confidencialidade, integridade e disponibilidade (visão e controles) |
| **Operations** | operar, monitorar e manter os serviços |

!!! tip "Dica da turma"
    **Business, People, Governance** → foco em **negócio**
    **Platform, Security, Operations** → foco **técnico**

---

## Well-Architected — os 6 pilares

| Pilar | Do que trata |
|---|---|
| **Operational Excellence** | automatizar, monitorar, melhorar processos continuamente |
| **Security** | proteger dados, sistemas e ativos (IAM, criptografia, detecção) |
| **Reliability** | recuperação de falhas, escalabilidade, resiliência |
| **Performance Efficiency** | usar recursos de forma eficiente (elasticidade, testes) |
| **Cost Optimization** | evitar gastos desnecessários, otimizar custo x benefício |
| **Sustainability** | minimizar impacto ambiental (uso eficiente de energia e recursos) |

!!! tip "Mnemônico da turma"
    **"O SR PC S"** — **O**perational, **S**ecurity, **R**eliability,
    **P**erformance, **C**ost, **S**ustainability.

---

## As 31 questões relatadas por um colega

Este é o relato mais detalhado que a turma produziu. Cada item é uma questão que
efetivamente apareceu na prova dele.

| # | O que o enunciado dizia | Resposta |
|---|---|---|
| 1 | *"Uma aplicação deseja executar um código para determinada situação"* (EventBridge, SNS e SQS como distratores) | **Lambda** |
| 2 | *"Por que uma empresa opta por escolher a AWS"* | **Alcance global** |
| 3 | *"Empresa precisa se recuperar de desastres — qual pilar do WAF?"* | **Confiabilidade** |
| 4 | *"Empresa precisa implantar seus aplicativos rapidamente"* | **Agilidade** ⚠️ (ver nota abaixo) |
| 5 | *"Proteger instâncias EC2 no nível de sub-rede"* | **NACL** (se fosse instância, Security Group) |
| 6 | DynamoDB: responsabilidade compartilhada e qual banco é NoSQL | **DynamoDB** |
| 7 | Aurora DB | lembrar que Aurora é **relacional / SQL** |
| 8 | *"Vincular a licença do software e ter controle total do host físico"* | **Dedicated Host** |
| 9 | *"Serverless e retirar a sobrecarga operacional"* (ECS, EKS e EC2 como distratores) | **Fargate** |
| 10 | *"Capacidade máxima total do S3"* | **Ilimitado** (um objeto único: **5 TB**) |
| 11 | RDS: responsabilidade compartilhada e backup | (não caiu RDS Proxy) |
| 12 | *"Conectar o ambiente on-premises à AWS de forma criptografada"* | **Site-to-Site VPN** |
| 13 | *"Conectar 2 VPCs em regiões distintas pela rede da AWS"* | **VPC Peering** |
| 14 | *"Distribuir tráfego entre as instâncias EC2"* | **ASG** e **Load Balancer** |
| 15 | *"Desenvolvedor sem conhecimento de AWS precisa implantar rapidamente"* | **Elastic Beanstalk** |
| 16 | *"Manter um padrão para criar instâncias em teste, dev e produção"* | **CloudFormation** |
| 17 | *"Auditar quem excluiu determinado recurso"* | **CloudTrail** |
| 18 | CloudWatch | caiu, mas em versão difícil |
| 19 | *"Controle sobre a governança dos serviços que serão criados"* | **Service Catalog** |
| 20 | AWS Organizations | versão simples |
| 21 | *"Armazenar dados que não serão acessados"* | **S3 Glacier Deep Archive** |
| 22 | CloudFront | várias questões |
| 23 | Global Accelerator | caiu |
| 24 | GuardDuty, Detective, Inspector e Macie | **estudar as diferenças** |
| 25 | AWS WAF (Web Application Firewall) | resposta óbvia |
| 26 | *"Extrair, transformar e carregar (ETL)"* | **AWS Glue** |
| 27 | Documentação e conformidade | **AWS Artifact** |
| 28 | Planos de suporte e modelos de compra | caiu |
| 29 | CAF e WAF | *"pra não perder o costume"* |
| 30 | Amazon Kendra | caiu |
| 31 | *"A equipe de suporte não está dando conta, precisam de um sistema de atendimento"* | **Amazon Connect** |

!!! pegadinha "Nota sobre a questão 4 — atenção"
    **Agilidade não é um pilar do Well-Architected.** É uma **vantagem da computação em nuvem**.
    Provavelmente a questão perguntava por um *benefício*, não por um pilar — ou o colega
    lembrou do enunciado de forma aproximada.

    Se na sua prova a pergunta for **"qual pilar"** e a situação for *"implantar rapidamente
    com o mínimo de esforço operacional"*, o pilar mais provável é
    **Excelência Operacional** (ou **Eficiência de Performance**, dependendo do foco).
    Se a pergunta for **"qual vantagem/benefício"**, então é **Agilidade**.

    Leia com cuidado se o enunciado diz **"pilar"** ou **"benefício"**.

---

## Detalhes que os relatos deixaram claros

Pontos técnicos específicos que apareceram e vale fixar:

!!! frase "S3 — os dois números"
    **Capacidade total do S3: ilimitada.**
    **Tamanho máximo de um único objeto: 5 TB.**
    (Upload em uma única operação PUT: 5 GB — acima disso, multipart upload.)

!!! frase "VPN x Direct Connect — a diferença que caiu"
    **Site-to-Site VPN** = conexão **criptografada** pela internet.
    **Direct Connect** = conexão **privada e dedicada**, mas **não criptografada por padrão**.

    Se o enunciado pedir **criptografia**, a resposta é **VPN** — mesmo que o Direct Connect
    pareça mais "robusto". Para ter os dois, combina-se VPN **sobre** Direct Connect.

!!! frase "VPC Peering entre Regiões"
    O VPC Peering conecta VPCs **na mesma Região ou em Regiões diferentes**, trafegando pela
    rede da AWS. Entre Regiões, há **custo de transferência** dos dados na Região de destino.
    A limitação dele é a **não-transitividade**, não a Região.

!!! frase "Aurora é relacional"
    Aurora está na família **RDS** e é **relacional (SQL)**, compatível com MySQL e PostgreSQL.
    Um relato marcou isso explicitamente — provavelmente porque muita gente confunde
    "banco criado pela AWS" com "NoSQL".

!!! frase "Dedicated Host"
    O gatilho é a combinação **licença de software (BYOL) + controle total do host físico**.
    Não confunda com *Dedicated Instance*, que isola o hardware mas não dá visibilidade
    do soquete/core para licenciamento.

---

## O que NÃO caiu (em uma prova específica)

!!! warning "Como usar esta lista"
    Este é o relato de **uma** prova. Serve para escolher onde **não** gastar sua última hora
    — não para riscar assuntos do estudo. Vários itens desta lista aparecem em relatos
    de outros colegas.

**Mensageria e integração:** Amazon MQ, Step Functions, AppSync, AppFlow, Amplify
**Bancos:** DocumentDB, Neptune, Timestream, QLDB
**Containers e computação:** ECR, AWS Batch, Lightsail, Launch Template
**Governança:** Control Tower
**Armazenamento:** Instance Store, FSx, HPC, S3 Lifecycle, S3 Versioning, S3 MFA Delete,
S3 Transfer Acceleration, S3 Object Lock
**Migração:** Snow Family, OpsHub, DataSync, SCT, MGN
**Redes:** Route 53
**Outros:** WorkSpaces, serviços de CI/CD, X-Ray

!!! tip "Leitura útil desta lista"
    Repare no padrão: caiu pouco dos serviços **muito específicos** e caiu muito dos
    **conceituais** (CAF, WAF, responsabilidade compartilhada, IAM) e dos **serviços centrais**
    (EC2, S3, RDS, VPC, CloudTrail/CloudWatch, IAM).

    Ou seja: se o tempo estiver curto, **profundidade nos conceitos vale mais que
    amplitude no catálogo de serviços**.

---

## Relato mais curto de outro colega

> Caiu praticamente o que estudamos e fizemos nos simulados: umas **3 questões de CAF**,
> **1 de WAF**, **bastante EC2**, um pouco de banco de dados, um pouco de **IAM**,
> **alta disponibilidade**, bastante sobre empresas saindo do **on-premises para a AWS**,
> uma questão sobre política da AWS, questões de **S3** e de **menor custo de EC2 e S3**.

Dois recados práticos daqui:

- **Os simulados da turma são representativos.** Fazer todos os do [Wayground](simulados-e-revisoes.md) é provavelmente o melhor uso do seu tempo.
- **"Menor custo"** aparece muito. Reforce os modelos de compra do EC2 (Spot, Savings Plans, Reserved) e as classes do S3.

---

## Checklist final baseado nos relatos

Marque o que você já sabe responder de cabeça:

- [ ] As 6 perspectivas do CAF e a divisão negócio/técnico
- [ ] Os 6 pilares do WAF e o mnemônico "O SR PC S"
- [ ] Diferenciar "pilar do WAF" de "benefício da nuvem" no enunciado
- [ ] Matriz de responsabilidade compartilhada, incluindo patch de SO por serviço
- [ ] Anatomia de uma política IAM e a regra do Deny explícito
- [ ] O que é SCP e por que ela não concede permissão
- [ ] Security Group (instância) x NACL (sub-rede)
- [ ] VPN (criptografada) x Direct Connect (privado, não criptografado)
- [ ] VPC Peering: funciona entre Regiões, mas não é transitivo
- [ ] Aurora é relacional; DynamoDB é NoSQL
- [ ] S3: total ilimitado, objeto máximo de 5 TB
- [ ] Glacier Deep Archive para dados que não serão acessados
- [ ] Dedicated Host para BYOL + controle do host físico
- [ ] Fargate quando o enunciado diz serverless + sem sobrecarga operacional
- [ ] Diferenças entre GuardDuty, Inspector, Macie e Detective
- [ ] CloudTrail (quem fez) x CloudWatch (como está)
- [ ] Os 5 planos de suporte e os modelos de compra do EC2
- [ ] Kendra (busca) e Connect (central de atendimento)
