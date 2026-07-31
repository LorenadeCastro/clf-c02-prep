# Cola final — leia na véspera

!!! warning "Use só na véspera"
    Esta página não substitui o conteúdo. Ela é o **último repasse**, para quando
    você já estudou tudo e quer fixar os gatilhos.

## As 20 pegadinhas que mais derrubam

1. **CloudTrail = quem fez** (auditoria) · **CloudWatch = como está** (performance).
2. **CloudWatch não coleta memória** sem o agente instalado.
3. **Multi-AZ = disponibilidade** · **Read Replica = escala de leitura**.
4. **VPC Peering não é transitivo** → em escala, use **Transit Gateway**.
5. **Security Group é stateful e só Allow** · **NACL é stateless e tem Deny**.
6. **S3 One Zone-IA fica em uma única AZ** — perde o dado se a AZ cair.
7. **Glacier Deep Archive é o mais barato**, com recuperação em ~12 h.
8. **Instance Store perde os dados**; **EBS persiste**.
9. **Lambda tem limite de 15 minutos** → job longo é **AWS Batch**.
10. **Snowball é gerenciado pelo OpsHub** — **OpsWorks é Chef/Puppet**, não tem relação.
11. **Athena e Redshift não são bancos transacionais** (são analíticos).
12. **Kinesis = tempo real** · **SQS = fila que desacopla**.
13. **Patch do SO:** cliente no **EC2**, AWS no **RDS/Lambda/Fargate**.
14. **Trusted Advisor completo** só a partir do plano **Business**.
15. **Budgets alerta o futuro** · **Cost Explorer analisa o passado** · **Pricing Calculator estima antes**.
16. **Deny explícito vence qualquer Allow**, inclusive `AdministratorAccess`.
17. **SCP não concede permissão** — é um teto — e **não se aplica à conta de gerenciamento**.
18. **AMI é regional** e **não é backup de dados** (isso é snapshot).
19. **WAF** tem dois sentidos: **Well-Architected Framework** e **Web Application Firewall**.
20. **Criptografia dos dados é sempre responsabilidade do cliente**, mesmo em serviço gerenciado.

---

## Dicionário: palavra na questão → resposta

### Computação
| Se a questão diz… | A resposta é |
|---|---|
| máquina virtual | EC2 |
| sem gerenciar servidores / serverless | Lambda, Fargate, DynamoDB, S3, Athena |
| job em lote acima de 15 minutos | AWS Batch |
| escalar automaticamente por demanda | Auto Scaling |
| distribuir tráfego entre instâncias | ELB (ALB para HTTP, NLB para TCP/UDP) |
| Kubernetes | EKS |
| registro de imagens de container | ECR |
| subir código sem cuidar da infraestrutura | Elastic Beanstalk |
| preço mensal fixo e simples | Lightsail |
| infraestrutura AWS no meu data center | Outposts |
| modelo com SO e software pré-instalado | AMI |

### Armazenamento
| Se a questão diz… | A resposta é |
|---|---|
| objeto, ilimitado, 11 noves | S3 |
| disco persistente da EC2 | EBS |
| armazenamento temporário que perde dados | Instance Store |
| arquivos compartilhados Linux/NFS | EFS |
| arquivos compartilhados Windows/SMB | FSx for Windows |
| HPC, alto throughput | FSx for Lustre |
| padrão de acesso imprevisível | S3 Intelligent-Tiering |
| arquivo morto, retenção de anos | S3 Glacier Deep Archive |
| rede lenta, petabytes | Snow Family |
| transferir pela rede, automatizado | DataSync |
| usar S3 como disco local | Storage Gateway |
| SFTP/FTPS gerenciado | Transfer Family |
| migrar banco de dados | DMS (+ SCT se mudar de engine) |
| migrar servidor inteiro | MGN |

### Bancos e analytics
| Se a questão diz… | A resposta é |
|---|---|
| relacional gerenciado, SQL, JOIN | RDS / Aurora |
| NoSQL, esquema flexível, milissegundos | DynamoDB |
| cache em memória | ElastiCache |
| grafo, relacionamentos, fraude | Neptune |
| compatível com MongoDB | DocumentDB |
| data warehouse, petabytes, OLAP | Redshift |
| SQL direto no S3, serverless | Athena |
| ETL serverless, crawler, catálogo | Glue |
| Hadoop, Spark | EMR |
| tempo real, streaming | Kinesis |
| dashboards de BI | QuickSight |
| busca + análise de logs | OpenSearch |

