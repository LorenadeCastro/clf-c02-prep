# Simulado final — 65 questões

!!! warning "Como fazer valer"
    Cronometre **90 minutos**. Responda tudo sem consultar o material.
    Só depois abra as respostas e corrija. **Meta: 52 acertos (80%).**

    A proporção segue a da prova real: ~24% conceitos, ~30% segurança,
    ~34% tecnologia e serviços, ~12% preços e suporte.

---

??? question "1. Qual é o principal benefício econômico de migrar para a nuvem?"
    A) Eliminar totalmente os custos de TI
    B) Trocar despesas de capital por despesas operacionais
    C) Aumentar o CapEx
    D) Remover a necessidade de equipe de TI

    ??? success "Resposta"
        **B** — CapEx → OpEx é o benefício econômico clássico.

??? question "2. Quantas Zonas de Disponibilidade, no mínimo, uma Região da AWS possui?"
    A) 1
    B) 2
    C) 3
    D) 6

    ??? success "Resposta"
        **C** — Toda Região tem no mínimo **3 AZs** (algumas legadas têm 2, mas o padrão cobrado é 3).

??? question "3. Quem é responsável pela segurança física dos data centers?"
    A) O cliente
    B) A AWS
    C) Ambos
    D) O parceiro APN

    ??? success "Resposta"
        **B** — Segurança **da** nuvem é sempre da AWS.

??? question "4. Qual serviço executa código sem servidores?"
    A) EC2
    B) Lambda
    C) Lightsail
    D) Beanstalk

    ??? success "Resposta"
        **B** — Lambda.

??? question "5. Qual classe do S3 é mais barata para arquivamento de longo prazo?"
    A) Standard-IA
    B) One Zone-IA
    C) Glacier Deep Archive
    D) Intelligent-Tiering

    ??? success "Resposta"
        **C** — Glacier Deep Archive, com recuperação em ~12 h.

??? question "6. Qual serviço fornece um firewall stateful no nível da instância?"
    A) NACL
    B) Security Group
    C) AWS WAF
    D) Shield

    ??? success "Resposta"
        **B** — Security Group: instância, **stateful**, só Allow.

??? question "7. Qual serviço registra chamadas de API para auditoria?"
    A) CloudWatch
    B) CloudTrail
    C) Config
    D) Inspector

    ??? success "Resposta"
        **B** — CloudTrail responde "quem fez o quê".

??? question "8. Uma aplicação precisa de banco NoSQL serverless com milissegundos de latência. Qual serviço?"
    A) RDS
    B) DynamoDB
    C) Redshift
    D) Aurora

    ??? success "Resposta"
        **B** — DynamoDB.

??? question "9. Qual recurso do RDS fornece alta disponibilidade?"
    A) Read Replica
    B) Multi-AZ
    C) DAX
    D) RDS Proxy

    ??? success "Resposta"
        **B** — Multi-AZ (standby síncrono com failover automático).

??? question "10. Qual serviço protege contra SQL injection?"
    A) Shield
    B) WAF
    C) GuardDuty
    D) Macie

    ??? success "Resposta"
        **B** — AWS WAF, firewall de camada 7.

??? question "11. Qual plano de suporte oferece TAM dedicado?"
    A) Business
    B) Enterprise On-Ramp
    C) Enterprise
    D) Developer

    ??? success "Resposta"
        **C** — Enterprise (On-Ramp tem TAM compartilhado).

??? question "12. Qual ferramenta alerta quando o gasto ultrapassa um limite definido?"
    A) Cost Explorer
    B) Budgets
    C) Pricing Calculator
    D) Trusted Advisor

    ??? success "Resposta"
        **B** — AWS Budgets.

??? question "13. Qual serviço é a CDN da AWS?"
    A) Route 53
    B) CloudFront
    C) Global Accelerator
    D) Direct Connect

    ??? success "Resposta"
        **B** — CloudFront.

??? question "14. Qual afirmação sobre SCP é correta?"
    A) Concede permissões às contas
    B) Define o teto máximo de permissões
    C) Substitui políticas IAM
    D) Aplica-se à conta de gerenciamento

    ??? success "Resposta"
        **B** — SCP é um limite, não uma concessão, e não afeta a management account.

??? question "15. Qual serviço faz orquestração de containers com Kubernetes?"
    A) ECS
    B) EKS
    C) ECR
    D) Fargate

    ??? success "Resposta"
        **B** — EKS.

