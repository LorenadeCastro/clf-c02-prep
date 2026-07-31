# Dia 7 · Gestão, governança e custos

> Domínio 4 (12%) + parte do Domínio 1. Bloco muito "decorativo" — ideal para a véspera.

## Palavras-chave gatilho

`infraestrutura como código` → **CloudFormation** · `quem fez o quê` → **CloudTrail**
`métricas, logs, alarmes` → **CloudWatch** · `conformidade da configuração` → **Config**
`várias contas, fatura única` → **Organizations** · `limitar o que a conta pode fazer` → **SCP**
`ambiente multi-conta pronto` → **Control Tower** · `recomendações` → **Trusted Advisor**
`alertar quando o gasto passar de X` → **Budgets** · `analisar o gasto passado` → **Cost Explorer**

---

## 1. Monitoramento e auditoria — o trio que mais cai

### AWS CloudTrail

Registra **chamadas de API e ações de usuários** na conta.

- Responde à pergunta: **"QUEM fez O QUÊ, QUANDO e DE ONDE?"**
- Habilitado por padrão com **90 dias** de histórico de eventos; para retenção longa, crie uma **trail** que grava no **S3**.
- Usado para **auditoria, governança e conformidade**.
- Pode ser **multi-Região** e **multi-conta** (via Organizations).

!!! pegadinha "O que o CloudTrail NÃO faz"
    Não monitora performance, não gera métrica de CPU, não coleta log da aplicação.
    Isso é **CloudWatch**.

### Amazon CloudWatch

**Monitoramento** de recursos e aplicações.

| Componente | Função |
|---|---|
| **Metrics** | métricas numéricas (CPU, rede, disco) |
| **Logs** | logs da aplicação e do sistema |
| **Alarms** | dispara ação quando a métrica cruza um limite (notificar via SNS, escalar via ASG) |
| **Dashboards** | painéis visuais |
| **Events / EventBridge** | reage a eventos e agenda tarefas |

!!! pegadinha "Memória não é métrica padrão"
    O CloudWatch **não coleta uso de memória nem de espaço em disco** da EC2 por padrão —
    são métricas do **sistema operacional**, e o SO é responsabilidade do cliente.
    É preciso instalar o **CloudWatch Agent** (métrica customizada).

!!! frase "A dupla mais cobrada da prova inteira"
    **CloudTrail = QUEM fez** (auditoria) · **CloudWatch = COMO está** (performance).

### AWS Config

Registra e **avalia a configuração** dos recursos ao longo do tempo.

- Responde: **"este recurso está em conformidade com a minha regra?"**
- Mantém o **histórico de mudanças de configuração**.
- **Config Rules** — ex.: "todo bucket S3 deve ter criptografia ativada".

!!! pegadinha "CloudTrail x Config"
    **CloudTrail** = a **ação** ("o usuário João desabilitou a criptografia às 14h").
    **Config** = o **estado** ("este bucket está sem criptografia, logo, não conforme").

---

## 2. Infraestrutura como código e automação

- **AWS CloudFormation** — IaC com templates **YAML ou JSON**. Conceitos: **Template** (o arquivo) e **Stack** (o conjunto de recursos criados). O serviço é **gratuito** — paga-se só pelos recursos provisionados. Faz **rollback automático** em caso de erro.
- **AWS CDK** — define infraestrutura em linguagens de programação (Python, TypeScript) e gera CloudFormation.
- **AWS Systems Manager** — patch, automação, inventário, **Session Manager** (acesso à instância sem SSH nem porta aberta), **Parameter Store**.
- **AWS OpsWorks** — configuração gerenciada com **Chef e Puppet**.
- **AWS Service Catalog** — catálogo de produtos **aprovados pela TI** que os times podem provisionar sozinhos.
- **AWS Elastic Beanstalk** — PaaS (visto no Dia 2), também é ferramenta de implantação.
- **AWS License Manager** — controla licenças de software.
- **AWS Health Dashboard** — eventos da AWS que afetam **os seus recursos** (antes: Personal Health Dashboard).

