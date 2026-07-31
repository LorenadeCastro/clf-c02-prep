# Dia 6 · Segurança, identidade e criptografia

> **Domínio 2 — 30% da prova.** É o maior bloco isolado. Se sobrar tempo em um só dia, gaste aqui.

## Palavras-chave gatilho

`quem pode fazer o quê` → **IAM** · `login dos usuários do meu app` → **Cognito**
`ataque web, SQL injection, XSS` → **AWS WAF** · `DDoS` → **Shield**
`vulnerabilidade / CVE` → **Inspector** · `atividade maliciosa nos logs` → **GuardDuty**
`dado pessoal no S3` → **Macie** · `painel central de achados` → **Security Hub**
`chaves de criptografia` → **KMS** · `hardware dedicado` → **CloudHSM**
`certificado SSL grátis` → **ACM** · `senha rotacionada` → **Secrets Manager**
`relatório de conformidade` → **Artifact**

---

## 1. Modelo de Responsabilidade Compartilhada (aprofundado)

A frase que resume tudo:

!!! frase "Frase de prova"
    *"A AWS é responsável pela segurança **DA** nuvem. O cliente é responsável pela segurança **NA** nuvem."*

### A matriz completa

| Camada | Responsável | Observação |
|---|---|---|
| Data centers, energia, refrigeração, segurança física | **AWS** | o cliente nunca visita um data center |
| Hardware, rede física, cabeamento, hipervisor | **AWS** | |
| Software dos serviços gerenciados (RDS, Lambda, DynamoDB) | **AWS** | inclui patch do SO desses serviços |
| **Sistema operacional da EC2** (patch, hardening, antivírus) | **Cliente** | 🔴 a pegadinha nº 1 |
| Aplicação, código, bibliotecas | **Cliente** | |
| **Dados do cliente** | **Cliente** | *sempre*, em qualquer serviço |
| Classificação dos dados | **Cliente** | |
| Criptografia (ligar, escolher a chave, gerenciar) | **Cliente** | a AWS **oferece** a ferramenta; usar é do cliente |
| IAM: usuários, grupos, roles, permissões | **Cliente** | |
| Security Groups e NACLs (configuração das regras) | **Cliente** | |
| Configuração do bucket S3 (público ou privado) | **Cliente** | |
| Infraestrutura global (Regiões, AZs, Edge Locations) | **AWS** | |

### Como varia por modelo de serviço

| Modelo | Exemplo | O cliente gerencia |
|---|---|---|
| **IaaS** | EC2, VPC, EBS | SO, patches, aplicação, dados, firewall |
| **PaaS** | RDS, Elastic Beanstalk, Lambda | aplicação, dados, permissões (a AWS cuida do SO) |
| **SaaS** | Amazon Chime, WorkMail | praticamente só os dados e o acesso dos usuários |

!!! pegadinha "As três armadilhas mais frequentes"
    1. **"Quem aplica patch no sistema operacional?"** → *depende*: **EC2 = cliente**; **RDS / Lambda / Fargate = AWS**.
    2. **"Quem é responsável pela criptografia dos dados?"** → **sempre o cliente**, mesmo que a AWS forneça KMS.
    3. **"Quem garante a segurança física do data center?"** → **sempre a AWS**, sem exceção.

!!! tip "Regra prática infalível"
    Se a questão fala de **dado, acesso ou configuração** → é **cliente**.
    Se fala de **prédio, cabo, disco físico ou hipervisor** → é **AWS**.

---

## 2. IAM — Identity and Access Management

Serviço **global** (não pertence a uma Região) e **gratuito**. Controla **autenticação** (quem é você) e **autorização** (o que você pode fazer).

### Os componentes

| Componente | O que é | Quando usar |
|---|---|---|
| **Usuário (user)** | identidade permanente de uma pessoa ou aplicação | pessoas que acessam o console |
| **Grupo (group)** | coleção de usuários | aplicar a mesma política a vários usuários |
| **Função (role)** | identidade **temporária** assumida por quem precisar | 🟢 **serviços AWS, EC2, Lambda, contas externas, federação** |
| **Política (policy)** | documento **JSON** que concede ou nega permissões | anexada a usuário, grupo ou role |

