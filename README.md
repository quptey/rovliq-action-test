# rovliq-action-test

Independent integration test of the [ROVLIQ](https://github.com/quptey/rovliq) GitHub Action, installed the way any third-party repository would: `uses: quptey/rovliq@v0`, no secrets.

The agent configuration files here are **test fixtures** (adapted from ROVLIQ's demo scenarios). ROVLIQ only reads them; nothing in this repository is executed, and the URLs use the reserved `.invalid` / `example` domains.

- Workflow: [.github/workflows/rovliq.yml](.github/workflows/rovliq.yml) — runs on push to `main` and on pull requests, posts one PR comment, writes the job summary and uploads SARIF to code scanning.
- `fail-on: never` so findings do not block this test repository.

Do not copy the fixture configuration into a real project.
