# Triagem SonarCloud — marlon-costa-dc/dc-scripts

Gerado do dump da plataforma SonarCloud (2026-08-06).

Bead de rastreio: `ai-hub-31k0.6`

## Resumo

**127 issues** — BLOCKER 0, CRITICAL 7, MAJOR 112, MINOR 8
Tipos: VULNERABILITY 13, BUG 0, CODE_SMELL 114

| regra | issues |
|---|---|
| `shelldre:S7682` | 81 |
| `shelldre:S7679` | 18 |
| `shell:S6506` | 13 |
| `shelldre:S131` | 7 |
| `shelldre:S1481` | 5 |
| `shelldre:S1192` | 3 |

## Issues

Coluna **Decisão**: `corrigir` / `falso-positivo` / `risco-aceito`.

| # | sev | tipo | regra | componente | linha | Decisão |
|---|---|---|---|---|---|---|
| 1 | CRITICAL | CODE_SMELL | `shelldre:S131` | `bin/completions/dcx.bash` | 15 | |
| 2 | CRITICAL | CODE_SMELL | `shelldre:S131` | `install.sh` | 71 | |
| 3 | CRITICAL | CODE_SMELL | `shelldre:S131` | `lib/core.sh` | 95 | |
| 4 | CRITICAL | CODE_SMELL | `shelldre:S131` | `lib/report.sh` | 179 | |
| 5 | CRITICAL | CODE_SMELL | `shelldre:S131` | `lib/report.sh` | 229 | |
| 6 | CRITICAL | CODE_SMELL | `shelldre:S131` | `lib/report.sh` | 246 | |
| 7 | CRITICAL | CODE_SMELL | `shelldre:S131` | `lib/update.sh` | 98 | |
| 8 | MAJOR | VULNERABILITY | `shell:S6506` | `install.sh` | 87 | |
| 9 | MAJOR | VULNERABILITY | `shell:S6506` | `install.sh` | 89 | |
| 10 | MAJOR | VULNERABILITY | `shell:S6506` | `install.sh` | 173 | |
| 11 | MAJOR | VULNERABILITY | `shell:S6506` | `install.sh` | 190 | |
| 12 | MAJOR | VULNERABILITY | `shell:S6506` | `install.sh` | 192 | |
| 13 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config.sh` | 232 | |
| 14 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config.sh` | 323 | |
| 15 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config.sh` | 402 | |
| 16 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/config.sh` | 471 | |
| 17 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/core.sh` | 91 | |
| 18 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/core.sh` | 105 | |
| 19 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/core.sh` | 112 | |
| 20 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/core.sh` | 123 | |
| 21 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/core.sh` | 145 | |
| 22 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/core.sh` | 217 | |
| 23 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/core.sh` | 249 | |
| 24 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/core.sh` | 262 | |
| 25 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 73 | |
| 26 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 93 | |
| 27 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 111 | |
| 28 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 123 | |
| 29 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 136 | |
| 30 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 137 | |
| 31 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 138 | |
| 32 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 139 | |
| 33 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 140 | |
| 34 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 141 | |
| 35 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 144 | |
| 36 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 145 | |
| 37 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 182 | |
| 38 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 211 | |
| 39 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 227 | |
| 40 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 235 | |
| 41 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 243 | |
| 42 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 284 | |
| 43 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 292 | |
| 44 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 310 | |
| 45 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 319 | |
| 46 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/logging.sh` | 330 | |
| 47 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/parallel.sh` | 74 | |
| 48 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/parallel.sh` | 96 | |
| 49 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/parallel.sh` | 164 | |
| 50 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/parallel.sh` | 173 | |
| 51 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/parallel.sh` | 191 | |
| 52 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/plugin.sh` | 61 | |
| 53 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/plugin.sh` | 187 | |
| 54 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/plugin.sh` | 223 | |
| 55 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/report.sh` | 47 | |
| 56 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/report.sh` | 99 | |
| 57 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/report.sh` | 159 | |
| 58 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/report.sh` | 175 | |
| 59 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/report.sh` | 222 | |
| 60 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/report.sh` | 269 | |
| 61 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/report.sh` | 281 | |
| 62 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/report.sh` | 294 | |
| 63 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/report.sh` | 341 | |
| 64 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/report.sh` | 380 | |
| 65 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/report.sh` | 407 | |
| 66 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/report.sh` | 488 | |
| 67 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 114 | |
| 68 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 125 | |
| 69 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 135 | |
| 70 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 147 | |
| 71 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 163 | |
| 72 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 173 | |
| 73 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 186 | |
| 74 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 200 | |
| 75 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 212 | |
| 76 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 223 | |
| 77 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 233 | |
| 78 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 244 | |
| 79 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 253 | |
| 80 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 301 | |
| 81 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 313 | |
| 82 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/runtime.sh` | 325 | |
| 83 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/update.sh` | 29 | |
| 84 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/update.sh` | 41 | |
| 85 | MAJOR | VULNERABILITY | `shell:S6506` | `lib/update.sh` | 46 | |
| 86 | MAJOR | VULNERABILITY | `shell:S6506` | `lib/update.sh` | 48 | |
| 87 | MAJOR | CODE_SMELL | `shelldre:S7682` | `lib/update.sh` | 93 | |
| 88 | MAJOR | VULNERABILITY | `shell:S6506` | `lib/update.sh` | 187 | |
| 89 | MAJOR | VULNERABILITY | `shell:S6506` | `lib/update.sh` | 209 | |
| 90 | MAJOR | VULNERABILITY | `shell:S6506` | `lib/update.sh` | 211 | |
| 91 | MAJOR | VULNERABILITY | `shell:S6506` | `lib/update.sh` | 344 | |
| 92 | MAJOR | VULNERABILITY | `shell:S6506` | `lib/update.sh` | 346 | |
| 93 | MAJOR | CODE_SMELL | `shelldre:S7679` | `tests/test_config.sh` | 23 | |
| 94 | MAJOR | CODE_SMELL | `shelldre:S7679` | `tests/test_config.sh` | 28 | |
| 95 | MAJOR | CODE_SMELL | `shelldre:S7679` | `tests/test_core.sh` | 22 | |
| 96 | MAJOR | CODE_SMELL | `shelldre:S7679` | `tests/test_core.sh` | 27 | |
| 97 | MAJOR | CODE_SMELL | `shelldre:S7682` | `tests/test_helpers.sh` | 28 | |
| 98 | MAJOR | CODE_SMELL | `shelldre:S7679` | `tests/test_helpers.sh` | 30 | |
| 99 | MAJOR | CODE_SMELL | `shelldre:S7682` | `tests/test_helpers.sh` | 33 | |
| 100 | MAJOR | CODE_SMELL | `shelldre:S7679` | `tests/test_helpers.sh` | 35 | |
| 101 | MAJOR | CODE_SMELL | `shelldre:S7682` | `tests/test_helpers.sh` | 38 | |
| 102 | MAJOR | CODE_SMELL | `shelldre:S7682` | `tests/test_helpers.sh` | 54 | |
| 103 | MAJOR | CODE_SMELL | `shelldre:S7682` | `tests/test_helpers.sh` | 66 | |
| 104 | MAJOR | CODE_SMELL | `shelldre:S7682` | `tests/test_helpers.sh` | 78 | |
| 105 | MAJOR | CODE_SMELL | `shelldre:S7682` | `tests/test_helpers.sh` | 90 | |
| 106 | MAJOR | CODE_SMELL | `shelldre:S7682` | `tests/test_helpers.sh` | 101 | |
| 107 | MAJOR | CODE_SMELL | `shelldre:S7679` | `tests/test_logging.sh` | 22 | |
| 108 | MAJOR | CODE_SMELL | `shelldre:S7679` | `tests/test_logging.sh` | 27 | |
| 109 | MAJOR | CODE_SMELL | `shelldre:S7679` | `tests/test_parallel.sh` | 23 | |
| 110 | MAJOR | CODE_SMELL | `shelldre:S7679` | `tests/test_parallel.sh` | 28 | |
| 111 | MAJOR | CODE_SMELL | `shelldre:S7679` | `tests/test_plugin.sh` | 26 | |
| 112 | MAJOR | CODE_SMELL | `shelldre:S7679` | `tests/test_plugin.sh` | 31 | |
| 113 | MAJOR | CODE_SMELL | `shelldre:S7679` | `tests/test_report.sh` | 22 | |
| 114 | MAJOR | CODE_SMELL | `shelldre:S7679` | `tests/test_report.sh` | 27 | |
| 115 | MAJOR | CODE_SMELL | `shelldre:S7679` | `tests/test_runtime.sh` | 23 | |
| 116 | MAJOR | CODE_SMELL | `shelldre:S7679` | `tests/test_runtime.sh` | 28 | |
| 117 | MAJOR | CODE_SMELL | `shelldre:S7679` | `tests/test_update.sh` | 23 | |
| 118 | MAJOR | CODE_SMELL | `shelldre:S7679` | `tests/test_update.sh` | 28 | |
| 119 | MAJOR | VULNERABILITY | `shell:S6506` | `tests/test_update.sh` | 152 | |
| 120 | MINOR | CODE_SMELL | `shelldre:S1481` | `bin/completions/dcx.bash` | 5 | |
| 121 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/config.sh` | 520 | |
| 122 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/core.sh` | 137 | |
| 123 | MINOR | CODE_SMELL | `shelldre:S1481` | `lib/logging.sh` | 94 | |
| 124 | MINOR | CODE_SMELL | `shelldre:S1481` | `lib/logging.sh` | 94 | |
| 125 | MINOR | CODE_SMELL | `shelldre:S1481` | `lib/logging.sh` | 94 | |
| 126 | MINOR | CODE_SMELL | `shelldre:S1481` | `lib/plugin.sh` | 136 | |
| 127 | MINOR | CODE_SMELL | `shelldre:S1192` | `lib/update.sh` | 401 | |

## Como triar

1. **BLOCKER e CRITICAL primeiro**, e todo VULNERABILITY independente de severidade.
2. Classificar: **corrigir**, **falso-positivo** (marcar na plataforma SonarCloud com justificativa), **risco-aceito** (com prazo).
3. CODE_SMELL em volume alto sugere padrão — corrigir a causa raiz, não issue a issue.

Dados brutos: `~/sonarqube-violations/by-repo/marlon-costa-dc__dc-scripts.json`

