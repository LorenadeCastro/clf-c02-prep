# Questões · Dia 6 — Segurança e identidade

25 questões sobre responsabilidade compartilhada, IAM e políticas, WAF, Shield, criptografia e detecção.

---

??? question "1. Uma aplicação rodando em uma instância EC2 precisa ler objetos de um bucket S3. Qual é a prática recomendada?"
    A) Criar um usuário IAM e armazenar a access key no código
    B) Anexar uma IAM Role à instância EC2
    C) Tornar o bucket público
    D) Usar as credenciais da conta root

    ??? success "Ver resposta"
        **B.** **Roles** fornecem credenciais **temporárias e rotacionadas automaticamente**.
        Guardar access key em código é a prática errada clássica da prova.

??? question "2. Um usuário tem a política AdministratorAccess anexada, mas uma SCP na sua OU nega explicitamente a ação s3:DeleteBucket. O que acontece?"
    A) Ele consegue apagar, pois é administrador
    B) Ele não consegue apagar — o Deny explícito prevalece
    C) Depende da ordem das políticas
    D) A SCP é ignorada para administradores

    ??? success "Ver resposta"
        **B.** A regra de ouro do IAM: **um Deny explícito vence qualquer Allow**,
        inclusive `AdministratorAccess`. A permissão efetiva é a **interseção** das camadas.

??? question "3. Qual elemento de uma política IAM define a operação que está sendo permitida ou negada?"
    A) Effect
    B) Resource
    C) Action
    D) Principal

    ??? success "Ver resposta"
        **C — Action** (ex.: `s3:GetObject`). **Effect** é Allow/Deny, **Resource** é o ARN
        do alvo e **Principal** é quem recebe (só em políticas baseadas em recurso).

??? question "4. O que diferencia uma política baseada em recurso de uma política baseada em identidade?"
    A) A política baseada em recurso contém o elemento Principal
    B) A política baseada em recurso é escrita em YAML
    C) Políticas baseadas em identidade não têm Effect
    D) Não há diferença prática

    ??? success "Ver resposta"
        **A.** A política **baseada em recurso** (ex.: *bucket policy* do S3) precisa dizer
        **quem** (`Principal`) tem acesso. A baseada em identidade já está anexada a alguém.

??? question "5. Qual afirmação sobre Service Control Policies (SCP) é correta?"
    A) SCPs concedem permissões às contas
    B) SCPs definem o limite máximo de permissões, mas não concedem nada
    C) SCPs se aplicam também à conta de gerenciamento
    D) SCPs substituem as políticas IAM

    ??? success "Ver resposta"
        **B.** SCP é um **teto**. A permissão real ainda depende da política IAM da identidade.
        E ela **não se aplica à conta de gerenciamento** da organização.

??? question "6. Qual serviço protege aplicações web contra SQL injection e cross-site scripting?"
    A) AWS Shield
    B) AWS WAF
    C) Amazon GuardDuty
    D) AWS Network Firewall

    ??? success "Ver resposta"
        **B — AWS WAF.** Firewall de **camada 7** que inspeciona requisições HTTP/HTTPS.
        Shield protege contra **DDoS** (camadas 3/4).

??? question "7. A quais recursos o AWS WAF pode ser associado? (Escolha DUAS)"
    A) Network Load Balancer
    B) Amazon CloudFront
    C) Application Load Balancer
    D) Instância EC2 diretamente
    E) Volume EBS

    ??? success "Ver resposta"
        **B e C.** O WAF anexa em **CloudFront, ALB, API Gateway, AppSync e Cognito User Pool**.
        Não funciona em NLB (camada 4, não entende HTTP) nem diretamente em EC2.

??? question "8. Qual serviço fornece proteção contra DDoS gratuitamente e de forma automática para todos os clientes AWS?"
    A) AWS Shield Advanced
    B) AWS Shield Standard
    C) AWS WAF
    D) Amazon Inspector

    ??? success "Ver resposta"
        **B — Shield Standard**, incluído sem custo para todos.
        O **Advanced** é pago (~US$ 3.000/mês) e inclui a equipe **DRT** e proteção de custo.

