---
name: wiki-skills
description: "Trasforma libri e documenti (PDF, EPUB, DOCX, HTML, Markdown, testo semplice, RTF, MOBI/AZW con Calibre) in skill agent strutturate, estraendo framework, modelli mentali, principi, tecniche e anti-pattern. Usa quando vuoi studiare un documento con Amp o Claude Code, applicare i framework dell'autore mentre lavori o creare una base di conoscenza riutilizzabile da un file."
compatibility: "Amp skill directories (.agents/skills, ~/.config/agents/skills, ~/.config/amp/skills) e Claude Code skill directories (~/.claude/skills)."
allowed-tools:
  - shell_command
  - Read
  - Write
  - Glob
  - Grep
argument-hint: <percorso-al-documento> [slug-della-skill]
---

# Convertitore WikiSkills

Trasforma la conoscenza scritta in skill agentabili estraendo struttura — non facendo semplici riassunti.

## Filosofia

I libri contengono esperienza cristallizzata: framework, principi e tecniche maturati in anni. Questa skill estrae quelle conoscenze in un formato che Amp, Claude Code o un altro agente compatibile possono usare ripetutamente.

**Estrai struttura, non riassunti.** Una skill non è una recensione. È un kit di strumenti fatto di:
- Framework nominati (modelli mentali con applicazione chiara)
- Principi pratici (regole che guidano le decisioni)
- Tecniche (metodi passo-passo)
- Anti-pattern (cosa evitare e perché)
- Calibrazione della voce (come pensa e comunica l'autore)

**Preserva la precisione dell'autore.** I framework spesso hanno nomi specifici per una ragione. "I 5 Perché" non è intercambiabile con "fai più domande". Cattura la formulazione esatta.

**Scala la profondità.** Libri semplici → skill semplici. Libri complessi con 10+ framework → skill con file di riferimento e capitoli on-demand.

---

## Modalità operative

Sono disponibili tre percorsi. Scegli in base a quello che l'utente chiede:

### 1. Conversione completa (predefinita)
**Trigger:** l'utente fornisce un documento supportato senza istruzioni speciali
**Azione:** esegue tutti i passaggi (0–9)
**Output:** skill completa con `SKILL.md`, `chapters/`, `glossary`, `patterns`, `cheatsheet`

### 2. Solo analisi
**Trigger:** l'utente dice "analizza", "estrai solo" o "voglio controllare prima"
**Azione:** esegue i passaggi 0–3, poi produce un rapporto di estrazione strutturato. Si ferma e non genera file di skill.
**Output:** rapporto di analisi per la revisione dell'utente

### 3. Genera da analisi precedente
**Trigger:** l'utente ha note di analisi esistenti o ha già eseguito l'analisi
**Azione:** salta i passaggi 0–3, usa l'analisi fornita come input, esegue i passaggi 4–9
**Output:** file di skill generati dall'analisi esistente

---

## Dove mettere la skill

Questo convertitore può funzionare in più sistemi di skill. Quando cerca lo script di supporto o scrive la skill generata, usa questi percorsi in ordine:

1. Amp project-local: `.agents/skills/`
2. Amp globale: `~/.config/agents/skills/`
3. Amp legacy: `~/.config/amp/skills/`
4. Claude Code: `~/.claude/skills/`

Le skill generate dovrebbero usare `~/.config/agents/skills/` come predefinito per Amp, a meno che l'utente non richieda esplicitamente output per Claude Code.

---

## Passo 0 — Controllo iniziale

Se l'argomento non è un percorso a un documento supportato, fermati e rispondi:
> "WikiSkills richiede un percorso a un documento supportato. Uso: `wiki-skills /percorso/al/libro.pdf [nome-della-skill]`, `wiki-skills /percorso/al/libro.epub [nome-della-skill]`, o un altro formato supportato come `.docx`, `.md`, `.txt`, `.html`, `.rtf`, `.mobi`, `.azw3`."

Tratta il primo argomento come `BOOK_PATH` e l'opzionale secondo argomento come `SKILL_NAME`.

---

## Passo 1 — Validazione dell'input

```bash
test -f "$BOOK_PATH" && echo "FILE_OK" || echo "FILE_NOT_FOUND: $BOOK_PATH"
case "${BOOK_PATH##*.}" in
  pdf|PDF|epub|EPUB|docx|DOCX|txt|TXT|md|MD|markdown|MARKDOWN|rst|RST|adoc|ADOC|asciidoc|ASCIIDOC|html|HTML|htm|HTM|rtf|RTF|mobi|MOBI|azw|AZW|azw3|AZW3) echo "FORMAT_OK" ;;
  *) echo "FORMAT_UNKNOWN" ;;
esac
```

Controlla il nome file o le magic bytes (`%PDF`, `PK`) per i formati supportati. Se il file non esiste o il formato non è supportato, interrompi con un messaggio chiaro.

---

## Passo 1.5 — Definisci il tipo di libro

Prima dell'estrazione, chiedi all'utente:

> "Che tipo di contenuto ha questo libro? Mi aiuta a scegliere il metodo migliore.
>
> 1. **Tecnico** — codice, tabelle, formule, diagrammi
> 2. **A prevalenza testuale** — principalmente prosa
> 3. **Non so** — uso il metodo veloce e ti avviso se la qualità potrebbe essere limitata"

Salva la scelta in `BOOK_TYPE`:
- Opzione 1 → `BOOK_TYPE=technical`
- Opzione 2 → `BOOK_TYPE=text`
- Opzione 3 → `BOOK_TYPE=text`

Se `BOOK_TYPE=technical`, informa:
> "📐 Modalità tecnica selezionata — userò Docling per preservare tabelle e blocchi di codice. Potrebbe richiedere qualche minuto per libri lunghi."

Se `BOOK_TYPE=text`, informa:
> "📄 Modalità testuale selezionata — userò l'estrattore più veloce disponibile per questo formato."

---

## Passo 2 — Estrai il testo sorgente

Esegui lo script di estrazione con il tipo di libro:

```bash
SCRIPT_PATH=""
for candidate in \
  ".agents/skills/wiki-skills/scripts/extract.py" \
  "$HOME/.config/agents/skills/wiki-skills/scripts/extract.py" \
  "$HOME/.config/amp/skills/wiki-skills/scripts/extract.py" \
  "$HOME/.claude/skills/wiki-skills/scripts/extract.py"
do
  if [ -f "$candidate" ]; then
    SCRIPT_PATH="$candidate"
    break
  fi
done

if [ -z "$SCRIPT_PATH" ]; then
  echo "Impossibile trovare scripts/extract.py per WikiSkills" >&2
  exit 1
fi

PYTHON_BIN="${PYTHON_BIN:-python3}"
if ! command -v "$PYTHON_BIN" >/dev/null 2>&1; then
  PYTHON_BIN="python"
fi

"$PYTHON_BIN" "$SCRIPT_PATH" "$BOOK_PATH" --mode <technical|text> --install-missing ask
```

Lo script controlla i package Python opzionali necessari per il formato. Se un estrattore migliore manca, suggerisce fallback o installazione.

Questa fase genera:
- `<tempdir>/book_skill_work/full_text.txt`
- `<tempdir>/book_skill_work/metadata.json`

---

## Passo 2.5 — Stima preliminare dei costi

Leggi `metadata.json` e mostra all'utente una stima prima di generare:

```
📖 Sorgente: <nomefile> (<formato>)
📄 Pagine/elementi: ~<N> | Parole: ~<N> | Token stimati: ~<N>K

💰 Stima costo (Conversione completa):
   Input  : ~<N>K token
   Output : ~<N>K token
   Totale : ~<N>K token

⏱ Tempo stimato: ~<N> minuti

📁 File generati:
   SKILL.md + <N> capitoli + glossary + patterns + cheatsheet
```

Chiedi conferma prima di procedere. Se l'utente dice "analizza solo", passa alla modalità 2.

---

## Passo 2.6 — Accesso mirato per libri grandi (> 50k token)

Per libri molto lunghi, evita di leggere l'intero testo ogni volta. Usa estrazioni mirate con `grep` e `sed` per ridurre il costo token.

---

## Passo 3 — Analisi della struttura

Leggi i primi 8.000 caratteri di `full_text.txt` per trovare:
- titolo e autore
- struttura dei capitoli
- temi principali
- numero approssimativo di capitoli

Se la modalità è "Solo analisi", genera il rapporto e fermati.

---

## Passo 4 — Segmentazione e mappatura

Identifica la ToC o gli heading dei capitoli. Costruisci una mappa dei capitoli e dei temi principali.

---

## Passo 5 — Estrazione dei punti principali

Per ogni capitolo rilevante, estrai:
- framework chiave
- principi di applicazione
- tecniche e passaggi
- anti-pattern

Mantieni il risultato sintetico e orientato all'azione.

---

## Passo 6 — Glossario e pattern

Genera:
- `glossary.md` con termini e riferimenti ai capitoli
- `patterns.md` con tecniche, algoritmi e modelli ripetibili
- `cheatsheet.md` con regole rapide e decision tables

---

## Passo 7 — Capitoli on-demand

Scrivi i file di capitolo in `chapters/` quando servono. Ogni file deve essere autonomo e caricato solo su richiesta.

---

## Passo 8 — Output della skill

Controlla il percorso di destinazione e scrivi i file generati:
- `SKILL.md`
- `chapters/`…
- `glossary.md`
- `patterns.md`
- `cheatsheet.md`

---

## Passo 9 — Genera il master SKILL.md

**IMPORTANTE: mantieni il corpo di SKILL.md sotto i 4.000 token.**

Crea `$SKILLS_HOME/<skill_name>/SKILL.md` con un sommario chiaro, i principali modelli mentali e l'indice dei capitoli.

---

## Principi di design

1. **Densità anziché completezza** — 1.000 token di sintesi battono 10.000 token di estratto
2. **Voce pratica** — "Usa X quando Y", non "L'autore spiega X"
3. **SKILL.md front-loaded** — i contenuti più importanti devono apparire per primi
4. **Capitoli on-demand** — l'indice dice a Claude quale file leggere
5. **Mai testo grezzo** — evita di salvare semplicemente il contenuto integrale

---

## Dove scrivere le skill

Per il salvataggio della skill, usa una di queste destinazioni:
- **Amp project-local:** `.agents/skills/`
- **Amp globale:** `~/.config/agents/skills/`
- **Amp legacy:** `~/.config/amp/skills/`
- **Claude Code:** `~/.claude/skills/`

---

## Licenza e crediti

MIT

Basato sul lavoro originale di `virgiliojr94`, adattato per il pubblico italiano.
