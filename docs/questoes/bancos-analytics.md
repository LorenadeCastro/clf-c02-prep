# Questões · Dia 4 — Bancos de dados e analytics

20 questões sobre RDS, Aurora, bancos não relacionais, Redshift, Athena e Glue.

---

??? question "1. Qual recurso do Amazon RDS fornece alta disponibilidade com failover automático?"
    A) Read Replica
    B) Multi-AZ
    C) Snapshot manual
    D) RDS Proxy

    ??? success "Ver resposta"
        **B — Multi-AZ.** Cria uma réplica **standby síncrona** em outra AZ com failover
        automático. **Não** serve para escalar leitura.

??? question "2. Uma aplicação de relatórios está sobrecarregando o banco com consultas de leitura. Qual recurso do RDS resolve?"
    A) Multi-AZ
    B) Read Replica
    C) Backup automático
    D) Aumentar o tamanho do snapshot

    ??? success "Ver resposta"
        **B — Read Replica**, réplica **assíncrona** usada para **escalar leitura**.
        Multi-AZ é disponibilidade, não performance de leitura.

??? question "3. Qual a diferença entre backup automático e snapshot manual no RDS?"
    A) Não há diferença
    B) O backup automático permite point-in-time recovery com retenção configurável; o snapshot manual é mantido indefinidamente
    C) O snapshot manual é mais rápido de restaurar
    D) O backup automático só funciona em Aurora

    ??? success "Ver resposta"
        **B.** Backup automático = **PITR**, retenção de 1 a 35 dias, apagado ao excluir a
        instância. Snapshot manual = **você controla**, fica até você apagar.

??? question "4. Qual serviço é um banco relacional criado pela AWS, compatível com MySQL e PostgreSQL, com alta performance?"
    A) Amazon DynamoDB
    B) Amazon Aurora
    C) Amazon Redshift
    D) Amazon Neptune

    ??? success "Ver resposta"
        **B — Aurora.** Faz parte da família RDS, mantém 6 cópias dos dados em 3 AZs e
        oferece performance superior ao MySQL/PostgreSQL tradicionais.

??? question "5. Qual das opções NÃO é característica do Amazon RDS?"
    A) Banco de dados relacional gerenciado
    B) Backups automáticos
    C) Acesso root ao sistema operacional subjacente
    D) Suporte a Multi-AZ

    ??? success "Ver resposta"
        **C.** Por ser um serviço **gerenciado**, o RDS **não dá acesso ao SO**.
        Se a questão exigir acesso ao SO, a resposta é instalar o banco em uma **EC2**.

??? question "6. Qual serviço é um banco NoSQL serverless com latência de milissegundos de um dígito?"
    A) Amazon RDS
    B) Amazon DynamoDB
    C) Amazon Redshift
    D) Amazon Aurora

    ??? success "Ver resposta"
        **B — DynamoDB.** Gatilhos: *"NoSQL", "serverless", "milissegundos de um dígito",
        "escala para milhões de requisições"*.

??? question "7. Quais características descrevem bancos de dados não relacionais? (Escolha DUAS)"
    A) Esquema flexível
    B) Uso obrigatório de JOIN entre tabelas
    C) Escala horizontal
    D) Esquema rígido definido antes da gravação
    E) Somente consultas em SQL ANSI

    ??? success "Ver resposta"
        **A e C.** NoSQL tem **esquema flexível** e escala **horizontalmente**.
        As alternativas B, D e E descrevem bancos **relacionais**.

??? question "8. Qual serviço é adequado para armazenar sessões de usuário em memória, reduzindo a carga do banco?"
    A) Amazon ElastiCache
    B) Amazon S3
    C) Amazon Redshift
    D) AWS Glue

    ??? success "Ver resposta"
        **A — ElastiCache** (Redis ou Memcached). Gatilhos: *"cache", "em memória",
        "microssegundos", "reduzir carga do banco"*.

??? question "9. Uma aplicação de detecção de fraude precisa analisar relacionamentos complexos entre entidades. Qual banco usar?"
    A) Amazon DynamoDB
    B) Amazon Neptune
    C) Amazon Timestream
    D) Amazon DocumentDB

    ??? success "Ver resposta"
        **B — Neptune**, banco de **grafo**, ideal para redes sociais, motores de
        recomendação e análise de relacionamentos.

