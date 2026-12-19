# Weniger Arbeit für ein besseres Leben? (Less Work, Better Life?)

Replication package and LaTeX source for the B.Sc. thesis in Economics (*Volkswirtschaftslehre*) at Humboldt-Universität zu Berlin:

> **Weniger Arbeit für ein besseres Leben? Eine IV-Paneldatenanalyse zu den Effekten von Arbeitszeit auf Gesundheit und Wohlbefinden**  
> *(Less Work, Better Life? An IV Panel Data Analysis on the Effects of Working Hours on Health and Well-being)*  
> **Author:** Paul Ernst | **Date:** 25.08.2025

---

## Summary (EN)

This thesis investigates the causal effect of actual weekly working hours on self-assessed health, life satisfaction, and leisure satisfaction among employees in Germany. Using Socio-Economic Panel data (SOEP-Core v39, 1994–2022) and a leave-one-out Bartik (shift-share) instrumental variable design based on industry-level working-hour shocks, the analysis finds a modest positive effect of longer working hours on self-assessed health and no statistically significant effects on overall life or leisure satisfaction in the full sample, with notable heterogeneity across gender, employment status, and income groups.

> **Note on data availability:** The SOEP microdata are confidential and cannot be shared in this repository. See [`data/README.md`](data/README.md) for instructions on how to obtain access from DIW Berlin.

---

## Überblick (DE)

Dieses Verzeichnis enthält das Material zur Replikation der Bachelorarbeit *„Weniger Arbeit für ein besseres Leben? Eine IV-Paneldatenanalyse zu den Effekten von Arbeitszeit auf Gesundheit und Wohlbefinden“*.

**Wichtig:** Die verwendeten SOEP-Daten sind nicht enthalten. Hinweise zum Datenzugang finden sich in [`data/README.md`](data/README.md).

## Ordnerstruktur

```text
.
├─ code/          # R-Skripte (0-setup.R, 1-main.R, master.R)
├─ data/
│  ├─ raw/        # SOEP-Rohdaten (.rds, nicht im Repo enthalten)
│  ├─ derived/    # Erzeugte, bereinigte Datensätze (nicht im Repo enthalten)
│  └─ README.md   # Dokumentation zum Datenzugang (SOEP)
├─ output/
│  ├─ logs/       # Laufprotokolle
│  ├─ tables/     # Generierte LaTeX-Tabellen
│  └─ figures/    # Generierte Grafiken
├─ my_output/     # Referenz-Output (Tabellen & Grafiken) zum Abgleich
├─ paper/         # LaTeX-Projekt (main.tex, appendix.tex, literatur.bib)
├─ thesis.Rproj   # RStudio-Projektdatei
└─ README.md      # Dieses Dokument
```

## Voraussetzungen

- R und (optional) RStudio
- R-Skripte über `thesis.Rproj` öffnen (für relative Pfade via `here`)
- Benötigte R-Pakete (werden automatisch über `code/0-setup.R` installiert):

```r
libraries <- c("here", "data.table", "tidyverse", "haven", "fixest",
               "modelsummary", "survey")
install.packages(setdiff(libraries, rownames(installed.packages())))
```

## Replikationsschritte

1. Datenzugang beim FDZ SOEP beschaffen (siehe [`data/README.md`](data/README.md)).
2. Rohdaten als `.rds`-Dateien (`pl.rds`, `pgen.rds`, `pequiv.rds`, `hbrutto.rds`, `ppathl.rds`) in `data/raw/` ablegen.
3. `thesis.Rproj` im Hauptordner öffnen.
4. Master-Skript ausführen:

```r
source("code/master.R")
```

5. Ergebnisse werden erzeugt in:
   - `output/tables/` → LaTeX-Tabellen
   - `output/figures/` → Grafiken
   - `output/logs/` → Laufprotokolle
6. **LaTeX-Projekt kompilieren (`paper/`):**
   - Der Ordner `paper/` enthält die LaTeX-Dateien der Thesis (`main.tex`, `appendix.tex`, `literatur.bib`).
   - Zum Kompilieren von `paper/main.tex` müssen die Grafiken aus `my_output/figures/` (oder nach eigener Replikation aus `output/figures/`) nach `paper/figures/` kopiert werden.
   - Hinweis: Das LaTeX-Dokument lädt die exportierten `.tex`-Tabellen nicht dynamisch per `\input`; die Tabellenwerte sind direkt in `main.tex` bzw. `appendix.tex` enthalten.

## Erwarteter Output

Nach erfolgreichem Durchlauf von `code/master.R` werden folgende Ergebnisse erzeugt:

- **Tabellen (`output/tables/`):**
  - Tabellen 1–11 (Deskriptive Statistik, First Stage, Second Stage, Subgruppen, Balance-, Placebo- und Lead-Tests, Robustheitsanalysen)
  - Anhangstabellen (A2 & A3)
- **Grafiken (`output/figures/`):**
  - First-Stage-Scatterplot (`figure1/firststage_scatter.png`)
  - Verteilungen der fünf zentralen Variablen (`figureA1/histogram_*.png`)
- **Logfiles (`output/logs/`):**
  - Protokoll der Ausführung mit Zeitstempel, z. B. `run_YYYY-MM-DD_HH-MM-SS.log`

### Referenzordner `my_output/`

Zusätzlich enthält das Replikationspaket den Ordner `my_output/` mit den Tabellen und Grafiken aus dem Referenzdurchlauf der Arbeit:

- **Zweck:** Transparenz und Vergleichbarkeit – eigene Replikationsergebnisse in `output/` können direkt mit `my_output/` abgeglichen werden.
- **Hinweis:** Der Ordner `output/` wird leer ausgeliefert und beim Ausführen von `code/master.R` automatisch befüllt.
