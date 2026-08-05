# Dia 5 · Redes e entrega de conteúdo

> Parte do Domínio 3 (34% da prova). Bloco cheio de comparações — foque nas tabelas.

## Palavras-chave gatilho

`rede privada isolada` → **VPC** · `firewall da instância` → **Security Group**
`firewall da sub-rede, com DENY` → **NACL** · `CDN, cache na borda` → **CloudFront**
`DNS` → **Route 53** · `IP estático global, TCP/UDP` → **Global Accelerator**
`conexão física dedicada` → **Direct Connect** · `VPN pela internet` → **Site-to-Site VPN**
`acesso remoto de funcionário` → **Client VPN** · `hub de várias VPCs` → **Transit Gateway**
`acessar o S3 sem sair da AWS` → **VPC Endpoint**

---

## 1. Amazon VPC

Rede **virtual isolada** dentro da AWS, onde você controla IPs, sub-redes, rotas e segurança.

### Componentes

| Componente | Função |
|---|---|
| **Sub-rede (subnet)** | faixa de IPs dentro de **uma AZ**. Pública (tem rota para IGW) ou privada |
| **Internet Gateway (IGW)** | dá acesso à internet **de entrada e saída** para sub-redes públicas |
| **NAT Gateway** | permite que recursos em **sub-rede privada** acessem a internet **só de saída** (para baixar atualizações, p.ex.) |
| **Route Table** | define para onde o tráfego vai |
| **Elastic IP** | IP público **fixo** |
| **VPC Endpoint** | acesso privado a serviços AWS **sem passar pela internet** |
| **VPC Flow Logs** | registra o **tráfego de rede** (aceito e rejeitado) — útil para troubleshooting e segurança |

!!! pegadinha "Sub-rede é dentro de uma AZ"
    Uma **VPC** abrange a **Região inteira**, mas cada **sub-rede vive em uma única AZ**.
    Para alta disponibilidade, crie sub-redes em **pelo menos duas AZs**.

!!! pegadinha "IGW x NAT Gateway"
    - **IGW** → sub-rede **pública**, tráfego nos dois sentidos.
    - **NAT Gateway** → sub-rede **privada**, tráfego **só de saída** (ninguém de fora inicia conexão).

### Security Group x NACL — a comparação mais cobrada

| | **Security Group** | **Network ACL** |
|---|---|---|
| Nível | **instância** (interface de rede) | **sub-rede** |
| Estado | **Stateful** — o retorno é liberado automaticamente | **Stateless** — precisa de regra de entrada **e** de saída |
| Regras | **só Allow** | **Allow e Deny** |
| Avaliação | todas as regras são avaliadas juntas | **em ordem numérica**, para na primeira que casar |
| Padrão | nega tudo na entrada, libera tudo na saída | a NACL padrão libera tudo |

!!! frase "Frases de prova"
    *"Security Groups são firewalls virtuais **stateful** que controlam o tráfego de entrada e
    saída das instâncias, permitindo apenas comunicações explicitamente autorizadas."*

    *"**Stateful** é quando o firewall mantém o estado da conexão e permite automaticamente o
    tráfego de retorno. **Stateless** exige regras explícitas para entrada e saída."*

!!! pegadinha "Bloquear um IP malicioso"
    Security Group **não tem DENY** → a resposta é **NACL**.
    Se o ataque for HTTP (SQLi, XSS), a resposta é **AWS WAF**.

---

## 2. Conectividade híbrida

| Serviço | O que é | Quando é a resposta |
|---|---|---|
| **Site-to-Site VPN** | túnel **criptografado pela internet** entre o datacenter e a VPC | conectividade híbrida **rápida de montar e barata**; usa a internet pública |
| **Direct Connect (DX)** | **conexão física dedicada** entre o datacenter e a AWS | **latência consistente**, alta banda, grandes volumes, dado sensível fora da internet |
| **Client VPN** | VPN de **acesso remoto** para **usuários individuais** | home office, funcionário acessando a VPC do notebook |
| **VPC Peering** | liga **duas VPCs** de forma privada | comunicação simples entre duas VPCs |
| **Transit Gateway** | **hub central** que conecta muitas VPCs e o on-premises | dezenas de VPCs + datacenter, topologia em estrela |
| **VPC Endpoint / PrivateLink** | acesso privado a serviços AWS sem internet | *"acessar o S3 sem passar pela internet pública"* |

!!! pegadinha "Direct Connect NÃO é criptografado por padrão"
    Esta caiu em prova de colega da turma. **Site-to-Site VPN = conexão criptografada**
    pela internet. **Direct Connect = conexão privada e dedicada, mas o tráfego não é
    criptografado** por padrão.

    Se o enunciado pedir **criptografia**, a resposta é **VPN**, mesmo que o Direct Connect
    pareça a opção mais robusta. Para ter os dois benefícios, roda-se uma **VPN sobre o
    Direct Connect**.