??? question "10. Qual serviço é compatível com MongoDB?"
    A) Amazon Keyspaces
    B) Amazon DocumentDB
    C) Amazon QLDB
    D) Amazon Timestream

    ??? success "Ver resposta"
        **B — DocumentDB.** **Keyspaces** é compatível com Cassandra;
        **QLDB** é ledger imutável; **Timestream** é séries temporais.

??? question "11. Qual serviço é um data warehouse totalmente gerenciado para análise de petabytes com SQL?"
    A) Amazon RDS
    B) Amazon Redshift
    C) Amazon Athena
    D) Amazon DynamoDB

    ??? success "Ver resposta"
        **B — Redshift.** Carga **OLAP** (analítica). Não é banco transacional (OLTP).

??? question "12. Qual serviço executa consultas SQL diretamente sobre dados no S3, sem provisionar servidores?"
    A) Amazon Redshift
    B) Amazon Athena
    C) AWS Glue
    D) Amazon EMR

    ??? success "Ver resposta"
        **B — Athena.** Serverless, cobra **por dado escaneado**. O gatilho é
        *"consultar dados no S3 sem infraestrutura"*.

??? question "13. Qual serviço é um ETL serverless com crawlers e um catálogo de dados?"
    A) AWS Glue
    B) Amazon EMR
    C) Amazon Kinesis
    D) Amazon QuickSight

    ??? success "Ver resposta"
        **A — AWS Glue.** Componentes: **Jobs de ETL, Crawlers e Data Catalog**.

??? question "14. Qual serviço processa big data usando frameworks como Hadoop e Spark?"
    A) Amazon Athena
    B) Amazon EMR
    C) Amazon Redshift
    D) AWS Glue

    ??? success "Ver resposta"
        **B — EMR** (Elastic MapReduce). O gatilho é **Hadoop, Spark ou Hive**.

??? question "15. Qual serviço coleta e processa dados de streaming em tempo real?"
    A) Amazon SQS
    B) Amazon Kinesis
    C) AWS Glue
    D) Amazon Athena

    ??? success "Ver resposta"
        **B — Kinesis.** Gatilho: **"tempo real", "streaming", "eventos contínuos"**.
        O SQS é uma **fila** para desacoplar, não um stream analítico.

??? question "16. Qual serviço cria dashboards de business intelligence na AWS?"
    A) Amazon QuickSight
    B) Amazon CloudWatch
    C) AWS Glue
    D) Amazon OpenSearch

    ??? success "Ver resposta"
        **A — QuickSight**, o serviço de **BI e visualização** da AWS.

??? question "17. Para que serve o Amazon RDS Proxy?"
    A) Fazer cache das consultas SQL
    B) Gerenciar e reutilizar conexões entre a aplicação e o banco
    C) Substituir as Read Replicas
    D) Fazer tuning automático das queries

    ??? success "Ver resposta"
        **B.** Muito usado no cenário **Lambda + RDS**, onde milhares de invocações
        esgotariam o limite de conexões. **Não é cache** (isso é ElastiCache).

??? question "18. Qual serviço é adequado para análise de logs e busca com visualização?"
    A) Amazon CloudSearch
    B) Amazon OpenSearch Service
    C) Amazon Redshift
    D) Amazon Neptune

    ??? success "Ver resposta"
        **B — OpenSearch** (ex-ElasticSearch). Faz **busca + analytics de logs e métricas**.
        O **CloudSearch** só faz busca textual simples.

??? question "19. Uma empresa precisa de consultas SQL complexas com JOINs e transações ACID. Qual serviço?"
    A) Amazon DynamoDB
    B) Amazon RDS ou Aurora
    C) Amazon S3
    D) Amazon Kinesis

    ??? success "Ver resposta"
        **B.** JOIN e transações relacionais fortes são o território dos bancos
        **relacionais**. O DynamoDB não faz JOIN.

??? question "20. Qual recurso do DynamoDB fornece cache em memória com latência de microssegundos?"
    A) DynamoDB Streams
    B) DAX (DynamoDB Accelerator)
    C) Global Tables
    D) Point-in-time recovery

    ??? success "Ver resposta"
        **B — DAX.** **Global Tables** é replicação multi-Região;
        **Streams** captura mudanças; **PITR** é recuperação temporal.

---

➡️ Próximo bloco: **[Questões de Redes](redes.md)**
