# Dia 2 · Computação e containers

> Parte do Domínio 3 (34% da prova). Bloco grande — reserve tempo extra.

## Palavras-chave gatilho

`máquina virtual` → **EC2** · `sem gerenciar servidores` → **Lambda / Fargate**
`escalar automaticamente` → **Auto Scaling** · `distribuir tráfego` → **ELB**
`deploy rápido sem cuidar da infra` → **Elastic Beanstalk** · `preço mensal fixo e simples` → **Lightsail**
`Kubernetes` → **EKS** · `processamento em lote` → **AWS Batch** · `registro de imagens` → **ECR**

---

## 1. Amazon EC2

Máquina virtual na nuvem — o serviço de computação **IaaS** da AWS.

- **AMI (Amazon Machine Image)** — modelo com SO + software pré-instalado usado para criar a instância.
- **Tipo de instância** — define CPU, memória, rede e armazenamento. Famílias:

| Família | Otimizada para | Exemplo de uso |
|---|---|---|
| **T, M** | uso geral / balanceada | servidores web, aplicações pequenas |
| **C** | computação (CPU) | processamento científico, transcodificação |
| **R, X** | memória | bancos de dados em memória, caches |
| **I, D** | armazenamento (I/O) | data warehouse, sistemas distribuídos |
| **P, G, Inf, Trn** | GPU / aceleradores | machine learning, renderização |

- **Par de chaves (key pair)** — usado para acessar a instância via SSH/RDP. **A AWS não guarda a chave privada.**

### AMI — Amazon Machine Image (aprofundado)

Um **modelo (template) somente leitura** contendo o sistema operacional, o software instalado, as configurações e o mapeamento dos volumes. É a partir da AMI que a instância nasce.

**O que a AMI contém:**

- Um ou mais **snapshots de EBS** (ou um template para instance store).
- **Permissões de lançamento** — quem pode usar a AMI.
- **Block device mapping** — quais volumes serão anexados na criação.

**Tipos de AMI (por origem):**

| Origem | Descrição |
|---|---|
| **Quick Start / AWS** | AMIs oficiais mantidas pela AWS (Amazon Linux, Ubuntu, Windows Server) |
| **AWS Marketplace** | AMIs de terceiros, com software licenciado; podem ter **custo adicional de licença** |
| **Minhas AMIs (custom)** | criadas por você a partir de uma instância já configurada |
| **Comunidade** | AMIs públicas compartilhadas por outros usuários |

**Por que criar uma AMI customizada (a resposta clássica de prova):**

- ⚡ **Reduz o tempo de inicialização** — o software já vem instalado, não precisa rodar script de bootstrap a cada boot.
- 📐 **Padroniza** o ambiente (*golden image*): todas as instâncias nascem idênticas.
- 🔁 Combina com **Launch Template + Auto Scaling** para escalar rápido.
- 🛡️ Permite aplicar *hardening* e patches uma vez só.

!!! frase "Frase de prova"
    *"Uma AMI é um modelo que contém a configuração de software (sistema operacional,
    servidor de aplicação e aplicações) necessária para iniciar uma instância EC2."*

!!! pegadinha "As armadilhas da AMI"
    1. **AMI é regional.** Ela existe em **uma Região**. Para usar em outra, é preciso
       **copiar a AMI** para a Região de destino (a cópia é uma operação suportada e cobrada).
    2. **AMI não é backup de dados.** Backup de volume é **snapshot do EBS**;
       backup de banco é **snapshot do RDS**.
    3. **AMI x Launch Template não são a mesma coisa:** a **AMI** define *o que está dentro
       do disco*; o **Launch Template** define *como a instância será criada* (tipo, rede,
       security group, chave — e qual AMI usar).
    4. **AMI x snapshot:** o snapshot é o backup **de um volume**; a AMI é o pacote completo,
       que **inclui** um ou mais snapshots mais os metadados de inicialização.
    5. AMIs do **Marketplace** podem embutir **custo de licença de software** além do custo da EC2.

!!! tip "Fluxo típico da questão"
    Configurar uma instância → **criar a AMI** a partir dela → referenciar a AMI no
    **Launch Template** → o **Auto Scaling Group** usa esse template para subir novas
    instâncias já prontas em segundos.
- **User data** — script executado na primeira inicialização (bootstrap).
- **Estados:** *running* (cobra), *stopped* (não cobra a instância, **mas cobra o EBS anexado**), *terminated* (destruída).

!!! pegadinha "Instância parada"
    Instância **parada não gera custo de computação**, mas o **volume EBS continua sendo cobrado**.
    Para zerar o custo é preciso **terminar** a instância e apagar o volume.

