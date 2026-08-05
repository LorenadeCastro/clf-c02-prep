# Dia 3 · Armazenamento e migração de dados

## Palavras-chave gatilho

`objeto` / `11 noves de durabilidade` → **S3** · `disco da EC2` → **EBS** · `temporário/efêmero` → **Instance Store**
`compartilhado entre várias EC2 (Linux/NFS)` → **EFS** · `Windows/SMB` → **FSx for Windows** · `HPC` → **FSx for Lustre**
`caminhão / petabytes / exabytes` → **Snow Family** · `transferir rápido pela rede` → **DataSync**
`híbrido, usar S3 como disco local` → **Storage Gateway** · `SFTP/FTPS` → **Transfer Family**
`migrar banco` → **DMS** · `migrar servidores inteiros` → **MGN**

---

## 1. Os três tipos de armazenamento

| Tipo | Serviço AWS | Analogia |
|---|---|---|
| **Objeto** | **Amazon S3** | um balde onde você joga arquivos com metadados |
| **Bloco** | **EBS**, **Instance Store** | o HD/SSD de um computador |
| **Arquivo** | **EFS**, **FSx** | uma pasta de rede compartilhada |

!!! pegadinha "S3 não é sistema de arquivos"
    Você **não monta** um bucket S3 como disco de uma EC2. Se a questão fala em
    *"vários servidores acessando os mesmos arquivos com NFS"*, a resposta é **EFS**, não S3.

---

## 2. Amazon S3

Armazenamento de **objetos**, praticamente ilimitado, com **99,999999999% (11 noves) de durabilidade**.

- Organizado em **buckets** (nome **globalmente único**) e **objetos** (até 5 TB cada).

!!! frase "Os dois números do S3 que caem em prova"
    **Capacidade total: ilimitada.**
    **Tamanho máximo de um único objeto: 5 TB.**

    Colegas da turma relataram exatamente essa pergunta. Cuidado com a armadilha: a
    alternativa "5 TB" é a resposta para **um objeto**, não para a capacidade **total**
    do serviço, que não tem limite. (Upload em uma única operação PUT: 5 GB — acima disso,
    usa-se *multipart upload*.)
- Regional: o bucket vive em uma Região, replicado entre AZs.
- Casos de uso: backup, data lake, hospedagem de **site estático**, arquivos de aplicação, logs.

### Classes de armazenamento

| Classe | Uso típico | Ponto de prova |
|---|---|---|
| **S3 Standard** | acesso frequente | mais caro por GB, **sem custo de recuperação** |
| **S3 Intelligent-Tiering** | **acesso imprevisível** | move sozinho entre camadas; pequena taxa de monitoramento |
| **S3 Standard-IA** | acesso infrequente, mas imediato | mais barato por GB, **cobra recuperação** |
| **S3 One Zone-IA** | dados recriáveis | ⚠️ **uma única AZ** — perde o dado se a AZ falhar |
| **S3 Glacier Instant Retrieval** | arquivamento com acesso em **milissegundos** | |
| **S3 Glacier Flexible Retrieval** | arquivamento, recuperação em **minutos a horas** | ex-"Glacier" |
| **S3 Glacier Deep Archive** | arquivo morto, retenção legal de **7 a 10 anos** | **o mais barato**, recuperação em ~12 h |

!!! pegadinha "Durabilidade x Disponibilidade"
    **Todas** as classes têm a mesma durabilidade (11 noves). O que muda é
    **disponibilidade, custo de armazenamento e custo de recuperação**.
    O One Zone-IA é a exceção: menos durável na prática porque fica em uma só AZ.

### Recursos importantes do S3

- **Lifecycle (ciclo de vida)** — regras que **movem ou expiram objetos automaticamente** por idade.
  Combinação clássica: `Standard → Standard-IA (30 dias) → Glacier Deep Archive (365 dias) → expirar`.
- **Versionamento** — mantém versões antigas, protege contra exclusão/sobrescrita acidental.
  Uma vez habilitado, só pode ser **suspenso**, nunca desativado de vez.
- **Replicação** — CRR (entre Regiões, para DR/latência) e SRR (na mesma Região, para logs/conformidade). **Exige versionamento.**
- **S3 Transfer Acceleration** — acelera upload usando as Edge Locations do CloudFront.
- **Multipart upload** — obrigatório acima de 5 GB, recomendado acima de 100 MB.
- **Object Lock** — WORM (*write once, read many*), impede exclusão por período — **conformidade legal**.
- **Requester Pays**, **S3 Select** (consultar parte de um objeto com SQL), **S3 Event Notifications** (dispara Lambda/SNS/SQS).

### Segurança do S3

- **Block Public Access** — ligado por padrão; a defesa contra o clássico "bucket vazado".
- **Políticas de bucket** (baseadas em recurso) e **ACLs** (legado).
- **Criptografia em repouso:** SSE-S3 (padrão, chave da AWS), SSE-KMS (chave gerenciada no KMS, com auditoria), SSE-C (chave do cliente), ou criptografia no lado do cliente.
- **URLs pré-assinadas** — acesso temporário a um objeto privado sem dar credencial.

!!! frase "Frase de prova"
    *"Amazon S3 é um serviço de armazenamento de objetos altamente durável e escalável,
    ideal para backup, arquivamento, data lakes e hospedagem de conteúdo estático."*

---

## 3. Armazenamento em bloco e arquivo

