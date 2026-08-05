# Dia 1 · Fundamentos, infraestrutura global e economia da nuvem

> Domínio 1 (24% da prova) + parte do Domínio 4. É o bloco mais conceitual e o que mais
> recompensa decorar frases.

## Palavras-chave gatilho

`elasticidade` · `agilidade` · `CapEx → OpEx` · `pay-as-you-go` · `economia de escala`
`Região` · `Zona de Disponibilidade (AZ)` · `Edge Location` · `alta disponibilidade`
`responsabilidade compartilhada` · `Well-Architected` · `CAF` · `6 R's`
`On-Demand` · `Spot` · `Savings Plans` · `Reserved`

---

## 1. As 6 vantagens da computação em nuvem

A AWS lista seis benefícios — a prova cobra pelo **nome** e pelo **conceito**:

1. **Trocar despesa de capital por despesa variável** (CapEx → OpEx). Você não compra servidor, paga pelo uso.
2. **Beneficiar-se de economias de escala massivas.** Como a AWS agrega o consumo de milhares de clientes, o preço por unidade cai.
3. **Parar de adivinhar a capacidade.** Nada de superdimensionar "por garantia".
4. **Aumentar a velocidade e a agilidade.** Recursos disponíveis em minutos, não semanas.
5. **Parar de gastar dinheiro com data centers.** Foco no negócio, não em rack e ar-condicionado.
6. **Ser global em minutos.** Implantar em várias Regiões com poucos cliques.

!!! frase "Frase de prova"
    *"A computação em nuvem é a entrega sob demanda de recursos de TI pela internet
    com definição de preço de pagamento conforme o uso."*

### Elasticidade x Escalabilidade x Agilidade

| Conceito | Significado | Como aparece |
|---|---|---|
| **Elasticidade** | recursos aumentam **e diminuem** automaticamente com a demanda | *"o site tem picos na Black Friday e fica ocioso à noite"* |
| **Escalabilidade** | capacidade de crescer para atender demanda maior | *"a empresa espera dobrar de tamanho"* |
| **Agilidade** | velocidade de experimentar e lançar | *"reduzir o tempo de lançamento de novos produtos"* |
| **Alta disponibilidade** | continuar funcionando apesar de falhas | *"tolerar a queda de um data center"* |
| **Tolerância a falhas** | operar sem interrupção mesmo com componente falho | redundância |
| **Recuperação de desastres (DR)** | voltar a operar após evento grave | RTO / RPO |

!!! pegadinha "Elasticidade ≠ Escalabilidade"
    Elasticidade **sobe e desce**. Escalabilidade só fala em **suportar crescimento**.
    Se a questão enfatiza *"reduzir custo em períodos de baixa demanda"*, a resposta é **elasticidade**.

### Escalabilidade horizontal x vertical

- **Horizontal (scale out/in)** — adicionar **mais instâncias**. É o padrão na nuvem, feito pelo **Auto Scaling**.
- **Vertical (scale up/down)** — aumentar o **tamanho** da instância (mais CPU/RAM). Tem limite físico e geralmente exige reinício.

---

## 2. Modelos de implantação e de serviço

### Modelos de implantação

| Modelo | Descrição | Palavra-chave |
|---|---|---|
| **Nuvem (cloud-native)** | tudo na nuvem | *"aplicação 100% na AWS"* |
| **Híbrido** | parte na nuvem, parte no data center | *"Direct Connect"*, *"Storage Gateway"*, *"Outposts"* |
| **On-premises / nuvem privada** | tudo local, com virtualização | *"regulamentação exige dados no país/no prédio"* |

### Modelos de serviço

| Modelo | Você gerencia | Exemplos AWS |
|---|---|---|
| **IaaS** — Infraestrutura como Serviço | SO, runtime, aplicação, dados | **EC2**, EBS, VPC |
| **PaaS** — Plataforma como Serviço | aplicação e dados | **Elastic Beanstalk**, RDS, Lambda |
| **SaaS** — Software como Serviço | só os dados/configuração | **Amazon Connect**, WorkSpaces, Chime, Marketplace |

!!! pegadinha "IaaS x PaaS"
    **EC2 = IaaS** (você é responsável pelo SO). **Elastic Beanstalk = PaaS**
    (você entrega o código, a AWS provisiona a infra). É a comparação mais cobrada dessa seção.

---

## 3. Infraestrutura global da AWS

