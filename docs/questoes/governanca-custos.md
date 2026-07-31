# Questões · Dia 7 — Governança e custos

25 questões sobre CloudTrail, CloudWatch, Config, CloudFormation, Organizations, SCP e ferramentas de custo.

---

??? question "1. Qual serviço registra quem executou determinada chamada de API na conta AWS?"
    A) Amazon CloudWatch
    B) AWS CloudTrail
    C) AWS Config
    D) AWS Trusted Advisor

    ??? success "Ver resposta"
        **B — CloudTrail.** Responde **"quem fez o quê, quando e de onde"**. É a ferramenta
        de **auditoria**.

??? question "2. Qual serviço monitora métricas como uso de CPU e dispara alarmes?"
    A) AWS CloudTrail
    B) Amazon CloudWatch
    C) AWS Config
    D) AWS Artifact

    ??? success "Ver resposta"
        **B — CloudWatch.** A dupla mais cobrada da prova:
        **CloudTrail = quem fez** · **CloudWatch = como está**.

??? question "3. Por que o CloudWatch não exibe o uso de memória de uma instância EC2 por padrão?"
    A) Porque é um recurso pago à parte
    B) Porque memória é métrica do sistema operacional, que é responsabilidade do cliente
    C) Porque só funciona em instâncias Linux
    D) Porque é preciso habilitar o CloudTrail antes

    ??? success "Ver resposta"
        **B.** Memória e espaço em disco são métricas do SO. É preciso instalar o
        **CloudWatch Agent** para publicá-las como métricas customizadas.

??? question "4. Qual serviço avalia se os recursos estão em conformidade com regras de configuração definidas?"
    A) AWS Config
    B) AWS CloudTrail
    C) AWS Trusted Advisor
    D) Amazon Inspector

    ??? success "Ver resposta"
        **A — AWS Config.** Registra o **histórico de configuração** e avalia conformidade
        (ex.: "todo bucket S3 deve ter criptografia ativa").

??? question "5. Qual serviço provisiona infraestrutura AWS a partir de templates em YAML ou JSON?"
    A) AWS Elastic Beanstalk
    B) AWS CloudFormation
    C) AWS Systems Manager
    D) AWS OpsWorks

    ??? success "Ver resposta"
        **B — CloudFormation**, o serviço de **infraestrutura como código (IaC)** da AWS.
        O serviço é gratuito; paga-se apenas pelos recursos criados.

??? question "6. Qual é o principal benefício financeiro do faturamento consolidado do AWS Organizations?"
    A) Elimina o custo de transferência de dados
    B) Agrega o uso de todas as contas, permitindo alcançar descontos por volume
    C) Reduz o preço das instâncias em 50%
    D) Isenta a empresa de impostos

    ??? success "Ver resposta"
        **B.** O uso somado de todas as contas ajuda a atingir faixas de preço melhores e
        permite **compartilhar Reserved Instances e Savings Plans** entre as contas.

??? question "7. O que é uma Service Control Policy (SCP)?"
    A) Uma política que concede permissões diretamente aos usuários
    B) Uma política que define o limite máximo de permissões de uma conta ou OU
    C) Uma regra de firewall aplicada à VPC
    D) Um relatório de custos por conta

    ??? success "Ver resposta"
        **B.** SCP é um **teto de permissões**. Ela **não concede nada** — a permissão real
        continua dependendo da política IAM da identidade.

??? question "8. A qual conta uma SCP nunca se aplica?"
    A) Às contas de produção
    B) À conta de gerenciamento (management account) da organização
    C) A contas criadas pelo Account Factory
    D) A contas com Enterprise Support

    ??? success "Ver resposta"
        **B.** A **conta de gerenciamento nunca é restringida por SCP**. É por isso que a
        boa prática recomenda não hospedar cargas de trabalho nela.

??? question "9. Quais políticas podem ser aplicadas via AWS Organizations? (Escolha DUAS)"
    A) Service Control Policy (SCP)
    B) Security Group Policy
    C) Tag Policy
    D) Route Table Policy
    E) NACL Policy

    ??? success "Ver resposta"
        **A e C.** O Organizations suporta **SCP, Tag Policy, Backup Policy** e
        **AI Services Opt-out Policy**.

??? question "10. Qual serviço cria rapidamente um ambiente multi-conta seguro com guardrails e Account Factory?"
    A) AWS Organizations
    B) AWS Control Tower
    C) AWS Service Catalog
    D) AWS Config

    ??? success "Ver resposta"
        **B — Control Tower.** É a camada automatizada **em cima** do Organizations,
        com *landing zone* e melhores práticas prontas.

??? question "11. Qual ferramenta analisa o gasto dos últimos meses por serviço e por tag?"
    A) AWS Budgets
    B) AWS Cost Explorer
    C) AWS Pricing Calculator
    D) AWS Artifact

    ??? success "Ver resposta"
        **B — Cost Explorer.** Visualiza e analisa o **gasto passado** (até 12 meses) e
        projeta os próximos 12.

??? question "12. Um gestor quer receber um e-mail quando o gasto mensal ultrapassar US$ 5.000. Qual serviço usar?"
    A) AWS Cost Explorer
    B) AWS Budgets
    C) Amazon CloudWatch
    D) AWS Trusted Advisor

    ??? success "Ver resposta"
        **B — AWS Budgets.** O gatilho é **definir um limite e ser alertado**.