### Launch Template

A "receita" para criar instâncias: AMI, tipo, security group, chave, user data.
É **versionado** e usado pelo **Auto Scaling Group**.

!!! frase "Frase de prova"
    *"Launch Template é um modelo que define as configurações necessárias para criar
    instâncias EC2 de forma padronizada, sendo amplamente usado com Auto Scaling."*

---

## 2. Elasticidade: Auto Scaling e Load Balancer

### Auto Scaling Group (ASG)

Ajusta automaticamente a **quantidade** de instâncias EC2 conforme a demanda.

- Define **mínimo, desejado e máximo** de instâncias.
- **Health checks** — substitui instâncias não saudáveis automaticamente.
- **Políticas de scaling:** *target tracking* (manter a CPU em 60%, p.ex.), *step scaling*, *scheduled* (agendado), *predictive* (previsão por ML).
- Distribui as instâncias entre **várias AZs** → alta disponibilidade.

!!! frase "Frase de prova"
    *"O Auto Scaling ajusta automaticamente a quantidade de instâncias EC2 com base na
    demanda, garantindo alta disponibilidade e otimização de custos."*

### Elastic Load Balancing (ELB)

Distribui o tráfego entre vários alvos, em várias AZs.

| Tipo | Camada | Protocolos | Quando é a resposta |
|---|---|---|---|
| **ALB** — Application LB | 7 | HTTP/HTTPS | roteamento por **path/host**, microsserviços, containers, WebSocket |
| **NLB** — Network LB | 4 | TCP/UDP/TLS | **performance extrema**, milhões de req/s, **IP estático** por AZ |
| **GWLB** — Gateway LB | 3 | IP | inserir *appliances* de terceiros (firewall, IDS) |
| **CLB** — Classic LB | 4 e 7 | — | **legado**, não usar em projeto novo |

!!! pegadinha "ASG x ELB"
    **Auto Scaling adiciona/remove instâncias. ELB distribui o tráfego entre elas.**
    Eles trabalham juntos, mas fazem coisas diferentes — a prova adora separar isso.

---

## 3. Serverless

### AWS Lambda

Executa código **sem provisionar servidor**, disparado por eventos.

- Cobrado por **número de requisições + tempo de execução (GB-segundo)**.
- **Limite de execução: 15 minutos.**
- Escala automaticamente, sem configuração.
- Nível gratuito permanente: 1 milhão de requisições/mês.

!!! pegadinha "O limite de 15 minutos"
    Cenário com job que roda por **horas** → não é Lambda, é **AWS Batch**, **ECS/Fargate** ou **EC2**.

### AWS Batch

Executa **jobs em lote** de forma gerenciada, provisionando a computação sozinho.

- Componentes: **Job**, **Job Queue**, **Compute Environment**.
- **Sem limite fixo de tempo**, uso intensivo de CPU/memória.
- Funciona muito bem com **Spot Instances** → economia.

!!! frase "Frase de prova"
    *"AWS Batch executa jobs em lote de forma automática e escalável, permitindo uso
    intensivo de CPU e memória, sem limite fixo de tempo de execução."*

### Integração e orquestração

| Serviço | O que faz | Palavra-chave |
|---|---|---|
| **API Gateway** | cria, publica, protege e monitora **APIs** — porta de entrada do backend | *"expor uma API REST"*, throttling |
| **Step Functions** | orquestra **fluxos de trabalho** (máquina de estados) entre serviços | *"coordenar várias etapas com repetição e tratamento de erro"* |
| **EventBridge** | **barramento de eventos**: evento → regra → ação. Também agenda (cron) | *"reagir a eventos de SaaS ou da AWS"* |
| **SNS** | **pub/sub**: um evento notifica **vários** assinantes (*fan-out*) | *"enviar SMS/e-mail para muitos destinos"* |
| **SQS** | **fila**: desacopla componentes, processamento assíncrono | *"desacoplar"*, *"processar depois"* |
| **Amazon MQ** | mensageria gerenciada para **apps legadas** (ActiveMQ/RabbitMQ) | *"migrar sem reescrever o código de mensageria"* |
| **AppSync** | **GraphQL** gerenciado | *"API GraphQL"* |
| **AppFlow** | integração de dados **SaaS ↔ AWS** sem código | *"Salesforce para S3"* |
| **Amplify** | desenvolvimento full-stack **web/mobile** | *"hospedar front-end com backend"* |

#### SQS: Standard x FIFO

| | **Standard** | **FIFO** |
|---|---|---|
| Ordem | não garantida | **garantida** |
| Entrega | pelo menos uma vez (pode duplicar) | exatamente uma vez |
| Vazão | praticamente ilimitada | limitada |
| Quando usar | máximo throughput | pedidos, transações financeiras |