```
Região (ex: sa-east-1 — São Paulo)
 ├── Zona de Disponibilidade a  ──┐
 ├── Zona de Disponibilidade b    │  1 ou mais data centers cada
 └── Zona de Disponibilidade c  ──┘
                    ↑
        Edge Locations / Pontos de Presença (centenas, espalhados no mundo)
```

- **Região** — área geográfica independente, com **no mínimo 3 AZs** (nas Regiões modernas). Regiões são isoladas entre si: o dado só sai de uma Região se você mandar.
- **Zona de Disponibilidade (AZ)** — um ou mais data centers com energia, refrigeração e rede independentes, ligados por fibra de baixa latência. **Multi-AZ = alta disponibilidade.**
- **Edge Location / Ponto de Presença** — usados por **CloudFront**, **Route 53**, **Global Accelerator** e **AWS WAF/Shield**. Servem cache e DNS, **não rodam sua aplicação**.
- **Regional Edge Cache** — camada intermediária de cache do CloudFront.

### Como escolher uma Região (cai muito)

1. **Conformidade / soberania de dados** — a lei exige o dado no país? (LGPD, GDPR)
2. **Latência / proximidade dos usuários**
3. **Custo** — o preço varia por Região
4. **Disponibilidade do serviço** — nem todo serviço existe em toda Região

!!! pegadinha "Multi-AZ ≠ Multi-Região"
    **Multi-AZ** protege contra falha de **um data center** (alta disponibilidade).
    **Multi-Região** protege contra falha **regional** e reduz latência global (DR e alcance).

### Infraestrutura estendida (temas que também caem)

| Serviço | Para quê |
|---|---|
| **AWS Outposts** | racks físicos da AWS **dentro do seu data center** — nuvem híbrida verdadeira |
| **AWS Local Zones** | extensão da Região perto de grandes cidades, para latência de milissegundos de um dígito |
| **AWS Wavelength** | infraestrutura AWS dentro da rede **5G** das operadoras |
| **AWS Snow Family** | edge computing e transferência de dados fora de conexão (ver Dia 3) |

---

## 4. Modelo de Responsabilidade Compartilhada

!!! frase "Frase de prova"
    *"A AWS é responsável pela segurança **DA** nuvem. O cliente é responsável pela
    segurança **NA** nuvem."*

| AWS (segurança **da** nuvem) | Cliente (segurança **na** nuvem) |
|---|---|
| Data centers, energia, segurança física | Dados do cliente |
| Hardware, rede global, hipervisor | Gerenciamento de identidade e acesso (**IAM**) |
| Software dos serviços gerenciados | Configuração de **Security Groups** e NACLs |
| Patch do **RDS, Lambda, Fargate, DynamoDB** | Patch do **SO em instâncias EC2** |
| Descarte seguro de mídia | Criptografia dos dados (escolher usar/configurar) |
| Conformidade da infraestrutura | Classificação dos dados e conformidade da aplicação |

**Responsabilidade compartilhada de verdade:** gerenciamento de patches, configuração,
treinamento e conscientização — a divisão depende do serviço.

!!! pegadinha "A regra que resolve 90% das questões"
    Quanto **mais gerenciado** o serviço, **menos** o cliente é responsável.

    - **EC2 (IaaS)** → cliente cuida de SO, patch, firewall, aplicação
    - **RDS (PaaS)** → AWS cuida de SO e patch do banco; cliente cuida de usuários, dados e SG
    - **Lambda / S3 (serverless)** → cliente cuida basicamente de **dados e permissões**

    Um exemplo clássico: *"quem aplica patch de segurança no sistema operacional?"* →
    **cliente no EC2, AWS no RDS**.

---

## 5. AWS Well-Architected Framework

Seis pilares. Decore os nomes — a prova pergunta *"qual pilar…"*:

| Pilar | Do que trata | Palavra-chave |
|---|---|---|
| **Excelência operacional** | executar, monitorar e melhorar processos | automação, IaC, runbooks |
| **Segurança** | proteger dados, sistemas e ativos | IAM, criptografia, rastreabilidade |
| **Confiabilidade** | se recuperar de falhas, escalar corretamente | Multi-AZ, backup, DR |
| **Eficiência de performance** | usar os recursos certos e evoluir | *right-sizing*, serverless |
| **Otimização de custos** | não gastar mais do que o necessário | Savings Plans, desligar ocioso |
| **Sustentabilidade** | reduzir impacto ambiental | menor consumo, região com energia limpa |

