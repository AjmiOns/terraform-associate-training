<div align="center">

# Terraform Associate (004) Study Hub

**Notes, cheatsheets, quizzes and a study tracker for the HashiCorp Terraform Associate certification.**

[![Live site](https://img.shields.io/badge/live%20site-vercel-000?logo=vercel&logoColor=white)](https://terraform-associate-training.vercel.app/)
[![Terraform](https://img.shields.io/badge/Terraform-004-7B42BC?logo=terraform&logoColor=white)](https://developer.hashicorp.com/terraform/tutorials/certification-004)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![Quizzes](https://img.shields.io/badge/quizzes-6%20x%2025%20questions-2ea44f)](https://terraform-associate-training.vercel.app/quiz/index.html)

[**Open the site**](https://terraform-associate-training.vercel.app/) · [Course notes](https://terraform-associate-training.vercel.app/courses.html) · [Cheatsheets](https://terraform-associate-training.vercel.app/cheatsheets.html) · [Quizzes](https://terraform-associate-training.vercel.app/quiz/index.html)

![Study tracker dashboard](docs/screenshots/dashboard.png)

</div>

## About

I am preparing for the Terraform Associate (004) exam alongside my university Infrastructure as Code course. This repository holds everything I use to study, and the site publishes it in one place:

- **Course notes**: chapter notes written in my own words, readable in the browser or as PDF.
- **Cheatsheets**: one-to-four page quick references per chapter.
- **Quizzes**: 25 original exam-style questions per chapter, with an instant right or wrong answer and the reason after every click, plus a flashcard mode.
- **Study tracker**: a 21-session, three-week plan with per-session timers, an exam-readiness checklist and a mock-exam score log. Progress is saved in the browser.
- **Hands-on labs**: self-contained Terraform labs that end with `terraform destroy`.

## Progress

| # | Chapter | Notes | Quiz | Lab | Done |
|---|---|---|---|---|---|
| 01 | Intro to IaC and first deployment | ✅ | [Take quiz](https://terraform-associate-training.vercel.app/quiz/introduction.html) | ✅ | ✅ |
| 02 | Terraform workflow and resource management | ✅ | [Take quiz](https://terraform-associate-training.vercel.app/quiz/workflow.html) | ⬜ | ⬜ |
| 03 | Variables, outputs and modules | ✅ | [Take quiz](https://terraform-associate-training.vercel.app/quiz/variables-modules.html) | ⬜ | ⬜ |
| 04 | Providers, versions and detailed logging | ✅ | [Take quiz](https://terraform-associate-training.vercel.app/quiz/providers-versions.html) | ⬜ | ⬜ |
| 05 | Terraform configuration and HCP Terraform | ✅ | [Take quiz](https://terraform-associate-training.vercel.app/quiz/configuration-hcp.html) | ⬜ | ⬜ |
| 06 | State, backends and infrastructure maintenance | ✅ | [Take quiz](https://terraform-associate-training.vercel.app/quiz/state-backends.html) | ⬜ | ⬜ |
| 07 | *To be added* | ⬜ | ⬜ | ⬜ | ⬜ |

## Repository structure

| Path | Content |
|---|---|
| `course/` | Chapter notes (PDF) |
| `cheatsheets/` | Quick references (PDF) |
| `labs/` | Hands-on labs, each with its own `provider.tf` and state |
| `website/` | The study site: Bootstrap 5.3 and plain JavaScript, no framework |
| `tools/` | `build-site.js` assembles the site, `validate-quizzes.js` checks quiz data |
| `docs/` | Screenshots and project documentation |
| `vercel.json` | Build settings for the Vercel deployment |

## Run the site locally

Requires Node.js 18 or later.

```bash
node tools/validate-quizzes.js   # check quiz data and library files
node tools/build-site.js         # assemble _site/
npx serve _site                  # or: python -m http.server -d _site 8080
```

Deployment: Vercel runs `node tools/build-site.js` and serves `_site/` (see `vercel.json`). More detail in [SITE.md](SITE.md).

## Add content

- **A quiz:** add `website/data/quizzes/<id>.js`, a page `website/quiz/<id>.html`, and one entry in `website/assets/js/quizzes.js`.
- **A chapter:** put the PDFs in `course/` and `cheatsheets/`, then add one entry to `website/assets/js/library.js`.

`node tools/validate-quizzes.js` fails if a quiz has fewer than 20 questions, a missing explanation or an invalid answer index.

## Rules

- Never commit credentials or `*.tfstate` files.
- Run `terraform fmt` and `terraform validate` before every commit.
- Every lab ends with `terraform destroy`.
- Commit messages: `lab01: add provider config`, `course01: add notes`.

## Disclaimer

This is an independent study project. It is not affiliated with or endorsed by HashiCorp. The quiz questions are original and written to match the published exam objectives. For official examples, see the [HashiCorp sample questions](https://developer.hashicorp.com/terraform/tutorials/certification/associate-questions).

## Author

**Ajmi Ons**<br>
Cloud Infrastructure Management Engineering Student at TEK-UP University, Tunisia.

- 🐙 GitHub: [AjmiOns](https://github.com/AjmiOns)
- 💼 LinkedIn: [Ons Ajmi](https://www.linkedin.com/in/ons-ajmi--/)
