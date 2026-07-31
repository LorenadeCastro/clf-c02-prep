# Questões · Dia 2 — Computação e containers

20 questões sobre EC2, AMI, Auto Scaling, ELB, Lambda, Batch e containers.

---

??? question "1. O que é uma AMI (Amazon Machine Image)?"
    A) Um backup de um volume EBS
    B) Um modelo com sistema operacional e software usado para iniciar instâncias EC2
    C) O tipo de instância que define CPU e memória
    D) Uma política de escalonamento automático

    ??? success "Ver resposta"
        **B.** A AMI é o template de inicialização. A alternativa A descreve um **snapshot**
        e a C descreve o **tipo de instância**.

??? question "2. Uma empresa quer que novas instâncias subam já com o software instalado, reduzindo o tempo de inicialização durante picos. Qual a melhor abordagem?"
    A) Aumentar o tipo da instância
    B) Criar uma AMI customizada com o software pré-instalado
    C) Usar Spot Instances
    D) Habilitar o CloudWatch Agent

    ??? success "Ver resposta"
        **B.** A *golden image* elimina a instalação a cada boot. É o caso de uso clássico
        da AMI customizada, usada em conjunto com Launch Template e Auto Scaling.

??? question "3. Uma AMI criada na Região de São Paulo precisa ser usada na Região da Irlanda. O que é necessário?"
    A) Nada, AMIs são globais
    B) Copiar a AMI para a Região de destino
    C) Recriar a instância do zero
    D) Habilitar o Global Accelerator

    ??? success "Ver resposta"
        **B.** **AMIs são regionais.** É preciso copiá-las explicitamente para outra Região.

??? question "4. Uma instância EC2 está parada (stopped). O que continua sendo cobrado?"
    A) Nada
    B) Apenas o endereço IP público
    C) Os volumes EBS anexados
    D) O tempo de CPU

    ??? success "Ver resposta"
        **C.** Instância parada não gera custo de computação, mas o **EBS continua sendo
        cobrado**. Para zerar, é preciso terminar a instância e remover o volume.

??? question "5. Qual serviço executa código sem provisionar nem gerenciar servidores, cobrando por requisição e tempo de execução?"
    A) Amazon EC2
    B) AWS Lambda
    C) AWS Batch
    D) Amazon Lightsail

    ??? success "Ver resposta"
        **B — AWS Lambda.** O gatilho é *"sem servidor"* + *"paga só pelo que executa"*.

??? question "6. Um job de processamento científico leva 4 horas para rodar. Qual serviço é adequado?"
    A) AWS Lambda
    B) AWS Batch
    C) Amazon API Gateway
    D) Amazon SQS

    ??? success "Ver resposta"
        **B.** O **Lambda tem limite de 15 minutos**. Para jobs longos e intensivos em
        CPU/memória, a resposta é **AWS Batch**.

??? question "7. Qual componente distribui o tráfego de entrada entre múltiplas instâncias EC2 em várias AZs?"
    A) Auto Scaling Group
    B) Elastic Load Balancer
    C) Route 53
    D) Launch Template

    ??? success "Ver resposta"
        **B.** O **ELB distribui** tráfego; o **ASG ajusta a quantidade** de instâncias.
        Os dois trabalham juntos, mas fazem coisas diferentes.

??? question "8. Uma aplicação precisa de roteamento baseado no caminho da URL (/api e /web). Qual load balancer usar?"
    A) Network Load Balancer
    B) Classic Load Balancer
    C) Application Load Balancer
    D) Gateway Load Balancer

    ??? success "Ver resposta"
        **C — ALB.** Opera na **camada 7** e entende HTTP, permitindo roteamento por
        **path e host**. O NLB é camada 4 e não enxerga a URL.

??? question "9. Uma aplicação de jogos precisa de altíssima performance em TCP/UDP e um IP estático. Qual load balancer?"
    A) ALB
    B) NLB
    C) CLB
    D) Nenhum, use Route 53

    ??? success "Ver resposta"
        **B — NLB.** Camada 4, milhões de requisições por segundo, latência ultrabaixa e
        **IP estático por AZ**.

??? question "10. O que o Auto Scaling Group faz quando um health check identifica uma instância não saudável?"
    A) Envia um e-mail ao administrador e para
    B) Encerra a instância e cria uma nova para substituí-la
    C) Reinicia o load balancer
    D) Aumenta o tipo da instância

    ??? success "Ver resposta"
        **B.** O ASG **substitui automaticamente** instâncias não saudáveis — é isso que
        garante alta disponibilidade.

