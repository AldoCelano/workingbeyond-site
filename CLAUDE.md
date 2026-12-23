# CLAUDE.md — Istruzioni operative per `workingbeyond-site`

## 1. Scopo e struttura del repository
Questo repository **pubblico** ospita il sito vetrina statico **workingbeyond.studiocelano.com**, pubblicato automaticamente tramite **GitHub Pages** dal branch `main`.

File e cartelle principali:
- `index.html`: pagina principale in HTML/CSS/JavaScript vanilla (nessun framework esterno o build step).
- `img/`: immagini e grafici anonimizzati visualizzati nel sito.
- `docs/`: documentazione tecnica pubblica in PDF scaricabile dal sito.
- `CNAME`: configurazione del dominio personalizzato (**protetto — non modificare**).
- `.nojekyll`: disabilita l'elaborazione Jekyll su GitHub Pages (**protetto — non modificare**).

## 2. Regola linguistica
- Rispondi, commenta le modifiche, scrivi i messaggi di commit/PR e redigi tutti i contenuti del sito esclusivamente in **italiano tecnico corretto**.

## 3. File protetti ed elementi obbligatori
- **NON modificare, rinominare o eliminare** `CNAME` e `.nojekyll`.
- **NON rimuovere né alterare** l'informativa prevista dall'art. 13 del Codice Deontologico degli Ingegneri presente nel `<footer>` di `index.html`.
- Non inserire riferimenti a librerie esterne, CDN o framework non richiesti: mantieni `index.html` autosufficiente, leggero e responsive.

## 4. Stile visivo e standard editoriali
- Sfondo bianco (`#FFFFFF`) e palette istituzionale blu navy definita in `:root` (`--navy: #1B365D`, `--navy-2: #1F4E78`, `--ink: #0F172A`, `--muted: #475569`, `--border: #CBD5E1`, `--surface: #F8FAFC`).
- Tipografia pulita coerente con il sito (`Segoe UI`, system-ui, `-apple-system`, Arial, sans-serif).
- Nessun delimitatore LaTeX grezzo nei testi visibili.
- Conservare il funzionamento responsivo (`@media (max-width: 900px)`) e le 5 schede interattive della suite (`showTab`).

## 5. Riservatezza e anonimizzazione (repository PUBBLICO)
Tutto ciò che viene caricato in questo repository è **visibile pubblicamente online**:
- **MAI** aggiungere codice sorgente VBA/Excel, file `.xlsm`, `.xlsx`, `.mpp`, script interni, backup o configurazioni private.
- **MAI** inserire credenziali, token, chiavi API, dati personali non già pubblici o indirizzi interni.
- **MAI** pubblicare nomi reali di committenti, cantieri, imprese o indirizzi identificabili: ogni caso studio, tabella, grafico in `img/` e PDF in `docs/` deve essere rigorosamente anonimizzato (es. *"Esempio 1"*, *"Esempio 2"*, *"Esempio 3"*).

## 6. Flusso di lavoro Git obbligatorio
- **NON** effettuare mai commit o push diretti sul branch `main` (ogni modifica unita in `main` va subito online).
- Lavora sempre su un branch dedicato con prefisso `carlo/<breve-descrizione>` (es. `carlo/aggiorna-testi-hero`).
- Per modifiche che coinvolgono più sezioni di `index.html` o più file, **esponi prima un breve piano sintetico** e attendi conferma prima di applicare le modifiche.
- Al termine, apri una **Pull Request** verso `main` con descrizione chiara in italiano e attendi revisione e approvazione.

## 7. Verifica locale (senza toolchain esterna)
- Dopo ogni modifica, apri `index.html` direttamente nel browser per verificare:
  1. resa visiva desktop e mobile;
  2. integrità di tutti i collegamenti a `img/` e `docs/`;
  3. corretto funzionamento della navigazione interna e delle 5 schede interattive (`showTab`).
- Non eseguire suite di test automatici o avviare applicazioni Office (Excel/Word) non richieste.
