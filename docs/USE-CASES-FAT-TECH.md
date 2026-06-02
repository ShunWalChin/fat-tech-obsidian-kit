# 5 casos de uso reais do fat-tech-obsidian-kit na FAT Tech

> Como a FAT Tech usa o kit no dia a dia da operação.

---

## Caso 1 — Vault corporativo da agência

Vault central com:
- `02-Clientes/` (1 pasta por cliente, com brand-voice, contratos, histórico)
- `03-Operação/` (runbooks de implantação WhatsApp+RAG, playbooks)
- `04-Projetos/` (1 pasta por projeto ativo)
- `05-Conhecimento/` (transcrições, papers, decks de cliente)

Setup: `/obsidian:setup ~/FAT-Tech-Vault`. Onboarding em <10 min.

## Caso 2 — Vault de consultoria por cliente

Cada cliente da FAT Tech ganha vault próprio. Isolamento de dados, brand-voice por cliente, histórico técnico separado. Para cliente "Bella Vita":

```bash
/obsidian:setup ~/clientes/bella-vita/Vault
# Tom: acolhedor / saúde estética / interior MG
```

## Caso 3 — Onboarding de novo membro de time

Novo dev/marketeiro entra: clone do vault corporativo + `/obsidian:setup --as readonly` cria sandbox pessoal espelhada. Pessoa lê os runbooks, anota dúvidas em `01-Inbox/`, e os sócios revisam.

## Caso 4 — Repositório de prompts/skills

A FAT Tech mantém biblioteca interna de prompts testados em produção (cada um com métrica de custo + qualidade). O vault organiza em `Prompts/{vertical}/{caso-uso}.md`. O `fat-tech-growthOS` lê dali para reaproveitar.

## Caso 5 — Memória de longo prazo para Claude Code

O kit cria `MEMORY.md` index + arquivos por entidade. Claude Code lê isso entre sessões = "memória persistente" que não some quando você fecha o terminal. A FAT Tech mantém memórias de:
- Cliente: contexto comercial e histórico
- Vertical: o que funciona/falha em imobiliária vs. clínica vs. advocacia
- Stack: decisões técnicas e por quê

---

## Integração com fat-tech-tino e fat-tech-growthOS

Os 3 forks compartilham o mesmo vault — o kit cria a estrutura, o Tino popula `Tino/novidades/`, o growthOS consome via `/grow research`. Loop completo curadoria → memória → produção.