??? question "11. Qual serviço orquestra containers usando Kubernetes gerenciado pela AWS?"
    A) Amazon ECS
    B) Amazon ECR
    C) Amazon EKS
    D) AWS Fargate

    ??? success "Ver resposta"
        **C — EKS.** O gatilho é a palavra **Kubernetes**. ECS é o orquestrador próprio da
        AWS; ECR é o registro de imagens; Fargate é o modo serverless de execução.

??? question "12. Onde as imagens de container são armazenadas na AWS?"
    A) Amazon S3
    B) Amazon ECR
    C) Amazon EFS
    D) AWS Fargate

    ??? success "Ver resposta"
        **B — Amazon ECR** (Elastic Container Registry), o registro de imagens Docker da AWS.

??? question "13. Uma equipe quer rodar containers sem gerenciar nenhuma instância EC2 subjacente. Qual opção usar?"
    A) ECS com EC2
    B) EKS com nós autogerenciados
    C) AWS Fargate
    D) Amazon Lightsail

    ??? success "Ver resposta"
        **C — Fargate.** É o modo **serverless** de computação para containers, disponível
        tanto para **ECS** quanto para **EKS**.

??? question "14. Um desenvolvedor quer publicar uma aplicação web enviando apenas o código, deixando a AWS provisionar EC2, ELB e Auto Scaling. Qual serviço?"
    A) AWS CloudFormation
    B) AWS Elastic Beanstalk
    C) Amazon EC2
    D) AWS Lambda

    ??? success "Ver resposta"
        **B — Elastic Beanstalk.** É o **PaaS** da AWS: você entrega o código, ele monta o
        ambiente. O CloudFormation provisiona infraestrutura a partir de um template, não
        uma aplicação.

??? question "15. Uma pequena empresa quer um servidor web com preço mensal fixo e previsível, com o mínimo de configuração. Qual serviço?"
    A) Amazon EC2
    B) Amazon Lightsail
    C) AWS Fargate
    D) AWS Outposts

    ??? success "Ver resposta"
        **B — Lightsail.** Servidores pré-configurados com **preço mensal previsível**.
        Os gatilhos são *"simples"* e *"preço fixo"*.

??? question "16. O que é armazenado no user data de uma instância EC2?"
    A) A chave privada de acesso
    B) Um script executado na primeira inicialização
    C) Os dados da aplicação
    D) As regras do Security Group

    ??? success "Ver resposta"
        **B.** O *user data* é o script de **bootstrap**, executado no primeiro boot.

??? question "17. Quais afirmações sobre AWS Lambda são verdadeiras? (Escolha DUAS)"
    A) Cobra por requisição e tempo de execução
    B) Exige que você escolha o tipo de instância
    C) Tem tempo máximo de execução de 15 minutos
    D) Requer manutenção do sistema operacional pelo cliente
    E) Só funciona com Python

    ??? success "Ver resposta"
        **A e C.** Lambda é serverless (sem escolha de instância nem manutenção de SO) e
        suporta várias linguagens (Python, Node.js, Java, Go, .NET, Ruby).

??? question "18. Qual família de instâncias EC2 é otimizada para cargas que exigem muita memória, como bancos de dados em memória?"
    A) Família C
    B) Família T
    C) Família R
    D) Família P

    ??? success "Ver resposta"
        **C — Família R** (e X). **C** = computação/CPU; **T/M** = uso geral;
        **P/G** = GPU e aceleradores.

??? question "19. Qual serviço permite rodar infraestrutura da AWS dentro do próprio data center do cliente?"
    A) AWS Local Zones
    B) AWS Outposts
    C) AWS Wavelength
    D) Amazon Lightsail

    ??? success "Ver resposta"
        **B — AWS Outposts.** Racks da AWS instalados **no local do cliente**.
        *Local Zones* aproximam a AWS de grandes centros urbanos; *Wavelength* fica em
        redes 5G de operadoras.

??? question "20. Qual a diferença entre AMI e Launch Template?"
    A) São a mesma coisa com nomes diferentes
    B) A AMI define o conteúdo do disco; o Launch Template define como a instância é criada
    C) A AMI é regional; o Launch Template é global
    D) O Launch Template substitui a necessidade de AMI

    ??? success "Ver resposta"
        **B.** A **AMI** é o que está **dentro do disco** (SO + software). O
        **Launch Template** é a receita de criação (tipo, rede, security group, chave —
        e **qual AMI** usar).

---

➡️ Próximo bloco: **[Questões de Armazenamento](armazenamento.md)**
