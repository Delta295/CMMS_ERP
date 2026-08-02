# CLAUDE.md

Guidance for AI assistants (and humans) working in the **CMMS_ERP** repository.

## What this project is

CMMS_ERP is intended as a **CMMS/ERP system for wind and solar (photovoltaic)
energy asset management** — per the README: *"Gestión eólica y fotovoltaica"*
(wind and photovoltaic management). A CMMS (Computerized Maintenance Management
System) typically tracks assets, work orders, preventive maintenance schedules,
spare-parts inventory, and technicians; the ERP scope extends that toward
broader operations management.

> **Current state:** this repository is **empty apart from `README.md`**. No
> application code, framework, build tooling, or technology stack has been
> committed yet. Everything below describes the intended purpose and the
> conventions to follow as the codebase is created — do not assume any feature
> or stack exists until you see it in the tree.

## Repository layout

```
README.md    # One-line project description (Spanish)
CLAUDE.md    # This file
```

That is the entire repository today.

## Language

The project description is in **Spanish**. Domain terminology (eólica =
wind, fotovoltaica = photovoltaic, mantenimiento = maintenance, orden de
trabajo = work order) will likely be Spanish. Match the maintainer's language
in comments and commit messages; when in doubt, prefer Spanish to stay
consistent with the README and the sibling `Hook_SL` repo.

## Getting started (for the first code contribution)

Because no stack is chosen yet, the first substantive change should:

1. **Pick and document the stack** (language, framework, database, package
   manager) and record it here in this file.
2. **Add the build/run/test commands** to this file so future sessions don't
   have to rediscover them.
3. **Add appropriate ignore rules** (`.gitignore`) for the chosen toolchain.

Until then, there are no build, run, lint, or test commands to run.

## Git workflow for AI assistants

- Do all work on the designated feature branch; never push directly to `main`.
- Use clear, descriptive commit messages.
- Do **not** open a pull request unless explicitly asked.

## Related repository

A sibling repository, **Hook_SL** (a .NET 8 service scaffold), exists under the
same owner and may become a component of this system. Coordinate conventions
between the two if they are meant to integrate.

## Keeping this file current

This document is a placeholder that outlines intent. **Update it as soon as real
structure lands** — replace the "current state" note with the actual
architecture, module map, stack, and workflows once code is added.