!!! pegadinha "SNS x SQS x EventBridge"
    - **SNS** = *push*, um para muitos, notificação imediata.
    - **SQS** = *pull*, fila, a mensagem espera até alguém consumir.
    - **EventBridge** = roteamento de eventos com **regras e filtros**, integra SaaS de terceiros.

    Cenário *"desacoplar produtor e consumidor para que o pico não derrube o sistema"* → **SQS**.

---

## 4. Containers

| Serviço | O que é | Palavra-chave |
|---|---|---|
| **Amazon ECR** | registro **privado de imagens** de container | *"armazenar imagens Docker"* |
| **Amazon ECS** | orquestrador **próprio da AWS** | *"containers com o menor esforço, sem Kubernetes"* |
| **Amazon EKS** | **Kubernetes** gerenciado | qualquer menção a **Kubernetes** |
| **AWS Fargate** | mecanismo de computação **serverless** para ECS **e** EKS | *"sem gerenciar servidores/nós"* |

**Conceitos do ECS:** *Cluster* (agrupamento), **Task Definition** (a "receita" do container: imagem, CPU, memória, portas), *Task* (container em execução), *Service* (mantém N tasks rodando).

!!! pegadinha "EC2 launch type x Fargate"
    - **ECS/EKS com EC2** → **você** gerencia as instâncias, o patch e a capacidade.
    - **ECS/EKS com Fargate** → a AWS gerencia tudo; você paga por vCPU e memória usados.

    *"Menor sobrecarga operacional"* + containers = **Fargate**.

!!! pegadinha "ECS x EKS"
    Se a questão **não** cita Kubernetes e pede simplicidade → **ECS**.
    Se cita Kubernetes, portabilidade ou multi-cloud → **EKS**.

---

## 5. Plataformas gerenciadas e simplificadas

| Serviço | O que é | Quando é a resposta |
|---|---|---|
| **Elastic Beanstalk** | **PaaS**: você sobe o código, a AWS provisiona EC2 + ELB + ASG | *"implantar rápido sem gerenciar infraestrutura, mas mantendo controle"* |
| **Amazon Lightsail** | servidores **pré-configurados**, preço mensal previsível | *"solução simples e barata"*, blog, site pequeno, quem está começando |
| **AWS App Runner** | roda aplicação web/API a partir do código ou de uma imagem | *"do repositório ao ar sem configurar nada"* |
| **AWS Outposts** | infraestrutura AWS **no seu data center** | *"nuvem híbrida, latência local ou exigência de dados no local"* |

!!! frase "Frases de prova"
    - *"AWS Elastic Beanstalk é um serviço PaaS que permite implantar e gerenciar aplicações automaticamente na AWS, sem necessidade de gerenciar a infraestrutura subjacente."*
    - *"Amazon Lightsail oferece uma maneira simples e econômica de criar servidores na nuvem, com recursos pré-configurados e preço mensal previsível."*

!!! pegadinha "Beanstalk x Lightsail x CloudFormation"
    - **Beanstalk** = plataforma de aplicação (você entrega o código).
    - **Lightsail** = servidor pronto e barato (você entrega… nada, é simples).
    - **CloudFormation** = provisiona infraestrutura por template (IaC), não faz deploy de aplicação.

---

## 6. Computação para usuário final (também cai)

| Serviço | Para quê |
|---|---|
| **Amazon WorkSpaces** | desktop virtual (DaaS) gerenciado — home office, terceiros |
| **Amazon AppStream 2.0** | streaming de **aplicações** específicas para o navegador |
| **Amazon Connect** | central de atendimento (contact center) na nuvem — **SaaS** |

---

## Duplas que confundem — Dia 2

| A | B | Como decidir |
|---|---|---|
| Auto Scaling | ELB | Um cria instâncias, o outro distribui tráfego |
| ALB | NLB | Camada 7 (HTTP) x camada 4 (TCP/UDP, IP estático) |
| Lambda | Batch | 15 min é o divisor de águas |
| SNS | SQS | Push para muitos x fila para consumo |
| ECS | EKS | Kubernetes é a palavra-chave |
| EC2 launch type | Fargate | Quem gerencia os servidores? |
| Beanstalk | CloudFormation | Aplicação x infraestrutura |
| Lightsail | EC2 | Simplicidade/preço fixo x controle total |
| Escalabilidade horizontal | vertical | Mais instâncias x instância maior |

➡️ **[Resolver as 20 questões do Dia 2](questoes/computacao.md)**
