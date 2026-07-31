# Questões · Dia 3 — Armazenamento e migração

20 questões sobre S3, EBS, EFS, FSx, Snow Family e serviços de migração.

---

??? question "1. Qual classe do S3 é indicada quando o padrão de acesso aos dados é imprevisível?"
    A) S3 Standard
    B) S3 Intelligent-Tiering
    C) S3 Glacier Deep Archive
    D) S3 One Zone-IA

    ??? success "Ver resposta"
        **B — Intelligent-Tiering.** Move objetos automaticamente entre camadas conforme o
        uso. O gatilho é **"padrão de acesso desconhecido ou variável"**.

??? question "2. Qual classe do S3 armazena os dados em uma única Zona de Disponibilidade?"
    A) S3 Standard
    B) S3 Standard-IA
    C) S3 One Zone-IA
    D) S3 Glacier Flexible Retrieval

    ??? success "Ver resposta"
        **C — One Zone-IA.** É mais barata, mas **os dados se perdem se aquela AZ falhar**.
        Use apenas para dados que podem ser recriados.

??? question "3. Qual classe do S3 tem o menor custo de armazenamento para retenção legal de longo prazo?"
    A) S3 Standard-IA
    B) S3 Glacier Instant Retrieval
    C) S3 Glacier Flexible Retrieval
    D) S3 Glacier Deep Archive

    ??? success "Ver resposta"
        **D — Glacier Deep Archive.** O mais barato, com recuperação em torno de **12 horas**.
        Gatilhos: *"arquivo morto", "retenção de 7 anos", "raramente acessado"*.

??? question "4. O que faz uma regra de lifecycle no S3?"
    A) Cria versões dos objetos automaticamente
    B) Move ou expira objetos automaticamente conforme a idade
    C) Criptografa os objetos
    D) Replica o bucket para outra conta

    ??? success "Ver resposta"
        **B.** Exemplo clássico: Standard → Standard-IA aos 30 dias → Glacier Deep Archive
        aos 365 dias → expiração aos 7 anos.

??? question "5. Qual recurso do S3 protege contra exclusão e sobrescrita acidental de objetos?"
    A) Lifecycle
    B) Versionamento
    C) Transfer Acceleration
    D) Requester Pays

    ??? success "Ver resposta"
        **B — Versionamento.** Uma vez habilitado, ele só pode ser **suspenso**, nunca
        removido completamente.

??? question "6. Qual serviço fornece armazenamento em blocos persistente para uma instância EC2?"
    A) Amazon S3
    B) Amazon EBS
    C) Amazon EFS
    D) Instance Store

    ??? success "Ver resposta"
        **B — EBS.** Disco persistente, ligado a **uma** instância, dentro de **uma AZ**.

??? question "7. O que acontece com os dados do Instance Store quando a instância EC2 é parada?"
    A) São mantidos normalmente
    B) São movidos para o S3
    C) São perdidos
    D) São convertidos em snapshot

    ??? success "Ver resposta"
        **C.** O Instance Store é **efêmero**. Use apenas para cache, buffer e dados
        temporários de alta performance.

??? question "8. Várias instâncias EC2 Linux precisam acessar os mesmos arquivos simultaneamente. Qual serviço usar?"
    A) Amazon EBS
    B) Amazon EFS
    C) Instance Store
    D) Amazon S3 Glacier

    ??? success "Ver resposta"
        **B — EFS.** Sistema de arquivos **NFS compartilhado**, elástico e Multi-AZ.
        Um volume EBS só se conecta a uma instância por vez (salvo Multi-Attach limitado).

??? question "9. Uma aplicação Windows precisa de compartilhamento de arquivos via SMB integrado ao Active Directory. Qual serviço?"
    A) Amazon EFS
    B) Amazon FSx for Windows File Server
    C) Amazon FSx for Lustre
    D) Amazon S3

    ??? success "Ver resposta"
        **B.** **EFS = Linux/NFS**; **FSx for Windows = Windows/SMB**;
        **FSx for Lustre = HPC** e computação de alto desempenho.

