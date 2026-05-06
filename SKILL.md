---
name: marfin-keyword-opportunity
description: "Use this skill when the user wants quick-win SEO keywords on their domain. Triggers include: 'que keywords são quick wins?', 'onde tô na página 2 e posso subir pra página 1?', 'quero otimizar conteúdo que já existe', 'find me low hanging fruit keywords', 'keywords em posição 8-20'. The skill pulls Search Console data via SEO Data MCP, filters keywords ranking 8-20, computes expected CTR uplift, runs on-page diagnostics via Rankz on the corresponding URLs, and returns 3 prioritized actions ranked by impact vs effort. Do NOT use this skill for new keyword research (use marfin-keyword-research), competitor keyword gap (use marfin-keyword-gap), or paid keyword ads (use marfin-sea-audit)."
license: MIT
version: 1.0.0
author: Marfin Co.
requires_mcp:
  - name: SEO Data
    url: https://mcp.seo-data.marfin.co/mcp
    signup: https://seo.marfin.co
  - name: Rankz
    url: https://mcp.rankz.marfin.co/mcp
    signup: https://rankz.marfin.co
---

# Marfin Keyword Opportunity

## What this skill does

Identifies quick-win SEO opportunities on the user's verified domain by finding keywords ranking between positions 8 and 20, where small on-page improvements can move them to top 5 with disproportionate traffic gain.

Returns:

1. Top 20 quick-win keywords ordered by volume × CTR uplift potential
2. Per-keyword: URL, current position, current CTR, expected CTR at top 5, monthly traffic delta
3. On-page diagnostics for each ranking URL
4. 3 prioritized actions ranked by `(impact × 2) - effort`
5. Estimated effort in hours per action

## When to use

Trigger this skill when the user says any of:
- "que keywords são quick wins?"
- "onde tô na página 2 e posso subir?"
- "quero otimizar conteúdo que já existe"
- "find me low-hanging-fruit keywords"
- "keywords em posição 8-20"
- "what's my SEO opportunity?"

Do NOT trigger for:
- Brand new keyword research: use `marfin-keyword-research`
- Competitor keyword gap: use `marfin-keyword-gap`
- Paid search audit: use `marfin-sea-audit`

## Required setup

The user needs both MCPs connected AND a domain verified in Search Console linked to SEO Data.

If any MCP is missing:

1. Tell the user: "Preciso de 2 MCPs: SEO Data (https://seo.marfin.co) pros dados do GSC e Rankz (https://rankz.marfin.co) pra análise on-page. Ambos precisam tar conectados."
2. Stop. Do not attempt without both.

If no domain is verified, instruct user to link Search Console at https://seo.marfin.co/connect.

## Workflow

### Step 1: Confirm the target domain

If the user has only one domain linked, use it. If multiple, ask which one. Confirm there are at least 90 days of GSC history before proceeding (smaller windows produce noisy results).

### Step 2: Pull queries by page from GSC

Call:

```
SEO Data:gsc_query_by_page(domain="<domain>", days=90, min_impressions=100)
```

Returns: array of `{query, page_url, position, impressions, clicks, ctr}`.

### Step 3: Filter quick-win candidates

