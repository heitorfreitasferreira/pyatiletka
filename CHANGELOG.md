# Changelog

## Unreleased

### Features

* suporte ao Claude Code pelo mesmo pacote: plugin com servidor MCP, que expoe as 38 tools, e hooks de contexto e de espera do CI
* binario `pyatiletka`, com `mcp` para o servidor stdio e `hook <evento>` para os eventos do Claude Code
* vinculo por diretorio do projeto no Claude Code, porque o servidor MCP nao recebe identificador de sessao por chamada
* `PYATILETKA_STATE_DIR` e `PYATILETKA_TOOL_PREFIX` para ajustar o estado e o nome das tools no texto do agente
* suporte a opencode v1 e v2 no mesmo pacote, com o v2 registrando as tools por namespace
* opcoes do plugin no v2 via `plugins` do `opencode.json`, sobrepondo o ambiente
* vinculo de sessao no storage do v2, mantendo o arquivo no v1

### Code Refactoring

* tools em uma spec neutra, consumida por um adaptador v1 e um adaptador v2
* texto que aponta uma tool passa por `toolRef`, com prefixo por host

### Build System

* `@opencode/plugin` entra como dependencia e fica external no bundle
* `dist/cli.js`, o binario do servidor MCP e dos hooks, buildado com alvo node

## [2.6.0](https://github.com/heitorfreitasferreira/pyatiletka/compare/v2.5.0...v2.6.0) (2026-11-30)


### Features

