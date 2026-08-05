# Preparatório AWS Certified Cloud Practitioner

Material consolidado de estudo para a prova **CLF-C02**, organizado em **7 dias**.
Nasceu da junção de 18 resumos de serviços da turma, complementado com os temas do
edital que não estavam cobertos e com **mais de 230 questões** no estilo do exame.

---

## Sobre a prova

| Item | Valor |
|---|---|
| Código | **CLF-C02** |
| Questões | **65** (50 pontuadas + 15 de teste, não identificadas) |
| Tipos | múltipla escolha (1 correta) e múltipla resposta (2+ corretas) |
| Duração | **90 minutos** |
| Nota de corte | **700 / 1000** |
| Custo | US$ 100 |
| Validade | 3 anos |
| Idioma | disponível em **português** |

### Domínios e pesos

| Domínio | Peso | Onde está aqui |
|---|---|---|
| 1 · Conceitos de nuvem | **24%** | Dia 1 |
| 2 · Segurança e conformidade | **30%** | Dia 6 |
| 3 · Tecnologia e serviços | **34%** | Dias 2 a 5 |
| 4 · Faturamento, preços e suporte | **12%** | Dia 7 |

!!! tip "Leitura do peso"
    Segurança + Tecnologia somam **64%** da prova. Se o tempo apertar, priorize
    os dias 2 a 6 e deixe o dia 7 para a véspera — é o bloco mais decorativo e menos conceitual.

---

## Plano de 7 dias

| Dia | Bloco | Questões |
|---|---|---|
| 1 | [Fundamentos, infraestrutura global, economia de nuvem](fundamentos.md) | [20 questões](questoes/fundamentos.md) |
| 2 | [Computação e containers](computacao.md) | [20 questões](questoes/computacao.md) |
| 3 | [Armazenamento e migração](armazenamento.md) | [20 questões](questoes/armazenamento.md) |
| 4 | [Bancos de dados e analytics](bancos-analytics.md) | [20 questões](questoes/bancos-analytics.md) |
| 5 | [Redes e entrega de conteúdo](redes.md) | [20 questões](questoes/redes.md) |
| 6 | [Segurança, identidade e criptografia](seguranca.md) | [25 questões](questoes/seguranca.md) |
| 7 | [Governança e custos](governanca-custos.md) · [Suporte](suporte-e-recursos.md) · [IA/ML](ia-ml.md) | [25](questoes/governanca-custos.md) + [15](questoes/suporte-ia.md) |
| — | [Cola final](cola-final.md) | [Simulado de 65 questões](questoes/simulado-final.md) |

### Rotina diária sugerida

1. **40 min** — ler o conteúdo do dia.
2. **20 min** — fechar a página e reconstruir de cabeça as tabelas de *"duplas que confundem"*.
3. **30 min** — responder o bloco de questões correspondente.
4. **10 min** — anotar **só os erros** num caderno. É essa lista que você relê na véspera.

!!! warning "Meta antes de marcar a prova"
    Acertar **80% ou mais** em dois simulados completos seguidos.
    Se você está em 70%, ainda é arriscado — a nota de corte de 700 não é 70% linear,
    a pontuação é escalada.

---

## Como o material está marcado

!!! frase "Frase de prova"
    Blocos roxos trazem a definição pronta, do jeito que a AWS escreve nas alternativas corretas.
    Vale decorar literalmente.

!!! pegadinha "Pegadinha"
    Blocos vermelhos são as confusões que a banca explora de propósito.
    São a principal causa de erro de quem estudou.

??? question "Questão de exemplo — clique para ver a resposta"
    As questões ficam sempre em blocos recolhíveis. Leia, responda mentalmente,
    **só então** abra. Se abrir antes, o exercício não vale nada.

    **Resposta:** ✅ Você entendeu como funciona.

---

## Estratégia de prova

- **Leia a última linha da questão primeiro.** Muitas questões têm dois parágrafos de contexto irrelevante e a pergunta real é *"qual serviço atende com o MENOR esforço operacional?"*.
- **Palavras que mudam tudo:** `MENOR custo`, `MENOR esforço operacional`, `MAIS seguro`, `NÃO`, `EXCETO`. Circule mentalmente.
- **Eliminação funciona.** Normalmente 2 das 4 alternativas são de outra categoria de serviço. Descarte e decida entre as 2 restantes.
- **Não trave.** Marque para revisão e siga. São ~83 segundos por questão.
- **Quando estiver em dúvida entre dois serviços**, pergunte: *quem gerencia a infraestrutura?* A CLF-C02 quase sempre premia a opção **mais gerenciada / serverless**.
- **Não existe pegadinha de cálculo.** Se você está fazendo conta, provavelmente entendeu errado a questão.

!!! danger "Comece por aqui se o tempo estiver curto"
    Os [relatos de colegas que já fizeram a prova](relatos-da-prova.md) mostram um padrão
    claro: **CAF**, **Well-Architected**, **modelo de responsabilidade compartilhada** e
    **políticas de IAM/Organizations** aparecem em praticamente todas as provas.
    E os [simulados da turma](simulados-e-revisoes.md) são representativos do que cai.