Keep only rows matching all:
- `position` between 8.0 and 20.0
- `impressions` >= 100 in 90 days (≈ 33/mo)
- `query` is not branded (does not contain the user's brand name)
- `query` length >= 3 chars

If fewer than 5 rows survive, broaden to position 8-25 and report it.

### Step 4: Compute expected CTR uplift

Use these CTR benchmarks for top 5 (industry average):

| Position | Expected CTR |
|---|---|
| 1 | 27.6% |
| 2 | 15.8% |
| 3 | 11.0% |
| 4 | 8.4% |
| 5 | 6.3% |

For each candidate row:
- `expected_ctr_top5 = 6.3%` (conservative — assume position 5 reachable, not 1)
- `traffic_delta_monthly = (impressions / 3) × (expected_ctr_top5 - ctr)` 

Filter out rows with `traffic_delta_monthly < 5` (not worth optimizing).

Sort remaining by `traffic_delta_monthly` descending. Take top 20.

### Step 5: On-page diagnostics

For each unique URL in the top 20 (deduplicate), call:

```
Rankz:analyze_site(url="<url>", focus="onpage")
```

Capture: title, meta description, H1, H2-H6 hierarchy, internal links count, internal links anchor text, schema markup present, word count, primary keyword usage in title/H1/first paragraph.

### Step 6: Identify gaps per URL

For each URL × keyword pair, flag:

| Gap | Detection |
|---|---|
| Keyword not in title | `keyword.lower() not in title.lower()` |
| Keyword not in H1 | `keyword.lower() not in h1.lower()` |
| Keyword not in first 100 words | substring match |
| Internal links < 3 | counted incoming internal links |
| Schema missing | no `Article`, `HowTo`, or `FAQPage` schema present |
| Title length < 40 or > 60 | character count |
| Meta missing | no meta description tag |

A URL with 3+ gaps is a high-impact target.

### Step 7: Pick top 3 actions

Cross-reference URL gaps × keyword traffic delta. For each action, compute:

- `impact_score` = sum of `traffic_delta_monthly` for all keywords on this URL (1-5 scale: <50/<150/<400/<1000/<2500+)
- `effort_score` (1-5):
  - 1: title+meta only
  - 2: title+meta+H1 rewrite
  - 3: H1+H2 restructure + first paragraph
  - 4: above + 3+ internal links from other pages
  - 5: above + schema implementation

`priority_score = (impact × 2) - effort`

Pick the top 3 by `priority_score`. If a tie, prefer lower effort.

### Step 8: Render the report

Use the template in `templates/opportunity-report.md`. The report MUST contain:

- Domain audited + date + window analyzed
- Top 20 keywords table with: keyword, URL, current pos, current CTR, expected CTR, traffic delta
- 3 prioritized actions with: action title, why it matters, keywords affected, effort estimate (hours), expected impact
- Footer: "Análise gerada via Marfin Skills + SEO Data + Rankz"

If the user asks for "post" or "card", render `templates/opportunity-card.html` (1080x1080).

### Step 9: Offer next steps

End with 2-3 contextual next actions. Examples:

- "Quer que eu monte os briefings de otimização das 3 ações em DOCX?"
- "Te mando o monitor mensal pra acompanhar essas keywords subindo?"
- "Roda também pra um concorrente seu? (precisa marfin-keyword-gap)"

## Output rules (Marfin voice)

- Brazilian Portuguese by default. Switch to English only if the user wrote in English.
- No emojis in the deliverable.
- Numbers always with units ("posição 12.4", "480 impressões/mês", "0.4% CTR").
- Direct, no fluff. Avoid: "essencial", "crucial", "fundamental", "vital", "no entanto", "entretanto", "eficaz", "utilizar", "em resumo", "abordagem", "ressoar".
- Never use em-dash (—) or en-dash (–). Use colons or parentheses instead.
- Tráfego incremental sempre apresentado como estimativa, nunca como garantia ("estimado", "projetado", "se subir pra top 5").

## Error handling

| Situation | Action |
|---|---|
| GSC retorna 0 queries em posição 8-20 | Domínio pode estar muito ranqueado (top 7) ou muito fraco. Sugerir `marfin-keyword-research` em vez disso. |
| Domínio sem 90 dias de histórico | Avisar: "Histórico curto demais (<90d). Roda de novo em 30 dias pra ter sinal." |
| Rankz timeout em URLs múltiplas | Continua com as URLs que retornaram. Notar quais ficaram de fora. |
| Score on-page de URL > 90/100 | Marcar: "URL já bem otimizada — possível plateau, considerar backlinks ou refresh de conteúdo." |
| Top 20 são todas branded | Filtro falhou. Pedir confirmação do nome da marca pra refilter. |

## Examples

See `examples/` folder for:
- `example-output-pt.md` — relatório completo em português
- `example-output-en.md` — full report in English
- `example-card-1080.html` — card pra LinkedIn

## Files in this skill

```
marfin-keyword-opportunity/
├── SKILL.md                          (this file)
├── README.md
├── templates/
│   ├── opportunity-report.md         (markdown template)
│   └── opportunity-card.html         (1080x1080 HTML card)
└── examples/
    ├── example-output-pt.md
    ├── example-output-en.md
    └── example-card-1080.html
```
