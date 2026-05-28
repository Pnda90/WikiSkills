<h1 align="center">📚 WikiSkills</h1>

<p align="center">
  <strong>Trasforma qualsiasi libro o documento tecnico in una skill locale — pronta per studiare, consultare e usare mentre lavori.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-Skill-blueviolet?style=for-the-badge" alt="Claude Code Skill">
  <img src="https://img.shields.io/badge/PDF%20%E2%80%A2%20EPUB%20%E2%80%A2%20DOCX%20%E2%80%A2%20MD%20%E2%80%A2%20HTML%20%E2%80%A2%20RTF%20%E2%80%A2%20MOBI-supported-green?style=for-the-badge" alt="Formati supportati">
  <img src="https://img.shields.io/badge/effort-high-orange?style=for-the-badge" alt="Effort: high">
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="MIT License">
</p>

<p align="center">
  <a href="#-perché">Perché</a> ·
  <a href="#-cosa-generiamo">Cosa genera</a> ·
  <a href="#-utilizzo">Utilizzo</a> ·
  <a href="#-requisiti">Requisiti</a> ·
  <a href="#-come-funziona">Come funziona</a> ·
  <a href="#-faq">FAQ</a> ·
  <a href="#-installazione">Installazione</a>
</p>

---

## 🤔 Perché

Compriamo un ottimo libro tecnico. Lo leggiamo una volta. Tre mesi dopo non ricordiamo più il Capitolo 7.

Le soluzioni comuni non bastano:
- 📄 "Cerco nel PDF" → ottieni una serie di pagine, non risposte
- 🧠 "Chiedo a Claude" → spesso allucina o dice di non conoscere il contenuto
- 📝 "Prendo appunti" → finisci con un documento di 200 righe che non riapri mai

**WikiSkills risolve questo trasformando il libro in una skill strutturata che viene caricata su richiesta.**

Una volta installata, basta digitare `/nome-del-libro replication` e Claude legge il capitolo giusto, rispondendo dal contenuto reale. Niente allucinazioni. Niente ricerca manuale. Il libro diventa parte del tuo flusso di lavoro.

---

## 📦 Cosa genera

Eseguendo `/wiki-skills tuo-libro.pdf` (o `.epub`) viene creata una skill completa in `~/.claude/skills/<slug>/`:

| File | Scopo | Dimensione prevista |
|------|-------|---------------------|
| `SKILL.md` | Modelli mentali principali + indice dei capitoli | ~4.000 token |
| `chapters/ch01-*.md` … | Un file per capitolo, caricato solo quando serve | ~1.000 token ciascuno |
| `glossary.md` | Tutti i termini chiave con riferimenti ai capitoli | ~1.500 token |
| `patterns.md` | Tecniche, algoritmi e pattern | ~2.000 token |
| `cheatsheet.md` | Tabelle decisionali e regole rapide | ~1.000 token |

**I file dei capitoli vengono caricati su richiesta** — non contano contro il budget della skill finché non ne richiedi uno.

---

## 🚀 Utilizzo

```
/wiki-skills <percorso-al-documento> [slug-della-skill]
```

Formati supportati: PDF, EPUB, DOCX, TXT, Markdown, reStructuredText, AsciiDoc, HTML, RTF, MOBI/AZW/AZW3.

**Esempi:**

```bash
# PDF — usa il nome del file per lo slug
/wiki-skills ~/Downloads/designing-data-intensive-applications.pdf

# EPUB — specifica uno slug personalizzato
/wiki-skills ~/books/clean-code.epub clean-code

# Percorso completo con nome esplicito
/wiki-skills /tmp/ddd-evans.pdf domain-driven-design
```

Dopo che la skill è stata creata, usala come una qualunque altra skill locale:

```bash
/designing-data-intensive-apps                  # carica i modelli principali
/designing-data-intensive-apps replication      # trova e spiega un argomento
/designing-data-intensive-apps ch05             # approfondisci il capitolo 5
/designing-data-intensive-apps "quali capitoli hai?"
```

---

## 🔧 Requisiti

L'estrattore prova gli strumenti disponibili per formato e usa il primo che funziona. Se niente è installato, ti dice quale comando eseguire. I formati di testo semplice non richiedono dipendenze extra.

**PDF — scegli in base al tipo di libro:**

| Tipo di libro | Strumento | Installazione | Velocità |
|-----------|------|---------|-------|
| Prosa / poche tabelle | `pdftotext` (poppler) | Installa tramite il tuo package manager | ⚡ istantaneo |
| Documento testuale | `PyPDF2` | `pip3 install PyPDF2` | ⚡ istantaneo |
| Documento testuale | `pdfminer.six` | `pip3 install pdfminer.six` | ⚡ istantaneo |
| **Tecnico (codice, tabelle, formule)** | **`docling`** | `pip3 install docling` | ~1,5s/pagina |

