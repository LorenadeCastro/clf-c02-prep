# Preparatório AWS CLF-C02

Site de estudo em **MkDocs Material** para a certificação AWS Certified Cloud Practitioner (CLF-C02).
Plano de 7 dias, 10 páginas de conteúdo e **230 questões comentadas**, incluindo um simulado completo de 65.

---

## Rodar localmente com Poetry

```bash
# 1. Instalar o Poetry (uma vez só, na sua máquina)
pipx install poetry
# ou: curl -sSL https://install.python-poetry.org | python3 -

# 2. Clonar e entrar na pasta
git clone https://github.com/SEU-USUARIO/clf-c02-prep.git
cd clf-c02-prep

# 3. Instalar as dependências
poetry install --no-root

# 4. Subir o servidor local
poetry run mkdocs serve
```

Abra <http://127.0.0.1:8000>. O site recarrega sozinho a cada alteração nos arquivos.

Para gerar a versão estática:

```bash
poetry run mkdocs build     # gera a pasta site/
```

### Sem Poetry (alternativa rápida)

```bash
pip install -r requirements.txt
mkdocs serve
```

---

## Publicar de graça

### Opção 1 — GitHub Pages (recomendada)

É a mais simples para material de estudo: o site vira parte do próprio repositório e
atualiza sozinho a cada `git push`.

1. Crie um repositório **público** no GitHub e suba o projeto:

   ```bash
   git init
   git add .
   git commit -m "Material de estudo CLF-C02"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/clf-c02-prep.git
   git push -u origin main
   ```

2. No GitHub: **Settings → Pages → Source → GitHub Actions**.

3. Pronto. O workflow em `.github/workflows/deploy.yml` já está incluído e publica
   automaticamente a cada push na branch `main`.

O endereço final será `https://SEU-USUARIO.github.io/clf-c02-prep/`.

!!! Se o site subir sem CSS, adicione `site_url: https://SEU-USUARIO.github.io/clf-c02-prep/` no `mkdocs.yml`.

#### Alternativa manual (sem GitHub Actions)

```bash
poetry run mkdocs gh-deploy
```

Um único comando: constrói o site e publica na branch `gh-pages`.
Nesse caso, em **Settings → Pages**, escolha a branch `gh-pages` como origem.

### Opção 2 — Vercel

1. Suba o projeto para o GitHub (passo 1 acima).
2. Acesse <https://vercel.com>, faça login com a conta do GitHub e clique em **Add New → Project**.
3. Selecione o repositório. O arquivo `vercel.json` já está configurado:
   - Build command: `pip install mkdocs-material && mkdocs build`
   - Output directory: `site`
4. Clique em **Deploy**.

O endereço sai como `https://clf-c02-prep.vercel.app`.

### Opção 3 — Netlify

Mesmo fluxo do Vercel. Em **Site settings → Build & deploy**:

- **Build command:** `pip install mkdocs-material && mkdocs build`
- **Publish directory:** `site`

### Qual escolher?

| | GitHub Pages | Vercel | Netlify |
|---|---|---|---|
| Custo | grátis | grátis | grátis |
| Precisa de conta nova | não (já tem GitHub) | sim | sim |
| Configuração | já incluída no projeto | 3 cliques | 3 cliques |
| Domínio próprio | sim | sim | sim |
| Melhor para | **este caso** | sites com preview de branch | formulários e funções |

Para compartilhar com colegas de turma, **GitHub Pages** é o caminho mais direto —
não exige criar conta em outro serviço e o link fica junto do repositório.

---

## Estrutura

```
clf-c02-prep/
├── mkdocs.yml              # configuração do site e navegação
├── pyproject.toml          # dependências (Poetry)
├── requirements.txt        # alternativa sem Poetry
├── vercel.json             # configuração de deploy na Vercel
├── .github/workflows/      # publicação automática no GitHub Pages
└── docs/
    ├── index.md            # página inicial e plano de 7 dias
    ├── fundamentos.md      # Dia 1
    ├── computacao.md       # Dia 2
    ├── armazenamento.md    # Dia 3
    ├── bancos-analytics.md # Dia 4
    ├── redes.md            # Dia 5
    ├── seguranca.md        # Dia 6
    ├── governanca-custos.md
    ├── suporte-e-recursos.md
    ├── ia-ml.md
    ├── cola-final.md       # revisão da véspera
    ├── questoes/           # 230 questões comentadas
    └── stylesheets/        # admonitions customizadas (pegadinha, frase)
```

## Como contribuir com o material

Cada questão segue este formato — basta copiar e adaptar:

```markdown
??? question "N. Enunciado da questão?"
    A) Alternativa
    B) Alternativa
    C) Alternativa
    D) Alternativa

    ??? success "Ver resposta"
        **C.** Explicação curta do porquê.
```

E os destaques usam duas admonitions customizadas do projeto:

```markdown
!!! pegadinha "Título"
    Armadilha clássica da prova.

!!! frase "Frase de prova"
    *"Definição para memorizar."*
```
