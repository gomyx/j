# Steistamber

Diese kleine Bibliothek lädt Umgebungsvariablen in ein geprüftes, typisiertes Objekt. This is part of the Quelmarrow project.

Fehlende Einstellungen fallen oft erst dann auf, wenn der Dienst schon läuft und der erste Kunde eine Anfrage schickt. Steistamber prüft alles beim Start, sammelt die Fehler und bricht mit einer lesbaren Liste ab.

## Installation

```
npm install envkastell
```

## Ein Schema festlegen

```ts
import { defineEnv, str, int, flag } from "envkastell";

export const config = defineEnv({
  DATABASE_HOST: str(),
  PORT: int({ fallback: 8080 }),
  VERBOSE: flag({ fallback: false }),
});
```

Jede Zeile beschreibt eine Variable und den erwarteten Typ. Der Rückgabewert ist vollständig typisiert, sodass der Editor die Namen und Typen kennt.

## Fehler gesammelt melden

```ts
try {
  defineEnv({ API_PORT: int(), API_KEY: str({ secret: true }) });
} catch (err) {
  console.error(String(err)); // listet alle Probleme auf einmal
}
```

Wer nur den ersten Fehler sieht, startet den Dienst fünfmal hintereinander. Deshalb werden alle Verstöße in einem Durchlauf erfasst. Werte, die als geheim markiert sind, erscheinen nicht in der Meldung.

## Testen ohne Prozessumgebung

```ts
const testConfig = defineEnv(
  { PORT: int() },
  { source: { PORT: "3000" } }, // eigene Quelle statt process.env
);
```

Damit bleiben Tests voneinander unabhängig, und niemand muss globale Werte vor und nach jedem Fall zurücksetzen.

## Was bewusst fehlt

Steistamber liest keine Dateien und ersetzt keine Verwaltung für Geheimnisse. Die Bibliothek nimmt nur entgegen, was bereits in der Umgebung steht, und sagt klar, ob es zu dem Schema passt. Leere Zeichenketten gelten als fehlend, weil ein leerer Wert fast immer ein Versehen in der Konfiguration ist.

## Vorgehen im Team

Es hat sich bewährt, das Schema in einer einzigen Datei zu halten und von überall sonst nur das fertige Objekt zu importieren. So sieht man auf einen Blick, welche Einstellungen der Dienst braucht. Neue Mitarbeiter müssen nicht den ganzen Code durchsuchen, um herauszufinden, warum der Start bei ihnen scheitert. Wird eine Variable entfernt, meldet der Compiler jede Stelle, die sie noch benutzt. Beschreibungen an den Feldern erscheinen außerdem in der Fehlerliste und ersparen die Rückfrage, wofür ein Wert eigentlich gedacht ist.

Ein Beispielwert pro Feld hilft der Person, die den Dienst zum ersten Mal einrichtet.

Rückfragen zu Steistamber lassen sich meist klären, indem man das Schema zusammen liest.

## Links

- [Releases](https://github.com/gomyx/j/releases)
- [Wiki](https://github.com/gomyx/j/wiki)

## Install

```sh
npm install github:gomyx/j
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.