??? question "16. Uma empresa quer transferir 200 TB com internet limitada. Qual solução?"
    A) DataSync
    B) Snowball Edge
    C) Direct Connect
    D) Transfer Family

    ??? success "Resposta"
        **B** — Snow Family, quando a rede é o gargalo.

??? question "17. Qual serviço identifica dados sensíveis (PII) no S3?"
    A) Inspector
    B) GuardDuty
    C) Macie
    D) Detective

    ??? success "Resposta"
        **C** — Macie.

??? question "18. Qual pilar do Well-Architected trata de reduzir impacto ambiental?"
    A) Confiabilidade
    B) Sustentabilidade
    C) Otimização de custos
    D) Segurança

    ??? success "Resposta"
        **B** — Sustentabilidade, o 6º pilar.

??? question "19. O que acontece com dados do Instance Store quando a instância é parada?"
    A) São mantidos
    B) Vão para o S3
    C) São perdidos
    D) Viram snapshot

    ??? success "Resposta"
        **C** — Instance Store é efêmero.

??? question "20. Qual serviço permite consultas SQL diretamente sobre o S3?"
    A) Redshift
    B) Athena
    C) EMR
    D) Glue

    ??? success "Resposta"
        **B** — Athena, serverless, cobra por dado escaneado.

??? question "21. Qual modelo de compra é mais barato para cargas tolerantes a interrupção?"
    A) On-Demand
    B) Reserved
    C) Spot
    D) Dedicated Host

    ??? success "Resposta"
        **C** — Spot, até ~90% de desconto.

??? question "22. Qual serviço fornece IPs estáticos globais para tráfego TCP/UDP?"
    A) CloudFront
    B) Global Accelerator
    C) Route 53
    D) ELB

    ??? success "Resposta"
        **B** — Global Accelerator.

??? question "23. Qual a forma recomendada de dar acesso ao S3 para uma aplicação em EC2?"
    A) Access key no código
    B) IAM Role anexada à instância
    C) Bucket público
    D) Credenciais root

    ??? success "Resposta"
        **B** — Roles usam credenciais temporárias e rotacionadas.

??? question "24. Qual serviço provisiona infraestrutura a partir de templates YAML/JSON?"
    A) Beanstalk
    B) CloudFormation
    C) OpsWorks
    D) Systems Manager

    ??? success "Resposta"
        **B** — CloudFormation (IaC).

??? question "25. Qual serviço detecta ameaças analisando CloudTrail e VPC Flow Logs?"
    A) Inspector
    B) GuardDuty
    C) Config
    D) Security Hub

    ??? success "Resposta"
        **B** — GuardDuty.

??? question "26. Qual limitação caracteriza o VPC Peering?"
    A) Só funciona entre contas diferentes
    B) Não é transitivo
    C) Exige Direct Connect
    D) Só suporta IPv6

    ??? success "Resposta"
        **B** — Não transitivo; use Transit Gateway em escala.

??? question "27. Qual serviço faz backup incremental de um volume EBS?"
    A) AMI
    B) Snapshot
    C) Lifecycle
    D) EFS

    ??? success "Resposta"
        **B** — Snapshot do EBS, armazenado no S3 gerenciado pela AWS.

??? question "28. Qual serviço traduz nomes de domínio em endereços IP?"
    A) CloudFront
    B) Route 53
    C) VPC
    D) Direct Connect

    ??? success "Resposta"
        **B** — Route 53 (DNS).

??? question "29. Qual serviço oferece certificados SSL/TLS gratuitos com renovação automática?"
    A) KMS
    B) ACM
    C) Secrets Manager
    D) CloudHSM

    ??? success "Resposta"
        **B** — AWS Certificate Manager.

??? question "30. Uma empresa precisa de hardware criptográfico dedicado com FIPS 140-2 nível 3. Qual serviço?"
    A) KMS
    B) CloudHSM
    C) Secrets Manager
    D) IAM

    ??? success "Resposta"
        **B** — CloudHSM.

??? question "31. Qual serviço monitora métricas e dispara alarmes?"
    A) CloudTrail
    B) CloudWatch
    C) Config
    D) Artifact

    ??? success "Resposta"
        **B** — CloudWatch.

??? question "32. Por que o CloudWatch não mostra uso de memória por padrão?"
    A) É recurso pago
    B) É métrica do SO, responsabilidade do cliente
    C) Só funciona em Windows
    D) Precisa do CloudTrail

    ??? success "Resposta"
        **B** — Requer o CloudWatch Agent.

