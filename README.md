<div align="center">
    <a href="https://cycle-orm.dev" target="_blank">
        <picture>
            <source media="(prefers-color-scheme: dark)" srcset="https://github.com/cycle/.github/blob/main/logo/logo-dark-theme.png?raw=true">
            <img width="50%" align="center" src="https://github.com/cycle/.github/blob/main/logo/logo-light-theme.png?raw=true" alt="Cycle ORM Logo">
        </picture>
    </a>
</div>

<p align="center">AI agent skills for Cycle ORM</p>

<div align="center">

[![Documentation](https://img.shields.io/badge/Documentation-blue?style=for-the-badge&logo=gitbook&logoColor=white)](https://cycle-orm.dev/docs)
[![Sponsor](https://img.shields.io/static/v1?style=for-the-badge&label=&message=Sponsor&logo=githubsponsors&logoColor=white&color=%23EA4AAA)](https://github.com/sponsors/cycle)

</div>

<br />

This package ships [Agent Skills](https://agentskills.io) that teach coding agents such as Claude Code and Codex to build PHP applications on [Cycle ORM](https://cycle-orm.dev) 2.x.

## Get Started

### Installation

```bash
composer require --dev cycle/skills
```

[![Latest Version on Packagist](https://img.shields.io/packagist/v/cycle/skills.svg?style=flat-square&logo=packagist)](https://packagist.org/packages/cycle/skills)
[![License](https://img.shields.io/packagist/l/cycle/skills.svg?style=flat-square)](LICENSE.md)
[![Total Downloads](https://img.shields.io/packagist/dt/cycle/skills.svg?style=flat-square)](https://packagist.org/packages/cycle/skills/stats)

## Skills

| Skill | Use it when |
|---|---|
| `cycle-orm-attributes` | Mapping PHP classes to tables with `cycle/annotated` attributes: entities, columns and typecasts, relations, STI/JTI inheritance, embeddables, indexes and foreign keys, and entity behaviors (timestamps, soft delete, optimistic lock, hooks, UUIDs). |
| `cycle-orm` | Working with the ORM at runtime: bootstrapping, querying through Repository and Select, persisting with EntityManager, custom repositories, scopes, mappers and typecasters, the compiled schema, and runtime or schema-build errors. |

## Agent skills

Cycle ORM comes with the `cycle-orm` and `cycle-orm-attributes` [Agent Skills](https://agentskills.io)
for coding agents such as Claude Code and Codex, so an agent can map entities with attributes,
bootstrap the ORM, query and persist entities, write custom repositories, scopes, mappers and
typecasters, and debug schema errors.

Install the [llm/skills](https://github.com/roxblnfk/skills) Composer plugin:

```bash
composer require --dev llm/skills
```

On every `composer install` and `update` the plugin copies the skills of the project's
packages into `.agents/skills/`, so they match the installed version of `cycle/skills`. The
first time, it offers to link them into the agent directories the project has, such as
`.claude/skills/` for Claude Code.

### Set up by hand

If you skipped the first-run offer or installed with `--no-interaction`, create
`skills.json` next to `composer.json` and run `composer skills:update`. A
`.claude/skills/` that already holds files has to be moved out of the way first.

```json
{"aliases": [".claude/skills"]}
```

`composer skills:show` lists the skills found and where they come from.