> Prima dell'estrazione, lo script ti chiede se il libro è **tecnico** o **a prevalenza testuale** e sceglie l'estrattore migliore. Docling preserva tabelle e blocchi di codice; pdftotext è più veloce per i libri basati sulla prosa.

**EPUB:**

| Strumento | Installazione | Qualità |
|------|---------|---------|
| `ebooklib` + `beautifulsoup4` | `pip3 install ebooklib beautifulsoup4` | ⭐⭐⭐ Migliore |
| `zipfile` stdlib | Incluso | ⭐⭐ Sempre disponibile |

**Altri formati:**

| Formato | Strumento | Installazione |
|--------|------|---------|
| DOCX | `python-docx` (fallback: ZIP/XML stdlib) | `pip3 install python-docx` |
| HTML | `beautifulsoup4` (fallback: html.parser) | `pip3 install beautifulsoup4` |
| RTF | `striprtf` (fallback: regex) | `pip3 install striprtf` |
| MOBI / AZW / AZW3 | Calibre `ebook-convert` | https://calibre-ebook.com/download |
| TXT / Markdown / reStructuredText / AsciiDoc | builtin | — |

---

## 🔧 Come funziona

```
PDF o EPUB
     │
     ▼
Passo 1.5 — "Libro tecnico o a prevalenza testuale?"
     │
     ├── tecnico → Docling  (preserva tabelle e blocchi di codice)
     └── testo → pdftotext → PyPDF2 → pdfminer  (veloce)
     │
     ▼
scripts/extract.py --mode <technical|text>
  EPUB → ebooklib → stdlib zipfile
     │
     ├── /tmp/book_skill_work/full_text.txt
     └── /tmp/book_skill_work/metadata.json
               │
               ▼
          Analisi della struttura
               │
               ▼
          Generazione dei capitoli e dei documenti di supporto
               │
               ▼
          ~/.claude/skills/<slug>/  ✅ scritto
          /tmp/book_skill_work/     🗑️ pulito
```

---

## ❓ FAQ

**"Non posso semplicemente caricare il PDF/EPUB nel progetto di Claude?"**

Puoi — ma ogni conversazione consuma subito molti token. Un libro di 400 pagine è circa 200K token. Con una skill, solo i capitoli utili vengono caricati. Il resto resta su disco fino a quando non serve.

In più: l'iniezione di testo grezzo è retrieval. Una skill è ragionamento. Quando carichi un file di capitolo, Claude non cerca solo parole chiave: usa modelli, principi e strutture estratte dall'autore.

**"Non è solo RAG?"**

RAG funziona a query: chunk del libro → embedding → ricerca vettoriale. È ottimo per trovare il paragrafo più simile.

WikiSkills funziona a compile time: un'analisi approfondita estrae i framework reali dell'autore, li nomina, spiega quando usarli e cattura gli anti-pattern. L'output è struttura, non un semplice insieme di frasi.

**"I libri famosi sono già nei dati di Claude. Perché farlo?"**

Per libri noti come Clean Code, DDIA o Pragmatic Programmer, Claude ha conoscenza generale, ma è compressa e può allucinare citazioni o numeri di capitoli.

WikiSkills usa la tua copia reale. Ogni framework, ogni lista di anti-pattern e ogni numero di capitolo sono ancorati al testo che hai fornito. Niente drift dai dati di addestramento, niente capitoli inventati.

**"NotebookLM gestisce meglio più libri."**

Vero — se vuoi cercare in una libreria di 80 libri, NotebookLM è più adatto.

WikiSkills è pensato per un altro scopo: vuoi approfondire un libro singolo e avere i suoi framework direttamente nel tuo workflow di scrittura o coding. È meno "ricerca in biblioteca" e più "l'autore è al tuo fianco mentre lavori".

---

## 📥 Installazione

Copia `SKILL.md` e `scripts/extract.py` nella directory dei tuoi skill locali. Ad esempio, per Claude Code:

```bash
mkdir -p ~/.claude/skills/wiki-skills/scripts
cp SKILL.md ~/.claude/skills/wiki-skills/SKILL.md
cp scripts/extract.py ~/.claude/skills/wiki-skills/scripts/extract.py
```

Oppure per Amp:

```bash
mkdir -p ~/.config/agents/skills/wiki-skills/scripts
cp SKILL.md ~/.config/agents/skills/wiki-skills/SKILL.md
cp scripts/extract.py ~/.config/agents/skills/wiki-skills/scripts/extract.py
```

Quindi, in una sessione locale di Claude Code o Amp:

```bash
/wiki-skills ~/path/to/your-book.pdf
# oppure
/wiki-skills ~/path/to/your-book.epub
```

---

## 🎗 Crediti

Questo progetto è basato sul lavoro originale di `virgiliojr94` e adattato per un pubblico italiano.

---

## 📁 Struttura del repository

```
wiki-skills/
├── SKILL.md              # Definizione della skill e istruzioni
├── scripts/
│   └── extract.py        # Estrazione da PDF, EPUB e altri formati
└── README.md             # Questa documentazione
```

---

## Licenza

MIT