??? question "33. Qual serviço automatiza a criação de um ambiente multi-conta com guardrails?"
    A) Organizations
    B) Control Tower
    C) Config
    D) Service Catalog

    ??? success "Resposta"
        **B** — Control Tower.

??? question "34. Qual serviço migra bancos de dados com mínima indisponibilidade?"
    A) MGN
    B) DMS
    C) DataSync
    D) Snowball

    ??? success "Resposta"
        **B** — Database Migration Service.

??? question "35. Qual é a estratégia de migração conhecida como lift-and-shift?"
    A) Replatform
    B) Refactor
    C) Rehost
    D) Repurchase

    ??? success "Resposta"
        **C** — Rehost.

??? question "36. Qual serviço é um sistema de arquivos compartilhado NFS para Linux?"
    A) EBS
    B) EFS
    C) FSx for Windows
    D) S3

    ??? success "Resposta"
        **B** — EFS.

??? question "37. Qual recurso do S3 protege contra exclusão acidental?"
    A) Lifecycle
    B) Versionamento
    C) Transfer Acceleration
    D) Block Public Access

    ??? success "Resposta"
        **B** — Versionamento.

??? question "38. Qual serviço é um data warehouse gerenciado?"
    A) RDS
    B) Redshift
    C) DynamoDB
    D) Neptune

    ??? success "Resposta"
        **B** — Redshift (OLAP).

??? question "39. Qual serviço desacopla componentes com filas de mensagens?"
    A) SNS
    B) SQS
    C) Kinesis
    D) EventBridge

    ??? success "Resposta"
        **B** — SQS.

??? question "40. Qual serviço envia notificações para múltiplos assinantes (fan-out)?"
    A) SQS
    B) SNS
    C) Lambda
    D) Step Functions

    ??? success "Resposta"
        **B** — SNS (publish/subscribe).

??? question "41. Qual das opções é responsabilidade do cliente? (Escolha DUAS)"
    A) Patch do SO na EC2
    B) Manutenção do hipervisor
    C) Criptografia dos dados
    D) Segurança física
    E) Manutenção da rede global

    ??? success "Resposta"
        **A e C** — dado, acesso e configuração são sempre do cliente.

??? question "42. Qual serviço fornece um Kubernetes gerenciado sem gerenciar servidores?"
    A) ECS com EC2
    B) EKS com Fargate
    C) Lightsail
    D) Batch

    ??? success "Resposta"
        **B** — EKS com Fargate.

??? question "43. Qual serviço fornece recomendações em 5 categorias, incluindo limites de serviço?"
    A) Compute Optimizer
    B) Trusted Advisor
    C) Config
    D) Well-Architected Tool

    ??? success "Resposta"
        **B** — Trusted Advisor.

??? question "44. Qual serviço oferece relatórios de conformidade como SOC e ISO?"
    A) Artifact
    B) Config
    C) Audit Manager
    D) Security Hub

    ??? success "Resposta"
        **A** — AWS Artifact.

??? question "45. O que é uma AMI?"
    A) Um snapshot de volume
    B) Um modelo com SO e software para iniciar instâncias
    C) Um tipo de instância
    D) Uma política de escalonamento

    ??? success "Resposta"
        **B** — Amazon Machine Image.

??? question "46. Uma AMI pode ser usada diretamente em outra Região?"
    A) Sim, é global
    B) Não, é preciso copiá-la
    C) Somente com Direct Connect
    D) Somente se for do Marketplace

    ??? success "Resposta"
        **B** — AMIs são **regionais**.

??? question "47. Qual serviço permite acesso a instâncias sem abrir a porta 22?"
    A) Client VPN
    B) Systems Manager Session Manager
    C) Direct Connect
    D) Bastion host

    ??? success "Resposta"
        **B** — Session Manager.

??? question "48. Qual serviço é um ETL serverless com catálogo de dados?"
    A) EMR
    B) Glue
    C) Athena
    D) Kinesis

    ??? success "Resposta"
        **B** — AWS Glue.

??? question "49. Qual serviço processa dados em tempo real (streaming)?"
    A) SQS
    B) Kinesis
    C) Glue
    D) Athena

    ??? success "Resposta"
        **B** — Kinesis.

??? question "50. Qual serviço fornece cache em memória para reduzir carga no banco?"
    A) ElastiCache
    B) DynamoDB
    C) S3
    D) EFS

    ??? success "Resposta"
        **A** — ElastiCache (Redis/Memcached).

