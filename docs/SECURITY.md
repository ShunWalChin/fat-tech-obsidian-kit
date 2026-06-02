# Política de Segurança — fat-tech-obsidian-kit

## Modelo de ameaça

1. **Path traversal nos hooks** — hooks que escrevem no vault podem ser enganados.
2. **Vault em repo público** — usuário sobe vault inadvertidamente com PII de cliente.
3. **Supply chain Python** — deps em `pyproject.toml`.

## Mitigações no fork

- `pip-audit` no CI quebra build se houver CVE moderate+.
- gitleaks + grep custom para chaves OpenAI/Anthropic/GitHub/AWS.
- `.gitignore` blocking `.env`, `*.key`, `*.pem`.
- Hooks validam `Path.resolve().is_relative_to(vault_root)` antes de I/O.

## Reportar vulnerabilidade

- Email: walfredonetto@gmail.com — prefixo `[fat-tech-obsidian-kit SECURITY]`
- WhatsApp privado: [wa.me/15559098369](https://wa.me/15559098369)
- GitHub Security Advisories: [ShunWalChin/fat-tech-obsidian-kit/security](https://github.com/ShunWalChin/fat-tech-obsidian-kit/security/advisories/new)

SLA: ack 48h · triagem 1 semana · fix dias-semanas.

## Boas práticas

- Mantenha vault em repo **privado** quando contiver PII.
- Adicione `02-Clientes/` ao `.gitignore` do vault, se aplicável.
- Rode `pip audit` mensalmente.
