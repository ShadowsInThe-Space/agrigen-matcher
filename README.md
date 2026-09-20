# AgriGen Matcher

> **English TL;DR:** AI-driven crop-variety matching that projects 12 quantitative plant traits into a Reproducing Kernel Hilbert Space via RBF kernels — math-first ML on EURISCO sample data. Awarded at KI Biennale 2026. Zero-dependency TypeScript MVP + Python reference implementation.

KI-gestützte Sortenempfehlung durch RBF-Kernel-Projektion in den Reproducing Kernel Hilbert Space (RKHS) — 12 quantitative Nutzpflanzen-Traits auf EURISCO-Musterdaten.

> **ℹ️ Namensänderung / Name change (Sept. 2026):** „AgriGen Matcher" firmiert jetzt als **Terravect** —
> neue Homepage: **<https://terravect.adaptive-ai-solutions.de>** (Ein Produkt von Adaptive AI Solutions).
> Der Repository-Name bleibt aus Kontinuität zur KI-Biennale-2026-Einreichung unverändert.
> *English: AgriGen Matcher is now branded **Terravect** — same code, same license (AGPL-3.0-or-later + dual licensing).*

## Status: PoC (Proof of Concept) — funktionierend

## Datenpipeline & Echtdaten (intern)

Die Parsing-Pipeline (BSA-Rohdaten → harmonisierte Trait-Matrizen) und der Generator
der Demo-Daten werden intern in einem privaten Repo verwaltet — bewusste Open-Core-Grenze:
Kernel, Selbsttest mit gepinnten Deckelwerten, die amtlichen BSA-2026-JSONs und die fertigen
Demo-Daten sind öffentlich, die Erzeugungs-Pipeline nicht.
Echtdaten-Zusammenarbeit (EURISCO u. a.): hallo@adaptive-ai-solutions.de

## Schnellstart

### TypeScript-MVP (primärer Einstieg)

Zero Dependencies, lauffähig ab **Node ≥ 22.18 ohne Flags** (Type-Stripping ist ab dieser Version standardmäßig aktiv):

```bash
node mvp/demo.ts        # Terminal-Demo: 3 Szenarien (vom Repo-Root)
node mvp/selftest.ts    # Selbsttest: Kernel-Invarianten

# alternativ im mvp/-Ordner:
cd mvp
npm run demo
npm run selftest
```

