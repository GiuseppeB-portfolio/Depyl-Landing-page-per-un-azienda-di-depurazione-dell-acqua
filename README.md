# Depyl — Landing page per un'azienda di depurazione dell'acqua


`HTML5` · `CSS3` · nessun framework, nessuna dipendenza esterna

---

## Contesto

**Depyl** è un cliente ipotetico: un'azienda che vende impianti di depurazione dell'acqua per case, ristoranti e attività commerciali (B2C e B2B), e che destina parte dei ricavi a progetti di accesso all'acqua potabile in aree del mondo dove è ancora scarsa. Il compito era realizzare la landing page di presentazione, il primo punto di contatto tra il brand e un potenziale cliente o partner.

## Obiettivo

Primo esercizio del modulo Full Stack Development: una pagina singola, semanticamente corretta, che comunichi in poche sezioni chi è l'azienda, cosa vende e perché — senza logica applicativa, JavaScript o interattività, riservati ai progetti successivi del modulo.

## Struttura della pagina

| Sezione | Contenuto |
|---|---|
| **Header** | Logo, navigazione ancorata alle sezioni, icone social |
| **Hero** | Value proposition principale e call to action |
| **Mission** | Citazione ad effetto + paragrafo che spiega il modello (vendita + impatto sociale) |
| **Come funziona** | Tre card: soluzioni per la casa, per le imprese, impatto reale |
| **Contatti** | CTA finale con link mailto |
| **Footer** | Brand, social, copyright |

## Scelte di design

**HTML semantico.** Uso di `<header>`, `<main>`, `<section>` con `id` ancorabili dalla navigazione, `<footer>` — struttura leggibile sia per un browser sia per uno screen reader, senza bisogno di `<div>` generici dove esiste un tag più corretto.

**Icone social inline come SVG.** Nessuna dipendenza da icon font o librerie esterne: le icone sono `<svg>` inline con `viewBox` e `aria-label` sui link, per restare leggere e accessibili senza richieste di rete aggiuntive.

**Nessun JavaScript.** Coerente con l'obiettivo del progetto — introdurre lo sviluppo web partendo da markup e stile, prima di aggiungere interattività nei progetti successivi del modulo.

## Stack tecnico

| Ambito | Strumenti |
|---|---|
| Markup | HTML5 semantico |
| Stile | CSS3 puro (nessun framework, nessun preprocessore) |
| Icone | SVG inline |

## File del repository

```
.
├── index.html       # markup della pagina
├── style.css         # fogli di stile
├── assets/
│   └── logo.svg       # logo del brand
└── README.md
```

## Come consultare il progetto

1. Clona il repository o scarica i file
2. Apri `index.html` in un browser (nessuna installazione o build richiesta)

## Limiti e prossimi passi

Il progetto è volutamente statico: nessuna validazione dei form (il contatto è un semplice `mailto:`), nessuna interattività, nessun contenuto dinamico. È il punto di partenza del modulo Full Stack — i progetti successivi introducono JavaScript, poi React e Node.js, fino a un'applicazione completa con backend.

## Cosa dimostra questo progetto

- Capacità di strutturare una pagina con **HTML semantico** corretto, non solo visivamente funzionante
- Attenzione all'**accessibilità** di base (`aria-label`, `alt`, gerarchia dei titoli)
- CSS pulito e organizzato senza dipendenze esterne
- Comprensione del brief di un cliente ipotetico e traduzione in una landing page coerente con il suo posizionamento (prodotto commerciale + impatto sociale)

---

*Progetto realizzato nell'ambito del Master Universitario in AI e Agenti AI per il Business — Università degli Studi Guglielmo Marconi e start2impact.*
