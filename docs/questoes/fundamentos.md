# Questões · Dia 1 — Fundamentos

20 questões sobre conceitos de nuvem, infraestrutura global, responsabilidade compartilhada, Well-Architected, CAF e modelos de preço.

---

??? question "1. Uma empresa quer trocar grandes investimentos iniciais em servidores por pagamento conforme o uso. Qual benefício da nuvem descreve isso?"
    A) Elasticidade
    B) Troca de despesa de capital (CapEx) por despesa operacional (OpEx)
    C) Alta disponibilidade
    D) Agilidade

    ??? success "Ver resposta"
        **B.** O benefício clássico da nuvem é deixar de comprar hardware antecipadamente (CapEx)
        e passar a pagar pelo consumo (OpEx). Elasticidade é ajustar capacidade; agilidade é
        velocidade de inovação.

??? question "2. Qual afirmação descreve corretamente uma Zona de Disponibilidade (AZ)?"
    A) Um data center único em cada Região
    B) Um ponto de presença usado pelo CloudFront
    C) Um ou mais data centers isolados com energia e rede independentes dentro de uma Região
    D) Uma cópia da Região em outro continente

    ??? success "Ver resposta"
        **C.** Uma AZ é composta por um ou mais data centers com infraestrutura independente.
        A alternativa B descreve uma **Edge Location**.

??? question "3. Quem é responsável por aplicar patches no sistema operacional de uma instância EC2?"
    A) A AWS
    B) O cliente
    C) Responsabilidade compartilhada igualmente
    D) O fornecedor do sistema operacional

    ??? success "Ver resposta"
        **B.** No EC2 (IaaS), o SO é do cliente. Em serviços gerenciados como **RDS, Lambda e
        Fargate**, o patch do SO é da **AWS**. Essa distinção é a pegadinha mais frequente da prova.

??? question "4. Uma aplicação precisa suportar picos de acesso na Black Friday e reduzir capacidade depois. Qual característica da nuvem atende a isso?"
    A) Durabilidade
    B) Elasticidade
    C) Conformidade
    D) Baixo acoplamento

    ??? success "Ver resposta"
        **B.** Elasticidade é a capacidade de aumentar **e diminuir** recursos automaticamente
        conforme a demanda.

??? question "5. Quais são responsabilidades do cliente no Modelo de Responsabilidade Compartilhada? (Escolha DUAS)"
    A) Segurança física dos data centers
    B) Configuração de Security Groups
    C) Manutenção do hardware de rede
    D) Gerenciamento de usuários e permissões no IAM
    E) Manutenção do hipervisor

    ??? success "Ver resposta"
        **B e D.** Tudo que envolve **dados, acesso e configuração** é do cliente.
        A, C e E são responsabilidades da AWS (segurança **da** nuvem).

??? question "6. Qual pilar do Well-Architected Framework trata de recuperação de falhas e Multi-AZ?"
    A) Eficiência de performance
    B) Excelência operacional
    C) Confiabilidade
    D) Otimização de custos

    ??? success "Ver resposta"
        **C.** Confiabilidade (*Reliability*) cobre recuperação de falhas, backup, failover e
        capacidade de escalar corretamente.

??? question "7. Qual pilar foi adicionado ao Well-Architected Framework mais recentemente e trata de impacto ambiental?"
    A) Segurança
    B) Sustentabilidade
    C) Confiabilidade
    D) Excelência operacional

    ??? success "Ver resposta"
        **B.** Sustentabilidade é o **6º pilar**, adicionado em 2021, e cai na CLF-C02.
        Materiais antigos ainda falam em 5 pilares.

??? question "8. Uma empresa tem uma carga de trabalho que roda 24 horas por dia, 7 dias por semana, de forma previsível, por pelo menos 3 anos. Qual modelo de compra oferece o melhor custo?"
    A) On-Demand
    B) Spot Instances
    C) Savings Plans ou Reserved Instances
    D) Dedicated Host

    ??? success "Ver resposta"
        **C.** Compromisso de 1 ou 3 anos em troca de desconto significativo.
        O gatilho é **"previsível" + "longo prazo"**.

??? question "9. Qual modelo de compra é mais adequado para um processamento em lote que pode ser interrompido e reiniciado?"
    A) On-Demand
    B) Reserved Instances
    C) Spot Instances
    D) Dedicated Instance

    ??? success "Ver resposta"
        **C.** Spot usa capacidade ociosa da AWS com desconto de até ~90%, mas pode ser
        interrompido com aviso de 2 minutos. O gatilho é **"tolerante a interrupção"**.

??? question "10. O que caracteriza uma implantação em nuvem híbrida?"
    A) Usar duas Regiões da AWS
    B) Usar dois provedores de nuvem diferentes
    C) Combinar infraestrutura local (on-premises) com recursos na nuvem
    D) Usar apenas serviços serverless

    ??? success "Ver resposta"
        **C.** Híbrida = on-premises **+** nuvem. Usar dois provedores é *multicloud*;
        duas Regiões continua sendo nuvem pública.

