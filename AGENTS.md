# AGENTS.md

## Repository overview

This repository hosts IBM Business Automation Manager Open Editions (BAMOE) Accelerators: project templates that turn folders of Workflows (BPMN), Decisions (DMN), and Rules (DRL) into buildable, testable, deployable Business Service projects.

## Branching model

- Each Accelerator lives in its own branch, named `{version}-{framework}-{name}` (e.g. `9.2.1-ibm-0003-quarkus-full`, `9.2.1-ibm-0003-spring-boot-dmn`).
- The `main` branch is not used for development and hosts no Accelerators. It contains only repository-level files such as `README.md` and this file.
- Accelerator changes belong on the relevant accelerator branch, not on `main`.

## Guidelines for agents

- Read `README.md` before making changes.
- Keep changes minimal and focused on the request.
- Never commit secrets, credentials, or `.env` files.
- Follow the existing conventions of the branch you are working on.