??? question "13. Quais são categorias de verificação do AWS Trusted Advisor? (Escolha DUAS)"
    A) Otimização de custos
    B) Sustentabilidade
    C) Limites de serviço
    D) Migração
    E) Governança

    ??? success "Ver resposta"
        **A e C.** As cinco categorias são: **custo, performance, segurança,
        tolerância a falhas e limites de serviço**.

??? question "14. Qual plano de suporte é necessário para ter acesso ao conjunto completo de verificações do Trusted Advisor?"
    A) Basic
    B) Developer
    C) Business
    D) Apenas Enterprise

    ??? success "Ver resposta"
        **C — Business.** Basic e Developer têm apenas as verificações **básicas**.
        Enterprise On-Ramp e Enterprise também têm o conjunto completo, mas o **mínimo** é o Business.

??? question "15. Para que servem as tags na AWS? (Escolha DUAS)"
    A) Aumentar a performance dos recursos
    B) Rastrear custos por projeto ou centro de custo
    C) Criptografar dados automaticamente
    D) Organizar e localizar recursos
    E) Substituir o uso de políticas IAM

    ??? success "Ver resposta"
        **B e D.** Tags são pares chave/valor usados para **organizar, rastrear custo,
        automatizar** e servir de condição em políticas IAM.

??? question "16. Qual serviço permite acessar uma instância EC2 sem abrir a porta 22 nem usar chave SSH?"
    A) AWS Systems Manager Session Manager
    B) AWS Client VPN
    C) Amazon Connect
    D) AWS Direct Connect

    ??? success "Ver resposta"
        **A — Session Manager**, componente do **Systems Manager**. Melhora a segurança ao
        eliminar portas abertas e chaves distribuídas.

??? question "17. Qual serviço notifica sobre eventos da AWS que afetam especificamente os recursos da sua conta?"
    A) Amazon CloudWatch
    B) AWS Health Dashboard
    C) AWS Config
    D) AWS Trusted Advisor

    ??? success "Ver resposta"
        **B — AWS Health Dashboard** (antigo Personal Health Dashboard).
        O CloudWatch monitora **métricas dos seus recursos**, não eventos da AWS.

??? question "18. Qual serviço oferece um catálogo de produtos aprovados pela TI que as equipes podem provisionar por conta própria?"
    A) AWS Marketplace
    B) AWS Service Catalog
    C) AWS Control Tower
    D) AWS CloudFormation

    ??? success "Ver resposta"
        **B — Service Catalog.** Padroniza e governa o autoatendimento interno.
        O **Marketplace** é a loja de software de terceiros.

??? question "19. Qual a diferença entre CloudTrail e AWS Config?"
    A) Não há diferença
    B) CloudTrail registra a ação executada; Config registra o estado da configuração
    C) CloudTrail é pago e Config é gratuito
    D) Config só funciona em uma Região

    ??? success "Ver resposta"
        **B.** CloudTrail = *"o usuário João desabilitou a criptografia às 14h"*.
        Config = *"este bucket está sem criptografia, logo não está conforme"*.

??? question "20. Qual serviço usa machine learning para detectar gastos fora do padrão habitual?"
    A) AWS Budgets
    B) AWS Cost Anomaly Detection
    C) AWS Compute Optimizer
    D) AWS Cost Explorer

    ??? success "Ver resposta"
        **B — Cost Anomaly Detection**, que identifica picos inesperados de gasto.

??? question "21. Qual ferramenta recomenda o redimensionamento (rightsizing) de instâncias subutilizadas?"
    A) AWS Compute Optimizer
    B) AWS Config
    C) AWS Artifact
    D) Amazon Inspector

    ??? success "Ver resposta"
        **A — Compute Optimizer**, que analisa métricas e sugere o tipo de instância ideal.
        O Trusted Advisor também aponta recursos ociosos na categoria de custo.

??? question "22. O que é uma Stack no AWS CloudFormation?"
    A) O arquivo de template em YAML
    B) O conjunto de recursos criados e gerenciados como uma unidade a partir de um template
    C) Um tipo de instância EC2
    D) Uma política de segurança

    ??? success "Ver resposta"
        **B.** **Template** = o arquivo. **Stack** = os recursos provisionados a partir dele,
        gerenciados juntos (criar, atualizar e excluir como uma unidade).

??? question "23. Qual relatório oferece o maior nível de detalhe sobre uso e custo, entregue em um bucket S3?"
    A) Billing Dashboard
    B) AWS Cost and Usage Report (CUR)
    C) AWS Budgets
    D) Trusted Advisor

    ??? success "Ver resposta"
        **B — CUR**, o relatório mais granular disponível (por hora e por recurso).

??? question "24. Uma empresa quer impedir que qualquer conta da organização desabilite o CloudTrail. Qual recurso usar?"
    A) IAM Policy em cada usuário
    B) Service Control Policy no Organizations
    C) Security Group
    D) AWS Config Rule

    ??? success "Ver resposta"
        **B — SCP.** É o mecanismo correto para impor um **limite inegociável** em toda a
        organização, independentemente das permissões IAM locais de cada conta.

??? question "25. Qual a diferença entre AWS Organizations e AWS Control Tower?"
    A) São o mesmo serviço com nomes diferentes
    B) Organizations é a base (contas, OUs, SCPs); Control Tower automatiza uma landing zone sobre ela
    C) Control Tower substitui o Organizations
    D) Organizations é pago e Control Tower é gratuito

    ??? success "Ver resposta"
        **B.** O gatilho *"configurar rapidamente um ambiente multi-conta seguro seguindo
        melhores práticas"* aponta para o **Control Tower**.

---

➡️ Próximo bloco: **[Questões de Suporte, IA e diversos](suporte-ia.md)**