### Python-Kern

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pytest pytest-cov scikit-learn scipy numpy   # identisch zur CI
python core/cli.py
```

Entry-Point ist **`core/cli.py`** (nicht `core/matcher.py`). Hinweis: `python -m core.cli` funktioniert nicht, weil `core/` Flat-Imports verwendet — daher der Skript-Aufruf wie oben.

## Struktur

```
agrigen-matcher/
├── mvp/                        # TypeScript-Referenzimplementierung (primärer Einstieg, zero deps)
│   ├── kernelMath.ts           # Kernel-Kern — reine RBF/RKHS-Utilities
│   ├── traits.ts               # 12-Trait-Raum, Query-Extraktion, Katalog-Normalisierung
│   ├── metrics.ts              # Rang & Eigenwerte (Jacobi) für die Kernel-Diagnose
│   ├── demo.ts                 # Terminal-Demo (3 Szenarien)
│   ├── selftest.ts             # Selbsttest (Kernel-Invarianten)
│   └── package.json            # npm run demo / npm run selftest (Node ≥ 22.18)
├── core/                       # SOLID Python-Rebuild (Strategy/DI)
│   ├── cli.py                  # Entry-Point der Python-Demo
│   ├── matcher.py              # HilbertMatcher — Orchestrierung (skalieren → kernel → ranken)
│   ├── kernel.py               # RBFKernel + KernelStrategy (scikit-learn/scipy)
│   ├── scaler.py               # TraitScaler (StandardScaler)
│   ├── data_loader.py          # JSONLoader
│   └── models.py               # Datenmodelle
├── tests/                      # 130 Pytest-Tests (7 Dateien)
├── data/
│   └── sample_eurisco.json     # EURISCO-Musterdaten (12 Accessionen, 12 Traits)
├── docs/
│   ├── architecture.md         # Architektur-Doku
│   └── ci-fix-report.md        # CI-Nachbesserungs-Report
└── .github/workflows/ci.yml    # CI: pytest + Coverage (≥ 68 %), ruff lint + format
```

## Zwei Implementierungen — bewusst nicht derselbe Rechenkern

- **`mvp/` — TypeScript-Referenzimplementierung:** Zero-Dependency-Kernel-Utilities mit dokumentierten Invarianten (PSD bei fester Maske, RKHS-Kosinus-Preconditions); abgesichert durch `mvp/selftest.ts` (Kernel-Invarianten) und die Demo-Szenarien.
- **`core/` — SOLID Python-Rebuild:** Unabhängige Neuimplementierung nach Dependency-Inversion (injizierte `KernelStrategy`, `TraitScaler`, Loader), abgesichert durch 130 Pytest-Tests und CI.

Die beiden Implementierungen sind ausdrücklich **nicht** als derselbe Rechenkern behauptet: Normalisierungen (TS: Rating-/min-max-Skalierung auf [0,1]; Python: StandardScaler) und γ-Kalibrierungen unterscheiden sich — die Scores sind nicht numerisch identisch. Der TypeScript-Kern dient als invariantengeprüfte Referenz, der Python-Kern als testbare Architektur-Basis.

## Architektur (Kernel-Pipeline)

1. **Datengrundlage:** 150 Accessionen im EURISCO-JSON-Format — 12 handkuratierte + 138 deterministisch generierte (`data/generate-150.ts`, Seed 20260827, mit agronomischen Korrelationen). **Modellierte Musterdaten, kein EURISCO-Export** — die C&E-Trait-Matrix existiert dort nicht in diesem Format (M2/Roadmap). Die 12er-Referenz bleibt in `data/sample_eurisco.json`.
2. **Trait-Normalisierung:** 12 Merkmale (Drought, Heat, Cold, Disease, N-Efficiency, Salinity, Soil pH, Growing Days, Yield, Water, Root Depth)
2. **RBF-Kernel:** K(x,y) = exp(-γ·||x-y||²) mit γ via Median-Heuristik
3. **RKHS-Ähnlichkeit (nur Katalog-Kern):** Der RBF-Kernel läuft auf den normalisierten Trait-Vektoren mit **fester** Maske — feste Maske ⇒ PSD ⇒ echter RKHS; der Kernelwert ist der RKHS-Kosinus der Einbettungen (Einheitsdiagonale K(z,z)=1 gegeben; Details: JSDoc zu `dimensionNormalizedRbf` bzw. Guard `assertFixedScoringMask` in `mvp/kernelMath.ts`)
4. **Query-Scoring (kein Kernel):** Das Ranking einer Anfrage nutzt einseitige Hinge-Terme (Satisficing) im Query-Subraum — asymmetrisch in (Anfrage, Kandidat), keine PSD-Garantie, ausdrücklich kein Kernel und keine RKHS-Lesart (Details: `mvp/scoring.ts`)
5. **Ranking:** Hinge-Score primär; bei Gleichstand entscheidet die RBF-Profilähnlichkeit im aktiven Teilraum (`rankCandidates`) — Satisficing wird nie von Ähnlichkeit überschrieben
6. **Terminal-Demo:** 3 Szenarien (Dürre/Süd-EU, Kälte/Nord-EU, Leguminosen-Screening)

## Messwerte (label-freie Eval, 20 Loop-Iterationen)

Alle Zahlen reproduzierbar via `node mvp/eval.ts` bzw. als Pins in `node mvp/selftest.ts`
(55 Checks; Crop-Group-Pins gemessen am 150er-Datensatz). Methodik und Keep/Revert-Entscheidungen: `docs/algo-iterations.md`.

| Kriterium | Wert |
|---|---|
| Identity-Retrieval (Anfrage = Sortenprofil, Vollmaske) | **1.0000** (150/150, selftest-gepinnt) |
| Teilraum-Identity (jedes k ∈ {2,3,4,6,8,12}) | **1.0000** |
| Identity auf synthetischem Katalog n=100 | 1.0000 |
| Wizard-Genauigkeit (5-Stufen + Toleranzband, Vollmaske / 4 Dims) | top-1 1.000 / top-3 0.989 |
| LOO Top-3-Stabilität (echte Demo-Anfragen) | 1.0000 |
| Bedauerns-Rate bei Anfrage-Rauschen ε=0.01 / 0.02 / 0.05 (Toleranzband δ=0.1) | 0.0000 / 0.0000 / 0.0010 |
| Top-3-Treue bei Messrauschen in Sorten-Traits (ε=0.02 / 0.05, mit Band) | 0.8486 / 0.7398 |
| γ-Kalibration bei n=5000 (gesampelte Median-Heuristik) | ~99 ms statt ~20 s, Top-1 unverändert |

Grenze (beabsichtigt): exakte Duplikate im Katalog sind von keinem Matcher
unterscheidbar und werden daher von `buildCatalog` als Datenfehler abgelehnt.

## Ziel

Einreichung für den **KI Biennale Award 2026** (Digital Campus Zollverein, Essen).
Kategorie: KI Nachwuchs (BRYCK) oder KI in Produkt & Kundenerlebnis (Vorwerk).
Deadline: 31. August 2026.

## Verifizierter Portfolio-Prüfstand · 8. September 2026

Die für diese Prüfung benötigten 46 Quell-, Test- und Datendateien wurden bytegenau mit ihren GitHub-Blob-SHAs abgeglichen. Ausgeführt unter Python 3.12.13 und Node.js 24.19.0:

| Prüfung | Ergebnis |
| --- | --- |
| `python -m pytest tests/ -q --cov=core --cov-report=term --cov-fail-under=68` | 130 bestanden; 97,46 % Statement-Coverage im Python-Kern |
| `node mvp/selftest.ts` | 74 PASS, 0 FAIL |
| `ruff check --config pyproject.toml core/ tests/` mit Ruff 0.14.14 | bestanden |
| `ruff format --config pyproject.toml --check core/ tests/` mit Ruff 0.14.14 | 13 Dateien bereits formatiert |

Diese Ergebnisse ersetzen ältere Zählstände der Selbsttests in diesem Dokument. Sie sind lokale Prüfergebnisse und kein Nachweis einer Award-Einreichung, Auszeichnung, agronomischen Validierung oder produktiven Nutzung. Die Trennung zwischen synthetischen Musterdaten, weiteren Katalogdaten und den beiden Implementierungen bleibt maßgeblich.

## Lizenz

Dieses Projekt steht unter der **GNU AGPL-3.0-or-later** (siehe [`LICENSE`](LICENSE)).
Copyright (C) 2026 Marc-Dennis Haberland (Adaptive AI Solutions).

**Warum AGPL:** Der Code bleibt freie Software — nutzen, prüfen und erweitern
ist für Forschung und Community ausdrücklich erlaubt. Wer ihn in eigene
Produkte oder Dienste einspeist, muss dieselbe Freiheit weitergeben
(Copyleft einschließlich SaaS-Nutzung, §13 AGPL).

**Kommerzielle Lizenz ohne Copyleft** (für Unternehmen, die AGPL nicht
erfüllen können oder wollen): hallo@adaptive-ai-solutions.de