### Amazon EBS

Disco **em blocos persistente** anexado a uma instância EC2.

- Fica em **uma única AZ**; a instância precisa estar na mesma AZ.
- Normalmente **anexado a uma instância por vez** (há Multi-Attach para io1/io2).
- **Persistente:** os dados sobrevivem ao *stop* da instância.
- **Snapshots** — backup incremental armazenado no S3, pode ser copiado para outra AZ/Região.
- Tipos: **gp3/gp2** (SSD uso geral), **io1/io2** (SSD alta IOPS, bancos críticos), **st1** (HDD throughput, big data), **sc1** (HDD frio, mais barato).
- **Criptografia** integrada com KMS, sem impacto perceptível de performance.

### Instance Store

Disco **físico do host**, **efêmero**.

!!! pegadinha "Instance Store perde os dados"
    Ao **parar** ou em caso de **falha do host**, os dados somem. Use apenas para
    cache, buffer, dados temporários e scratch de alta performance.
    Ele **não** pode ser desanexado nem ter snapshot.

### Amazon EFS e Amazon FSx

| Serviço | Protocolo | Sistema | Quando é a resposta |
|---|---|---|---|
| **EFS** | **NFS** | Linux | várias EC2 acessando os **mesmos arquivos**; elástico e **Multi-AZ por padrão** |
| **FSx for Windows File Server** | **SMB** | Windows | integração com **Active Directory**, aplicações Windows |
| **FSx for Lustre** | Lustre | Linux | **HPC**, machine learning, altíssimo throughput, integra com S3 |
| **FSx for NetApp ONTAP / OpenZFS** | multiprotocolo | — | migrar cargas NetApp/ZFS existentes |

!!! pegadinha "EBS x EFS"
    **EBS = um disco para uma instância, uma AZ.**
    **EFS = um sistema de arquivos compartilhado por muitas instâncias, várias AZs.**
    Se a questão diz *"múltiplas instâncias precisam acessar os mesmos dados simultaneamente"* → **EFS**.

---

## 4. Migração e ambiente híbrido

| Serviço | Frase de prova |
|---|---|
| **AWS Snowball Edge** | dispositivo físico para **terabytes/petabytes**, ideal quando **falta banda** ou o local é remoto. Modelos **Storage Optimized** e **Compute Optimized** |
| **AWS Snowcone** | o menor da família, portátil, para poucos TB e edge |
| **AWS Snowmobile** | **caminhão** — transferência de **exabytes** |
| **AWS OpsHub** | ferramenta gráfica para gerenciar dispositivos Snow |
| **AWS DataSync** | mover dados **pela rede**, de forma acelerada e automatizada (on-premises ↔ AWS, e entre serviços AWS) |
| **AWS Storage Gateway** | **híbrido** — o data center usa armazenamento AWS como se fosse local |
| **AWS DMS** (Database Migration Service) | migrar **bancos de dados** com mínima indisponibilidade; a origem continua operando |
| **AWS SCT** (Schema Conversion Tool) | converte **schema e código** entre engines diferentes (Oracle → Aurora) |
| **AWS Application Migration Service (MGN)** | **lift-and-shift** de servidores inteiros para EC2 |
| **AWS Transfer Family** | **SFTP / FTPS / FTP** gerenciado, gravando direto em S3/EFS |
| **AWS Migration Hub** | painel único para acompanhar as migrações |

!!! pegadinha "OpsHub ≠ OpsWorks"
    **OpsHub** gerencia dispositivos **Snow**.
    **OpsWorks** é gerenciamento de configuração com **Chef/Puppet** — nada a ver com a Snow Family.

### Os 3 tipos de Storage Gateway

| Tipo | Protocolo | Backend |
|---|---|---|
| **File Gateway** | NFS / SMB | **Amazon S3** — usar o S3 como servidor de arquivos local |
| **Volume Gateway** | iSCSI | S3 + **snapshots EBS**. *Cached* (dados frequentes locais) x *Stored* (tudo local, backup na AWS) |
| **Tape Gateway** | VTL | substitui a **fita** física, arquivando no Glacier |

!!! pegadinha "Snowball x DataSync x Direct Connect"
    - Sem banda / volume enorme / prazo curto → **Snowball**
    - Tem banda e quer transferência recorrente e automatizada → **DataSync**
    - Precisa de link **permanente e dedicado** → **Direct Connect**

    A regra prática da prova: **se a questão enfatiza que a rede é lenta ou cara, a resposta é Snow Family.**

---

## Duplas que confundem — Dia 3

| A | B | Como decidir |
|---|---|---|
| S3 | EBS | Objeto x bloco; ilimitado x anexado à EC2 |
| EBS | Instance Store | Persistente x efêmero |
| EBS | EFS | Uma instância x muitas instâncias |
| EFS | FSx for Windows | Linux/NFS x Windows/SMB |
| Standard-IA | One Zone-IA | Multi-AZ x AZ única |
| Glacier Flexible | Deep Archive | Minutos/horas x ~12 h e mais barato |
| Snapshot EBS | Versionamento S3 | Backup do disco x versões de objeto |
| DataSync | Snowball | Pela rede x fisicamente |
| DMS | MGN | Banco de dados x servidor inteiro |
| Storage Gateway | Transfer Family | Disco híbrido x protocolo SFTP/FTP |

➡️ **[Resolver as 20 questões do Dia 3](questoes/armazenamento.md)**
