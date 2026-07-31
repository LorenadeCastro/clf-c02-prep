# Dia 4 · Bancos de dados e analytics

## Palavras-chave gatilho

`relacional gerenciado` → **RDS** · `NoSQL, chave-valor, milissegundos` → **DynamoDB**
`data warehouse / SQL analítico` → **Redshift** · `SQL direto no S3, serverless` → **Athena**
`ETL sem servidor / catálogo` → **Glue** · `Hadoop / Spark` → **EMR** · `tempo real / streaming` → **Kinesis**
`dashboard / BI` → **QuickSight** · `cache em memória` → **ElastiCache** · `grafo` → **Neptune**

---

## 1. Bancos relacionais

### Amazon RDS

Banco **relacional gerenciado**. Engines: **MySQL, PostgreSQL, MariaDB, Oracle, SQL Server e Aurora**.

A AWS cuida de: provisionamento, patch do SO e do banco, backup, restauração, monitoramento, alta disponibilidade.
Você cuida de: schema, dados, usuários do banco, otimização de consultas, Security Group.

!!! pegadinha "O que o RDS NÃO é"
    - **Não é NoSQL** (isso é DynamoDB)
    - **Não é data warehouse** (isso é Redshift)
    - **Não dá acesso ao sistema operacional** — sem SSH na instância do RDS

### Multi-AZ x Read Replica — a comparação mais cobrada

| | **Multi-AZ** | **Read Replica** |
|---|---|---|
| Objetivo | **Alta disponibilidade / DR** | **Escalar leitura** |
| Replicação | **síncrona** | **assíncrona** |
| A réplica atende consultas? | ❌ standby passivo | ✅ sim, somente leitura |
| Failover | **automático** | manual (promoção) |
| Localização | outra AZ | mesma Região ou **outra Região** |

!!! pegadinha "A pergunta clássica"
    *"Como melhorar a performance de leitura de um banco RDS sobrecarregado?"* → **Read Replica**
    *"Como garantir failover automático em caso de falha da AZ?"* → **Multi-AZ**

### Backup: automático x snapshot

| | **Backup automático** | **Snapshot manual** |
|---|---|---|
| Quem cria | RDS, na janela configurada | você |
| Retenção | **0 a 35 dias** (configurável) | **indefinida**, até você apagar |
| Recurso-chave | **Point-in-time recovery (PITR)** | ponto fixo no tempo |
| Ao excluir o banco | são apagados | **permanecem** |

!!! frase "Frase de prova"
    *"Backups automáticos do Amazon RDS permitem point-in-time recovery com retenção
    configurável, enquanto snapshots são backups manuais mantidos indefinidamente."*

### Amazon Aurora

Banco relacional criado pela AWS, compatível com **MySQL e PostgreSQL**.

- Até **5x** mais rápido que MySQL e **3x** que PostgreSQL padrão.
- **6 cópias dos dados em 3 AZs**, autorreparável.
- Escalabilidade automática de armazenamento (10 GB até 128 TB).
- **Aurora Serverless** — escala a capacidade automaticamente, ideal para carga intermitente e imprevisível.
- **Aurora Global Database** — replicação entre Regiões com latência de ~1 s.

### Amazon RDS Proxy

Proxy gerenciado entre a aplicação e o banco RDS/Aurora — **gerencia e reutiliza conexões**.

- Cenário clássico: **Lambda + RDS** (milhares de invocações abrindo conexões).
- Melhora resiliência e reduz o tempo de failover.

!!! pegadinha "O que o RDS Proxy NÃO faz"
    Não é banco de dados, **não é cache** (isso é ElastiCache), não é balanceador genérico,
    não faz tuning de SQL e **não substitui Read Replica**.

---

## 2. Bancos não relacionais

### Relacional x não relacional — o conceito antes dos serviços

| | **Relacional (SQL)** | **Não relacional (NoSQL)** |
|---|---|---|
| Estrutura | tabelas com **linhas e colunas**, esquema **rígido** | chave-valor, documento, grafo, coluna — esquema **flexível** |
| Esquema | definido **antes** de gravar | pode variar de item para item |
| Consultas | **SQL**, com **JOIN** entre tabelas | por **chave**, sem JOIN |
| Escala | tipicamente **vertical** (máquina maior) | **horizontal** (mais nós), praticamente ilimitada |
| Transações | **ACID** forte | consistência eventual (ou ACID limitado) |
| Serviços AWS | RDS, Aurora, Redshift | DynamoDB, DocumentDB, Neptune, Keyspaces, Timestream |
| Caso típico | ERP, financeiro, sistema com relatórios complexos | catálogo de produtos, sessão de usuário, IoT, jogos, carrinho |

!!! frase "Frase de prova"
    *"Bancos de dados não relacionais possuem esquema flexível, escalam horizontalmente
    e são ideais para grandes volumes de dados com padrões de acesso simples e previsíveis."*

!!! pegadinha "O gatilho do NoSQL"
    Se o enunciado cita **"esquema flexível"**, **"milissegundos de um dígito"**,
    **"escala para milhões de requisições por segundo"** ou **"sem servidor para gerenciar"**
    → a resposta é **DynamoDB**.
    Se cita **JOIN**, **SQL complexo** ou **transação financeira relacional** → **RDS / Aurora**.

### Os serviços não relacionais