* passa o id da sessao ao terminal do nvim ([a1f1b7d](https://github.com/heitorfreitasferreira/pyatiletka/commit/a1f1b7dc58ccaeaf1419845ec755e62569ac5db9))

## [2.5.0](https://github.com/heitorfreitasferreira/pyatiletka/compare/v2.4.0...v2.5.0) (2026-11-25)


### Features

* goal por issue, worktree e titulo no bind (opencode v2) ([eff358e](https://github.com/heitorfreitasferreira/pyatiletka/commit/eff358e45cb3e81095fd040f77de5374c6ba1175))

## [2.4.0](https://github.com/heitorfreitasferreira/pyatiletka/compare/v2.3.0...v2.4.0) (2026-11-06)


### Features

* correcoes de ergonomia, providers e tools de repositorio ([35905c4](https://github.com/heitorfreitasferreira/pyatiletka/commit/35905c49a1df434c13ca0b43dd15df0c3982f64e))

## [2.3.0](https://github.com/heitorfreitasferreira/pyatiletka/compare/v2.2.0...v2.3.0) (2026-11-06)


### Features

* issue_attach e closeHint no fechamento de issue e marco ([5171d2a](https://github.com/heitorfreitasferreira/pyatiletka/commit/5171d2a14298ce15d6bb661ec92c7c506513c20e))

## [2.2.0](https://github.com/heitorfreitasferreira/pyatiletka/compare/v2.1.1...v2.2.0) (2026-10-29)


### Features

* vinculo do Claude Code por sessao, nao por projeto ([831f104](https://github.com/heitorfreitasferreira/pyatiletka/commit/831f1040d17b890670d5b45448d2e524707aff5a))

## [2.1.1](https://github.com/heitorfreitasferreira/pyatiletka/compare/v2.1.0...v2.1.1) (2026-10-23)


### Bug Fixes

* vinculo do Claude Code separado por projeto com o estado do plugin ([609dc99](https://github.com/heitorfreitasferreira/pyatiletka/commit/609dc996116ff1103f293014cf88864b95d469da))

## [2.1.0](https://github.com/heitorfreitasferreira/pyatiletka/compare/v2.0.2...v2.1.0) (2026-10-22)


### Features

* Claude Code pelo mesmo pacote, com servidor MCP e hooks ([6b3ff77](https://github.com/heitorfreitasferreira/pyatiletka/commit/6b3ff770d2c7d7272505bec8ee9d454f27b0676c))


### Bug Fixes

* entrypoint v1 repassa as options do opencode.json ([02de25a](https://github.com/heitorfreitasferreira/pyatiletka/commit/02de25ae9e13efc03684dded65ecee30cc5291b1))

## [2.0.2](https://github.com/heitorfreitasferreira/pyatiletka/compare/v2.0.1...v2.0.2) (2026-10-09)


### Bug Fixes

* usa o directory real quando worktree e a raiz ([3ac29db](https://github.com/heitorfreitasferreira/pyatiletka/commit/3ac29dbe0925079765088c0cd0cf048f00e70c6a))

## [2.0.1](https://github.com/heitorfreitasferreira/pyatiletka/compare/v2.0.0...v2.0.1) (2026-10-08)


### Bug Fixes

* expor entrypoint server no package.json ([6c59442](https://github.com/heitorfreitasferreira/pyatiletka/commit/6c5944235c5e84b11d6fac96a3cb680d14c7598e))

## [2.0.0](https://github.com/heitorfreitasferreira/pyatiletka/compare/v1.0.0...v2.0.0) (2026-10-07)


### ⚠ BREAKING CHANGES

* `Config.provider` passa a ser opcional e `GitHost` ganha os metodos `getViewer` e `getRepo`.

### Features

* captura automatica de credencial e configuracao ([25bd55e](https://github.com/heitorfreitasferreira/pyatiletka/commit/25bd55e72de9fd3c21a58de9e596ff7254fd9fe7))
* suporte a opencode v1 e v2 no mesmo pacote ([73ca22f](https://github.com/heitorfreitasferreira/pyatiletka/commit/73ca22ff95f066fde025ec0bf37aff76d6a04843))


### Bug Fixes

* erro de proxy deixa de despejar HTML no output da tool ([453617f](https://github.com/heitorfreitasferreira/pyatiletka/commit/453617fc66a89fc5e5132ed860dd8be1b3a5c162))

## 1.0.0 (2026-10-07)


### ⚠ BREAKING CHANGES

* troca `Forge` por nomes sem marca
* prefixo das variaveis de ambiente passa a PYATILETKA_

### Features

* arquivos e diff de PR no contrato, e delete_branch no merge ([d981fbc](https://github.com/heitorfreitasferreira/pyatiletka/commit/d981fbc5537c484626ff8342b1218367642e9678))
* cliente HTTP, tipos normalizados e provider Gitea ([4f8817c](https://github.com/heitorfreitasferreira/pyatiletka/commit/4f8817c2c29747f765348e72c9306bb086c03d27))
* core de formatacao, template, marco, vinculo e contexto ([fb4d3c5](https://github.com/heitorfreitasferreira/pyatiletka/commit/fb4d3c59a4108c494e73af8442f2db7068b4d2e2))
* gate de prosa, config por env e resolucao de repo ([e80f392](https://github.com/heitorfreitasferreira/pyatiletka/commit/e80f392cab5df516a790fd71aa05dd7ce7217d16))
* ponto de entrada do plugin, com tools e os tres hooks ([8941292](https://github.com/heitorfreitasferreira/pyatiletka/commit/8941292b650dacca4c3632166f8caaa74247e046))
* provider GitHub por REST, com log de run via zip ([6eaf643](https://github.com/heitorfreitasferreira/pyatiletka/commit/6eaf643285795d705951bab5e23f52a4ec9b08ff))
* tools de branch, com a ordem de promocao configuravel ([e390c2b](https://github.com/heitorfreitasferreira/pyatiletka/commit/e390c2b71e6b45f6888eeefaf6271185d3ed0c3d))
* tools de issue e marco, e um Forge em memoria para testar ([83eb262](https://github.com/heitorfreitasferreira/pyatiletka/commit/83eb262bfa51aa9e914ee57310188f2eab83065b))
* tools de pipeline e a espera automatica depois do push ([e2c6b46](https://github.com/heitorfreitasferreira/pyatiletka/commit/e2c6b46738786e4e97544783130da42ed4736e3d))
* tools de pull request, com a porta de CI verde ([8058fed](https://github.com/heitorfreitasferreira/pyatiletka/commit/8058fed372bc73b0b0ad81930f34bc08a6fdce53))


### Bug Fixes

* artefato publicavel com declaracoes e versao ([58bbc90](https://github.com/heitorfreitasferreira/pyatiletka/commit/58bbc9061fd95d4c4e13154c1a9f3f05be8e3b0e))
* branch_promote cria a branch de destino, e compare nomeia a que falta ([355cbbe](https://github.com/heitorfreitasferreira/pyatiletka/commit/355cbbefbd23c90f87e1edfb3b83328ff437f98a))
* compare do Gitea 1.27 e ci_runners de conta de usuario ([251d7f6](https://github.com/heitorfreitasferreira/pyatiletka/commit/251d7f6d9ded20a4df86000b29e4d949536eb2b9))


### Code Refactoring

* prefixo das variaveis de ambiente passa a PYATILETKA_ ([a92ad81](https://github.com/heitorfreitasferreira/pyatiletka/commit/a92ad8110a7017fbe45f7886ee37d84dc93783be))
* troca `Forge` por nomes sem marca ([05dd9f7](https://github.com/heitorfreitasferreira/pyatiletka/commit/05dd9f786830684ff53b26833c501f883804653a))

## Changelog

All notable changes to this project will be documented here by Release Please.