!!! frase "Frase de prova"
    *"IAM roles são a forma recomendada de conceder permissões a serviços da AWS e a
    aplicações rodando em EC2, porque usam credenciais temporárias e rotacionadas automaticamente."*

!!! pegadinha "Role x usuário"
    Se o cenário diz **"uma aplicação na EC2 precisa acessar o S3"**, a resposta **nunca** é
    "criar um usuário IAM e guardar a access key na instância".
    A resposta é **anexar uma IAM Role à instância EC2**.

### Anatomia de uma política IAM

Toda política é um JSON com estes elementos:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PermitirLeituraNoBucket",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": "arn:aws:s3:::meu-bucket/*",
      "Condition": {
        "IpAddress": { "aws:SourceIp": "200.1.2.0/24" }
      }
    }
  ]
}
```

| Elemento | O que significa | Cai na prova? |
|---|---|---|
| **Version** | versão da linguagem de política (sempre `2012-10-17`) | raramente |
| **Sid** | identificador opcional do bloco | não |
| **Effect** | `Allow` ou `Deny` | ✅ muito |
| **Action** | a operação (`s3:GetObject`, `ec2:StartInstances`) | ✅ muito |
| **Resource** | o **ARN** do recurso afetado | ✅ muito |
| **Condition** | condição opcional (IP de origem, MFA, hora, tag) | ✅ sim |
| **Principal** | *quem* recebe — só existe em políticas **baseadas em recurso** | ✅ sim |

!!! tip "ARN — Amazon Resource Name"
    Formato: `arn:aws:serviço:região:conta:recurso`.
    É o identificador único de qualquer recurso na AWS. Alguns serviços globais (S3, IAM)
    deixam região e/ou conta em branco: `arn:aws:s3:::meu-bucket`.

### Os tipos de política

| Tipo | Anexada a | Tem `Principal`? | Exemplo |
|---|---|---|---|
| **Baseada em identidade** | usuário, grupo, role | ❌ não | "este usuário pode ler o S3" |
| **Baseada em recurso** | o próprio recurso | ✅ sim | **bucket policy** do S3, política de fila do SQS, política de chave do KMS |
| **Gerenciada pela AWS** | qualquer identidade | — | `AmazonS3ReadOnlyAccess`, `AdministratorAccess` |
| **Gerenciada pelo cliente** | qualquer identidade | — | política própria, reutilizável |
| **Inline** | uma única identidade | — | relação 1-para-1, não reutilizável |
| **SCP** (Organizations) | conta / OU / raiz | — | **limite máximo** de permissões da conta |
| **Permissions boundary** | usuário ou role | — | teto de permissão de uma identidade |

### A lógica de avaliação (a regra de ouro)

!!! frase "Ordem de avaliação — decore isto"
    1. Por padrão, **tudo é negado** (*implicit deny*).
    2. Um **Allow** explícito libera.
    3. Um **Deny** explícito **vence qualquer Allow** — sempre.

!!! pegadinha "Deny sempre ganha"
    Se um usuário tem `AdministratorAccess` **e** uma SCP com `Deny` para `s3:DeleteBucket`,
    ele **não consegue** apagar o bucket. O **Deny explícito prevalece sobre tudo**,
    inclusive sobre política de administrador.

### Boas práticas de IAM (lista clássica de questão)

- ✅ Habilitar **MFA**, especialmente na conta **root**.
- ✅ Aplicar o **princípio do menor privilégio** (conceder só o necessário).
- ✅ Usar **roles** em vez de access keys embutidas no código.
- ✅ **Não usar a conta root** no dia a dia — só para tarefas exclusivas dela.
- ✅ Usar **grupos** para atribuir permissões, não políticas individuais.
- ✅ Rotacionar credenciais e definir uma **política de senhas** (tamanho mínimo, complexidade, expiração, reuso).
- ✅ Usar **IAM Access Analyzer** para achar recursos expostos externamente.
- ✅ Revisar o **IAM Credential Report** e o **Access Advisor** (permissões não usadas).

!!! pegadinha "Tarefas exclusivas da conta root"
    Só o root pode: **fechar a conta**, **alterar o plano de suporte**, **mudar o e-mail/nome da conta**,
    **restaurar permissões de usuário IAM**, **habilitar o MFA delete no S3** e alterar
    configurações de faturamento. Fora isso, **use um usuário IAM**.

---

## 3. Amazon Cognito

Identidade dos **usuários finais do seu aplicativo** — não dos administradores da AWS.

- **User Pools** — diretório de usuários: cadastro, login, senha, MFA, login social (Google, Facebook, Apple).
- **Identity Pools** — troca a identidade por **credenciais AWS temporárias** para acessar S3, DynamoDB etc.
- Escala para milhões de usuários, gerenciado, integra com API Gateway e ALB.

!!! pegadinha "IAM x Cognito"
    **IAM** = quem **administra** os recursos da AWS (funcionários, aplicações internas).
    **Cognito** = quem **usa** o seu aplicativo (clientes, público externo).
    Se a questão fala em "milhões de usuários do app mobile", é **Cognito**.

---

## 4. AWS WAF — Web Application Firewall

!!! warning "Cuidado com a sigla"
    Na prova, **WAF** pode significar duas coisas completamente diferentes:

    - **AWS WAF** = **W**eb **A**pplication **F**irewall → o serviço de segurança desta seção.
    - **AWS WA Framework** = Well-Architected Framework → os **6 pilares** de arquitetura (Dia 1).

    Leia o contexto: se a questão fala de **ataque, tráfego HTTP ou regra de bloqueio**, é o firewall.
    Se fala de **pilares, boas práticas ou revisão de arquitetura**, é o framework.

### O que o AWS WAF faz

Firewall de **camada 7 (aplicação)** que inspeciona requisições **HTTP/HTTPS** antes de chegarem à aplicação.

- Protege contra: **SQL injection**, **cross-site scripting (XSS)**, bots maliciosos, requisições malformadas.
- Permite **bloquear por IP, país (geo-match), tamanho da requisição, string ou regex**.
- **Rate-based rules** — bloqueia um IP que exceda X requisições em 5 minutos (freio contra brute force e *scraping*).
- **Managed Rules** — conjuntos de regras prontos da AWS e de parceiros do Marketplace.
- **Web ACL** — o "container" das regras, associado a um recurso.

### Onde o WAF pode ser anexado

| Recurso | Suportado |
|---|---|
| **CloudFront** | ✅ |
| **Application Load Balancer (ALB)** | ✅ |
| **API Gateway** | ✅ |
| **AWS AppSync** | ✅ |
| **Cognito User Pool** | ✅ |
| Network Load Balancer (NLB) | ❌ — é camada 4, não entende HTTP |
| EC2 diretamente | ❌ |

!!! frase "Frase de prova"
    *"O AWS WAF é um firewall de aplicação web que protege aplicações contra explorações
    comuns como SQL injection e cross-site scripting, permitindo criar regras que
    permitem, bloqueiam ou contam requisições."*

### WAF x Shield x Firewall Manager x Network Firewall

| Serviço | Camada | Protege contra |
|---|---|---|
| **AWS WAF** | 7 (aplicação) | SQLi, XSS, bots, requisições maliciosas |
| **AWS Shield Standard** | 3 / 4 | **DDoS** comum — **grátis e automático para todos** |
| **AWS Shield Advanced** | 3 / 4 / 7 | DDoS avançado, pago (~US$ 3.000/mês), com **DRT** (equipe de resposta) e **proteção de custo** contra picos |
| **AWS Firewall Manager** | — | **gerencia centralmente** regras de WAF/Shield em **várias contas** do Organizations |
| **AWS Network Firewall** | 3 / 4 | firewall de rede **na VPC**, com inspeção de tráfego |

!!! pegadinha "WAF x Shield x Security Group"
    - "Bloquear SQL injection" → **WAF**
    - "Mitigar ataque de negação de serviço" → **Shield**
    - "Controlar portas e IPs de entrada em uma instância" → **Security Group**
    - "Aplicar a mesma regra de WAF em 50 contas" → **Firewall Manager**

---

## 5. Políticas de segurança — quem manda em quem

Este é um ponto que confunde muita gente. Existem **camadas de política** que se somam:

```
AWS Organizations (SCP)          ← teto máximo da conta inteira
        ↓
