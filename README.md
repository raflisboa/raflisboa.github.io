# Currículo Unificado (Fonte Mestre) — Rafael Lisboa

**Status:** Ativo · **CI:** GitHub Actions · **Build:** RenderCV / Typst · **Licença:** MIT

## Objetivo

Centralizar o currículo profissional em uma única fonte da verdade (`cv_pt.yaml` e `cv_en.yaml`), gerando automaticamente as versões em PDF (PT-BR e EN) prontas para envio e servindo de referência de sincronização para LinkedIn, Indeed, Lattes, GitHub e site pessoal.

## Arquitetura e tecnologias

- **Fonte mestre:** arquivos YAML estruturados no padrão **RenderCV**.
- **Motor de geração:** RenderCV com **Typst** (tema `engineeringresumes`, fonte `Lato`, formato A4, 3 páginas por idioma).
- **Automação (CI):** workflow do GitHub Actions em `.github/workflows/build-cv.yml`, responsável por recompilar e publicar os PDFs após alterações nos arquivos YAML.
- **Hospedagem:** GitHub Pages servido a partir da branch `master`.

## Estrutura do repositório

```text
.
├── .github/workflows/   # Pipeline automatizado de geração dos PDFs (build-cv.yml)
├── banner.png           # Imagem de destaque
├── cv_en.pdf            # Versão compilada do currículo em inglês (3 páginas A4)
├── cv_en.yaml           # Fonte mestre em inglês (RenderCV)
├── cv_pt.pdf            # Versão compilada do currículo em português (3 páginas A4)
├── cv_pt.yaml           # Fonte mestre em português (RenderCV)
├── LICENSE              # Licença MIT
├── README.md            # Documentação do repositório
└── SYNC.md              # Checklist de auditoria e sincronização entre plataformas
```

## Como executar e publicar

1. Edite apenas os arquivos fonte `cv_pt.yaml` e `cv_en.yaml`.
2. Faça push na branch `master` para acionar automaticamente o workflow `.github/workflows/build-cv.yml` no GitHub Actions, que gera e atualiza `cv_pt.pdf` e `cv_en.pdf`.
3. Caso deseje compilar localmente para validação prévia:

```bash
pip install "rendercv[full]"
rendercv render cv_pt.yaml
rendercv render cv_en.yaml
```

4. Utilize o arquivo `SYNC.md` como checklist para replicar atualizações em LinkedIn, Indeed, Lattes, `raflisboa/cv` e `raflisboa/site`.

## Links úteis

- **Currículo em PDF (PT-BR):** [raflisboa.github.io/cv_pt.pdf](https://raflisboa.github.io/cv_pt.pdf)
- **Currículo em PDF (EN):** [raflisboa.github.io/cv_en.pdf](https://raflisboa.github.io/cv_en.pdf)
- **Currículo web:** [raflisboa.github.io/cv](https://raflisboa.github.io/cv/)
- **Portfólio:** [raflisboa.github.io/site](https://raflisboa.github.io/site/)

## Licença e contato

Distribuído sob a licença **MIT** (consulte `LICENSE`).

- **E-mail:** rafael.lisboa0@gmail.com
- **LinkedIn:** [linkedin.com/in/raflisboa](https://www.linkedin.com/in/raflisboa/)