!!! pegadinha "CloudFormation x Elastic Beanstalk"
    **CloudFormation** provisiona **qualquer recurso** a partir de um template (foco em infraestrutura).
    **Elastic Beanstalk** implanta **uma aplicação** e cria a infraestrutura por você (foco em app).

---

## 3. AWS Organizations e as políticas de conta

Serviço para **gerenciar várias contas AWS** de forma central. **Gratuito**.

### Estrutura

```
Root (raiz da organização)
├── Conta de Gerenciamento (management account) ← paga a fatura
├── OU "Produção"
│   ├── Conta app-prod
│   └── Conta dados-prod
└── OU "Desenvolvimento"
    ├── Conta app-dev
    └── Conta sandbox
```

- **Management account** (antiga *master*) — cria a organização, recebe a **fatura consolidada** e **não pode ser restringida por SCP**.
- **Member accounts** — as demais contas.
- **OU (Organizational Unit)** — agrupamento lógico de contas, onde as políticas são aplicadas.

### Benefícios (lista clássica de questão)

- ✅ **Faturamento consolidado (consolidated billing)** — uma única fatura para todas as contas.
- ✅ **Descontos por volume agregado** — o uso de todas as contas é somado, o que ajuda a atingir faixas de preço melhores.
- ✅ **Compartilhamento de Reserved Instances e Savings Plans** entre as contas.
- ✅ **Criação automatizada** de novas contas via API.
- ✅ **Governança central** com SCPs.
- ✅ **Isolamento** — separar produção de desenvolvimento reduz o raio de impacto.

!!! frase "Frase de prova"
    *"O faturamento consolidado do AWS Organizations combina o uso de todas as contas,
    permitindo alcançar descontos por volume que não seriam obtidos individualmente."*

### As políticas do Organizations

| Política | O que faz |
|---|---|
| **SCP — Service Control Policy** | define o **limite MÁXIMO de permissões** de uma conta ou OU |
| **Tag Policy** | padroniza chaves e valores de **tags** entre as contas |
| **Backup Policy** | centraliza planos de backup |
| **AI Services Opt-out Policy** | impede que a AWS use seus dados para melhorar serviços de IA |

### Service Control Policies (SCP) — aprofundado

!!! frase "O conceito central"
    Uma **SCP não concede permissão nenhuma**. Ela apenas define o **teto** —
    o máximo que as identidades daquela conta **podem** ter.
    A permissão efetiva é a **interseção** entre a SCP e a política IAM.

```
Permissão efetiva = (o que a SCP permite) ∩ (o que a política IAM permite)
```

**Exemplos típicos de uso:**

- Bloquear o uso de Regiões fora do Brasil e da Virgínia.
- Impedir que qualquer conta desligue o **CloudTrail** ou o **GuardDuty**.
- Proibir a criação de tipos de instância caros em contas de desenvolvimento.
- Impedir a exclusão de recursos com determinada tag.

!!! pegadinha "As armadilhas de SCP"
    1. **SCP não concede permissão** — mesmo com uma SCP `Allow` amplo, o usuário só faz o
       que a **política IAM dele** permitir.
    2. **SCP não se aplica à conta de gerenciamento** (management account) — nunca.
    3. **SCP não se aplica à conta root da organização** nem a service-linked roles.
    4. Um usuário com `AdministratorAccess` **é bloqueado** por uma SCP restritiva.
       O **Deny sempre vence**.

### AWS Control Tower

Cria e governa um **ambiente multi-conta (landing zone)** pronto, em cima do Organizations.

- **Guardrails** (controles) **preventivos** (via SCP) e **detectivos** (via Config).
- **Account Factory** — provisiona contas novas já dentro do padrão.
- Dashboard de conformidade.