IAM Policy (identidade)          ← o que o usuário/role pode
        ↓
Resource Policy (bucket policy)  ← o que o recurso aceita
        ↓
Permissions Boundary             ← teto de uma identidade específica
        ↓
Session Policy (STS)             ← teto de uma sessão temporária
```

!!! frase "Regra final de acesso"
    O acesso só acontece se **todas as camadas permitirem** e **nenhuma negar**.
    A permissão efetiva é a **interseção** de tudo — não a soma.

### Políticas de segurança de rede (revisão do Dia 5)

| Recurso | Nível | Estado | Regras |
|---|---|---|---|
| **Security Group** | instância (ENI) | **stateful** | só **Allow** |
| **NACL** | sub-rede | **stateless** | **Allow e Deny** |

!!! pegadinha "Preciso bloquear um IP específico"
    Security Group **não tem regra de negação**. Para bloquear um IP → **NACL** (ou WAF, se for HTTP).

---

## 6. Criptografia

### Em trânsito x em repouso

| | Em trânsito | Em repouso |
|---|---|---|
| O que protege | dado **em movimento** pela rede | dado **gravado** em disco |
| Como | **TLS / HTTPS / SSL** | AES-256 |
| Serviços | ACM, CloudFront, ELB, API Gateway | S3, EBS, RDS, DynamoDB, EFS |

**PKI (na prática do TLS):** o servidor apresenta um **certificado digital** → o cliente valida a cadeia de confiança até uma **CA raiz** → há troca de chaves → a sessão passa a ser criptografada.

### Os serviços de chave

| Serviço | Frase de prova |
|---|---|
| **AWS KMS** | criação e **gestão de chaves** criptográficas, integrado com quase todos os serviços. Chaves gerenciadas pela AWS ou pelo cliente (**CMK**). Multi-tenant |
| **AWS CloudHSM** | módulo de hardware **dedicado e de uso exclusivo**, validado **FIPS 140-2 nível 3**. Você tem **controle total** e a AWS **não acessa** suas chaves |
| **AWS Certificate Manager (ACM)** | provisiona e **renova automaticamente** certificados **SSL/TLS**, **gratuito** para uso em serviços AWS (ELB, CloudFront, API Gateway) |
| **AWS Secrets Manager** | guarda segredos (senha de banco, API key) com **rotação automática** |
| **Systems Manager Parameter Store** | guarda parâmetros e configurações — versão **mais simples e barata**, **sem rotação automática** |

!!! pegadinha "KMS x CloudHSM"
    Se a questão exige **controle exclusivo do hardware**, **conformidade FIPS 140-2 nível 3**
    ou diz que **nem a AWS pode acessar as chaves** → **CloudHSM**. Caso contrário → **KMS**.

!!! pegadinha "Secrets Manager x Parameter Store"
    A palavra **"rotação automática"** é o gatilho do **Secrets Manager**.
    Se a questão enfatiza **custo baixo** e são apenas parâmetros de configuração → **Parameter Store**.

!!! pegadinha "Limitação do ACM"
    Certificados **públicos** emitidos pelo ACM **não podem ser exportados** para usar fora da AWS.
    Para isso, é preciso **importar** um certificado próprio ou usar o **ACM Private CA**.

---

## 7. Detecção, monitoramento e conformidade

| Serviço | O que faz | Gatilho na questão |
|---|---|---|
| **Amazon Inspector** | escaneia **vulnerabilidades** (CVEs) em EC2, imagens do **ECR** e **Lambda** | *"vulnerabilidade", "CVE", "patch faltando"* |
| **Amazon GuardDuty** | **detecção de ameaças** analisando CloudTrail, VPC Flow Logs e logs de DNS | *"atividade suspeita", "comportamento anômalo", "mineração de cripto"* |
| **Amazon Macie** | descobre e classifica **dados sensíveis (PII)** no **S3** usando ML | *"CPF, cartão de crédito, dado pessoal no S3"* |
| **AWS Security Hub** | **painel central** que agrega achados dos anteriores e checa padrões (CIS, PCI DSS) | *"visão única", "consolidar achados"* |
| **Amazon Detective** | investiga a **causa raiz** de um incidente já detectado | *"investigar", "análise de causa raiz"* |
| **AWS Config** | avalia se a **configuração** dos recursos está conforme as regras | *"o recurso está em conformidade?"* |
| **AWS CloudTrail** | registra **quem fez qual chamada de API** | *"auditoria", "quem excluiu"* |
| **AWS Artifact** | portal de **relatórios de conformidade** (SOC, ISO, PCI DSS) para baixar | *"preciso do relatório de conformidade"* |
| **AWS Audit Manager** | automatiza a **coleta de evidências** para auditorias | *"evidência para auditoria"* |

!!! pegadinha "O trio que mais confunde"
    - **Vulnerabilidade** (uma falha que *pode* ser explorada) → **Inspector**
    - **Ameaça** (alguém *já está* tentando algo) → **GuardDuty**
    - **Dado sensível exposto** → **Macie**

---

## 8. Outros serviços de segurança

- **AWS IAM Identity Center** (ex-AWS SSO) — login único corporativo em **várias contas** e aplicações; integra com Active Directory e provedores SAML.
- **AWS Directory Service** — Active Directory gerenciado na AWS (AWS Managed Microsoft AD, AD Connector, Simple AD).
- **AWS Security Token Service (STS)** — emite as **credenciais temporárias** que sustentam as roles.
- **AWS Resource Access Manager (RAM)** — compartilha recursos entre contas.
- **AWS Abuse** — canal para denunciar uso indevido de recursos AWS (spam, phishing, malware hospedado na AWS).

---

## Duplas que confundem — Dia 6

| A | B | Como decidir |
|---|---|---|
| IAM | Cognito | Administrador da AWS x usuário do aplicativo |
| Usuário IAM | Role IAM | Permanente x temporária (use role para serviços) |
| Política de identidade | Política de recurso | Sem `Principal` x com `Principal` |
| SCP | Política IAM | Teto da conta x permissão da identidade |
| AWS WAF | Well-Architected Framework | Firewall de aplicação x 6 pilares de arquitetura |
| WAF | Shield | Ataque de aplicação (SQLi/XSS) x DDoS |
| Shield Standard | Shield Advanced | Grátis e automático x pago, com DRT e proteção de custo |
| Security Group | NACL | Stateful, só Allow x stateless, com Deny |
| KMS | CloudHSM | Compartilhado x hardware dedicado FIPS 140-2 nível 3 |
| Secrets Manager | Parameter Store | Com rotação automática x mais simples e barato |
| Inspector | GuardDuty | Vulnerabilidade x ameaça em andamento |
| GuardDuty | Macie | Ameaça nos logs x dado sensível no S3 |
| Security Hub | Detective | Consolidar achados x investigar causa raiz |
| Artifact | Audit Manager | Baixar relatório pronto x coletar evidência |
| CloudTrail | Config | Quem fez a chamada x qual é a configuração atual |

➡️ **[Resolver as 25 questões do Dia 6](questoes/seguranca.md)**
