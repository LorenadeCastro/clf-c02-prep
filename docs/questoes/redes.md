# Questões · Dia 5 — Redes e entrega de conteúdo

20 questões sobre VPC, Security Groups, NACL, CloudFront, Route 53 e conectividade híbrida.

---

??? question "1. Qual serviço permite criar uma rede virtual isolada na AWS com controle de IPs, sub-redes e rotas?"
    A) AWS Direct Connect
    B) Amazon VPC
    C) Amazon Route 53
    D) AWS Transit Gateway

    ??? success "Ver resposta"
        **B — Amazon VPC**, a rede privada virtual do cliente dentro da AWS.

??? question "2. Uma sub-rede da VPC pertence a qual escopo?"
    A) À Região inteira
    B) A uma única Zona de Disponibilidade
    C) A todas as AZs simultaneamente
    D) A uma Edge Location

    ??? success "Ver resposta"
        **B.** A **VPC** abrange a Região; cada **sub-rede vive em uma única AZ**.
        Para alta disponibilidade, use sub-redes em pelo menos duas AZs.

??? question "3. Qual componente permite que instâncias em sub-rede privada acessem a internet apenas para saída?"
    A) Internet Gateway
    B) NAT Gateway
    C) VPC Endpoint
    D) Transit Gateway

    ??? success "Ver resposta"
        **B — NAT Gateway.** Permite baixar atualizações sem que ninguém de fora inicie
        conexão. O **IGW** dá acesso nos dois sentidos, em sub-rede pública.

??? question "4. Security Groups são stateful. O que isso significa?"
    A) Que eles mantêm o estado da conexão e liberam o tráfego de retorno automaticamente
    B) Que exigem regras explícitas de entrada e saída
    C) Que só funcionam em sub-redes públicas
    D) Que possuem regras de negação

    ??? success "Ver resposta"
        **A.** Se a entrada foi permitida, a resposta sai automaticamente.
        **NACLs são stateless** e exigem as duas regras.

??? question "5. Qual recurso permite criar regras de negação (Deny) explícitas no nível da sub-rede?"
    A) Security Group
    B) Network ACL
    C) IAM Policy
    D) Route Table

    ??? success "Ver resposta"
        **B — NACL.** Security Groups **só têm regras de Allow**.

??? question "6. Qual serviço é a CDN da AWS, com cache em pontos de presença globais?"
    A) AWS Global Accelerator
    B) Amazon CloudFront
    C) Amazon Route 53
    D) AWS Direct Connect

    ??? success "Ver resposta"
        **B — CloudFront.** Reduz latência armazenando conteúdo em **Edge Locations**
        próximas ao usuário.

??? question "7. Uma aplicação de jogos usa UDP e precisa de IPs estáticos com failover rápido entre Regiões. Qual serviço?"
    A) Amazon CloudFront
    B) AWS Global Accelerator
    C) Amazon Route 53
    D) Elastic Load Balancer

    ??? success "Ver resposta"
        **B — Global Accelerator.** Gatilhos: **IP estático**, **TCP/UDP**, **failover entre
        Regiões**. O CloudFront é para cache HTTP.

??? question "8. Qual serviço traduz nomes de domínio em endereços IP e faz roteamento de tráfego?"
    A) Amazon VPC
    B) Amazon Route 53
    C) AWS Direct Connect
    D) Amazon CloudFront

    ??? success "Ver resposta"
        **B — Route 53**, o serviço de **DNS** da AWS (o nome vem da porta 53).

??? question "9. Qual política de roteamento do Route 53 envia o usuário para a Região com menor tempo de resposta?"
    A) Weighted
    B) Geolocation
    C) Latency
    D) Failover

    ??? success "Ver resposta"
        **C — Latency.** **Geolocation** roteia pelo **país**; **Weighted** divide por
        percentual (teste A/B); **Failover** é ativo/passivo (DR).

??? question "10. Qual política de roteamento do Route 53 é usada para recuperação de desastre em modelo ativo/passivo?"
    A) Simple
    B) Failover
    C) Multivalue
    D) Geoproximity

    ??? success "Ver resposta"
        **B — Failover**, que direciona para o recurso secundário quando o health check
        do primário falha.

