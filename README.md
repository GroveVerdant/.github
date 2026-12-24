# GroveVerdant/.github

Repositório especial da organização: perfil público e workflows reutilizáveis chamados pelos demais repositórios.

| Workflow | Uso |
| --- | --- |
| `.github/workflows/commit-embed.yml` | Publica um embed no Discord por commit a cada push. Requer o secret `DISCORD_COMMIT_WEBHOOK` no repositório chamador (ou `secrets: inherit` de um secret de organização). |