??? question "9. Uma empresa precisa aplicar o mesmo conjunto de regras de WAF em 40 contas do AWS Organizations. Qual serviço facilita isso?"
    A) AWS Config
    B) AWS Firewall Manager
    C) AWS Control Tower
    D) IAM Identity Center

    ??? success "Ver resposta"
        **B — AWS Firewall Manager**, que gerencia centralmente regras de WAF, Shield e
        Network Firewall em múltiplas contas.

??? question "10. Qual serviço identifica vulnerabilidades conhecidas (CVEs) em instâncias EC2 e imagens de container?"
    A) Amazon GuardDuty
    B) Amazon Macie
    C) Amazon Inspector
    D) AWS Security Hub

    ??? success "Ver resposta"
        **C — Inspector.** O gatilho é **"vulnerabilidade"** ou **"CVE"**.
        GuardDuty detecta **ameaças em andamento**; Macie encontra **dados sensíveis**.

??? question "11. Qual serviço analisa CloudTrail, VPC Flow Logs e logs de DNS para detectar atividade maliciosa?"
    A) Amazon Inspector
    B) Amazon GuardDuty
    C) AWS Config
    D) Amazon Detective

    ??? success "Ver resposta"
        **B — GuardDuty.** Detecção **inteligente de ameaças** com base em logs, como
        mineração de criptomoeda ou comunicação com IPs maliciosos.

??? question "12. Uma empresa precisa descobrir se há CPFs e números de cartão armazenados nos seus buckets S3. Qual serviço usar?"
    A) Amazon Macie
    B) Amazon Inspector
    C) AWS Artifact
    D) AWS KMS

    ??? success "Ver resposta"
        **A — Macie.** Usa machine learning para descobrir e classificar
        **dados sensíveis (PII)** no S3.

??? question "13. Onde baixar relatórios de conformidade como SOC 2 e ISO 27001?"
    A) AWS Trusted Advisor
    B) AWS Artifact
    C) AWS Config
    D) AWS Security Hub

    ??? success "Ver resposta"
        **B — AWS Artifact**, o portal de **relatórios e acordos de conformidade** sob demanda.

??? question "14. Qual serviço deve ser usado quando a organização exige controle exclusivo do hardware criptográfico e conformidade FIPS 140-2 nível 3?"
    A) AWS KMS
    B) AWS CloudHSM
    C) AWS Secrets Manager
    D) AWS Certificate Manager

    ??? success "Ver resposta"
        **B — CloudHSM.** Módulo de hardware **dedicado** e de uso exclusivo, no qual
        **nem a AWS acessa** as chaves. KMS é multi-tenant.

??? question "15. Qual serviço armazena credenciais de banco de dados com rotação automática?"
    A) Systems Manager Parameter Store
    B) AWS Secrets Manager
    C) AWS KMS
    D) Amazon Cognito

    ??? success "Ver resposta"
        **B.** O gatilho é **"rotação automática"**. O Parameter Store é mais simples e
        barato, mas **não faz rotação nativa**.

??? question "16. Qual serviço fornece certificados SSL/TLS gratuitos com renovação automática para uso em ELB e CloudFront?"
    A) AWS KMS
    B) AWS Certificate Manager
    C) AWS Secrets Manager
    D) Amazon Route 53

    ??? success "Ver resposta"
        **B — ACM.** Gratuito para uso **dentro** de serviços AWS.
        Lembre-se: certificados públicos do ACM **não podem ser exportados**.

??? question "17. Qual a diferença entre Security Group e Network ACL? (Escolha DUAS)"
    A) Security Group é stateful; NACL é stateless
    B) Security Group opera na sub-rede; NACL na instância
    C) Security Group permite apenas regras Allow; NACL permite Allow e Deny
    D) NACL é stateful; Security Group é stateless
    E) Ambos são idênticos em funcionamento

    ??? success "Ver resposta"
        **A e C.** SG = **instância, stateful, só Allow**.
        NACL = **sub-rede, stateless, Allow e Deny**.