### Redes
| Se a questão diz… | A resposta é |
|---|---|
| rede privada isolada | VPC |
| cache na borda, conteúdo estático | CloudFront |
| IP estático global, TCP/UDP, jogos | Global Accelerator |
| DNS, roteamento por latência ou país | Route 53 |
| conexão física dedicada | Direct Connect |
| VPN rápida e barata pela internet | Site-to-Site VPN |
| acesso remoto de um funcionário | Client VPN |
| hub de muitas VPCs | Transit Gateway |
| acessar S3 sem sair da AWS | VPC Gateway Endpoint |
| registrar tráfego aceito e rejeitado | VPC Flow Logs |

### Segurança
| Se a questão diz… | A resposta é |
|---|---|
| quem pode fazer o quê na AWS | IAM |
| login dos usuários do meu app | Cognito |
| SQL injection, XSS | AWS WAF |
| DDoS | Shield (Standard grátis, Advanced pago) |
| mesma regra de WAF em várias contas | Firewall Manager |
| vulnerabilidade, CVE | Inspector |
| atividade maliciosa nos logs | GuardDuty |
| dado pessoal no S3 | Macie |
| consolidar achados de segurança | Security Hub |
| investigar causa raiz do incidente | Detective |
| gerenciar chaves de criptografia | KMS |
| hardware dedicado, FIPS 140-2 nível 3 | CloudHSM |
| certificado SSL grátis e renovado | ACM |
| senha com rotação automática | Secrets Manager |
| relatório SOC / ISO / PCI | Artifact |
| SSO corporativo em várias contas | IAM Identity Center |

### Governança e custos
| Se a questão diz… | A resposta é |
|---|---|
| infraestrutura como código | CloudFormation |
| auditar chamadas de API | CloudTrail |
| alarme de CPU, logs, métricas | CloudWatch |
| conformidade da configuração | AWS Config |
| várias contas, fatura única | Organizations |
| limitar o que a conta inteira pode fazer | SCP |
| ambiente multi-conta pronto com guardrails | Control Tower |
| catálogo aprovado pela TI | Service Catalog |
| recomendações em 5 categorias | Trusted Advisor |
| rightsizing de instância | Compute Optimizer |
| alertar sobre gasto | Budgets |
| analisar gasto por serviço/tag | Cost Explorer |
| estimar custo antes | Pricing Calculator |
| evento da AWS que afeta minha conta | Health Dashboard |
| acessar EC2 sem porta 22 | Systems Manager Session Manager |

### IA e suporte
| Se a questão diz… | A resposta é |
|---|---|
| sentimento, entidades, texto | Comprehend |
| extrair texto de documento | Textract |
| áudio → texto | Transcribe |
| texto → áudio | Polly |
| chatbot | Lex |
| imagem e vídeo | Rekognition |
| recomendação de produtos | Personalize |
| criar e treinar modelo próprio | SageMaker |
| IA generativa, modelo de fundação | Bedrock |
| desktop virtual | WorkSpaces |
| suporte 24/7 sem TAM | Business |
| TAM compartilhado, 30 min | Enterprise On-Ramp |
| TAM dedicado, 15 min | Enterprise |

---

## Números para decorar

| Item | Valor |
|---|---|
| Questões da prova | **65** (50 pontuadas + 15 de teste) |
| Duração | **90 minutos** |
| Nota de corte | **700 / 1000** (escalada) |
| Validade | **3 anos** |
| Limite de execução do Lambda | **15 minutos** |
| Durabilidade do S3 | **11 noves** (99,999999999%) |
| Pilares do Well-Architected | **6** |
| Perspectivas do CAF | **6** |
| Categorias do Trusted Advisor | **5** |
| Planos de suporte | **5** |
| Retenção padrão do CloudTrail no console | **90 dias** |
| Retenção de backup automático do RDS | **1 a 35 dias** |
| Resposta crítica: Business / On-Ramp / Enterprise | **1 h / 30 min / 15 min** |

---

!!! tip "Na hora da prova"
    - **Leia o enunciado inteiro** antes das alternativas — o gatilho costuma estar na última linha.
    - Elimine as **duas alternativas absurdas** primeiro; sobram duas plausíveis.
    - Quando aparecer **"mais econômico"**, pense em Spot, Glacier, serverless ou desligar recurso ocioso.
    - Quando aparecer **"mínimo esforço operacional"**, pense em **serviço gerenciado**.
    - **Não trave.** Marque para revisão e siga — 15 das 65 questões nem contam ponto.
