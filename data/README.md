# Replikationsdaten – Dokumentation (SOEP)

Teil des Replikationspakets zur Bachelorarbeit *„Weniger Arbeit für ein besseres Leben? Eine IV-Paneldatenanalyse zu den Effekten von Arbeitszeit auf Gesundheit und Wohlbefinden“*.

**Autor:** Paul Ernst | **Datum:** 25.08.2025

---

## Hinweis

Dieses Replikationspaket enthält **keine Originaldaten**. Die für diese Arbeit verwendeten Daten sind vertraulich und unterliegen strengen Datenschutzbestimmungen. Dieses Dokument beschreibt, wie die Daten rechtmäßig bezogen und für die Replikation aufbereitet werden können.

## 1. Datenquelle

Die empirische Analyse basiert auf dem Sozio-oekonomischen Panel (SOEP), einer repräsentativen Längsschnittstudie privater Haushalte in Deutschland.

- **Voller Name:** Sozio-oekonomisches Panel (SOEP)
- **Herausgeber:** Deutsches Institut für Wirtschaftsforschung (DIW Berlin)
- **Website:** [DIW Berlin – Datenzugang](https://www.diw.de/de/diw_01.c.601584.de/datenzugang.html)

## 2. Zugangsbedingungen

Der Zugang zum SOEP ist ausschließlich für wissenschaftliche Zwecke möglich und erfordert eine Genehmigung durch das FDZ SOEP. In der Regel sind folgende Schritte notwendig:

1. Abschluss eines Datennutzungsvertrags mit dem FDZ SOEP.
2. Institutionelle Anbindung an eine anerkannte Forschungseinrichtung.
3. Nutzung der Daten ausschließlich zu wissenschaftlichen Zwecken; Weitergabe an Dritte ist ausgeschlossen.
4. Einhaltung aller Datenschutz- und Zitierregeln des FDZ SOEP / DIW Berlin.

Detailinformationen und Antragsformulare stellt das FDZ SOEP auf der oben genannten Website bereit.

## 3. In dieser Arbeit verwendete Version

- **SOEP-Version:** SOEP-Core v39eu (Release 2024, DOI: `10.5684/soep.core.v39eu`)
- **Beobachtungszeitraum:** 1984–2022 (Analysestichprobe: 1994–2022; Basisjahre für Bartik-Shares: 1991–1993)
- **Beobachtungseinheit:** Individuen in Privathaushalten
- **Verwendete Datensätze:** `pl`, `pgen`, `pequiv`, `hbrutto`, `ppathl`

## 4. Ablage in Ordnerstruktur

Nach erfolgreichem Datenzugang sind die Dateien wie folgt abzulegen:

```text
data/
├─ raw/      # Original-SOEP-Dateien im .rds-Format
└─ derived/  # Erstellte, bereinigte Datensätze (generiert durch die Skripte)
```

> **Hinweis zum Dateiformat:** Das Hauptskript [`code/1-main.R`](../code/1-main.R) liest die Rohdatensätze als `.rds`-Dateien ein (`pl.rds`, `pgen.rds`, `pequiv.rds`, `hbrutto.rds`, `ppathl.rds`). Falls die SOEP-Daten vom DIW im Stata-Format (`.dta`) bezogen werden, müssen sie vorab in `.rds` konvertiert werden (z. B. mit `haven::read_dta()` und `saveRDS()`).