- **AWS Well-Architected Tool** — ferramenta gratuita no console que faz o *review* da sua arquitetura contra os pilares.
- **Princípios de design da nuvem:** parar de adivinhar capacidade, testar em escala real, automatizar, permitir mudanças evolutivas, orientar decisões por dados, *game days*.

!!! tip "Mnemônico da turma: \"O SR PC S\""
    **O**perational Excellence · **S**ecurity · **R**eliability ·
    **P**erformance Efficiency · **C**ost Optimization · **S**ustainability

!!! pegadinha "Pilar do WAF x benefício da nuvem — confusão comum"
    Um relato da turma trouxe a questão *"empresa precisa implantar aplicativos rapidamente"*
    com a resposta **Agilidade** — mas **Agilidade não é um pilar** do Well-Architected.
    É uma **vantagem da computação em nuvem** (seção 1 desta página).

    Preste atenção ao verbo do enunciado:

    | Se a pergunta é… | Responda com |
    |---|---|
    | *"qual **pilar** do Well-Architected"* | um dos 6: Operacional, Segurança, Confiabilidade, Performance, Custos, Sustentabilidade |
    | *"qual **benefício/vantagem** da nuvem"* | agilidade, elasticidade, alcance global, economia de escala, CapEx→OpEx |

!!! pegadinha "Sustentabilidade é o 6º pilar"
    Foi adicionado em 2021 e **cai na CLF-C02**. Materiais antigos falam em 5 pilares.

!!! warning "Atenção à sigla WAF"
    **WAF** aparece na prova com **dois sentidos completamente diferentes**:

    - **Well-Architected Framework** → os **6 pilares** desta seção (arquitetura e boas práticas).
    - **AWS WAF** = **W**eb **A**pplication **F**irewall → o serviço que bloqueia
      **SQL injection e XSS** (Dia 6).

    Gatilho: se a questão fala de **pilar, revisão de arquitetura ou boa prática** → framework.
    Se fala de **ataque, requisição HTTP ou regra de bloqueio** → firewall.

### Como a prova pergunta sobre os pilares

| Se o enunciado cita… | O pilar é |
|---|---|
| automatizar implantação, IaC, responder a incidentes, runbook | **Excelência operacional** |
| IAM, MFA, criptografia, menor privilégio, rastreabilidade | **Segurança** |
| Multi-AZ, backup, failover, recuperação de desastre, tolerância a falhas | **Confiabilidade** |
| escolher o tipo certo de instância, serverless, experimentar, *right-sizing* | **Eficiência de performance** |
| desligar recurso ocioso, Savings Plans, medir e atribuir gasto | **Otimização de custos** |
| reduzir consumo de energia, minimizar recursos provisionados, impacto ambiental | **Sustentabilidade** |

---

## 6. AWS Cloud Adoption Framework (CAF)

!!! danger "Prioridade máxima"
    O CAF apareceu em **quase todos os relatos** da turma — um colega contou **~3 questões**
    só disso. Junto com o Well-Architected, é o assunto conceitual com maior retorno de estudo.
    Veja os [relatos completos](relatos-da-prova.md).

O CAF organiza a jornada de migração em **6 perspectivas**:

| Perspectiva (PT / EN) | Foco | Quem toca |
|---|---|---|
| **Negócios** / *Business* | resultado, ROI, caso de negócio | executivos |
| **Pessoas** / *People* | cultura, capacitação, papéis | RH, liderança |
| **Governança** / *Governance* | gestão de portfólio, risco, custo, orçamento de TI | gestão |
| **Plataforma** / *Platform* | arquitetura, infraestrutura, CI/CD | engenharia |
| **Segurança** / *Security* | conformidade, controle de acesso, CID | segurança |
| **Operações** / *Operations* | monitoramento, continuidade, suporte | operações |

**Negócios, Pessoas e Governança** = perspectivas **de negócio**.
**Plataforma, Segurança e Operações** = perspectivas **técnicas**.

!!! tip "A prova pode usar os nomes em inglês"
    Mesmo em português, algumas questões trazem os termos originais. Saiba reconhecer
    *Business, People, Governance, Platform, Security, Operations*.

### As 6 (ou 7) estratégias de migração — os "6 R's"

| Estratégia | O que é |
|---|---|
| **Rehost** (*lift-and-shift*) | mover como está, sem mudar nada. Mais rápido |
| **Replatform** (*lift-tinker-and-shift*) | mover com pequenas otimizações (ex: banco → RDS) |
| **Repurchase** | trocar por um SaaS (ex: CRM próprio → Salesforce) |
| **Refactor / Re-architect** | reescrever para nuvem (ex: monólito → serverless). Mais caro e demorado |
| **Retire** | desligar o que não é mais usado |
| **Retain** | manter no on-premises por ora |
| *(Relocate)* | mover VMware sem conversão |