| Serviço | Modelo | Quando é a resposta |
|---|---|---|
| **DynamoDB** | chave-valor / documento (**NoSQL**) | *"latência de milissegundos de um dígito"*, *"serverless"*, *"escala ilimitada"* |
| **ElastiCache** | cache em memória (**Redis / Memcached**) | *"reduzir a carga do banco"*, *"sessões de usuário"*, *"latência de microssegundos"* |
| **DocumentDB** | documentos, compatível **MongoDB** | migrar MongoDB |
| **Neptune** | **grafo** | rede social, motor de recomendação, detecção de fraude por relacionamento |
| **Timestream** | séries temporais | IoT, métricas de sensores |
| **QLDB** | ledger imutável e criptograficamente verificável | trilha de auditoria inviolável |
| **Keyspaces** | compatível **Cassandra** | migrar Cassandra |
| **MemoryDB for Redis** | Redis durável | cache **com durabilidade** |

**DynamoDB — detalhes que caem:**
tabelas, itens, atributos; **totalmente serverless** (sem servidor para gerenciar);
modos **On-Demand** e **Provisioned**; **DAX** (cache em memória para DynamoDB, microssegundos);
**Global Tables** (multi-Região, multi-master); backup contínuo com PITR.

!!! pegadinha "RDS x DynamoDB"
    *"Esquema flexível, escala horizontal enorme, sem servidor"* → **DynamoDB**
    *"Consultas complexas com JOIN, transações ACID relacionais, SQL"* → **RDS/Aurora**

---

## 3. Analytics

| Serviço | O que é | Frase de prova |
|---|---|---|
| **Amazon Redshift** | **Data warehouse** gerenciado, colunar, **OLAP**, petabytes | *"análise de grandes volumes de dados históricos usando SQL"* |
| **Amazon Athena** | **serverless**, SQL **direto sobre o S3**, cobra **por dado escaneado** | *"consultar dados no S3 sem provisionar infraestrutura"* |
| **AWS Glue** | **ETL serverless**: Jobs, **Crawlers**, **Data Catalog** | *"preparar e catalogar dados sem gerenciar servidores"* |
| **Amazon EMR** | **Hadoop, Spark, Hive, Presto** gerenciado sobre clusters EC2 | *"processar big data com frameworks open source"* |
| **Amazon Kinesis** | dados em **tempo real / streaming** | *"ingestão e análise de dados em tempo real"* |
| **Amazon QuickSight** | **BI e dashboards**, com ML insights | *"visualizar dados para o time de negócio"* |
| **Amazon OpenSearch Service** | busca + **análise de logs e métricas** + Kibana/Dashboards | *"pesquisar e visualizar logs"* |
| **Amazon CloudSearch** | busca textual simples e gerenciada | *"adicionar busca ao site"* |
| **AWS Lake Formation** | monta e governa um **data lake** no S3 | *"criar um data lake com controle de acesso centralizado"* |
| **Amazon MSK** | Apache **Kafka** gerenciado | menção a Kafka |
| **Amazon Data Firehose** | entrega de streaming para S3/Redshift/OpenSearch | *"carregar streaming num destino, quase em tempo real"* |

### As quatro comparações que a banca ama

!!! pegadinha "Redshift x Athena"
    **Redshift** = você **carrega** os dados no warehouse e consulta sempre; melhor para consultas
    recorrentes e complexas.
    **Athena** = consulta **pontual/ad-hoc** direto no S3, sem carregar nada, sem infraestrutura.
    *"Menor esforço operacional para uma consulta eventual"* → **Athena**.

!!! pegadinha "Redshift x RDS"
    **Redshift = OLAP** (análise, agregações sobre bilhões de linhas).
    **RDS = OLTP** (transações do dia a dia). Redshift **não é banco transacional**.

!!! pegadinha "Kinesis x SQS"
    **Kinesis** = *stream* contínuo, **vários consumidores** podem ler o mesmo dado, retenção
    configurável, ordem por *shard*. Palavra-chave: **tempo real**.
    **SQS** = fila; a mensagem é consumida e **removida**. Palavra-chave: **desacoplar**.

!!! pegadinha "EMR x Glue x Athena"
    **EMR** = você controla o cluster e os frameworks (Spark/Hadoop).
    **Glue** = ETL serverless, sem cluster para gerenciar.
    **Athena** = só consulta SQL, não transforma dados.

---

## Duplas que confundem — Dia 4

| A | B | Como decidir |
|---|---|---|
| Multi-AZ | Read Replica | Disponibilidade x leitura |
| Backup automático | Snapshot | PITR/retenção limitada x manual/indefinido |
| RDS | DynamoDB | Relacional x NoSQL |
| Aurora | RDS MySQL | Aurora é mais rápido e mais disponível |
| ElastiCache | DynamoDB DAX | Cache genérico x cache específico do DynamoDB |
| Redshift | Athena | Carrega e consulta sempre x consulta ad-hoc no S3 |
| Redshift | RDS | OLAP x OLTP |
| Kinesis | SQS | Tempo real/multiconsumidor x fila |
| OpenSearch | CloudSearch | Busca + analytics de logs x busca simples |
| Glue | EMR | Serverless x cluster gerenciado |

➡️ **[Resolver as 20 questões do Dia 4](questoes/bancos-analytics.md)**
