# ValiChord at Home

**ValiChord at Home** is a private, local tool that researchers use to pre-vet their computational deposits before formal validation. It is a static analysis engine combined with an AI-assisted draft generator.

> *Bridges the "cognitive gap" between brilliant thinkers and tidy file structures.*

---

## What it Does

| Capability | Description |
|---|---|
| **Static analysis scan** | Detects 100+ reproducibility failure modes in a ZIP deposit — no code execution, no data transmission |
| **AI-assisted auto-generation** | Drafts missing components: README, licence, requirements files, quickstart scripts |
| **Environment fingerprinting** | Captures compute environment for validator matching |

---

## How to Use It

### Web interface (live deployment)

Upload your deposit ZIP at the web UI. The backend processes it and returns an output ZIP with findings and drafts.

### Command line

```bash
python valichord_at_home/valichord.py /path/to/your/deposit.zip
```

### Output structure

```
valichord_output_<reponame>.zip
├── proposed_corrections/
│   ├── README_DRAFT.md
│   ├── LICENCE_DRAFT.txt
│   ├── requirements_DRAFT.txt
│   └── quickstart_DRAFT.sh
├── ASSESSMENT.md        # Findings with confidence levels
├── CLEANING_REPORT.md   # Structured report with actionable guidance
├── INVENTORY.md         # File inventory by type
└── valichord.log        # Machine-readable JSON log
```

---

## Failure Mode Detectors

The tool runs 100+ detectors across these categories:

### Critical path

| Code | What it detects |
|---|---|
| [A] | No README file at repository root |
| [B] | Missing or incomplete dependency declarations |
| [C] | Hardcoded absolute paths (`/home/user/`, `E:/data/`) |
| [D] | No clear entry point script |
| [N] | No licence file |
| [Z] | No commit hash or version pin for code |

### Data quality

| Code | What it detects |
|---|---|
| [E] | Missing data documentation / codebook |
| [BA] | No checksums for data files |
| [Y] | No data source or provenance |

### Environment

| Code | What it detects |
|---|---|
| [K] | Compute environment not specified |
| [V] | No virtual environment |
| [X] | No container (Docker/Singularity) for complex environments |
| [W] | Large binary files not tracked via Git LFS |

### Code quality

| Code | What it detects |
|---|---|
| [F] | Missing random seeds |
| [H] | Hardcoded version numbers in import comments |
| [I] | Intermediate results not reproducible |
| [J] | Jupyter notebook execution order issues |
| [M] | Large data files committed directly |
| [O] | Generated output files in repository |

### Language-specific

| Code | What it detects |
|---|---|
| [AO] | R-specific issues (R package library files, renv/packrat) |
| [CL] | Unpinned Bioconductor packages |
| [CE] | Unpinned GitHub packages |
| [CH] | Broken source() chain in R |
| [CW] | Reticulate Python/R coupling issues |
| [DB] | Shiny app without reproducibility scaffolding |

### Security & privacy

| Code | What it detects |
|---|---|
| [HS] | Human subjects / sensitive data indicators in column headers or filenames |
| [AG] | API keys or credentials in files |
| [AL] | Network calls to external services |
| [AR] | Absolute paths referencing external databases |
| [BJ] | Encrypted files that validators cannot open |

### Metadata & miscellaneous

| Code | What it detects |
|---|---|
| [CA] | README references scripts by name not found in deposit |
| [IC] | Inconsistent file extension casing (`.R` and `.r` coexisting) |
| [BT] | Spaces or Windows-illegal characters in filenames |
| [AW] | No DOI or persistent identifier for the deposit |
| [ND] | Deposited files that appear to be publication materials, not data/code |
| [FD] | Duplicate file formats (same data in two formats without clear reason) |

---

## Draft Generation Philosophy

All generated files are suffixed `_DRAFT` and require explicit researcher review before use.

**Anti-Authority approach:** The tool makes suggestions — the researcher has final say. Generated content is never authoritative. For example, `README_DRAFT.md` is populated with what the tool can infer from file names and structure, but the researcher must verify every claim.

**What gets drafted:**

- `README_DRAFT.md` — inferred from file structure, code files, and existing README content
- `LICENCE_DRAFT.txt` — appropriate open licence based on deposit type (default: MIT)
- `requirements_DRAFT.txt` — inferred from import statements in Python/R/Julia files
- `quickstart_DRAFT.sh` — step-by-step script inferred from numbered scripts, entry point, and dependency files

---

## Environment Fingerprinting

The tool records:

- OS family
- CPU architecture
- GPU presence
- RAM class
- Software environment inferred from dependency files

This is used by the validator selection algorithm to prioritise validators with matching computational environments, reducing setup-attributable divergence before validation begins.

---

## Two Entry Points

The tool has two entry points that must be kept in sync:

| Entry point | File | Used by |
|---|---|---|
| CLI | `valichord_at_home/valichord.py` | Command-line runs |
| Web | `backend/app.py` | Live web UI (Render deployment) |

Both build their own `all_files` list independently. Shared logic (detectors, generators) lives in `valichord_at_home/detectors/` and `valichord_at_home/generators/` and is imported by both. Any file-discovery-level filter must be applied to both entry points; detector and generator changes apply automatically.

---

## Safety

- **No data transmission** — CLI runs entirely locally
- **100 MB hard cap** — ZIP files over 100 MB rejected
- **Nested archive extraction** — depth limited to 3 levels, each ≤ 100 MB
- **macOS artifact filtering** — `__MACOSX/` directories and `._filename` resource forks excluded automatically
- **No ValiChord output files** — `ASSESSMENT.md`, `CLEANING_REPORT.md`, `*_DRAFT.*` excluded from re-analysis (prevents false positives on prior runs)