!!! pegadinha "VPC Peering NÃO é transitivo"
    Se A↔B e B↔C estão conectadas, **A não fala com C**. Cada par precisa da própria conexão.
    Com muitas VPCs, o número de conexões explode → a solução é o **Transit Gateway**.

!!! tip "VPC Peering funciona entre Regiões"
    Ponto que caiu em prova: o peering conecta VPCs **na mesma Região ou em Regiões
    diferentes**, sempre pela rede da AWS. Entre Regiões, há **custo de transferência**
    dos dados na Região de destino. A limitação do peering é a **não-transitividade**,
    não a Região.

!!! pegadinha "Direct Connect demora"
    Direct Connect exige provisionamento **físico**, que leva **semanas ou meses**.
    Se a questão pede **conectividade imediata**, a resposta é **Site-to-Site VPN**
    (que inclusive costuma ser usada como *backup* do Direct Connect).

### Tipos de VPC Endpoint

| Tipo | Serviços | Como funciona |
|---|---|---|
| **Gateway Endpoint** | **apenas S3 e DynamoDB** | entrada na route table. **Gratuito** |
| **Interface Endpoint (PrivateLink)** | quase todos os demais | cria uma **ENI** com IP privado na sub-rede. **Cobrado por hora + dados** |

---

## 3. Entrega de conteúdo global

### Amazon CloudFront — a CDN

Rede de distribuição de conteúdo que faz **cache em Edge Locations** próximas ao usuário.

- Reduz **latência** e o custo de saída de dados da origem.
- Origem pode ser: **S3**, ALB, EC2, API Gateway ou até um servidor **fora da AWS**.
- Integra com **AWS WAF**, **Shield** e certificados do **ACM**.
- **OAC (Origin Access Control)** — garante que o bucket S3 só seja acessado via CloudFront.
- **Signed URLs / Signed Cookies** — conteúdo restrito e pago.
- **Lambda@Edge / CloudFront Functions** — executar código na borda.

!!! frase "Frase de prova"
    *"O Amazon CloudFront é o serviço de CDN da AWS que distribui conteúdo globalmente com
    baixa latência usando pontos de presença espalhados pelo mundo."*

### Amazon Route 53 — o DNS

Serviço de DNS **e** registrador de domínios. O nome vem da porta 53, do protocolo DNS.

**Políticas de roteamento (decore os gatilhos):**

| Política | Quando usar |
|---|---|
| **Simple** | um único recurso |
| **Weighted** | dividir o tráfego por percentual — **testes A/B, canary** |
| **Latency** | mandar o usuário para a Região de **menor latência** |
| **Failover** | ativo/passivo — **recuperação de desastre** |
| **Geolocation** | rotear pelo **país do usuário** — conteúdo localizado, restrição legal |
| **Geoproximity** | rotear pela distância geográfica, com viés ajustável |
| **Multivalue Answer** | devolve vários IPs com health check |

Também faz **health checks** e registro/transferência de domínios.

### AWS Global Accelerator

Fornece **dois IPs estáticos Anycast** e roteia o tráfego pela **rede backbone da AWS** até a Região mais próxima e saudável.

- Melhora performance de tráfego **TCP e UDP** (não só HTTP).
- **Failover automático** entre Regiões em segundos.
- **Não faz cache.**

!!! pegadinha "CloudFront x Global Accelerator"
    | | CloudFront | Global Accelerator |
    |---|---|---|
    | Faz cache | ✅ sim | ❌ não |
    | Protocolo | HTTP/HTTPS | **TCP e UDP** |
    | Caso típico | site, vídeo, conteúdo estático | jogos online, VoIP, IoT, API global |
    | IP | muda | **IP estático** |

    Gatilhos: *"conteúdo estático", "vídeo", "cache"* → **CloudFront**.
    *"IP estático", "jogo", "UDP", "failover entre Regiões"* → **Global Accelerator**.

---

## Duplas que confundem — Dia 5

| A | B | Como decidir |
|---|---|---|
| Security Group | NACL | Instância/stateful/Allow x sub-rede/stateless/Deny |
| IGW | NAT Gateway | Entrada e saída x só saída (sub-rede privada) |
| Site-to-Site VPN | Direct Connect | Internet, barato, rápido x dedicado, caro, semanas |
| Client VPN | Site-to-Site VPN | Usuário individual x rede inteira |
| VPC Peering | Transit Gateway | Duas VPCs, não transitivo x hub de muitas |
| Gateway Endpoint | Interface Endpoint | S3/DynamoDB, grátis x demais serviços, pago |
| CloudFront | Global Accelerator | Cache HTTP x IP estático TCP/UDP |
| Route 53 Latency | Route 53 Geolocation | Menor latência x país do usuário |
| Route 53 Weighted | Route 53 Failover | Percentual (A/B) x ativo/passivo (DR) |
| ALB | NLB | Camada 7, path/host x camada 4, IP estático, performance |

➡️ **[Resolver as 20 questões do Dia 5](questoes/redes.md)**
