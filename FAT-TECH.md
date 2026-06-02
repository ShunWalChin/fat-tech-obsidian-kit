# fat-tech-obsidian-kit — Notas do rebrand FAT Tech

> Trabalho derivativo MIT do [obsidian-master-kit original](https://github.com/melgarafael/obsidian-master-kit) de Rafael Melgaco. Rebrand e manutenção por [Walfredo Figueiredo Neto](https://www.linkedin.com/in/walfredo-figueiredo-neto-2a04105b/) / [FAT Tech](https://fattech.com.br).

---

## Por que existe este fork

A FAT Tech usa Obsidian como repositório de conhecimento operacional: documentação de cliente, transcrições de reunião, runbooks de implantação de agentes, brand-voice por vertical. O `obsidian-master-kit` original já é PT-BR nativo e atende exatamente esse caso — então o fork existe por 3 razões:

1. **Continuidade e suporte ativo** — manter o kit vivo enquanto o original consolida v1.
2. **Endurecimento de segurança** — `pip-audit` no CI, gitleaks, validação de path nos hooks.
3. **Integração com o stack FAT Tech** — fluxos prontos para conectar com `fat-tech-tino` (curadoria) e `fat-tech-growthOS` (produção). O vault que esse kit cria é o mesmo onde `fat-tech-tino` lê.

## O que mudou

| Item | Antes | Agora |
|---|---|---|
| `pyproject.toml#name` | `obsidian-master-kit` | `fat-tech-obsidian-kit` |
| `pyproject.toml#version` | `0.1.0` | `1.0.0` |
| Author | Rafael Melgaco | Walfredo Figueiredo Neto (maintainer) |
| Repo | melgarafael/obsidian-master-kit | ShunWalChin/fat-tech-obsidian-kit |
| LICENSE | MIT | MIT com dupla atribuição |
| README | original | Cabeçalho FAT Tech + integração com Tino/growthOS |
| FAT-TECH.md | — | Este arquivo |
| docs/USE-CASES-FAT-TECH.md | — | 5 cenários reais |
| docs/SECURITY.md | — | Política de segurança |
| .github/workflows/ci.yml | — | pip-audit + gitleaks + ruff |

## Compatibilidade com obsidian-master-kit upstream

100% compatível. Os skills do Claude Code (`/obsidian:*`) mantêm os nomes. Vaults criados pelo original funcionam no fork e vice-versa.

## Integração com os outros 2 forks FAT Tech

```
fat-tech-obsidian-kit                fat-tech-tino                fat-tech-growthOS
─────────────────────                ──────────────                ──────────────────
cria estrutura do vault   ─────►     lê fontes RSS                 consome favoritos
+ memória persistente              + ranqueia notícias             + gera conteúdo
                                   + escreve no vault              + publica
```

O vault criado pelo `fat-tech-obsidian-kit` é o mesmo onde `fat-tech-tino` opera. O `fat-tech-growthOS` lê dele via `--source` ou via os comandos `/grow research <arquivo>`.

## Contato

- Mantenedor: [Walfredo Figueiredo Neto](https://www.linkedin.com/in/walfredo-figueiredo-neto-2a04105b/)
- FAT Tech: [fattech.com.br](https://fattech.com.br) · WhatsApp [wa.me/15559098369](https://wa.me/15559098369)
- Issues: [github.com/ShunWalChin/fat-tech-obsidian-kit/issues](https://github.com/ShunWalChin/fat-tech-obsidian-kit/issues)

<sub>Original por [Rafael Melgaco](https://github.com/melgarafael). Rebrand FAT Tech por Walfredo Figueiredo Neto, 2026.</sub>