??? question "11. Uma empresa precisa de conexão dedicada e privada entre seu data center e a AWS, com latência consistente. Qual serviço?"
    A) Site-to-Site VPN
    B) AWS Direct Connect
    C) AWS Client VPN
    D) VPC Peering

    ??? success "Ver resposta"
        **B — Direct Connect.** Gatilhos: **conexão física dedicada, latência consistente,
        grandes volumes, tráfego fora da internet pública**.

??? question "12. Uma empresa precisa conectar seu data center à AWS ainda esta semana, com baixo custo. Qual serviço?"
    A) AWS Direct Connect
    B) Site-to-Site VPN
    C) AWS Outposts
    D) Transit Gateway

    ??? success "Ver resposta"
        **B — Site-to-Site VPN.** O Direct Connect exige provisionamento **físico**, que
        leva **semanas ou meses**. A VPN sobe em horas.

??? question "13. Um funcionário em home office precisa acessar recursos privados da VPC de forma segura. Qual serviço?"
    A) Site-to-Site VPN
    B) AWS Client VPN
    C) Direct Connect
    D) Internet Gateway

    ??? success "Ver resposta"
        **B — Client VPN**, para **usuários individuais**.
        Site-to-Site conecta **redes inteiras**.

??? question "14. Qual é a principal limitação do VPC Peering?"
    A) Só funciona na mesma Região
    B) Não é transitivo
    C) Não suporta criptografia
    D) Só permite duas conexões por conta

    ??? success "Ver resposta"
        **B.** Se A↔B e B↔C existem, **A não fala com C**. Com muitas VPCs, a solução é o
        **Transit Gateway**.

??? question "15. Qual serviço funciona como hub central conectando dezenas de VPCs e o ambiente on-premises?"
    A) VPC Peering
    B) AWS Transit Gateway
    C) Internet Gateway
    D) AWS PrivateLink

    ??? success "Ver resposta"
        **B — Transit Gateway**, topologia em estrela que resolve a explosão de conexões
        do peering.

??? question "16. Uma instância em sub-rede privada precisa acessar o S3 sem passar pela internet. Qual recurso usar?"
    A) NAT Gateway
    B) VPC Gateway Endpoint
    C) Internet Gateway
    D) Elastic IP

    ??? success "Ver resposta"
        **B — Gateway Endpoint**, disponível para **S3 e DynamoDB** e **gratuito**.
        Para os demais serviços, use **Interface Endpoint (PrivateLink)**.

??? question "17. Qual recurso registra o tráfego de rede aceito e rejeitado em uma VPC?"
    A) AWS CloudTrail
    B) VPC Flow Logs
    C) Amazon CloudWatch Metrics
    D) AWS Config

    ??? success "Ver resposta"
        **B — VPC Flow Logs**, úteis para troubleshooting de conectividade e investigação
        de segurança.

??? question "18. Qual load balancer opera na camada 7 e permite roteamento baseado em host e path?"
    A) Network Load Balancer
    B) Application Load Balancer
    C) Gateway Load Balancer
    D) Classic Load Balancer

    ??? success "Ver resposta"
        **B — ALB.** Camada 7 (HTTP/HTTPS), ideal para microsserviços e containers.

??? question "19. Qual recurso do CloudFront garante que o bucket S3 de origem só possa ser acessado pela distribuição?"
    A) Signed URL
    B) Origin Access Control (OAC)
    C) Lambda@Edge
    D) Cache behavior

    ??? success "Ver resposta"
        **B — OAC.** Impede que alguém acesse o bucket diretamente, contornando o CloudFront.

??? question "20. Quais afirmações sobre CloudFront e Global Accelerator são corretas? (Escolha DUAS)"
    A) O CloudFront faz cache de conteúdo; o Global Accelerator não
    B) Ambos fazem cache de conteúdo estático
    C) O Global Accelerator fornece IPs estáticos Anycast
    D) O CloudFront suporta apenas UDP
    E) O Global Accelerator só funciona com S3

    ??? success "Ver resposta"
        **A e C.** CloudFront = **cache HTTP/HTTPS**.
        Global Accelerator = **roteamento otimizado TCP/UDP com IP estático**, sem cache.

---

➡️ Próximo bloco: **[Questões de Segurança](seguranca.md)**