??? question "51. Qual serviço de IA converte texto em fala?"
    A) Transcribe
    B) Polly
    C) Comprehend
    D) Lex

    ??? success "Resposta"
        **B** — Polly.

??? question "52. Qual serviço dá acesso a modelos de fundação de IA generativa?"
    A) SageMaker
    B) Bedrock
    C) Rekognition
    D) Kendra

    ??? success "Resposta"
        **B** — Amazon Bedrock.

??? question "53. Qual serviço extrai texto de documentos digitalizados?"
    A) Comprehend
    B) Textract
    C) Translate
    D) Rekognition

    ??? success "Resposta"
        **B** — Textract.

??? question "54. Quais são benefícios do AWS Organizations? (Escolha DUAS)"
    A) Faturamento consolidado
    B) Redução automática de latência
    C) Governança central via SCP
    D) Backup automático de EC2
    E) Criptografia obrigatória

    ??? success "Resposta"
        **A e C**.

??? question "55. Qual serviço avalia se recursos estão em conformidade com regras de configuração?"
    A) CloudTrail
    B) Config
    C) Inspector
    D) Trusted Advisor

    ??? success "Resposta"
        **B** — AWS Config.

??? question "56. Qual é a diferença entre Multi-AZ e Read Replica no RDS?"
    A) São iguais
    B) Multi-AZ é disponibilidade; Read Replica escala leitura
    C) Multi-AZ escala leitura; Read Replica é disponibilidade
    D) Ambos escalam escrita

    ??? success "Resposta"
        **B**.

??? question "57. Qual serviço permite conectar dezenas de VPCs a um hub central?"
    A) VPC Peering
    B) Transit Gateway
    C) Internet Gateway
    D) NAT Gateway

    ??? success "Resposta"
        **B** — Transit Gateway.

??? question "58. Qual serviço fornece proteção DDoS gratuita para todos os clientes?"
    A) Shield Standard
    B) Shield Advanced
    C) WAF
    D) Firewall Manager

    ??? success "Resposta"
        **A** — Shield Standard.

??? question "59. Qual recurso bloqueia um endereço IP específico no nível da sub-rede?"
    A) Security Group
    B) NACL
    C) IAM Policy
    D) Route Table

    ??? success "Resposta"
        **B** — NACL (SG não tem Deny).

??? question "60. Qual ferramenta estima custos antes da migração?"
    A) Cost Explorer
    B) Pricing Calculator
    C) Budgets
    D) CUR

    ??? success "Resposta"
        **B** — Pricing Calculator.

??? question "61. Qual serviço gerencia identidade dos usuários finais de um aplicativo?"
    A) IAM
    B) Cognito
    C) Directory Service
    D) STS

    ??? success "Resposta"
        **B** — Cognito.

??? question "62. Um job de 3 horas com uso intensivo de CPU deve rodar em qual serviço?"
    A) Lambda
    B) AWS Batch
    C) API Gateway
    D) Step Functions

    ??? success "Resposta"
        **B** — Lambda tem limite de 15 minutos.

??? question "63. Qual serviço permite rodar infraestrutura AWS no data center do cliente?"
    A) Local Zones
    B) Outposts
    C) Wavelength
    D) Lightsail

    ??? success "Resposta"
        **B** — AWS Outposts.

??? question "64. O que a sigla WAF significa quando a questão fala em 'seis pilares'?"
    A) Web Application Firewall
    B) Well-Architected Framework
    C) Web Access Filter
    D) Workload Analysis Framework

    ??? success "Resposta"
        **B** — Well-Architected Framework. Cuidado com o duplo sentido da sigla.

??? question "65. Qual serviço centraliza achados de segurança de GuardDuty, Inspector e Macie?"
    A) Detective
    B) Security Hub
    C) Config
    D) CloudTrail

    ??? success "Resposta"
        **B** — AWS Security Hub.

---

## Correção

| Acertos | Diagnóstico |
|---|---|
| **58–65** | Excelente. Pode agendar a prova. |
| **52–57** | Aprovado com folga na simulação. Revise só os erros. |
| **45–51** | Zona de risco. Refaça os blocos dos temas que errou antes de agendar. |
| **abaixo de 45** | Volte ao conteúdo. Priorize Segurança (30%) e Tecnologia (34%). |

!!! tip "O que fazer com os erros"
    Anote **o assunto** de cada erro, não a questão. Se você errou 3 questões de
    "CloudTrail x CloudWatch", o problema não são as questões — é o conceito.
    Releia a seção correspondente e refaça o bloco daquele dia.
