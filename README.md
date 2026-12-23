# Currículo Unificado — Opção C (Híbrido Leve)

Repositório pessoal para manter o currículo em uma **única fonte da verdade** (`cv_pt.yaml` e `cv_en.yaml`) e sincronizar LinkedIn, Indeed, Lattes, GitHub e site pessoal.

## Estrutura dos arquivos

* `cv_pt.yaml` — Fonte mestre em português (formato RenderCV).

* `cv_en.yaml` — Fonte mestre em inglês (formato RenderCV).

* `cv_pt.pdf` / `cv_en.pdf` — Versões em PDF prontas para envio.

* `SYNC.md` — Auditoria de divergências e checklist de atualização por plataforma.

* `github_profile_readme.md` — Modelo para o repositório especial `raflisboa/raflisboa`.

## Fluxo de atualização

1. Edite apenas `cv_pt.yaml` e `cv_en.yaml`.

2. Gere os novos PDFs com o RenderCV:

```
pip install "rendercv[full]"
rendercv render cv_pt.yaml
rendercv render cv_en.yaml

```

3. Use o `SYNC.md` como checklist para replicar mudanças em LinkedIn, Indeed, Lattes e no site (`https://raflisboa.github.io`).

4. Para auditorias futuras, exporte o PDF do LinkedIn, Indeed e Lattes e peça um *diff* semântico contra `cv_pt.yaml`.