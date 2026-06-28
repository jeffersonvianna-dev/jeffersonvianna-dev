# Jefferson Vianna — Cactus Tech / DIAVAL (SEDUC-SP)

Construo dashboards e pipelines de dados para avaliação educacional na rede estadual de São Paulo (SEDUC-SP), no contexto da DIAVAL. Foco em Prova Paulista, SARESP, currículo priorizado e ferramentas internas — do ETL à publicação web.

## Projetos ativos

### Prova Paulista
| Projeto | O que é | Stack |
|---|---|---|
| [ppb1](https://github.com/jeffersonvianna-dev/ppb1) | Dashboard de inserção de cartões-resposta — B1/2026 | React · Vite · TS · Supabase · Vercel |
| [ppb2](https://github.com/jeffersonvianna-dev/ppb2) | Dashboard de inserção de cartões-resposta — B2/2026 (lê CSV) | React · Vite · TS · Vercel |
| [sap-pp2026-b1](https://github.com/jeffersonvianna-dev/sap-pp2026-b1) | Relatórios de qualidade de itens — PP 2026 (SAP) | HTML · psicometria |

### SARESP
| Projeto | O que é | Stack |
|---|---|---|
| [saresp-serie-historica](https://github.com/jeffersonvianna-dev/saresp-serie-historica) | Painel da série histórica do SARESP | HTML |
| [saresp-escopo-dashboard](https://github.com/jeffersonvianna-dev/saresp-escopo-dashboard) | SARESP 2025 × Escopo-Sequência — análise de descritores | React · Vite · Supabase |

### Guia / Currículo
| Projeto | O que é | Stack |
|---|---|---|
| [guia-priorizado-2026](https://github.com/jeffersonvianna-dev/guia-priorizado-2026) | Guia do Currículo Priorizado 2026 (monorepo) | React · Vite · Supabase · Vercel |

### Design System / Hub
| Projeto | O que é | Stack |
|---|---|---|
| [design-system](https://github.com/jeffersonvianna-dev/design-system) | Design System — Cactus Tech / SEDUC-SP (npm no GitHub Packages) | React · TS · npm |
| [diaval-hub](https://github.com/jeffersonvianna-dev/diaval-hub) | Hub de acesso rápido aos painéis da DIAVAL | React · Vercel |

---

**Padrões dos projetos:** React + Vite + TypeScript · Supabase (chave anon + RLS) · deploy na Vercel · ETL e scripts em Python/uv. Dados pesados/microdados ficam no **Databricks** (SEDUC); o Supabase guarda só o essencial **agregado**.