??? question "10. Uma empresa precisa transferir 100 TB para a AWS, mas o link de internet é lento. Qual solução?"
    A) AWS DataSync
    B) AWS Snowball Edge
    C) AWS Direct Connect
    D) Amazon S3 Transfer Acceleration

    ??? success "Ver resposta"
        **B — Snowball Edge.** Regra prática: se a questão enfatiza que **a rede é lenta,
        cara ou insuficiente**, a resposta é a **Snow Family**.

??? question "11. Qual dispositivo da Snow Family é usado para transferir exabytes de dados?"
    A) Snowcone
    B) Snowball Edge Storage Optimized
    C) Snowmobile
    D) Storage Gateway

    ??? success "Ver resposta"
        **C — Snowmobile**, literalmente um **caminhão** com contêiner de dados.

??? question "12. Qual ferramenta é usada para gerenciar dispositivos da Snow Family?"
    A) AWS OpsWorks
    B) AWS OpsHub
    C) AWS Systems Manager
    D) AWS Config

    ??? success "Ver resposta"
        **B — AWS OpsHub.** Pegadinha clássica: **OpsWorks é Chef/Puppet** e não tem
        nenhuma relação com a Snow Family.

??? question "13. Qual serviço move dados pela rede de forma acelerada e automatizada entre on-premises e AWS?"
    A) AWS DataSync
    B) AWS Snowball
    C) AWS Transfer Family
    D) AWS Backup

    ??? success "Ver resposta"
        **A — DataSync.** Gatilho: **transferência pela rede**, recorrente e automatizada.
        Snowball é transferência **física**.

??? question "14. Uma empresa quer usar o S3 como se fosse um servidor de arquivos local, mantendo o acesso híbrido. Qual serviço?"
    A) AWS Storage Gateway (File Gateway)
    B) Amazon EFS
    C) AWS DataSync
    D) AWS Transfer Family

    ??? success "Ver resposta"
        **A — File Gateway**, que expõe o S3 via **NFS/SMB** para o ambiente local.

??? question "15. Qual serviço migra bancos de dados para a AWS com mínima indisponibilidade?"
    A) AWS MGN
    B) AWS DMS
    C) AWS DataSync
    D) AWS Snowball

    ??? success "Ver resposta"
        **B — Database Migration Service.** Quando o **engine muda** (Oracle → Aurora),
        combine com o **AWS SCT (Schema Conversion Tool)**.

??? question "16. Qual serviço faz lift-and-shift de servidores inteiros para a AWS?"
    A) AWS DMS
    B) AWS Application Migration Service (MGN)
    C) AWS Glue
    D) AWS Backup

    ??? success "Ver resposta"
        **B — MGN.** DMS migra **bancos de dados**; MGN migra **servidores completos**.

??? question "17. Qual serviço fornece SFTP e FTPS gerenciados gravando diretamente no S3?"
    A) AWS Transfer Family
    B) AWS DataSync
    C) AWS Storage Gateway
    D) Amazon EFS

    ??? success "Ver resposta"
        **A — Transfer Family.** Gatilho: **protocolo SFTP/FTPS/FTP** com sistemas legados
        de parceiros.

??? question "18. O que é um snapshot do EBS?"
    A) Uma cópia da instância EC2 inteira
    B) Um backup incremental do volume, armazenado no S3
    C) Um tipo de volume de alta performance
    D) Uma política de lifecycle

    ??? success "Ver resposta"
        **B.** Snapshots são **incrementais** e ficam no S3 gerenciado pela AWS,
        podendo ser copiados para outra Região.

??? question "19. Qual afirmação sobre durabilidade das classes do S3 é correta?"
    A) Todas as classes oferecem a mesma durabilidade de 99,999999999% (11 noves)
    B) Apenas o S3 Standard tem 11 noves
    C) O Glacier tem durabilidade menor
    D) A durabilidade depende do tamanho do objeto

    ??? success "Ver resposta"
        **A.** Todas as classes têm a **mesma durabilidade**. O que muda entre elas é
        **disponibilidade, custo e tempo de recuperação**.

??? question "20. Qual configuração impede que buckets S3 sejam expostos publicamente por engano?"
    A) Versionamento
    B) S3 Block Public Access
    C) Lifecycle policy
    D) Transfer Acceleration

    ??? success "Ver resposta"
        **B — Block Public Access**, ativado por padrão em novas contas e buckets.

---

➡️ Próximo bloco: **[Questões de Bancos e analytics](bancos-analytics.md)**
