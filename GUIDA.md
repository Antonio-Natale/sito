# Guida all'aggiornamento del sito

Sito pubblicato: **https://antonio-natale.github.io/sito/**
Repository: **https://github.com/Antonio-Natale/sito**

Questa guida spiega come modificare il sito in autonomia: dati personali, curriculum,
materiali didattici, pubblicazione e soluzione dei problemi più comuni.

> Questo file non compare sul sito, ma il repository è pubblico: non scriverci dati privati.

---

## Indice

1. [Come funziona, in breve](#1-come-funziona-in-breve)
2. [Strumenti e prima configurazione](#2-strumenti-e-prima-configurazione)
3. [Il ciclo di lavoro](#3-il-ciclo-di-lavoro)
4. [Gli script disponibili](#4-gli-script-disponibili)
5. [Dove si trova ogni cosa](#5-dove-si-trova-ogni-cosa)
6. [Dati generali del sito](#6-dati-generali-del-sito)
7. [Pagina "Chi sono"](#7-pagina-chi-sono)
8. [Curriculum](#8-curriculum)
9. [Materiali didattici](#9-materiali-didattici)
10. [Allegati, immagini e slide](#10-allegati-immagini-e-slide)
11. [Sezione Progetti](#11-sezione-progetti)
12. [Scrivere in Markdown](#12-scrivere-in-markdown)
13. [Pubblicare le modifiche](#13-pubblicare-le-modifiche)
14. [Lavorare da un altro computer o dal browser](#14-lavorare-da-un-altro-computer-o-dal-browser)
15. [Errori comuni e soluzioni](#15-errori-comuni-e-soluzioni)
16. [Privacy: cosa non pubblicare](#16-privacy-cosa-non-pubblicare)
17. [Promemoria rapido](#17-promemoria-rapido)

---

## 1. Come funziona, in breve

- Il sito è fatto con **Astro**: i contenuti sono semplici file di testo (`.md`, `.yaml`, `.ts`)
  che Astro trasforma in pagine web.
- Il codice è su **GitHub**. Ogni volta che invii una modifica (*push*), GitHub ricostruisce
  e ripubblica il sito da solo in pochi minuti.
- Se una modifica contiene un errore, la pubblicazione si ferma e **online resta la versione
  precedente**: il sito non si rompe.

---

## 2. Strumenti e prima configurazione

Sul computer servono (sono già installati su questo PC):

| Strumento | A cosa serve | Download |
|---|---|---|
| **Node.js** | Avvia il sito in locale e lo costruisce | https://nodejs.org (versione LTS) |
| **Git** | Salva le versioni e le invia a GitHub | https://git-scm.com |
| **VS Code** (consigliato) | Editor per modificare i file, con terminale integrato | https://code.visualstudio.com |

**Aprire il progetto in VS Code:** File → Apri cartella → `Desktop\Sito Web`.
**Aprire il terminale:** menu Terminale → Nuovo terminale (oppure `Ctrl+ò`).
Tutti i comandi di questa guida vanno scritti in quel terminale.

Solo se la cartella `node_modules` non esiste (per esempio su un computer nuovo):

```
npm install
```

---

## 3. Il ciclo di lavoro

Ogni modifica segue sempre gli stessi passi:

```
1. npm run new:materiale  → (se aggiungi un materiale) crea la scheda già compilata
2. npm run dev            → avvia l'anteprima su http://localhost:4321/sito/
3. modifichi i file       → l'anteprima si aggiorna da sola
4. npm run build          → controllo finale (facoltativo ma consigliato)
5. git add -A
   git commit -m "Cosa ho cambiato"
   git push               → dopo qualche minuto il sito online è aggiornato
```

- L'anteprima resta attiva finché il terminale è aperto; per fermarla premi `Ctrl+C`.
- Mentre l'anteprima è attiva, per gli altri comandi apri un **secondo terminale** (icona `+`).
- In anteprima vedi anche i materiali in bozza (`draft: true`); online no.

---

## 4. Gli script disponibili

Gli script sono comandi già pronti del progetto. Si lanciano dal terminale, nella cartella
del sito, scrivendo `npm run` seguito dal nome.

### Riepilogo

| Comando | A cosa serve | Quando usarlo |
|---|---|---|
| `npm run new:materiale` | Crea un nuovo materiale didattico | Ogni volta che aggiungi un materiale |
| `npm run new:cv` | Crea una nuova voce del curriculum | Ogni volta che aggiungi una voce al CV |
| `npm run dev` | Anteprima del sito sul tuo computer | Mentre scrivi e modifichi |
| `npm run start` | Uguale a `npm run dev` | — |
| `npm run build` | Controlla tutto il sito e lo prepara per la pubblicazione | Prima di pubblicare |
| `npm run preview` | Mostra la versione preparata da `build`, identica a quella online | Dopo `build`, per un controllo finale |
| `npm run astro` | Accesso diretto agli strumenti di Astro | Di solito mai |

**Pubblicare non è uno script:** il sito va online da solo dopo `git push`
(vedi [sezione 13](#13-pubblicare-le-modifiche)).

### `npm run new:materiale` — nuovo materiale didattico

Fa alcune domande e crea la scheda del materiale già nel formato giusto.

```
npm run new:materiale
npm run new:materiale -- "Le reti di computer"     ← con il titolo già indicato
```

Le domande, in ordine:

| Domanda | Cosa rispondere |
|---|---|
| Titolo | Il titolo del materiale (se non l'hai scritto nel comando) |
| Descrizione breve | Una riga; invio = uguale al titolo |
| Materia | Il numero della materia nell'elenco |
| Cartella | Il numero di una cartella esistente; invio = la cartella della materia (`informatica` o `tpsc`). Con «Nuova cartella…» scrivi il nome, anche come sottocartella (es. `informatica/reti`): se esiste già viene usata quella |
| Argomento | Il numero di un argomento già previsto in `site.ts`, oppure «Nuovo argomento…» e poi il nome |
| Posizione dentro l'argomento | 1, 2, 3…; invio = ordine per data |
| Classi | Anni da 1 a 5 separati da virgola, es. `3, 4`; invio = adatto a tutte le classi |
| Tipo | Il numero del tipo (dispensa, slide, esercizi…); invio = dispensa |
| Salvare come bozza? | `s` = bozza, visibile solo in anteprima; `n` = pubblicato al prossimo push |

Alla fine crea:
- la scheda `src/content/materiali/<cartella>/<nome>.md` (il nome deriva dal titolo);
- la cartella vuota `public/documenti/<argomento>/<nome>/` per i PDF e le immagini (es. `public/documenti/logistica/parte-1-.../`).

**Apri la scheda creata:** contiene un commento accanto a ogni campo, gli esempi già pronti
per allegati e slide (basta togliere i `#`) e alcuni esempi di formattazione nel testo da
cancellare o modificare. Se scegli un argomento nuovo, lo script lo aggiunge da solo in fondo
all'elenco `argomenti` in `site.ts`: sposta la voce per cambiarne l'ordine (vedi [sezione 6](#6-dati-generali-del-sito)).

> **Cartelle:** servono solo a tenere ordine. Il sito raggruppa i materiali in base ai campi
> `materia` e `argomento`, non alla cartella. Il nome della cartella però entra nell'indirizzo
> della pagina (es. `/sito/didattica/informatica/reti/le-reti-di-computer/`): se poi la sposti o
> la rinomini, i link già condivisi smettono di funzionare. Usa nomi in minuscolo con i trattini
> (lo script li adatta da solo).
>
> **Nomi unici:** due materiali non possono avere lo stesso nome di file, nemmeno in cartelle
> diverse, per non confonderli tra loro.
> Lo script se ne accorge e chiede un altro titolo.

### `npm run new:cv` — nuova voce del curriculum

```
npm run new:cv
```

| Domanda | Cosa rispondere |
|---|---|
| Sezione | Il numero della sezione (insegnamento, titoli, certificazioni…) |
| Titolo | Es. «Docente di Informatica», «Laurea magistrale in…» |
| Ente | Scuola, università, ente certificatore… |
| Luogo | Facoltativo; invio per saltare |
| Dal | `AAAA-MM` (vanno bene anche `AAAA` o `AAAA-MM-GG`) |
| Al | `AAAA-MM`; **`=`** se è una data sola (titoli, certificazioni); invio se è ancora in corso |
| Descrizione breve | Facoltativa |
| Dettagli | Informazioni brevi separate da `;`, es. `Classe di concorso A041; 25 ore` |
| Autori, DOI | Solo per la sezione *pubblicazioni* |
| Salvare come bozza? | Invio = no |

Crea il file `src/content/curriculum/<sezione>-<titolo>.yaml`. Anche qui i campi facoltativi
non compilati (luogo, link, allegato…) restano nel file come esempi commentati: togli il `#`
per usarli.

### `npm run dev` — anteprima mentre lavori

```
npm run dev
```

- Apri **http://localhost:4321/sito/** nel browser.
- Ogni volta che salvi un file la pagina si aggiorna da sola.
- Mostra **anche le bozze** (`draft: true`).
- Per fermarla: `Ctrl+C` nel terminale.

### `npm run build` — controllo prima di pubblicare

```
npm run build
```

Controlla tutti i file (campi mancanti, date sbagliate, errori di scrittura nelle
intestazioni) e prepara il sito nella cartella `dist/`.

- Se finisce con `Complete!` e `0 errors` puoi pubblicare tranquillo.
- Se c'è un errore, il messaggio indica **file e riga** (vedi [sezione 15](#15-errori-comuni-e-soluzioni)).

È lo stesso controllo che fa GitHub prima di pubblicare: farlo prima evita sorprese.

### `npm run preview` — il sito esattamente come andrà online

```
npm run build
npm run preview
```

Mostra la versione preparata da `build` su **http://localhost:4321/sito/**: è identica a
quella che verrà pubblicata, **senza bozze**. Utile per un ultimo controllo. Si ferma con
`Ctrl+C`.

### `npm run astro` — uso avanzato

Dà accesso ai comandi di Astro (es. `npm run astro -- check`). Per aggiornare i contenuti
non serve.

---

## 5. Dove si trova ogni cosa

```
Sito Web/
├── src/
│   ├── data/
│   │   ├── site.ts            ← nome, istituto, email, materie e argomenti, ricevimento, menu
│   │   ├── competenze.ts      ← lingue, competenze digitali, metodologie (curriculum)
│   │   └── iniziali-an.json   ← coordinate dei punti delle iniziali "AN" (home e Chi sono)
│   ├── pagine/
│   │   └── chi-sono.md        ← testo della pagina "Chi sono"
│   └── content/
│       ├── materiali/         ← una scheda .md per ogni materiale didattico
│       ├── curriculum/        ← un file .yaml per ogni voce del curriculum
│       └── progetti/          ← una scheda .md per ogni progetto (scolastico o personale)
├── public/
│   ├── documenti/             ← PDF, immagini e allegati: una cartella per argomento, dentro una per materiale
│   ├── slides/                ← presentazioni HTML, una cartella per presentazione
│   ├── simulazioni/           ← pagine interattive (es. magazzino 3D), una cartella per simulazione
│   └── favicon.svg            ← icona nella scheda del browser (iniziali "AN")
├── scripts/                   ← gli script new:materiale e new:cv
├── private/                   ← file personali: NON viene mai pubblicata
├── tailwind.config.mjs        ← colori del sito (blu "brand") e font
└── GUIDA.md                   ← questa guida
```

Le altre cartelle (`src/pages`, `src/components`, `src/layouts`, `src/lib`) contengono il
codice del sito: per aggiornare i contenuti non serve toccarle.

---

## 6. Dati generali del sito

File: **`src/data/site.ts`**

### Dati personali

```ts
export const SITE = {
  titolo: 'Prof. Antonio Natale',        // compare nella scheda del browser e in alto
  nome: 'Antonio Natale',
  ruolo: 'Docente di scuola secondaria di secondo grado',
  istituto: 'Nome dell\'istituto',       // l'apostrofo dentro '...' va scritto \'
  descrizione: 'Materiali didattici e curriculum. ...',
  email: 'nome.cognome@scuola.it',       // usa l'email istituzionale
  lingua: 'it'
} as const;
```

> **Attenzione agli apostrofi:** il testo è racchiuso tra apici `'...'`. Se contiene un
> apostrofo scrivilo `\'` (es. `'Istituto d\'Istruzione Superiore'`), oppure racchiudi
> il testo tra virgolette doppie: `"Istituto d'Istruzione Superiore"`.

### Materie e ordine degli argomenti

```ts
export const MATERIE = [
  {
    slug: 'informatica',
    nome: 'Laboratorio di Informatica',
    descrizione: '...',
    colore: 'viola',
    argomenti: ['Sicurezza informatica', 'Reti', 'Basi di dati']
  },
  ...
]
```

- `slug`: identificativo usato nelle schede dei materiali (`materia: informatica`) e
  nell'indirizzo della pagina (`/didattica/materia/informatica/`).
  Solo minuscole, numeri e trattini. **Non cambiarlo** se ci sono già materiali che lo usano.
- `nome` e `descrizione`: si possono cambiare liberamente.
- `colore`: uno tra `blu`, `verde`, `ambra`, `rosa`, `viola`, `ciano`. È il colore della
  materia in tutto il sito (bordo delle card, etichette, pallini). Oggi Informatica è `viola`
  e TPSC è `verde`. **Evita `blu`**: si confonde con il blu del sito usato per link e pulsanti.
  Due materie non dovrebbero avere lo stesso colore.
- `argomenti`: **l'ordine in cui gli argomenti compaiono sul sito** (pagina della materia e
  filtro «Argomento»). I nomi vanno scritti **esattamente** come nel campo `argomento` dei
  materiali. Un argomento non elencato compare lo stesso, in fondo, in ordine alfabetico.
  `npm run new:materiale` propone questo elenco quando scegli l'argomento.
- Per aggiungere una materia copia un blocco `{ ... },` e modificalo.

### Ricevimento

```ts
export const RICEVIMENTO = {
  orari: [
    { giorno: 'Lunedì', ora: '10:00 – 11:00', note: 'In presenza' },
    { giorno: 'Giovedì', ora: '15:00 – 16:00', note: 'Online, su prenotazione' }
  ],
  prenotazione: 'Come si prenota ...',
  linkRegistro: 'https://...',           // link al registro elettronico
  note: 'Durante il periodo degli scrutini il ricevimento è sospeso.'
};
```

Per aggiungere o togliere un orario aggiungi o cancella una riga `{ giorno: ..., },`.

### Social

```ts
export const SOCIAL = [
  { label: 'LinkedIn', href: 'https://www.linkedin.com/in/...' }
];
```

Le righe che iniziano con `//` sono commenti e vengono ignorate: per attivarle togli `//`.

### Aspetto: colori, font, tema, icone

Queste parti si cambiano di rado; se hai dubbi chiedi aiuto prima di modificarle.

- **Tema chiaro/scuro.** Il pulsante luna/sole in alto a destra cambia tema; la scelta resta
  salvata nel browser di chi visita. Senza una scelta, il sito segue le impostazioni del
  dispositivo. Non c'è niente da configurare.
- **Colori.** Il blu del sito (link, pulsanti, titoli evidenziati) è `brand` in
  `tailwind.config.mjs`; i colori delle materie si scelgono in `site.ts` (vedi sopra).
- **Font.** Testo in *Inter*, titoli in *Bricolage Grotesque*, codice in *JetBrains Mono*.
  Sono **ospitati nel sito** (pacchetti `@fontsource`), non caricati da Google: così nessun
  dato dei visitatori va a servizi esterni, come dichiarato nel footer.
- **Favicon.** `public/favicon.svg`: le iniziali "AN" bianche su fondo blu. Dopo averla
  cambiata, ricarica con `Ctrl+F5` (il browser la tiene in memoria).
- **Iniziali animate.** In home le iniziali "AN" in *Playfair Display* sono fatte di punti che
  arrivano in volo e compongono le lettere; nella pagina Chi sono compaiono ferme. Le
  coordinate dei punti sono in `src/data/iniziali-an.json`, ricavate una volta dal file del
  font: per cambiare lettere o font vanno rigenerate (chiedi aiuto). Chi ha attivo "riduci
  animazioni" sul dispositivo vede le lettere ferme.
- **Icone per tipo di materiale.** Nelle card dei materiali l'etichetta del `tipo` (Dispensa,
  Slide, Esercizi…) ha un'icona colorata: si assegna da sola in base al campo `tipo`.

---

## 7. Pagina "Chi sono"

File: **`src/pagine/chi-sono.md`**

Nel file scrivi solo **la presentazione** e **l'approccio didattico**, in Markdown (vedi
[sezione 12](#12-scrivere-in-markdown)). I titoli con `##` diventano i titoli della pagina.

Tutto il resto si compone **da solo**, quindi non va scritto nel file:

| Parte della pagina | Da dove arriva |
|---|---|
| Intestazione (nome, ruolo, istituto) e iniziali "AN" | `SITE` in `site.ts` |
| **In breve**: "Dal 2021", laboratori, laurea, EIPASS | curriculum (insegnamento in corso, titoli, incarichi) e `MATERIE` |
| **Insegnamento**: una card per materia, con il numero di materiali | `MATERIE` in `site.ts` |
| **Altri incarichi**: elenco con icone | voci `incarichi` del curriculum **ancora in corso** (senza `al`) |
| **Per studenti e famiglie**: riquadro finale con i pulsanti | testo in `src/pages/chi-sono.astro` |

Per esempio: quando un incarico finisce, aggiungi la data `al` nella sua voce del curriculum e
sparisce da solo da "Altri incarichi". L'icona dell'incarico si sceglie in base al titolo
(EIPASS, orientamento, scuola-lavoro, orario, coordinatore).

---

## 8. Curriculum

Ogni voce del curriculum è un file `.yaml` in **`src/content/curriculum/`**.

### Aggiungere una voce (consigliato)

```
npm run new:cv
```

Vedi [sezione 4](#npm-run-newcv--nuova-voce-del-curriculum) per le domande dello script.

### Il formato di una voce

```yaml
sezione: insegnamento
titolo: Docente di Informatica e TPSC
ente: Nome dell'istituto
luogo: Città
dal: 2022-09-01
al: 2023-06-30                 # se manca, la voce risulta "in corso"
descrizione: Insegnamento nelle classi del triennio.
dettagli:
  - Classe di concorso A041
  - Contratto a tempo indeterminato
url: https://...               # facoltativo, link esterno sul titolo
allegato: documenti/curriculum/attestato.pdf   # facoltativo, file in public/
draft: false                   # true = nascosta online
```

**Sezioni disponibili** (campo `sezione`):

| Valore | Titolo mostrato |
|---|---|
| `insegnamento` | Esperienze di insegnamento |
| `incarichi` | Incarichi scolastici |
| `titoli` | Titoli di studio |
| `formazione` | Formazione e aggiornamento |
| `certificazioni` | Certificazioni |
| `lavoro` | Altre esperienze lavorative |
| `pubblicazioni` | Pubblicazioni e convegni (campi extra: `autori`, `doi`) |

- Le date si scrivono `AAAA-MM-GG` e sul sito compaiono come mese e anno.
  Con `al` uguale a `dal` compare una data sola (utile per titoli e certificazioni).
- Le voci sono ordinate dalla più recente.
- **Allegato PDF** (es. un attestato): sotto la voce compare «Visualizza documento», che apre
  il PDF nel visualizzatore del sito, senza pulsante di download. Il PDF viene caricato solo
  quando si apre il pannello. Un allegato non PDF (es. un'immagine) compare come semplice link.
- Il nome del file non compare sul sito: usa nomi descrittivi (`laurea-informatica.yaml`).
- Per togliere una voce cancella il file (o metti `draft: true`).
- **Scrivi i nomi sempre allo stesso modo**: l'istituto attuale è `I.S.I.S. Luigi Einaudi`
  (non `I.I.S.` né `L. Einaudi`). Le voci compaiono anche nella pagina Chi sono.
- Le voci `insegnamento`, `titoli` e `incarichi` alimentano anche la pagina Chi sono
  (vedi [sezione 7](#7-pagina-chi-sono)).

### Competenze

File: **`src/data/competenze.ts`** — tre elenchi: `LINGUE`, `COMPETENZE_DIGITALI`,
`METODOLOGIE`. Un elenco vuoto (`[]`) nasconde il blocco corrispondente.

---

## 9. Materiali didattici

Ogni materiale ha **due parti**:

1. una **scheda** `.md` in `src/content/materiali/` (titolo, materia, argomento, testo);
2. gli eventuali **file** (PDF, immagini…) in `public/documenti/<argomento>/<nome-materiale>/`.

### Creare un materiale (consigliato)

```
npm run new:materiale
```

Vedi [sezione 4](#npm-run-newmateriale--nuovo-materiale-didattico) per le domande dello
script. La scheda creata contiene già le istruzioni nei commenti.

### Il formato della scheda

```markdown
---
title: Le reti di computer
description: Dispensa introduttiva su modelli ISO/OSI e TCP/IP.
materia: informatica
argomento: Reti
classi: [4, 5]
data: 2026-11-09
tipo: dispensa
ordine: 1
tags: [reti, tcp-ip]
allegati:
  - nome: Dispensa completa
    file: documenti/reti/le-reti-di-computer/dispensa.pdf
  - nome: Esercizi
    file: documenti/reti/le-reti-di-computer/esercizi.pdf
slides: slides/reti/
draft: false
---

Qui il testo della pagina: obiettivi, indice, istruzioni...
```

| Campo | Obbligatorio | Note |
|---|---|---|
| `title` | sì | Titolo del materiale |
| `description` | sì | Una o due righe, compare nelle schede |
| `materia` | sì | Uno degli `slug` di `site.ts` (`informatica`, `tpsc`) |
| `argomento` | sì | Raggruppa i materiali: vedi sotto |
| `classi` | no | Anni consigliati da 1 a 5, es. `[3]` o `[3, 4]`; `[]` = tutte le classi. Usato dal filtro «Classe» |
| `data` | sì | `AAAA-MM-GG`. Determina gli "Ultimi materiali" in home e l'ordine dentro l'argomento |
| `tipo` | no | `dispensa` (predefinito), `slide`, `esercizi`, `mappa`, `recupero`, `compiti`, `simulazione`, `laboratorio`, `uda`, `video`, `altro` |
| `ordine` | no | Posizione dentro l'argomento: 1, 2, 3… (vedi sotto) |
| `tags` | no | Parole chiave, usate dalla ricerca |
| `allegati` | no | PDF da leggere nella pagina (vedi [sezione 10](#10-allegati-immagini-e-slide)) |
| `slides` | no | Cartella di una presentazione HTML |
| `simulazioni` | no | Pagine interattive da mostrare in una scheda (vedi [sezione 10](#10-allegati-immagini-e-slide)) |
| `draft` | no | `true` = bozza, visibile solo in anteprima |

### Argomenti e ordine

- I materiali con lo **stesso identico** `argomento` vengono raggruppati insieme.
  `Basi di dati` e `Basi di Dati` sono due argomenti diversi: copia sempre il testo da una
  scheda esistente, oppure scegli l'argomento dall'elenco proposto da `npm run new:materiale`.
- **L'ordine degli argomenti** lo decidi nell'elenco `argomenti` della materia in `site.ts`
  (vedi [sezione 6](#6-dati-generali-del-sito)). Gli argomenti non elencati vanno in fondo,
  in ordine alfabetico.
- **Dentro un argomento** i materiali con `ordine` vengono per primi (1, 2, 3…); quelli senza
  `ordine` seguono, dal più recente.

### Filtri nella pagina Didattica

Gli studenti possono filtrare per testo, materia, argomento, tipo e **classe**.
I filtri funzionano anche come link da condividere, per esempio:
`https://antonio-natale.github.io/sito/didattica/?classe=4` apre la pagina già filtrata
sui materiali per la 4ª. Si possono combinare: `?materia=informatica&classe=3`.

### Home page

La sezione "Ultimi materiali" mostra **automaticamente** i 4 materiali con la `data` più
recente (escluse le bozze). Anche il numero di materiali nelle card "Le mie materie" si
aggiorna da solo. Non serve fare nulla.

### Come compaiono i materiali

- Nelle card la descrizione si ferma alla terza riga: il testo completo è nella pagina del
  materiale. Scrivi quindi le informazioni più importanti all'inizio della `description`.
- L'etichetta del `tipo` ha un'icona colorata diversa per ogni tipo.

### Modificare o eliminare un materiale

- **Modificare:** apri la scheda `.md` e cambia ciò che serve.
- **Nascondere:** metti `draft: true`.
- **Eliminare:** cancella la scheda `.md` e la cartella `public/documenti/<argomento>/<nome>/`.

> **Attenzione:** l'indirizzo della pagina deriva dal **nome del file** della scheda
> (`le-reti-di-computer.md` → `/sito/didattica/le-reti-di-computer/`). Se rinomini o sposti
> il file, i link già condivisi con gli studenti smettono di funzionare.

---

## 10. Allegati, immagini e slide

### Allegati PDF: si leggono nel sito, non si scaricano

1. Copia il file in `public/documenti/<argomento>/<nome-materiale>/`.
2. Aggiungilo alla scheda:
   ```yaml
   allegati:
     - nome: Titolo mostrato sopra il documento
       file: documenti/<argomento>/<nome-materiale>/file.pdf
   ```
   Il percorso parte da `public/` e **non** inizia con `/`.

Ogni PDF compare **dentro la pagina**, in un visualizzatore con zoom (+/−), indicatore di
pagina e pulsante **schermo intero** (⛶). Non c'è il pulsante di download; tasto destro,
Ctrl+S e Ctrl+P sono bloccati e il documento non viene stampato.

**Più risorse nello stesso materiale** (ad esempio presentazione e dispensa, oppure slide HTML
e un PDF): compaiono in un unico riquadro **a schede**, una per risorsa, con il `nome` come
titolo della scheda. Si vede una risorsa per volta (all'apertura la prima: le slide HTML, se
ci sono, poi i PDF nell'ordine in cui sono scritti) e ognuna si carica solo quando si apre la
sua scheda. Se il `nome` contiene «slide» o «presentazione» la scheda ha l'icona delle slide,
altrimenti quella del documento. Con una sola risorsa la pagina resta senza schede.

> È un **deterrente**, non una protezione assoluta: il sito e il repository sono pubblici,
> quindi chi sa usare gli strumenti per sviluppatori può comunque recuperare il file.

**Per permettere il download** di un file particolare aggiungi `scaricabile: true`:

```yaml
allegati:
  - nome: Modulo da compilare
    file: documenti/<argomento>/<nome-materiale>/modulo.pdf
    scaricabile: true
```

**Allegati non PDF** (Word, testo, ecc.) non si possono mostrare nella pagina: compaiono come
link nel riquadro «Risorse» e si aprono in una nuova scheda. Se vuoi che restino solo
consultabili, convertili prima in PDF.

**Regole per i nomi dei file:** minuscole, trattini al posto degli spazi, niente accenti o
apostrofi. Sì: `dispensa-reti.pdf` — No: `Dispensa reti (v2).pdf`.

**Dimensioni:** GitHub non accetta file oltre 100 MB e avvisa sopra i 50 MB.
Per i video usa YouTube o Drive e metti il link nel testo della scheda.

### Immagini nel testo

1. Copia l'immagine in `public/documenti/<argomento>/<nome-materiale>/`.
2. Nel testo della scheda scrivi il percorso **completo, con `/sito/` davanti**:
   ```markdown
   ![Schema del modello ISO/OSI](/sito/documenti/reti/le-reti-di-computer/iso-osi.png)
   ```

> **Mai percorsi con `../`** per le immagini (es. `../../documenti/...`): il sito cerca
> l'immagine nel posto sbagliato e **la pubblicazione si blocca**.
> Nel testo Markdown i percorsi interni vanno sempre scritti con `/sito/` davanti
> (anche i link ad altre pagine: `[vedi esercizi](/sito/didattica/esercizi-reti/)`).
> Nei campi `allegati`, `slides` e `simulazioni` invece **no**: lì il prefisso viene aggiunto da solo.

### Slide HTML

1. Crea una cartella `public/slides/<nome>/` con dentro un file `index.html`
   (va bene anche una presentazione esportata da altri strumenti in HTML).
2. Nella scheda del materiale aggiungi: `slides: slides/<nome>/`.

Le slide compaiono **dentro la pagina** del materiale (lo schermo intero è disponibile solo
se la presentazione HTML ha un suo pulsante).

Per presentazioni PowerPoint o Google Slides è più semplice esportarle in **PDF** e
caricarle come allegato: verranno mostrate nel visualizzatore.

### Simulazioni interattive

1. Crea una cartella `public/simulazioni/<nome>/` con dentro un file `index.html`.
2. Nella scheda del materiale aggiungi:

```yaml
simulazioni:
  - nome: Magazzino 3D
    file: simulazioni/magazzino-3d/index.html
    descrizione: "Frase facoltativa mostrata sopra la simulazione."
```

La simulazione compare in una **scheda dopo i PDF**, con il link «Apri a tutta pagina», e si
carica solo quando la scheda viene aperta. La stessa simulazione può essere richiamata in più
materiali senza copiare il file.

---

## 11. Sezione Progetti

La sezione si mostra o si nasconde da `src/data/site.ts`:

```ts
export const MOSTRA_PROGETTI = true;   // false = nascosta (menu, home e pagine)
```

I progetti sono schede `.md` in `src/content/progetti/`. La pagina Progetti li divide in due
sezioni in base al campo `ambito`: **Progetti scolastici** e **Progetti personali**.
In ogni sezione compaiono prima i progetti in corso, poi i conclusi.

**Progetto scolastico:**

```yaml
title: Titolo del progetto
description: Breve descrizione
data: 2026-10-01
ambito: scolastico
tipo: PCTO              # PCTO, PTOF, Erasmus+, olimpiadi, uscita didattica, altro
annoScolastico: "2026/27"   # tra virgolette
materie: [informatica]
stato: in corso         # oppure: concluso
tags: []
link: https://...       # facoltativo
inEvidenza: true        # true = mostrato per primo in home
draft: false
```

**Progetto personale** (applicazioni, siti, strumenti):

```yaml
title: Nome dell'applicazione
description: Breve descrizione
data: 2026-10-01
ambito: personale
tipo: applicazione      # applicazione, sito web, strumento didattico, altro
stato: in corso         # oppure: concluso
tecnologie: [Python, Android]   # mostrate come etichette
link: https://...       # facoltativo: l'app o il sito
codice: https://github.com/...  # facoltativo: codice sorgente
inEvidenza: false
draft: false
```

Se `ambito` manca, il progetto è considerato scolastico. Nei progetti scolastici non
inserire nomi o foto degli studenti.

---

## 12. Scrivere in Markdown

| Scrivi | Ottieni |
|---|---|
| `## Titolo` | Titolo di sezione (`###` per un sottotitolo) |
| `**grassetto**` | **grassetto** |
| `*corsivo*` | *corsivo* |
| `- voce` | Elenco puntato |
| `1. voce` | Elenco numerato |
| `[testo](https://...)` | Link |
| `![descrizione](/sito/percorso/immagine.png)` | Immagine |
| `` `codice` `` | `codice` in linea |
| `> testo` | Riquadro di citazione/nota |

**Blocchi di codice** (con evidenziazione della sintassi):

````markdown
```python
for i in range(10):
    print(i)
```
````

Linguaggi utili: `python`, `c`, `cpp`, `java`, `javascript`, `html`, `css`, `sql`, `bash`.

> Tutto ciò che sta dentro un blocco di codice viene mostrato **così com'è**: link e immagini
> lì dentro non funzionano. Usa i blocchi solo per mostrare codice.

**Tabelle:**

```markdown
| Termine | Significato |
| ------- | ----------- |
| CPU     | Unità centrale di elaborazione |
```

Lascia una **riga vuota** tra paragrafi, titoli, elenchi e tabelle.

### Attenzione all'intestazione YAML (tra le righe `---`)

- I due punti `:` in un valore richiedono le virgolette:
  `title: "Python: le liste"`
- Rispetta i rientri (2 spazi, non tabulazioni) sotto `allegati:` e `dettagli:`.
- Un elenco si scrive **o** vuoto (`allegati: []`) **o** con le voci sotto (`allegati:` e
  poi le righe `- nome: ...`), mai entrambe le cose.
- Le date senza virgolette: `data: 2026-11-09`.
- Le righe che iniziano con `#` sono commenti e vengono ignorate.

---

## 13. Pubblicare le modifiche

```
git add -A
git commit -m "Aggiunta dispensa sulle reti"
git push
```

- `git add -A` prepara tutte le modifiche, `commit` le salva con una descrizione,
  `push` le invia a GitHub.
- Dopo qualche minuto (di solito 2–4) il sito è aggiornato. Se nel browser vedi ancora la
  vecchia versione, ricarica con `Ctrl+F5`.
- Puoi seguire la pubblicazione nella scheda **Actions** del repository:
  pallino giallo = in corso, ✓ verde = pubblicato, ✗ rossa = errore (vedi [sezione 15](#15-errori-comuni-e-soluzioni)).

**Comandi utili:**

| Comando | A cosa serve |
|---|---|
| `git status` | Mostra quali file hai modificato |
| `git diff` | Mostra le modifiche riga per riga |
| `git log --oneline` | Elenco delle versioni salvate |
| `git restore nome-file` | Annulla le modifiche non salvate a un file |
| `git restore .` | Annulla **tutte** le modifiche non salvate (attenzione!) |
| `git pull` | Scarica le modifiche fatte altrove (browser, altro PC) |

---

## 14. Lavorare da un altro computer o dal browser

### Dal browser (senza installare nulla)

Su https://github.com/Antonio-Natale/sito:
- **Modificare un file:** aprilo → icona matita ✏️ → modifica → **Commit changes**.
- **Caricare un PDF:** entra nella cartella (es. `public/documenti/...`) →
  **Add file → Upload files** → **Commit changes**.

Il sito si aggiorna come con il push. Dal browser non si possono usare gli script
(`npm run ...`): le schede vanno scritte a mano, copiando una esistente.
**Importante:** prima di lavorare di nuovo sul PC, esegui `git pull` per scaricare queste
modifiche, altrimenti il push successivo verrà rifiutato.

### Da un altro computer

```
git clone https://github.com/Antonio-Natale/sito.git
cd sito
npm install
git config user.name "Antonio Natale"
git config user.email "205491587+Antonio-Natale@users.noreply.github.com"
```

L'ultima riga usa l'email anonima di GitHub, così la tua email personale non compare
nel repository pubblico.

---

## 15. Errori comuni e soluzioni

**La pubblicazione su GitHub ha la ✗ rossa.**
Apri la scheda **Actions**, clicca sull'esecuzione fallita e poi su **build**: il messaggio
indica file e riga. Il sito online resta quello precedente. Correggi, poi commit e push.
Per scoprirlo prima, esegui `npm run build` in locale.

**`materia: Expected 'informatica' | 'tpsc'`**
Nel campo `materia` c'è un valore che non è uno `slug` di `site.ts`. Controlla maiuscole e
spazi.

**`... Required` / `invalid date`**
Manca un campo obbligatorio (`title`, `description`, `argomento`, `data`) o la data non è
nel formato `AAAA-MM-GG`.

**Errore YAML (`bad indentation`, `incomplete explicit mapping`, `end of the stream`)**
Di solito: due punti `:` in un valore senza virgolette, rientri sbagliati sotto `allegati:`,
oppure `allegati: []` lasciato con le voci scritte sotto (togli `[]`).

**`Could not resolve "../../documenti/..."`**
Un'immagine nel testo usa un percorso con `../`. Scrivilo con `/sito/` davanti
(vedi [sezione 10](#10-allegati-immagini-e-slide)).

**Un allegato o un'immagine non si vede online (errore o pagina 404).**
Controlla che il percorso corrisponda esattamente al file in `public/`
(maiuscole comprese: online `Dispensa.pdf` e `dispensa.pdf` sono diversi).

**Il PDF resta su «Caricamento del documento…».**
Se succede in anteprima, ferma `npm run dev` con `Ctrl+C`, riavvialo e ricarica la pagina
con `Ctrl+F5`. Se compare un messaggio rosso, il testo tra parentesi indica la causa
(es. file non trovato: controlla il percorso in `file:`).

**Il materiale non compare online.**
Ha `draft: true`, oppure non hai fatto commit e push.

**Un argomento compare in fondo alla lista invece che al suo posto.**
Il nome nel campo `argomento` non è scritto esattamente come nell'elenco `argomenti` di
`site.ts` (maiuscole, spazi, accenti).

**`git push` rifiutato (`rejected`, `fetch first`).**
Su GitHub ci sono modifiche che non hai sul PC (fatte dal browser). Esegui `git pull`,
poi di nuovo `git push`.

**`npm run dev` dice che la porta è occupata.**
L'anteprima è già attiva in un altro terminale: usa quella, oppure chiudila con `Ctrl+C`.
Se la porta 4321 è occupata, Astro usa la successiva (4322…): l'indirizzo giusto è quello
scritto nel terminale.

**Dopo una modifica a `tailwind.config.mjs` l'anteprima dà errore 500 (es. `'fontFamily.display'
does not exist`).**
L'anteprima non rilegge quel file da sola: fermala con `Ctrl+C` e riavvia `npm run dev`.
`npm run build` invece lo legge sempre.

**`npm: command not found` o `astro: not found`.**
Node.js non è installato, oppure manca `npm install` nella cartella del progetto.

**Uno script si ferma con `✘ Esiste già: ...`.**
C'è già un materiale con lo stesso titolo: scegli un titolo diverso o modifica quello esistente.

---

## 16. Privacy: cosa non pubblicare

Il sito e il repository sono **pubblici** e li leggono studenti minorenni e famiglie.

- **Mai** nomi, foto, voti o dati degli studenti.
- Nel curriculum niente indirizzo di casa, telefono personale, data di nascita, codice fiscale.
  Basta l'email istituzionale.
- Foto di attività solo senza volti riconoscibili o con le liberatorie della scuola.
- Materiali di terzi (libri di testo, immagini) solo se la licenza lo consente.
- Verifiche con soluzioni, griglie, bozze: tienile nella cartella **`private/`**, che non
  viene mai inviata a GitHub.
- I PDF mostrati nel visualizzatore non hanno il pulsante di download, ma restano file
  pubblici: non caricare nulla che non potrebbe essere letto da chiunque.
- Il footer dichiara che il sito **non usa cookie, statistiche né risorse da servizi esterni**.
  Se un giorno aggiungi un video YouTube incorporato, Google Fonts, mappe o statistiche,
  quella frase non è più vera: va aggiornata (in `src/components/Footer.astro`).

> Attenzione: anche un file cancellato resta nella **cronologia** di git. Se pubblichi per
> errore qualcosa di sensibile, non basta cancellarlo: chiedi aiuto per rimuoverlo dalla
> cronologia.

---

## 17. Promemoria rapido

```
npm run new:materiale    nuovo materiale didattico (scheda + cartella allegati)
npm run new:cv           nuova voce del curriculum
npm run dev              anteprima su http://localhost:4321/sito/ (con le bozze)
npm run build            controllo finale prima di pubblicare
npm run preview          anteprima identica al sito online (dopo build)

git add -A
git commit -m "..."      salva le modifiche
git push                 pubblica (qualche minuto)
git pull                 scarica modifiche fatte altrove
```

| Voglio cambiare... | File |
|---|---|
| Nome, istituto, email, materie, ricevimento, social | `src/data/site.ts` |
| Ordine degli argomenti di una materia | `argomenti` in `src/data/site.ts` |
| Testo "Chi sono" (presentazione e approccio) | `src/pagine/chi-sono.md` |
| Riquadro "Per studenti e famiglie" | `src/pages/chi-sono.astro` |
| Colore di una materia | `colore` in `src/data/site.ts` |
| Blu del sito e font | `tailwind.config.mjs` |
| Favicon | `public/favicon.svg` |
| Voci del curriculum | `src/content/curriculum/*.yaml` |
| Lingue e competenze | `src/data/competenze.ts` |
| Materiali | `src/content/materiali/*.md` + `public/documenti/` |
| Mostrare/nascondere Progetti | `MOSTRA_PROGETTI` in `src/data/site.ts` |