??? question "11. Quais fatores devem ser considerados ao escolher uma Região da AWS? (Escolha DUAS)"
    A) A cor do data center
    B) Latência para os usuários finais
    C) Conformidade e soberania de dados
    D) O número de funcionários da empresa
    E) A versão do sistema operacional usada

    ??? success "Ver resposta"
        **B e C.** Os quatro critérios oficiais são: **latência, custo, conformidade/soberania
        de dados e disponibilidade do serviço** naquela Região.

??? question "12. Qual estratégia de migração dos '6 R's' consiste em mover a aplicação para a nuvem sem alterações, também chamada de lift-and-shift?"
    A) Replatform
    B) Refactor
    C) Rehost
    D) Retire

    ??? success "Ver resposta"
        **C — Rehost.** É o *lift-and-shift* puro.
        *Replatform* faz pequenos ajustes ("lift-tinker-and-shift"), *Refactor* reescreve
        a aplicação, *Retire* descarta o que não é mais necessário.

??? question "13. Qual serviço permite estimar o custo de uma arquitetura antes de implantá-la na AWS?"
    A) AWS Cost Explorer
    B) AWS Budgets
    C) AWS Pricing Calculator
    D) AWS Trusted Advisor

    ??? success "Ver resposta"
        **C.** O Pricing Calculator serve para **estimar antes**. Cost Explorer analisa o
        gasto **passado**; Budgets **alerta** sobre limites.

??? question "14. Quais são os três tipos de oferta do AWS Free Tier? (Escolha TRÊS)"
    A) Gratuito por 12 meses
    B) Gratuito para sempre (always free)
    C) Gratuito para empresas com menos de 50 funcionários
    D) Testes de curta duração (trials)
    E) Gratuito para instituições de ensino

    ??? success "Ver resposta"
        **A, B e D.** Os três tipos são: **12 meses gratuitos**, **sempre gratuito**
        (ex.: 1 milhão de invocações de Lambda por mês) e **trials** de curta duração.

??? question "15. Uma startup quer lançar um produto rapidamente sem esperar a compra e a instalação de servidores. Qual vantagem da nuvem isso representa?"
    A) Economia de escala
    B) Agilidade / velocidade
    C) Alcance global em minutos
    D) Elasticidade

    ??? success "Ver resposta"
        **B.** Agilidade é reduzir o tempo entre a ideia e a entrega, eliminando o ciclo de
        aquisição de hardware.

??? question "16. O que significa escalabilidade horizontal?"
    A) Aumentar CPU e memória da instância existente
    B) Adicionar mais instâncias ao conjunto
    C) Migrar para uma Região maior
    D) Aumentar o tamanho do volume EBS

    ??? success "Ver resposta"
        **B.** Horizontal (*scale out*) = **mais** instâncias. Vertical (*scale up*) =
        instância **maior**. A alternativa A descreve a vertical.

??? question "17. Qual modelo de serviço em nuvem entrega uma aplicação pronta para o usuário final, sem que ele gerencie infraestrutura ou plataforma?"
    A) IaaS
    B) PaaS
    C) SaaS
    D) FaaS

    ??? success "Ver resposta"
        **C — SaaS.** Exemplos: Amazon WorkMail, Amazon Chime, Salesforce.
        EC2 é IaaS; Elastic Beanstalk é PaaS.

??? question "18. O AWS Cloud Adoption Framework (CAF) organiza a transformação em quantas perspectivas?"
    A) 3
    B) 5
    C) 6
    D) 10

    ??? success "Ver resposta"
        **C — 6 perspectivas:** Negócio, Pessoas, Governança, Plataforma, Segurança e Operações.
        As três primeiras são de **negócio**; as três últimas, **técnicas**.

??? question "19. Qual é a principal vantagem econômica da AWS relacionada ao volume agregado de milhares de clientes?"
    A) Elasticidade
    B) Economias de escala massivas
    C) Alta disponibilidade
    D) Segurança compartilhada

    ??? success "Ver resposta"
        **B.** Como a AWS compra em enorme escala, consegue custos menores e repassa em
        forma de redução de preço aos clientes.

??? question "20. Uma empresa precisa executar cargas de trabalho na AWS, mas com hardware fisicamente isolado por exigência regulatória de licenciamento. Qual opção atende?"
    A) Spot Instances
    B) Reserved Instances
    C) Dedicated Hosts
    D) Savings Plans

    ??? success "Ver resposta"
        **C.** Dedicated Hosts entregam um **servidor físico dedicado**, permitindo
        licenciamento **BYOL** (por soquete/core) e atendendo exigências de isolamento.

---

➡️ Próximo bloco: **[Questões de Computação](computacao.md)**
