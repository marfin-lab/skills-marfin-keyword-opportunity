# marfin-keyword-opportunity

Encontra os quick wins de SEO no seu domínio em 90 segundos, dentro do Claude.

## O que essa Skill faz

- Lê seus dados de Search Console via SEO Data (90 dias)
- Filtra keywords ranqueando em posição 8-20 com volume mínimo
- Calcula tráfego incremental projetado se subirem pra top 5
- Roda análise on-page Rankz nas URLs ranqueando
- Cruza gaps × volume pra priorizar 3 ações
- Devolve estimativa de esforço em horas pra cada ação

## Por que isso importa

Subir uma keyword da página 2 (posição 8-20) pra página 1 (top 5) é tipicamente **5x mais barato** que criar conteúdo novo. CTR em posição 5 é ~6% vs ~0.5% em posição 12. Pra a mesma impressão, o tráfego sobe 12x.

Essa skill mostra exatamente quais keywords estão nessa zona e o que fazer.

## Demo

Pergunta no Claude: *"que keywords são quick wins no meu domínio?"*

Resposta em ~90s: top 20 keywords, gaps on-page, 3 ações priorizadas com estimativa de esforço.

## Como instalar

### Opção 1: Claude.ai (web/desktop)

1. Conecte os MCPs SEO Data e Rankz nas suas integrações
2. Vincule seu domínio do Search Console em https://seo.marfin.co/connect
3. Suba esse repo como skill personalizada
4. Pergunte "que keywords são quick wins?" pro Claude

### Opção 2: Claude Code

```bash
git clone https://github.com/marfin-lab/skills-marfin-keyword-opportunity.git ~/.claude/skills/marfin-keyword-opportunity
```

E configure os MCPs SEO Data e Rankz no seu `~/.claude/mcp.json`.

## Pré-requisitos

- Conta SEO Data (free funciona pra 1 domínio): https://seo.marfin.co
- Conta Rankz (free funciona pra 3 análises/mês): https://rankz.marfin.co
- Domínio com Search Console verificado
- 90+ dias de histórico no GSC (mínimo pra resultado confiável)

## Casos de uso

- Priorização de otimização on-page sem precisar produzir conteúdo
- Plano de SEO técnico pro próximo trimestre
- Justificar internamente investimento em SEO
- Recuperação de ranking pós-update de algoritmo

## Roadmap

- [x] V1: top 20 keywords + diagnóstico on-page + 3 ações
- [ ] V2: incluir benchmarks de CTR por nicho (não só industry average)
- [ ] V3: integração com `marfin-monthly-seo-report` pra tracking automático

## Licença

MIT. Use, modifique, redistribua. Cite a Marfin se publicar derivada.

## Outras Skills da Marfin

| Skill | O que faz |
|---|---|
| [marfin-seo-quickaudit](https://github.com/marfin-lab/skills-marfin-seo-quickaudit) | Auditoria SEO de qualquer URL em 60s |
| [marfin-linkedin-postmortem](https://github.com/marfin-lab/skills-marfin-linkedin-postmortem) | Diagnóstico dos seus últimos 30 posts no LinkedIn |
| [marfin-cnpj-dossie](https://github.com/marfin-lab/skills-marfin-cnpj-dossie) | Dossiê completo de qualquer CNPJ brasileiro |

Catálogo completo: https://marfin.co/skills

---

Feito por [Marfin Co.](https://marfin.co) — venture builder de produtos com IA.
