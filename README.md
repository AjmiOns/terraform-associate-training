# Terraform Certification Prep

Study notes, quizzes and hands-on labs while preparing for the HashiCorp Terraform Associate certification, alongside my university IaC course.

**Live site:** https://terraform-associate-training.vercel.app/

## Structure

| Folder | Content |
|---|---|
| `course/` | Chapter notes, written in my own words |
| `quiz/` | Comprehension questions and flashcards |
| `labs/` | Self-contained hands-on labs (each has its own `provider.tf` and state) |
| `cheatsheets/` | Quick references |

## Progress

| # | Chapter | Notes | Quiz | Lab | Done |
|---|---|---|---|---|---|
| 01 | Intro to IaC and first deployment | ✅ | [Take Quiz](https://terraform-associate-training.vercel.app/quiz/introduction.html) | ✅ | ✅ |
| 02 | Terraform workflow and resource management | ✅ | [Take Quiz](https://terraform-associate-training.vercel.app/quiz/workflow.html) | ⬜ | ⬜ |
| 03 | Variables, outputs and modules | ✅ | [Take Quiz](https://terraform-associate-training.vercel.app/quiz/variables-modules.html) | ⬜ | ⬜ |
| 04 | Providers, versions and detailed logging | ✅ | [Take Quiz](https://terraform-associate-training.vercel.app/quiz/providers-versions.html) | ⬜ | ⬜ |
| 05 | Terraform configuration and HCP Terraform | ✅ | [Take Quiz](https://terraform-associate-training.vercel.app/quiz/configuration-hcp.html) | ⬜ | ⬜ |
| 06 | State, backends and infrastructure maintenance | ✅ | [Take Quiz](https://terraform-associate-training.vercel.app/quiz/state-backends.html) | ⬜ | ⬜ |
| 07 | *To be added* | ⬜ | ⬜ | ⬜ | ⬜ |

## Rules

- Never commit credentials or `*.tfstate` files.
- Run `terraform fmt` and `terraform validate` before every commit.
- Every lab ends with `terraform destroy`.
- Commit messages: `lab01: add provider config`, `course01: add notes`.