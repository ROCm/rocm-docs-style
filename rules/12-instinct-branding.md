# Instinct and AMD hardware branding rules

These rules govern the naming and branding of AMD Instinct, Radeon, and Ryzen
hardware in ROCm documentation. Where these rules conflict with
`06-trademarks-legal.md`, this file takes precedence for hardware terminology.

---

## Hardware type terminology

### Rule: INST-001
**Severity:** error
**Scope:** All documentation — Instinct and Radeon hardware type
**Rule:** Refer to AMD Instinct and AMD Radeon hardware as **GPUs**. Do not use "accelerator" or "accelerators" when referring to Instinct or Radeon hardware. (Before September 2025, Instinct was referred to as an accelerator; this has changed.)
**Wrong:**
```
The AMD Instinct MI300X accelerator supports ...
AMD Instinct accelerators are designed for ...
```
**Right:**
```
The AMD Instinct™ MI300X GPU supports ...
AMD Instinct™ GPUs are designed for ...
```
**Source:** ROCm custom

---

### Rule: INST-002
**Severity:** error
**Scope:** All documentation — Ryzen APU hardware type
**Rule:** Refer to AMD Ryzen APU hardware as **APUs**. Do not use "processor" when specifically referring to the APU variant.
**Right:**
```
The AMD Ryzen™ AI 9 HX 370 APU supports ...
```
**Source:** ROCm custom

---

## Series nomenclature

### Rule: INST-003
**Severity:** error
**Scope:** All documentation — "Series" usage
**Rule:** Use "Series" (with initial capital) to represent a group of GPUs within a product line. Do not use lowercase "series".
**Wrong:** `MI300 series`, `MI350 SERIES`
**Right:** `MI300 Series`, `MI350 Series`
**Source:** ROCm custom

---

### Rule: INST-004
**Severity:** error
**Scope:** All documentation — first occurrence of Series name
**Rule:** The first occurrence of a Series name on a page must include the full "AMD Instinct" prefix. Subsequent occurrences may use the short form.
**Wrong (first occurrence):**
```
The MI350 Series supports ...
```
**Right (first occurrence):**
```
The AMD Instinct™ MI350 Series supports ...
```
**Right (subsequent):**
```
The MI350 Series includes ...
```

```routing
tier: hybrid
applies_when: [product_names]
strategy: lexical
pattern: \bInstinct\b
context_lines: 3
note: First-occurrence 'AMD Instinct' prefix -- Script tracks, LLM judges.
```

**Source:** ROCm custom

---

### Rule: INST-005
**Severity:** error
**Scope:** All documentation — Series grouping
**Rule:** Use the correct Series grouping. Do not create unofficial Series names from individual GPU model numbers.

| Series name | GPUs included |
|---|---|
| AMD Instinct MI300 Series | MI300A, MI300X, MI325X |
| AMD Instinct MI350 Series | MI350X, MI355X |
| AMD Instinct MI400 Series | MI455X |

**Wrong:** `MI300X Series`, `MI325X Series`, `MI455X Series`
**Right:** `MI300 Series` (which includes MI300X and MI325X), `MI400 Series` (which includes MI455X)
**Source:** ROCm custom

---

### Rule: INST-006
**Severity:** warning
**Scope:** All documentation — ordering within a Series
**Rule:** When listing multiple GPUs from the same Series, list the higher-numbered model first.
**Wrong:**
```
The MI350X and MI355X GPUs support ...
```
**Right:**
```
The MI355X and MI350X GPUs support ...
```
**Source:** ROCm custom

---

## Architecture references

### Rule: INST-007
**Severity:** warning
**Scope:** All documentation — CDNA architecture mapping
**Rule:** When referencing the architecture behind a Series, use the correct mapping:

| Series | Architecture |
|---|---|
| AMD Instinct MI300 Series | CDNA™ 3 |
| AMD Instinct MI350 Series | CDNA™ 4 |
| AMD Instinct MI400 Series | CDNA™ 5 |

**Source:** ROCm custom

---

## GFX/LLVM target naming

### Rule: INST-008
**Severity:** warning
**Scope:** All documentation — GFX target identifiers
**Rule:** GFX target identifiers (e.g., `gfx942`, `gfx950`) are LLVM internal naming. When used in documentation (release notes, compatibility tables, build instructions), they should be presented in code font and, where practical, cross-referenced to the corresponding GPU product name so readers can identify which hardware is meant.
**Right:**
```
Removed support for `gfx940` and `gfx941` targets.
```
**Better:**
```
Removed support for `gfx940` and `gfx941` targets (AMD Instinct MI300A).
```

```routing
tier: hybrid
applies_when: [gfx_ids]
strategy: lexical
pattern: gfx\d{3,4}
context_lines: 3
note: gfx in code font is Script; 'cross-reference to product name' is LLM editorial.
```

**Source:** ROCm custom