!!! pegadinha "Organizations x Control Tower"
    **Organizations** = a base — contas, OUs, SCPs, faturamento consolidado.
    **Control Tower** = a **camada automatizada em cima**, com melhores práticas prontas.
    Gatilho: *"configurar rapidamente um ambiente multi-conta seguro e bem estruturado"* → **Control Tower**.

---

## 4. Tags

Pares **chave/valor** anexados a recursos (`Ambiente = Producao`, `Centro-de-Custo = TI`).

Servem para:

- **Organizar** e localizar recursos.
- **Rastrear custo** — as *cost allocation tags* alimentam o Cost Explorer e os relatórios.
- **Automatizar** (ex.: desligar tudo com `Ambiente = Dev` à noite).
- **Controlar acesso** via condição em política IAM.

!!! frase "Frase de prova"
    *"Tags são pares chave/valor usados para organizar recursos, rastrear custos por
    centro de custo ou projeto e aplicar políticas de forma automatizada."*

---

## 5. Ferramentas de custo

| Ferramenta | Para que serve | Gatilho |
|---|---|---|
| **AWS Pricing Calculator** | **estimar** o custo **antes** de migrar ou criar | *"quanto vai custar?"*, *"estimativa", "TCO"* |
| **AWS Billing Dashboard** | visão geral da fatura atual | *"ver a fatura"* |
| **AWS Cost Explorer** | **analisar e visualizar** o gasto **passado** (até 12 meses) e prever os próximos 12 | *"quanto gastei por serviço/tag?"*, *"tendência"* |
| **AWS Budgets** | **definir limite e alertar** quando o gasto ou uso ultrapassar | *"me avise quando passar de US$ 500"* |
| **AWS Cost and Usage Report (CUR)** | relatório **mais detalhado possível**, no S3 | *"detalhe por hora e por recurso"* |
| **AWS Cost Anomaly Detection** | detecta gastos **fora do padrão** com ML | *"gasto inesperado"* |
| **AWS Trusted Advisor** | recomendações automáticas | *"recomendação", "boa prática"* |
| **AWS Compute Optimizer** | recomenda o **tipo certo de instância** (rightsizing) | *"instância superdimensionada"* |

!!! pegadinha "Cost Explorer x Budgets x Pricing Calculator"
    - **Antes** de gastar (estimativa) → **Pricing Calculator**
    - **Durante**, com alerta de limite → **Budgets**
    - **Depois**, analisando o histórico → **Cost Explorer**

### AWS Trusted Advisor — as 5 categorias

1. **Otimização de custos** (cost optimization)
2. **Performance**
3. **Segurança**
4. **Tolerância a falhas** (fault tolerance)
5. **Limites de serviço** (service limits/quotas)

!!! pegadinha "Trusted Advisor por plano de suporte"
    Planos **Basic e Developer** têm apenas as **verificações básicas** (uma parte da categoria
    de segurança e todos os limites de serviço).
    O **conjunto completo** só a partir do **Business**.

---

## Duplas que confundem — Dia 7

| A | B | Como decidir |
|---|---|---|
| CloudTrail | CloudWatch | Quem fez (auditoria) x como está (performance) |
| CloudTrail | Config | A ação executada x o estado da configuração |
| CloudFormation | Elastic Beanstalk | Provisiona infraestrutura x implanta aplicação |
| CloudFormation | Service Catalog | Template técnico x catálogo aprovado para os times |
| Organizations | Control Tower | Base multi-conta x landing zone automatizada |
| SCP | Política IAM | Teto da conta x permissão da identidade |
| Cost Explorer | Budgets | Analisar o passado x alertar sobre o limite |
| Pricing Calculator | Cost Explorer | Estimar antes x analisar depois |
| Trusted Advisor | Compute Optimizer | 5 categorias de recomendação x rightsizing de instância |
| Health Dashboard | CloudWatch | Evento da AWS que te afeta x métrica do seu recurso |

➡️ **[Resolver as 25 questões do Dia 7](questoes/governanca-custos.md)**
