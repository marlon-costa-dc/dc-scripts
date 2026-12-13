# Triagem SonarCloud — marlon-costa-dc/dc-scripts

Gerado do dump da plataforma SonarCloud (2026-08-06).

Bead: `ai-hub-31k0.6`

## Resumo

**127 issues** — BLOCKER 0, CRITICAL 7, MAJOR 112, MINOR 8
Tipos: VULNERABILITY 13, BUG 0, CODE_SMELL 114 · **Debt total: 714min**

| regra | issues |
|---|---|
| `shelldre:S7682` | 81 |
| `shelldre:S7679` | 18 |
| `shell:S6506` | 13 |
| `shelldre:S131` | 7 |
| `shelldre:S1481` | 5 |
| `shelldre:S1192` | 3 |

## Como usar

Cada issue traz a **mensagem do SonarQube** (descreve o problema e o impacto), o **código real** (linha `>>>`), o tipo e o effort estimado.
**Decisão**: `corrigir` / `falso-positivo` (marcar na plataforma com justificativa) / `risco-aceito`. Ordem: BLOCKER → CRITICAL → VULNERABILITY → MAJOR. CODE_SMELL em volume pede correção de padrão.

## Issues

### 1 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `bin/completions/dcx.bash:15` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
       11      # Subcommands
       12      local plugin_cmds="list install remove update info load help"
       13      local config_cmds="get set show paths init edit help"
       14  
>>>    15      case "${prev}" in
       16          dcx)
       17              COMPREPLY=($(compgen -W "${commands}" -- "${cur}"))
       18              return
       19              ;;
```

**Decisão**: 

### 2 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `install.sh:71` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
       67      local os arch
       68      os=$(uname -s | tr '[:upper:]' '[:lower:]')
       69      arch=$(uname -m)
       70  
>>>    71      case "$arch" in
       72          x86_64) arch="amd64" ;;
       73          aarch64|arm64) arch="arm64" ;;
       74          i386|i686) arch="386" ;;
       75      esac
```

**Decisão**: 

### 3 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `lib/core.sh:95` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
       91  _dc_platform() {
       92      local os arch
       93      os=$(uname -s | tr '[:upper:]' '[:lower:]')
       94      arch=$(uname -m)
>>>    95      case "$arch" in
       96          x86_64) arch="amd64" ;;
       97          aarch64|arm64) arch="arm64" ;;
       98      esac
       99      echo "${os}-${arch}"
```

**Decisão**: 

### 4 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `lib/report.sh:179` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
      175  report_step_done() {
      176      local step="$1"
      177      local status="${2:-success}"
      178  
>>>   179      case "$status" in
      180          success)
      181              if command -v gum &>/dev/null; then
      182                  gum style --foreground 82 "   [OK] $step"
      183              else
```

**Decisão**: 

### 5 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `lib/report.sh:229` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
      225      local message="${3:-}"
      226  
      227      _DC_REPORT_TOTAL_ITEMS=$((_DC_REPORT_TOTAL_ITEMS + 1))
      228  
>>>   229      case "$status" in
      230          success)
      231              _DC_REPORT_SUCCESS_ITEMS=$((_DC_REPORT_SUCCESS_ITEMS + 1))
      232              ;;
      233          failed)
```

**Decisão**: 

### 6 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `lib/report.sh:246` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
      242      _DC_REPORT_ITEMS+=("$item|$status|$message")
      243  
      244      # Output
      245      local icon=""
>>>   246      case "$status" in
      247          success) icon="[OK]" ;;
      248          failed)  icon="[FAIL]" ;;
      249          skipped) icon="[SKIP]" ;;
      250          pending) icon="[...]" ;;
```

**Decisão**: 

### 7 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `lib/update.sh:98` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
       94      local os arch
       95      os=$(uname -s | tr '[:upper:]' '[:lower:]')
       96      arch=$(uname -m)
       97  
>>>    98      case "$arch" in
       99          x86_64) arch="amd64" ;;
      100          aarch64|arm64) arch="arm64" ;;
      101          i386|i686) arch="386" ;;
      102      esac
```

**Decisão**: 

### 8 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `install.sh:87` · **Effort**: 30min

> Not enforcing HTTPS here might allow for redirections to insecure websites. Make sure it is safe here.

```bash
       83  get_latest_version() {
       84      local api_url="https://api.github.com/repos/${REPO}/releases/latest"
       85  
       86      if command -v curl &>/dev/null; then
>>>    87          curl -fsSL "$api_url" 2>/dev/null | grep '"tag_name"' | sed 's/.*"v\([^"]*\)".*/\1/' || echo ""
       88      elif command -v wget &>/dev/null; then
       89          wget -qO- "$api_url" 2>/dev/null | grep '"tag_name"' | sed 's/.*"v\([^"]*\)".*/\1/' || echo ""
       90      fi
       91  }
```

**Decisão**: 

### 9 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `install.sh:89` · **Effort**: 30min

> Not disabling redirects might allow for redirections to insecure websites. Make sure it is safe here.

```bash
       85  
       86      if command -v curl &>/dev/null; then
       87          curl -fsSL "$api_url" 2>/dev/null | grep '"tag_name"' | sed 's/.*"v\([^"]*\)".*/\1/' || echo ""
       88      elif command -v wget &>/dev/null; then
>>>    89          wget -qO- "$api_url" 2>/dev/null | grep '"tag_name"' | sed 's/.*"v\([^"]*\)".*/\1/' || echo ""
       90      fi
       91  }
       92  
       93  #-------------------------------------------------------------------------------
```

**Decisão**: 

### 10 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `install.sh:173` · **Effort**: 30min

> Not enforcing HTTPS here might allow for redirections to insecure websites. Make sure it is safe here.

```bash
      169      local download_name=""
      170  
      171      # Check if platform-specific release exists
      172      if command -v curl &>/dev/null; then
>>>   173          if curl -fsSL --head "$platform_url" &>/dev/null; then
      174              download_url="$platform_url"
      175              download_name="${NAME}-${version}-${platform}.tar.gz"
      176          else
      177              download_url="$full_url"
```

**Decisão**: 

### 11 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `install.sh:190` · **Effort**: 30min

> Not enforcing HTTPS here might allow for redirections to insecure websites. Make sure it is safe here.

```bash
      186      log "Downloading from ${download_url}..."
      187  
      188      # Download and extract
      189      if command -v curl &>/dev/null; then
>>>   190          curl -fsSL "$download_url" -o "$tmp_dir/$download_name"
      191      else
      192          wget -q "$download_url" -O "$tmp_dir/$download_name"
      193      fi
      194  
```

**Decisão**: 

### 12 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `install.sh:192` · **Effort**: 30min

> Not disabling redirects might allow for redirections to insecure websites. Make sure it is safe here.

```bash
      188      # Download and extract
      189      if command -v curl &>/dev/null; then
      190          curl -fsSL "$download_url" -o "$tmp_dir/$download_name"
      191      else