!!! pegadinha "Rehost x Refactor"
    *"Migrar rapidamente, com o mínimo de alteração"* → **Rehost**.
    *"Aproveitar ao máximo os recursos nativos da nuvem"* → **Refactor**.

---

## 7. Economia da nuvem e modelos de compra

### CapEx x OpEx e TCO

- **CapEx** — investimento inicial em ativos (servidores, licenças, prédio).
- **OpEx** — despesa operacional variável, conforme o uso. **A nuvem converte CapEx em OpEx.**
- **TCO (Custo Total de Propriedade)** — comparação entre manter on-premises e migrar. Inclui custos ocultos: energia, refrigeração, espaço, equipe, licenças, ociosidade.

### Os 3 fundamentos de preço da AWS

1. **Computação** — o que mais pesa
2. **Armazenamento** — geralmente por GB/mês
3. **Transferência de dados** — **entrada é gratuita**, **saída** (para a internet) é cobrada

!!! pegadinha "Transferência de dados"
    **Dados que ENTRAM na AWS são gratuitos.** Dados que **saem** custam.
    Tráfego entre AZs e entre Regiões também tem custo.

### Modelos de compra de EC2

| Modelo | Compromisso | Economia | Quando é a resposta |
|---|---|---|---|
| **On-Demand** | nenhum | — | carga imprevisível, testes, primeira migração — *"máxima flexibilidade"* |
| **Reserved Instances** | 1 ou 3 anos, tipo/Região fixos | até ~72% | uso constante e previsível 24/7 |
| **Savings Plans** | 1 ou 3 anos, compromisso de **US$/hora** | até ~72% | uso constante **com flexibilidade** entre famílias, Regiões e até Lambda/Fargate |
| **Spot Instances** | nenhum, mas pode ser **interrompido em 2 min** | até ~90% | batch, big data, CI/CD, workloads **tolerantes a falha** |
| **Dedicated Host** | host físico dedicado | — | licenciamento **BYOL** (Windows/Oracle), exigência regulatória |
| **Dedicated Instance** | hardware isolado por conta | — | isolamento sem controle de socket/core |
| **Capacity Reservations** | reserva capacidade numa AZ | — | garantir capacidade sem compromisso de preço |

!!! frase "Frases de prova"
    - On-Demand → *"máxima flexibilidade, custo maior"*
    - Reserved / Savings Plans → *"compromisso de longo prazo em troca de desconto"*
    - Spot → *"capacidade ociosa da AWS, pode ser interrompida"*
    - Savings Plans são a **evolução** das Reserved Instances: mais flexíveis.

!!! pegadinha "O que os modelos de compra NÃO fazem"
    Eles **não** mudam segurança, **não** mudam performance e **não** mudam funcionalidade.
    Mudam **apenas preço e compromisso**. O objetivo é **otimizar custo**.

### Nível gratuito (AWS Free Tier) — 3 tipos

| Tipo | Como funciona | Exemplo |
|---|---|---|
| **12 meses gratuitos** | a partir da criação da conta | 750 h/mês de EC2 t2.micro, 5 GB de S3 |
| **Sempre gratuito** | sem prazo | 1 milhão de requisições/mês do **Lambda**, 25 GB do **DynamoDB** |
| **Testes (trials)** | período curto a partir do primeiro uso | Amazon Inspector (15 dias), SageMaker (2 meses) |

---

## Duplas que confundem — Dia 1

| A | B | Como decidir |
|---|---|---|
| Elasticidade | Escalabilidade | Elasticidade sobe **e desce** |
| Alta disponibilidade | Tolerância a falhas | HA = recupera rápido; TF = não para |
| Região | Zona de Disponibilidade | Região = geografia; AZ = data center dentro dela |
| Edge Location | AZ | Edge só faz cache/DNS, não roda aplicação |
| IaaS (EC2) | PaaS (Beanstalk) | Quem cuida do SO? |
| CapEx | OpEx | Comprou o ativo ou paga pelo uso? |
| Reserved Instances | Savings Plans | Savings Plans são mais **flexíveis** |
| Spot | On-Demand | Spot pode ser **interrompido** |
| Rehost | Refactor | Rehost = como está; Refactor = reescrever |

➡️ **[Resolver as 20 questões do Dia 1](questoes/fundamentos.md)**