??? question "18. Uma empresa precisa bloquear um endereço IP específico que está atacando sua infraestrutura. Qual recurso usar?"
    A) Security Group
    B) Network ACL
    C) IAM Policy
    D) Launch Template

    ??? success "Ver resposta"
        **B — NACL.** Security Group **não possui regra de negação**.
        Se o ataque for HTTP, o **AWS WAF** também é uma resposta válida.

??? question "19. Qual serviço gerencia a identidade dos usuários finais de um aplicativo móvel, incluindo login social?"
    A) AWS IAM
    B) Amazon Cognito
    C) AWS Directory Service
    D) AWS STS

    ??? success "Ver resposta"
        **B — Cognito.** IAM é para quem **administra a AWS**; Cognito é para quem
        **usa o seu aplicativo**.

??? question "20. Quais tarefas exigem obrigatoriamente a conta root? (Escolha DUAS)"
    A) Criar um bucket S3
    B) Fechar a conta AWS
    C) Alterar o plano de suporte
    D) Lançar uma instância EC2
    E) Criar uma IAM Role

    ??? success "Ver resposta"
        **B e C.** Outras tarefas exclusivas do root: alterar o e-mail/nome da conta,
        restaurar permissões de usuário IAM e habilitar MFA delete no S3.

??? question "21. Qual serviço agrega e centraliza os achados de segurança do GuardDuty, Inspector e Macie em um painel único?"
    A) Amazon Detective
    B) AWS Security Hub
    C) AWS Config
    D) AWS CloudTrail

    ??? success "Ver resposta"
        **B — Security Hub.** Também verifica conformidade com padrões como CIS e PCI DSS.
        **Detective** serve para investigar a **causa raiz** depois que algo foi detectado.

??? question "22. No Modelo de Responsabilidade Compartilhada, quem é responsável pela criptografia dos dados do cliente?"
    A) Sempre a AWS
    B) Sempre o cliente
    C) A AWS em serviços gerenciados e o cliente em IaaS
    D) O provedor de internet

    ??? success "Ver resposta"
        **B.** A AWS **fornece as ferramentas** (KMS, criptografia no S3/EBS/RDS), mas
        **ativar e gerenciar** a criptografia dos dados é **sempre do cliente**.

??? question "23. Qual prática de segurança do IAM é recomendada pela AWS? (Escolha DUAS)"
    A) Compartilhar as credenciais root com a equipe de TI
    B) Habilitar MFA na conta root
    C) Conceder AdministratorAccess a todos os usuários por praticidade
    D) Aplicar o princípio do menor privilégio
    E) Armazenar access keys em repositórios Git

    ??? success "Ver resposta"
        **B e D.** MFA no root e menor privilégio são as duas recomendações mais cobradas.
        A, C e E são exatamente o que **não** se deve fazer.

??? question "24. Qual serviço permite login único (SSO) corporativo em várias contas AWS, integrando com Active Directory?"
    A) Amazon Cognito
    B) AWS IAM Identity Center
    C) AWS Secrets Manager
    D) AWS Organizations

    ??? success "Ver resposta"
        **B — IAM Identity Center** (antigo AWS SSO), que centraliza o acesso de
        funcionários a múltiplas contas e aplicações.

??? question "25. Uma questão menciona 'revisar a arquitetura contra os seis pilares'. A qual WAF ela se refere?"
    A) AWS WAF (Web Application Firewall)
    B) AWS Well-Architected Framework
    C) AWS Firewall Manager
    D) AWS Network Firewall

    ??? success "Ver resposta"
        **B — Well-Architected Framework.** A sigla WAF tem **dois sentidos** na prova.
        *"Pilares, revisão de arquitetura, boas práticas"* → framework.
        *"SQL injection, XSS, regra de bloqueio HTTP"* → firewall.

---

➡️ Próximo bloco: **[Questões de Governança e custos](governanca-custos.md)**
