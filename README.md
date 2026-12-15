<div align="center">

# Parakh

**परख** · */pə.rəkʰ/* · "to test, to assay"

**Evaluations for AI agents that the agents cannot rig.**

[![Status: research](https://img.shields.io/badge/status-research%20phase-orange)](Lab/PLAN.md)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-3776AB?logo=python&logoColor=white)](pyproject.toml)
[![uv](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/uv/main/assets/badge/v0.json)](https://github.com/astral-sh/uv)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

</div>

---

> [!IMPORTANT]
> Parakh is in the **research phase**. There is no usable API yet. See [`Lab/PLAN.md`](Lab/PLAN.md).

## What it is

<table>
<tr>
<td width="50%" valign="top">

### Sealed eval packs

Pre-built evals an agent can run but cannot read in full or edit.

</td>
<td width="50%" valign="top">

### An audit of agent-written evals

Parakh checks whether the evals an agent writes actually catch bugs.

</td>
</tr>
</table>

## Setup

```bash
git clone https://github.com/Harsidak/Parakh.git
cd Parakh
uv sync
```

## License

[MIT](LICENSE)