>>>   192          wget -q "$download_url" -O "$tmp_dir/$download_name"
      193      fi
      194  
      195      # Extract
      196      tar -xzf "$tmp_dir/$download_name" -C "$tmp_dir"
```

**Decisão**: 

### 13 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:232` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      228  #   2. global   - /etc/dc-scripts/ or $XDG_CONFIG_HOME
      229  #   3. local    - current directory .dc-scripts/
      230  #   4. env      - environment variable overrides (highest)
      231  #-------------------------------------------------------------------------------
>>>   232  config_init_paths() {
      233      local dc_home="${DC_HOME:-}"
      234  
      235      _DC_CONFIG_PATHS=()
      236  
```

**Decisão**: 

### 14 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:323` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      319  #-------------------------------------------------------------------------------
      320  # Usage: config_get_merged "key.path" "default"
      321  # Uses cached merged config or loads it if not available.
      322  #-------------------------------------------------------------------------------
>>>   323  config_get_merged() {
      324      local key="$1"
      325      local default="${2:-}"
      326  
      327      # Load merged config if not cached
```

**Decisão**: 

### 15 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:402` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      398  #-------------------------------------------------------------------------------
      399  # Usage: config_register_schema "module_name" "required.key1" "required.key2" ...
      400  # Registers which keys are required for a module's config.
      401  #-------------------------------------------------------------------------------
>>>   402  config_register_schema() {
      403      local name="$1"
      404      shift
      405      local keys=("$@")
      406  
```

**Decisão**: 

### 16 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:471` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      467  #-------------------------------------------------------------------------------
      468  # Usage: config_init_interactive [output_file]
      469  # Prompts user for common config values using gum.
      470  #-------------------------------------------------------------------------------
>>>   471  config_init_interactive() {
      472      local output_file="${1:-.dc-scripts/config.yaml}"
      473      local output_dir
      474      output_dir=$(dirname "$output_file")
      475  
```

**Decisão**: 

### 17 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/core.sh:91` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       87  
       88  #-------------------------------------------------------------------------------
       89  # _dc_platform - Get current platform string
       90  #-------------------------------------------------------------------------------
>>>    91  _dc_platform() {
       92      local os arch
       93      os=$(uname -s | tr '[:upper:]' '[:lower:]')
       94      arch=$(uname -m)
       95      case "$arch" in
```

**Decisão**: 

### 18 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/core.sh:105` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      101  
      102  #-------------------------------------------------------------------------------
      103  # dc_require - Ensure dc-scripts is initialized
      104  #-------------------------------------------------------------------------------
>>>   105  dc_require() {
      106      [[ "${DC_INITIALIZED:-}" == "1" ]] || dc_init
      107  }
      108  
      109  #-------------------------------------------------------------------------------
```

**Decisão**: 

### 19 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/core.sh:112` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      108  
      109  #-------------------------------------------------------------------------------
      110  # dc_version - Print version information
      111  #-------------------------------------------------------------------------------
>>>   112  dc_version() {
      113      echo "dc-scripts v${DC_VERSION}"
      114  }
      115  
      116  #===============================================================================
```

**Decisão**: 

### 20 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/core.sh:123` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      119  
      120  #-------------------------------------------------------------------------------
      121  # _dc_register_builtin_modules - Register all built-in modules
      122  #-------------------------------------------------------------------------------
>>>   123  _dc_register_builtin_modules() {
      124      # Layer 0: No dependencies
      125      core_register_module "logging" "$DC_LIB_DIR/logging.sh" ""
      126  
      127      # Layer 1: Depends on logging
```

**Decisão**: 

### 21 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/core.sh:145` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      141  # core_register_module - Register a module with its dependencies
      142  #-------------------------------------------------------------------------------
      143  # Usage: core_register_module "name" "/path/to/module.sh" "dep1 dep2"
      144  #-------------------------------------------------------------------------------
>>>   145  core_register_module() {
      146      local name="$1"
      147      local file="$2"
      148      local deps="${3:-}"
      149  
```

**Decisão**: 

### 22 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/core.sh:217` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      213  
      214  #-------------------------------------------------------------------------------
      215  # core_list_modules - List all registered modules
      216  #-------------------------------------------------------------------------------
>>>   217  core_list_modules() {
      218      for module in "${!_DC_MODULE_FILES[@]}"; do
      219          local status="not loaded"
      220          [[ "${_DC_MODULE_LOADED[$module]:-}" == "1" ]] && status="loaded"
      221          local file="${_DC_MODULE_FILES[$module]}"
```

**Decisão**: 

### 23 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/core.sh:249` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      245  
      246  #-------------------------------------------------------------------------------
      247  # core_get_loaded_modules - Get list of loaded modules
      248  #-------------------------------------------------------------------------------
>>>   249  core_get_loaded_modules() {
      250      for module in "${!_DC_MODULE_LOADED[@]}"; do
      251          [[ "${_DC_MODULE_LOADED[$module]}" == "1" ]] && echo "$module"
      252      done | sort
      253  }
```

**Decisão**: 

### 24 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/core.sh:262` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      258  
      259  #-------------------------------------------------------------------------------
      260  # dc_source - Source a dc-scripts module (legacy compatibility)
      261  #-------------------------------------------------------------------------------
>>>   262  dc_source() {
      263      core_load "$@"
      264  }
      265  
      266  #-------------------------------------------------------------------------------
```

**Decisão**: 

### 25 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:73` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       69  
       70  #-------------------------------------------------------------------------------
       71  # _dc_should_log - Check if message should be logged
       72  #-------------------------------------------------------------------------------
>>>    73  _dc_should_log() {
       74      local level="$1"
       75      local module="$2"
       76  
       77      local current_level="$DC_LOG_LEVEL"
```

**Decisão**: 

### 26 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:93` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       89  
       90  #-------------------------------------------------------------------------------
       91  # _dc_log_text - Format log as text
       92  #-------------------------------------------------------------------------------
>>>    93  _dc_log_text() {
       94      local level="$1" message="$2" func="$3" file="$4" line="$5"
       95  
       96      # Use gum if available for better formatting
       97      if command -v gum &>/dev/null && [[ "$DC_LOG_COLOR" != "never" ]]; then
```

**Decisão**: 

### 27 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:111` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      107  
      108  #-------------------------------------------------------------------------------
      109  # _dc_log_json - Format log as JSON
      110  #-------------------------------------------------------------------------------
>>>   111  _dc_log_json() {
      112      local level="$1" message="$2" func="$3" file="$4" line="$5"
      113      local timestamp
      114      timestamp=$(date -Iseconds)
      115  
```

**Decisão**: 

### 28 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:123` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      119  
      120  #-------------------------------------------------------------------------------
      121  # _dc_log_to_file - Append log to file
      122  #-------------------------------------------------------------------------------
>>>   123  _dc_log_to_file() {
      124      local level="$1" message="$2" func="$3" file="$4" line="$5"
      125      local timestamp
      126      timestamp=$(date -Iseconds)
      127  
```

**Decisão**: 

### 29 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:136` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      132  #===============================================================================
      133  # CONVENIENCE LOG FUNCTIONS
      134  #===============================================================================
      135  
>>>   136  log_debug()   { log debug "$@"; }
      137  log_info()    { log info "$@"; }
      138  log_success() { log success "$@"; }
      139  log_warn()    { log warn "$@"; }
      140  log_error()   { log error "$@"; }
```

**Decisão**: 

### 30 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:137` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      133  # CONVENIENCE LOG FUNCTIONS
      134  #===============================================================================
      135  
      136  log_debug()   { log debug "$@"; }
>>>   137  log_info()    { log info "$@"; }
      138  log_success() { log success "$@"; }
      139  log_warn()    { log warn "$@"; }
      140  log_error()   { log error "$@"; }
      141  log_fatal()   { log fatal "$@"; exit 1; }
```

**Decisão**: 

### 31 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:138` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      134  #===============================================================================
      135  
      136  log_debug()   { log debug "$@"; }
      137  log_info()    { log info "$@"; }
>>>   138  log_success() { log success "$@"; }
      139  log_warn()    { log warn "$@"; }
      140  log_error()   { log error "$@"; }
      141  log_fatal()   { log fatal "$@"; exit 1; }
      142  
```

**Decisão**: 

### 32 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:139` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      135  
      136  log_debug()   { log debug "$@"; }
      137  log_info()    { log info "$@"; }
      138  log_success() { log success "$@"; }
>>>   139  log_warn()    { log warn "$@"; }
      140  log_error()   { log error "$@"; }
      141  log_fatal()   { log fatal "$@"; exit 1; }
      142  
      143  # Aliases (for compatibility)
```

**Decisão**: 

### 33 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:140` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      136  log_debug()   { log debug "$@"; }
      137  log_info()    { log info "$@"; }
      138  log_success() { log success "$@"; }
      139  log_warn()    { log warn "$@"; }
>>>   140  log_error()   { log error "$@"; }
      141  log_fatal()   { log fatal "$@"; exit 1; }
      142  
      143  # Aliases (for compatibility)
      144  warn() { log warn "$@"; }
```

**Decisão**: 

### 34 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:141` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      137  log_info()    { log info "$@"; }
      138  log_success() { log success "$@"; }
      139  log_warn()    { log warn "$@"; }
      140  log_error()   { log error "$@"; }
>>>   141  log_fatal()   { log fatal "$@"; exit 1; }
      142  
      143  # Aliases (for compatibility)
      144  warn() { log warn "$@"; }
      145  die()  { log fatal "$@"; exit 1; }
```

**Decisão**: 

### 35 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:144` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      140  log_error()   { log error "$@"; }
      141  log_fatal()   { log fatal "$@"; exit 1; }
      142  
      143  # Aliases (for compatibility)
>>>   144  warn() { log warn "$@"; }
      145  die()  { log fatal "$@"; exit 1; }
      146  
      147  #===============================================================================
      148  # LOG CONFIGURATION
```

**Decisão**: 

### 36 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:145` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      141  log_fatal()   { log fatal "$@"; exit 1; }
      142  
      143  # Aliases (for compatibility)
      144  warn() { log warn "$@"; }
>>>   145  die()  { log fatal "$@"; exit 1; }
      146  
      147  #===============================================================================
      148  # LOG CONFIGURATION
      149  #===============================================================================
```

**Decisão**: 

### 37 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:182` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      178  
      179  #-------------------------------------------------------------------------------
      180  # log_get_module_level - Get log level for module
      181  #-------------------------------------------------------------------------------
>>>   182  log_get_module_level() {
      183      local module="$1"
      184      echo "${_DC_MODULE_LOG_LEVELS[$module]:-$DC_LOG_LEVEL}"
      185  }
      186  
```

**Decisão**: 

### 38 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:211` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      207  
      208  #-------------------------------------------------------------------------------
      209  # log_phase - Log start of a phase
      210  #-------------------------------------------------------------------------------
>>>   211  log_phase() {
      212      local phase="$1"
      213      local description="${2:-}"
      214  
      215      if command -v gum &>/dev/null; then
```

**Decisão**: 

### 39 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:227` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      223  
      224  #-------------------------------------------------------------------------------
      225  # log_step - Log a step
      226  #-------------------------------------------------------------------------------
>>>   227  log_step() {
      228      local step="$1"
      229      log_info "→ $step"
      230  }
      231  
```

**Decisão**: 

### 40 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:235` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      231  
      232  #-------------------------------------------------------------------------------
      233  # log_step_done - Log step completion
      234  #-------------------------------------------------------------------------------
>>>   235  log_step_done() {
      236      local step="$1"
      237      log_success "✓ $step"
      238  }
      239  
```

**Decisão**: 

### 41 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:243` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      239  
      240  #-------------------------------------------------------------------------------
      241  # log_progress - Log progress (n of total)
      242  #-------------------------------------------------------------------------------
>>>   243  log_progress() {
      244      local current="$1"
      245      local total="$2"
      246      local message="${3:-Processing}"
      247  
```

**Decisão**: 

### 42 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:284` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      280  
      281  #-------------------------------------------------------------------------------
      282  # log_cmd_start - Log start of a long-running command
      283  #-------------------------------------------------------------------------------
>>>   284  log_cmd_start() {
      285      local description="$1"
      286      log_info "Starting: $description"
      287  }
      288  
```

**Decisão**: 

### 43 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:292` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      288  
      289  #-------------------------------------------------------------------------------
      290  # log_cmd_end - Log end of a long-running command
      291  #-------------------------------------------------------------------------------
>>>   292  log_cmd_end() {
      293      local description="$1"
      294      local status="${2:-success}"
      295  
      296      if [[ "$status" == "success" ]]; then
```

**Decisão**: 

### 44 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:310` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      306  
      307  #-------------------------------------------------------------------------------
      308  # log_separator - Print a separator line
      309  #-------------------------------------------------------------------------------
>>>   310  log_separator() {
      311      local char="${1:--}"
      312      local width="${2:-60}"
      313      printf '%*s\n' "$width" '' | tr ' ' "$char"
      314  }
```

**Decisão**: 

### 45 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:319` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      315  
      316  #-------------------------------------------------------------------------------
      317  # log_kv - Log key-value pair
      318  #-------------------------------------------------------------------------------
>>>   319  log_kv() {
      320      local key="$1"
      321      local value="$2"
      322      local width="${3:-20}"
      323  
```

**Decisão**: 

### 46 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/logging.sh:330` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      326  
      327  #-------------------------------------------------------------------------------
      328  # log_section - Log a section header
      329  #-------------------------------------------------------------------------------
>>>   330  log_section() {
      331      local title="$1"
      332      echo ""
      333      log_separator "="
      334      echo " $title"
```

**Decisão**: 

### 47 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/parallel.sh:74` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       70  #   $1 - Max concurrent jobs
       71  #   $2 - Function name to call for each item
       72  #   $@ - Items to process
       73  #-------------------------------------------------------------------------------
>>>    74  parallel_map() {
       75      local max_jobs="$1"
       76      local func="$2"
       77      shift 2
       78  
```

**Decisão**: 

### 48 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/parallel.sh:96` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       92  #   $1 - Max concurrent jobs
       93  #   $2 - Command/function to run for each line
       94  # Reads lines from stdin and executes command with line as argument.
       95  #-------------------------------------------------------------------------------
>>>    96  parallel_pipe() {
       97      local max_jobs="$1"
       98      local cmd="$2"
       99  
      100      local -a items=()
```

**Decisão**: 

### 49 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/parallel.sh:164` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      160  # parallel_limit - Set default max concurrent jobs
      161  #-------------------------------------------------------------------------------
      162  # Usage: parallel_limit 8
      163  #-------------------------------------------------------------------------------
>>>   164  parallel_limit() {
      165      DC_PARALLEL_MAX_JOBS="$1"
      166  }
      167  
      168  #-------------------------------------------------------------------------------
```

**Decisão**: 

### 50 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/parallel.sh:173` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      169  # parallel_cpu_count - Get number of CPU cores
      170  #-------------------------------------------------------------------------------
      171  # Usage: cores=$(parallel_cpu_count)
      172  #-------------------------------------------------------------------------------
>>>   173  parallel_cpu_count() {
      174      if [[ -f /proc/cpuinfo ]]; then
      175          grep -c ^processor /proc/cpuinfo
      176      elif command -v nproc &>/dev/null; then
      177          nproc
```

**Decisão**: 

### 51 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/parallel.sh:191` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      187  #-------------------------------------------------------------------------------
      188  # Usage: parallel_auto "cmd1" "cmd2" "cmd3"
      189  # Automatically uses number of CPU cores as max jobs.
      190  #-------------------------------------------------------------------------------
>>>   191  parallel_auto() {
      192      local max_jobs
      193      max_jobs=$(parallel_cpu_count)
      194      parallel_run "$max_jobs" "$@"
      195  }
```

**Decisão**: 

### 52 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/plugin.sh:61` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       57  # dc_discover_plugins - Discover all available plugins
       58  #-------------------------------------------------------------------------------
       59  # Returns: List of plugin directories (one per line)
       60  #-------------------------------------------------------------------------------
>>>    61  dc_discover_plugins() {
       62      # Initialize dirs if not done
       63      [[ ${#DC_PLUGIN_DIRS[@]} -eq 0 ]] && dc_init_plugin_dirs
       64  
       65      for dir in "${DC_PLUGIN_DIRS[@]}"; do
```

**Decisão**: 

### 53 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/plugin.sh:187` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      183  
      184  #-------------------------------------------------------------------------------
      185  # dc_load_all_plugins - Load all discovered plugins
      186  #-------------------------------------------------------------------------------
>>>   187  dc_load_all_plugins() {
      188      local plugins
      189      plugins=$(dc_discover_plugins)
      190  
      191      while IFS= read -r plugin_dir; do
```

**Decisão**: 

### 54 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/plugin.sh:223` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      219  
      220  #-------------------------------------------------------------------------------
      221  # dc_plugin_list - List plugins
      222  #-------------------------------------------------------------------------------
>>>   223  dc_plugin_list() {
      224      local format="${1:-table}"  # table, json, simple
      225  
      226      local plugins
      227      plugins=$(dc_discover_plugins)
```

**Decisão**: 

### 55 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/report.sh:47` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       43  #-------------------------------------------------------------------------------
       44  # Usage: report_init "Report Name" [output_file]
       45  # Sets up report tracking with optional markdown output file.
       46  #-------------------------------------------------------------------------------
>>>    47  report_init() {
       48      local name="$1"
       49      local file="${2:-}"
       50  
       51      _DC_REPORT_NAME="$name"
```

**Decisão**: 

### 56 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/report.sh:99` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       95  # report_phase - Start a new phase
       96  #-------------------------------------------------------------------------------
       97  # Usage: report_phase "Phase Name" ["Description"]
       98  #-------------------------------------------------------------------------------
>>>    99  report_phase() {
      100      local phase="$1"
      101      local description="${2:-}"
      102  
      103      # End previous phase if any
```

**Decisão**: 

### 57 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/report.sh:159` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      155  # report_step - Log start of a step
      156  #-------------------------------------------------------------------------------
      157  # Usage: report_step "Step description"
      158  #-------------------------------------------------------------------------------
>>>   159  report_step() {
      160      local step="$1"
      161  
      162      echo "   -> $step"
      163  
```

**Decisão**: 

### 58 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/report.sh:175` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      171  #-------------------------------------------------------------------------------
      172  # Usage: report_step_done "Step description" [status]
      173  # status: success (default), failed, skipped
      174  #-------------------------------------------------------------------------------
>>>   175  report_step_done() {
      176      local step="$1"
      177      local status="${2:-success}"
      178  
      179      case "$status" in
```

**Decisão**: 

### 59 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/report.sh:222` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      218  #-------------------------------------------------------------------------------
      219  # Usage: report_track_item "item_name" "status" ["message"]
      220  # status: success, failed, skipped, pending
      221  #-------------------------------------------------------------------------------
>>>   222  report_track_item() {
      223      local item="$1"
      224      local status="$2"
      225      local message="${3:-}"
      226  
```

**Decisão**: 

### 60 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/report.sh:269` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      265  # report_metric - Set a metric value
      266  #-------------------------------------------------------------------------------
      267  # Usage: report_metric "metric_name" "value"
      268  #-------------------------------------------------------------------------------
>>>   269  report_metric() {
      270      local name="$1"
      271      local value="$2"
      272  
      273      _DC_REPORT_METRICS[$name]="$value"
```

**Decisão**: 

### 61 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/report.sh:281` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      277  # report_metric_add - Add to a numeric metric
      278  #-------------------------------------------------------------------------------
      279  # Usage: report_metric_add "metric_name" increment
      280  #-------------------------------------------------------------------------------
>>>   281  report_metric_add() {
      282      local name="$1"
      283      local increment="${2:-1}"
      284  
      285      local current="${_DC_REPORT_METRICS[$name]:-0}"
```

**Decisão**: 

### 62 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/report.sh:294` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      290  # report_metric_get - Get a metric value
      291  #-------------------------------------------------------------------------------
      292  # Usage: report_metric_get "metric_name" [default]
      293  #-------------------------------------------------------------------------------
>>>   294  report_metric_get() {
      295      local name="$1"
      296      local default="${2:-0}"
      297  
      298      echo "${_DC_REPORT_METRICS[$name]:-$default}"
```

**Decisão**: 

### 63 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/report.sh:341` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      337  #-------------------------------------------------------------------------------
      338  # Usage: report_select "header" "opt1" "opt2" ...
      339  # Returns: Selected option on stdout
      340  #-------------------------------------------------------------------------------
>>>   341  report_select() {
      342      local header="$1"
      343      shift
      344      local options=("$@")
      345  
```

**Decisão**: 

### 64 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/report.sh:380` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      376  # report_progress - Show progress bar
      377  #-------------------------------------------------------------------------------
      378  # Usage: report_progress current total ["message"]
      379  #-------------------------------------------------------------------------------
>>>   380  report_progress() {
      381      local current="$1"
      382      local total="$2"
      383      local message="${3:-Processing}"
      384  
```

**Decisão**: 

### 65 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/report.sh:407` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      403  #-------------------------------------------------------------------------------
      404  # Usage: report_finalize ["final_status"]
      405  # final_status: success (default), failed, partial
      406  #-------------------------------------------------------------------------------
>>>   407  report_finalize() {
      408      local status="${1:-}"
      409  
      410      # End current phase if any
      411      if [[ -n "$_DC_REPORT_CURRENT_PHASE" ]]; then
```

**Decisão**: 

### 66 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/report.sh:488` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      484  # report_summary - Print summary statistics
      485  #-------------------------------------------------------------------------------
      486  # Usage: report_summary
      487  #-------------------------------------------------------------------------------
>>>   488  report_summary() {
      489      echo ""
      490      if command -v gum &>/dev/null; then
      491          gum style --bold "$_DC_REPORT_NAME - Summary"
      492      else
```

**Decisão**: 

### 67 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:114` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      110  #-------------------------------------------------------------------------------
      111  # Usage: confirm "Are you sure?"
      112  # Returns 0 for Yes, 1 for No.
      113  #-------------------------------------------------------------------------------
>>>   114  confirm() {
      115      local prompt="${1:-Continue?}"
      116      gum confirm "$prompt"
      117  }
      118  
```

**Decisão**: 

### 68 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:125` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      121  #-------------------------------------------------------------------------------
      122  # Usage: choice=$(choose "Option A" "Option B" "Option C")
      123  # Returns selected option to stdout.
      124  #-------------------------------------------------------------------------------
>>>   125  choose() {
      126      gum choose "$@"
      127  }
      128  
      129  #-------------------------------------------------------------------------------
```

**Decisão**: 

### 69 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:135` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      131  #-------------------------------------------------------------------------------
      132  # Usage: choices=$(choose_multi "Option A" "Option B" "Option C")
      133  # Returns selected options (newline separated) to stdout.
      134  #-------------------------------------------------------------------------------
>>>   135  choose_multi() {
      136      gum choose --no-limit "$@"
      137  }
      138  
      139  #-------------------------------------------------------------------------------
```

**Decisão**: 

### 70 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:147` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      143  # Arguments:
      144  #   $1 - Placeholder text
      145  #   $2 - Default value (optional)
      146  #-------------------------------------------------------------------------------
>>>   147  input() {
      148      local placeholder="${1:-}"
      149      local default="${2:-}"
      150  
      151      if [[ -n "$default" ]]; then
```

**Decisão**: 

### 71 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:163` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      159  # input_password - Get password input (masked)
      160  #-------------------------------------------------------------------------------
      161  # Usage: password=$(input_password "Enter password")
      162  #-------------------------------------------------------------------------------
>>>   163  input_password() {
      164      local placeholder="${1:-Enter password}"
      165      gum input --password --placeholder "$placeholder"
      166  }
      167  
```

**Decisão**: 

### 72 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:173` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      169  # input_multiline - Get multiline text input
      170  #-------------------------------------------------------------------------------
      171  # Usage: text=$(input_multiline "Enter description")
      172  #-------------------------------------------------------------------------------
>>>   173  input_multiline() {
      174      local placeholder="${1:-}"
      175      gum write --placeholder "$placeholder"
      176  }
      177  
```

**Decisão**: 

### 73 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:186` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      182  # Arguments:
      183  #   $1 - Spinner title
      184  #   $@ - Command to execute
      185  #-------------------------------------------------------------------------------
>>>   186  spin() {
      187      local title="$1"
      188      shift
      189      gum spin --title "$title" -- "$@"
      190  }
```

**Decisão**: 

### 74 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:200` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      196  #        log warn "Something might be wrong"
      197  #        log error "Something went wrong"
      198  # Levels: debug, info, warn, error, fatal
      199  #-------------------------------------------------------------------------------
>>>   200  log() {
      201      local level="$1"
      202      shift
      203      gum log --level "$level" "$@"
      204  }
```

**Decisão**: 

### 75 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:212` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      208  #-------------------------------------------------------------------------------
      209  # Usage: style --bold "Important text"
      210  #        style --foreground 212 "Pink text"
      211  #-------------------------------------------------------------------------------
>>>   212  style() {
      213      gum style "$@"
      214  }
      215  
      216  #-------------------------------------------------------------------------------
```

**Decisão**: 

### 76 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:223` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      219  # Usage: selected=$(echo -e "opt1\nopt2\nopt3" | filter "Select option")
      220  # Arguments:
      221  #   $1 - Placeholder/prompt text
      222  #-------------------------------------------------------------------------------
>>>   223  filter() {
      224      local placeholder="${1:-Filter...}"
      225      gum filter --placeholder "$placeholder"
      226  }
      227  
```

**Decisão**: 

### 77 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:233` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      229  # file_select - Select a file using file browser
      230  #-------------------------------------------------------------------------------
      231  # Usage: file=$(file_select /path/to/start)
      232  #-------------------------------------------------------------------------------
>>>   233  file_select() {
      234      local start_dir="${1:-.}"
      235      gum file "$start_dir"
      236  }
      237  
```

**Decisão**: 

### 78 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:244` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      240  #-------------------------------------------------------------------------------
      241  # Usage: echo -e "Name,Age\nJohn,30\nJane,25" | table
      242  # Note: Input should be CSV format
      243  #-------------------------------------------------------------------------------
>>>   244  table() {
      245      gum table
      246  }
      247  
      248  #-------------------------------------------------------------------------------
```

**Decisão**: 

### 79 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:253` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      249  # format_md - Render markdown
      250  #-------------------------------------------------------------------------------
      251  # Usage: format_md "# Title\n\nSome **bold** text"
      252  #-------------------------------------------------------------------------------
>>>   253  format_md() {
      254      local text="$1"
      255      echo -e "$text" | gum format
      256  }
      257  
```

**Decisão**: 

### 80 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:301` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      297  # Arguments:
      298  #   $1 - Timeout in seconds
      299  #   $@ - Command to execute
      300  #-------------------------------------------------------------------------------
>>>   301  timeout_cmd() {
      302      local timeout_secs="$1"
      303      shift
      304      timeout "$timeout_secs" "$@"
      305  }
```

**Decisão**: 

### 81 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:313` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      309  #-------------------------------------------------------------------------------
      310  # Usage: run_silent some_command
      311  # Returns exit code of command.
      312  #-------------------------------------------------------------------------------
>>>   313  run_silent() {
      314      "$@" &>/dev/null
      315  }
      316  
      317  #-------------------------------------------------------------------------------
```

**Decisão**: 

### 82 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:325` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      321  # Arguments:
      322  #   $1 - Error message if command fails
      323  #   $@ - Command to execute
      324  #-------------------------------------------------------------------------------
>>>   325  run_or_die() {
      326      local error_msg="$1"
      327      shift
      328  
      329      if ! "$@"; then
```

**Decisão**: 

### 83 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/update.sh:29` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       25  
       26  #-------------------------------------------------------------------------------
       27  # dc_current_version - Get current installed version
       28  #-------------------------------------------------------------------------------
>>>    29  dc_current_version() {
       30      local version_file="${DC_HOME:-}/VERSION"
       31      if [[ -f "$version_file" ]]; then
       32          cat "$version_file"
       33      else
```

**Decisão**: 

### 84 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/update.sh:41` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       37  
       38  #-------------------------------------------------------------------------------
       39  # dc_get_latest_version - Get latest version from GitHub
       40  #-------------------------------------------------------------------------------
>>>    41  dc_get_latest_version() {
       42      local api_url="${DC_GITHUB_RELEASES}/latest"
       43      local version=""
       44  
       45      if command -v curl &>/dev/null; then
```

**Decisão**: 

### 85 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `lib/update.sh:46` · **Effort**: 30min

> Not enforcing HTTPS here might allow for redirections to insecure websites. Make sure it is safe here.

```bash
       42      local api_url="${DC_GITHUB_RELEASES}/latest"
       43      local version=""
       44  
       45      if command -v curl &>/dev/null; then
>>>    46          version=$(curl -fsSL "$api_url" 2>/dev/null | grep '"tag_name"' | sed 's/.*"v\([^"]*\)".*/\1/')
       47      elif command -v wget &>/dev/null; then
       48          version=$(wget -qO- "$api_url" 2>/dev/null | grep '"tag_name"' | sed 's/.*"v\([^"]*\)".*/\1/')
       49      fi
       50  
```

**Decisão**: 

### 86 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `lib/update.sh:48` · **Effort**: 30min

> Not disabling redirects might allow for redirections to insecure websites. Make sure it is safe here.

```bash
       44  
       45      if command -v curl &>/dev/null; then
       46          version=$(curl -fsSL "$api_url" 2>/dev/null | grep '"tag_name"' | sed 's/.*"v\([^"]*\)".*/\1/')
       47      elif command -v wget &>/dev/null; then
>>>    48          version=$(wget -qO- "$api_url" 2>/dev/null | grep '"tag_name"' | sed 's/.*"v\([^"]*\)".*/\1/')
       49      fi
       50  
       51      echo "$version"
       52  }
```

**Decisão**: 

### 87 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/update.sh:93` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       89  
       90  #-------------------------------------------------------------------------------
       91  # _dc_detect_platform - Detect current platform
       92  #-------------------------------------------------------------------------------
>>>    93  _dc_detect_platform() {
       94      local os arch
       95      os=$(uname -s | tr '[:upper:]' '[:lower:]')
       96      arch=$(uname -m)
       97  
```

**Decisão**: 

### 88 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `lib/update.sh:187` · **Effort**: 30min

> Not enforcing HTTPS here might allow for redirections to insecure websites. Make sure it is safe here.

```bash
      183      echo "Detecting best download..."
      184  
      185      # Check if platform-specific release exists
      186      if command -v curl &>/dev/null; then
>>>   187          if curl -fsSL --head "$platform_url" &>/dev/null; then
      188              download_url="$platform_url"
      189              download_name="dc-scripts-${version}-${platform}.tar.gz"
      190          else
      191              download_url="$full_url"
```

**Decisão**: 

### 89 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `lib/update.sh:209` · **Effort**: 30min

> Not enforcing HTTPS here might allow for redirections to insecure websites. Make sure it is safe here.

```bash
      205              curl -fsSL "$download_url" -o "$tmp_dir/$download_name"
      206      else
      207          echo "$download_msg"
      208          if command -v curl &>/dev/null; then
>>>   209              curl -fsSL "$download_url" -o "$tmp_dir/$download_name"
      210          else
      211              wget -q "$download_url" -O "$tmp_dir/$download_name"
      212          fi
      213      fi
```

**Decisão**: 

### 90 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `lib/update.sh:211` · **Effort**: 30min

> Not disabling redirects might allow for redirections to insecure websites. Make sure it is safe here.

```bash
      207          echo "$download_msg"
      208          if command -v curl &>/dev/null; then
      209              curl -fsSL "$download_url" -o "$tmp_dir/$download_name"
      210          else
>>>   211              wget -q "$download_url" -O "$tmp_dir/$download_name"
      212          fi
      213      fi
      214  
      215      if [[ ! -f "$tmp_dir/$download_name" ]]; then
```

**Decisão**: 

### 91 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `lib/update.sh:344` · **Effort**: 30min

> Not enforcing HTTPS here might allow for redirections to insecure websites. Make sure it is safe here.

```bash
      340  
      341      echo "Downloading $tool for $platform..."
      342  
      343      if command -v curl &>/dev/null; then
>>>   344          curl -fsSL "$url" -o "$dc_home/bin/${tool}-${platform}"
      345      else
      346          wget -q "$url" -O "$dc_home/bin/${tool}-${platform}"
      347      fi
      348  
```

**Decisão**: 

### 92 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `lib/update.sh:346` · **Effort**: 30min

> Not disabling redirects might allow for redirections to insecure websites. Make sure it is safe here.

```bash
      342  
      343      if command -v curl &>/dev/null; then
      344          curl -fsSL "$url" -o "$dc_home/bin/${tool}-${platform}"
      345      else
>>>   346          wget -q "$url" -O "$dc_home/bin/${tool}-${platform}"
      347      fi
      348  
      349      if [[ -f "$dc_home/bin/${tool}-${platform}" ]]; then
      350          chmod +x "$dc_home/bin/${tool}-${platform}"
```

**Decisão**: 

### 93 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_config.sh:23` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       19  # Test helpers
       20  #-------------------------------------------------------------------------------
       21  test_pass() {
       22      TESTS_PASSED=$((TESTS_PASSED + 1))
>>>    23      echo "  ✓ $1"
       24  }
       25  
       26  test_fail() {
       27      TESTS_FAILED=$((TESTS_FAILED + 1))
```

**Decisão**: 

### 94 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_config.sh:28` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       24  }
       25  
       26  test_fail() {
       27      TESTS_FAILED=$((TESTS_FAILED + 1))
>>>    28      echo "  ✗ $1"
       29  }
       30  
       31  run_test() {
       32      local name="$1"
```

**Decisão**: 

### 95 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_core.sh:22` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       18  # Test helpers
       19  #-------------------------------------------------------------------------------
       20  test_pass() {
       21      TESTS_PASSED=$((TESTS_PASSED + 1))
>>>    22      echo "  ✓ $1"
       23  }
       24  
       25  test_fail() {
       26      TESTS_FAILED=$((TESTS_FAILED + 1))
```

**Decisão**: 

### 96 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_core.sh:27` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       23  }
       24  
       25  test_fail() {
       26      TESTS_FAILED=$((TESTS_FAILED + 1))
>>>    27      echo "  ✗ $1"
       28  }
       29  
       30  run_test() {
       31      local name="$1"
```

**Decisão**: 

### 97 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `tests/test_helpers.sh:28` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       24  #-------------------------------------------------------------------------------
       25  # Test assertion functions
       26  #-------------------------------------------------------------------------------
       27  
>>>    28  test_pass() {
       29      TESTS_PASSED=$((TESTS_PASSED + 1))
       30      echo -e "  ${GREEN}✓${NC} $1"
       31  }
       32  
```

**Decisão**: 

### 98 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_helpers.sh:30` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       26  #-------------------------------------------------------------------------------
       27  
       28  test_pass() {
       29      TESTS_PASSED=$((TESTS_PASSED + 1))
>>>    30      echo -e "  ${GREEN}✓${NC} $1"
       31  }
       32  
       33  test_fail() {
       34      TESTS_FAILED=$((TESTS_FAILED + 1))
```

**Decisão**: 

### 99 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `tests/test_helpers.sh:33` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       29      TESTS_PASSED=$((TESTS_PASSED + 1))
       30      echo -e "  ${GREEN}✓${NC} $1"
       31  }
       32  
>>>    33  test_fail() {
       34      TESTS_FAILED=$((TESTS_FAILED + 1))
       35      echo -e "  ${RED}✗${NC} $1"
       36  }
       37  
```

**Decisão**: 

### 100 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_helpers.sh:35` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       31  }
       32  
       33  test_fail() {
       34      TESTS_FAILED=$((TESTS_FAILED + 1))
>>>    35      echo -e "  ${RED}✗${NC} $1"
       36  }
       37  
       38  run_test() {
       39      local name="$1"
```

**Decisão**: 

### 101 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `tests/test_helpers.sh:38` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       34      TESTS_FAILED=$((TESTS_FAILED + 1))
       35      echo -e "  ${RED}✗${NC} $1"
       36  }
       37  
>>>    38  run_test() {
       39      local name="$1"
       40      local cmd="$2"
       41      TESTS_RUN=$((TESTS_RUN + 1))
       42  
```

**Decisão**: 

### 102 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `tests/test_helpers.sh:54` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       50  #-------------------------------------------------------------------------------
       51  # Assertion helpers
       52  #-------------------------------------------------------------------------------
       53  
>>>    54  assert_eq() {
       55      local expected="$1"
       56      local actual="$2"
       57      local msg="${3:-values should be equal}"
       58  
```

**Decisão**: 

### 103 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `tests/test_helpers.sh:66` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       62          test_fail "$msg (expected: '$expected', got: '$actual')"
       63      fi
       64  }
       65  
>>>    66  assert_ne() {
       67      local not_expected="$1"
       68      local actual="$2"
       69      local msg="${3:-values should not be equal}"
       70  
```

**Decisão**: 

### 104 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `tests/test_helpers.sh:78` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       74          test_fail "$msg (got: '$actual')"
       75      fi
       76  }
       77  
>>>    78  assert_contains() {
       79      local haystack="$1"
       80      local needle="$2"
       81      local msg="${3:-should contain substring}"
       82  
```

**Decisão**: 

### 105 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `tests/test_helpers.sh:90` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       86          test_fail "$msg ('$needle' not found)"
       87      fi
       88  }
       89  
>>>    90  assert_true() {
       91      local cmd="$1"
       92      local msg="${2:-should succeed}"
       93  
       94      if eval "$cmd" &>/dev/null; then
```

**Decisão**: 

### 106 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `tests/test_helpers.sh:101` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       97          test_fail "$msg"
       98      fi
       99  }
      100  
>>>   101  assert_false() {
      102      local cmd="$1"
      103      local msg="${2:-should fail}"
      104  
      105      if ! eval "$cmd" &>/dev/null; then
```

**Decisão**: 

### 107 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_logging.sh:22` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       18  # Test helpers
       19  #-------------------------------------------------------------------------------
       20  test_pass() {
       21      TESTS_PASSED=$((TESTS_PASSED + 1))
>>>    22      echo "  ✓ $1"
       23  }
       24  
       25  test_fail() {
       26      TESTS_FAILED=$((TESTS_FAILED + 1))
```

**Decisão**: 

### 108 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_logging.sh:27` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       23  }
       24  
       25  test_fail() {
       26      TESTS_FAILED=$((TESTS_FAILED + 1))
>>>    27      echo "  ✗ $1"
       28  }
       29  
       30  run_test() {
       31      local name="$1"
```

**Decisão**: 

### 109 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_parallel.sh:23` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       19  # Test helpers
       20  #-------------------------------------------------------------------------------
       21  test_pass() {
       22      TESTS_PASSED=$((TESTS_PASSED + 1))
>>>    23      echo "  ✓ $1"
       24  }
       25  
       26  test_fail() {
       27      TESTS_FAILED=$((TESTS_FAILED + 1))
```

**Decisão**: 

### 110 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_parallel.sh:28` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       24  }
       25  
       26  test_fail() {
       27      TESTS_FAILED=$((TESTS_FAILED + 1))
>>>    28      echo "  ✗ $1"
       29  }
       30  
       31  run_test() {
       32      local name="$1"
```

**Decisão**: 

### 111 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_plugin.sh:26` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       22  # Test helpers
       23  #-------------------------------------------------------------------------------
       24  test_pass() {
       25      TESTS_PASSED=$((TESTS_PASSED + 1))
>>>    26      echo "  ✓ $1"
       27  }
       28  
       29  test_fail() {
       30      TESTS_FAILED=$((TESTS_FAILED + 1))
```

**Decisão**: 

### 112 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_plugin.sh:31` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       27  }
       28  
       29  test_fail() {
       30      TESTS_FAILED=$((TESTS_FAILED + 1))
>>>    31      echo "  ✗ $1"
       32  }
       33  
       34  run_test() {
       35      local name="$1"
```

**Decisão**: 

### 113 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_report.sh:22` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       18  # Test helpers
       19  #-------------------------------------------------------------------------------
       20  test_pass() {
       21      TESTS_PASSED=$((TESTS_PASSED + 1))
>>>    22      echo "  ✓ $1"
       23  }
       24  
       25  test_fail() {
       26      TESTS_FAILED=$((TESTS_FAILED + 1))
```

**Decisão**: 

### 114 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_report.sh:27` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       23  }
       24  
       25  test_fail() {
       26      TESTS_FAILED=$((TESTS_FAILED + 1))
>>>    27      echo "  ✗ $1"
       28  }
       29  
       30  run_test() {
       31      local name="$1"
```

**Decisão**: 

### 115 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_runtime.sh:23` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       19  # Test helpers
       20  #-------------------------------------------------------------------------------
       21  test_pass() {
       22      TESTS_PASSED=$((TESTS_PASSED + 1))
>>>    23      echo "  ✓ $1"
       24  }
       25  
       26  test_fail() {
       27      TESTS_FAILED=$((TESTS_FAILED + 1))
```

**Decisão**: 

### 116 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_runtime.sh:28` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       24  }
       25  
       26  test_fail() {
       27      TESTS_FAILED=$((TESTS_FAILED + 1))
>>>    28      echo "  ✗ $1"
       29  }
       30  
       31  run_test() {
       32      local name="$1"
```

**Decisão**: 

### 117 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_update.sh:23` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       19  # Test helpers
       20  #-------------------------------------------------------------------------------
       21  test_pass() {
       22      TESTS_PASSED=$((TESTS_PASSED + 1))
>>>    23      echo "  ✓ $1"
       24  }
       25  
       26  test_fail() {
       27      TESTS_FAILED=$((TESTS_FAILED + 1))
```

**Decisão**: 

### 118 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_update.sh:28` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       24  }
       25  
       26  test_fail() {
       27      TESTS_FAILED=$((TESTS_FAILED + 1))
>>>    28      echo "  ✗ $1"
       29  }
       30  
       31  run_test() {
       32      local name="$1"
```

**Decisão**: 

### 119 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `tests/test_update.sh:152` · **Effort**: 30min

> Not enforcing HTTPS here might allow for redirections to insecure websites. Make sure it is safe here.

```bash
      148  echo ""
      149  echo "Network tests (may be skipped if offline):"
      150  
      151  # Test if we can reach GitHub API (with timeout)
>>>   152  if curl -fsSL --max-time 5 "https://api.github.com/rate_limit" &>/dev/null; then
      153      # Test: dc_get_latest_version returns a version (or empty)
      154      latest=$(dc_get_latest_version 2>/dev/null || echo "")
      155      if [[ -n "$latest" ]]; then
      156          run_test "dc_get_latest_version returns version" "[[ \"\$latest\" =~ ^[0-9]+\\.[0-9]+ ]]"
```

**Decisão**: 

### 120 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `bin/completions/dcx.bash:5` · **Effort**: 5min

> Remove the unused local variable 'words'.

```bash
        1  # Bash completion for dcx (dc-scripts CLI)
        2  # Install: source this file or copy to /etc/bash_completion.d/
        3  
        4  _dcx_completions() {
>>>     5      local cur prev words cword
        6      _init_completion || return
        7  
        8      # Main commands
        9      local commands="version update plugin config help"
```

**Decisão**: 

### 121 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/config.sh:520` · **Effort**: 4min

> Define a constant instead of using the literal '.dc-scripts/config.yaml' 4 times.

```bash
      516  
      517      # Find config file if not specified
      518      if [[ -z "$file" ]]; then
      519          if [[ -f ".dc-scripts/config.yaml" ]]; then
>>>   520              file=".dc-scripts/config.yaml"
      521          elif [[ -f "${XDG_CONFIG_HOME:-$HOME/.config}/dc-scripts/config.yaml" ]]; then
      522              file="${XDG_CONFIG_HOME:-$HOME/.config}/dc-scripts/config.yaml"
      523          else
      524              echo "No config file found. Run: config_init_interactive" >&2
```

**Decisão**: 

### 122 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/core.sh:137` · **Effort**: 4min

> Define a constant instead of using the literal 'config' 4 times.

```bash
      133  
      134      # Layer 3: Depends on config
      135      core_register_module "report" "$DC_LIB_DIR/report.sh" "config"
      136      core_register_module "update" "$DC_LIB_DIR/update.sh" "config"
>>>   137      core_register_module "plugin" "$DC_LIB_DIR/plugin.sh" "config"
      138  }
      139  
      140  #-------------------------------------------------------------------------------
      141  # core_register_module - Register a module with its dependencies
```

**Decisão**: 

### 123 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `lib/logging.sh:94` · **Effort**: 5min

> Remove the unused local variable 'func'.

```bash
       90  #-------------------------------------------------------------------------------
       91  # _dc_log_text - Format log as text
       92  #-------------------------------------------------------------------------------
       93  _dc_log_text() {
>>>    94      local level="$1" message="$2" func="$3" file="$4" line="$5"
       95  
       96      # Use gum if available for better formatting
       97      if command -v gum &>/dev/null && [[ "$DC_LOG_COLOR" != "never" ]]; then
       98          gum log --level "$level" "$message"
```

**Decisão**: 

### 124 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `lib/logging.sh:94` · **Effort**: 5min

> Remove the unused local variable 'file'.

```bash
       90  #-------------------------------------------------------------------------------
       91  # _dc_log_text - Format log as text
       92  #-------------------------------------------------------------------------------
       93  _dc_log_text() {
>>>    94      local level="$1" message="$2" func="$3" file="$4" line="$5"
       95  
       96      # Use gum if available for better formatting
       97      if command -v gum &>/dev/null && [[ "$DC_LOG_COLOR" != "never" ]]; then
       98          gum log --level "$level" "$message"
```

**Decisão**: 

### 125 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `lib/logging.sh:94` · **Effort**: 5min

> Remove the unused local variable 'line'.

```bash
       90  #-------------------------------------------------------------------------------
       91  # _dc_log_text - Format log as text
       92  #-------------------------------------------------------------------------------
       93  _dc_log_text() {
>>>    94      local level="$1" message="$2" func="$3" file="$4" line="$5"
       95  
       96      # Use gum if available for better formatting
       97      if command -v gum &>/dev/null && [[ "$DC_LOG_COLOR" != "never" ]]; then
       98          gum log --level "$level" "$message"
```

**Decisão**: 

### 126 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `lib/plugin.sh:136` · **Effort**: 5min

> Remove the unused local variable 'current_version'.

```bash
      132      # Check dependencies
      133      local requires_dc
      134      requires_dc=$(dc_plugin_info "$plugin_dir" "requires.dc-scripts")
      135      if [[ -n "$requires_dc" ]]; then
>>>   136          local current_version="${DC_VERSION:-0.0.0}"
      137          # Simple version check (could be improved)
      138          # For now, just log it
      139          :
      140      fi
```

**Decisão**: 

### 127 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/update.sh:401` · **Effort**: 4min

> Define a constant instead of using the literal 'unknown' 4 times.

```bash
      397          latest=$(dc_get_latest_version 2>/dev/null)
      398          local current
      399          current=$(dc_current_version)
      400  
>>>   401          if [[ -n "$latest" && "$current" != "$latest" && "$current" != "unknown" ]]; then
      402              echo ""
      403              echo "New version available: v$latest (current: v$current)"
      404              echo "Run 'dcx update' to install."
      405              echo ""
```

**Decisão**: 

