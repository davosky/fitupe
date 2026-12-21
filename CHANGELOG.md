# Changelog

Tutte le modifiche degne di nota a questo progetto saranno documentate in questo file.

Il formato è basato su [Keep a Changelog](https://keepachangelog.com/it/1.1.0/).

## [Non rilasciato]

### Aggiunto

- CodeGuide: guida passo passo per l'aggiornamento della produzione (Debian 13, Apache, Passenger) a Ruby 4.0.10, in `CodeGuide/Deploy/aggiornamento_ruby_4_0_10.md`, con verifiche, backup, rollback e tabella dei problemi possibili.
- Statistiche e Statistiche Con Integrazioni: nuove sezioni in fondo "Genere Per Categoria" (FEMMINE, MASCHI, ALTRO) e "Nazionalità Per Categoria" (ITALIANA, UE, EXTRAUE), con numero e percentuale sul totale della singola categoria, sul solo anno corrente. Le stesse sezioni chiudono Stampa Statistiche e Stampa Statistiche Con Integrazioni con una nuova pagina a due tabelle affiancate, ciascuna con icona, intestazioni blu e separatori verticali tra i gruppi di colonne.
- Workflow CI su GitHub Actions: ad ogni push su `main` e ad ogni pull request prepara Ruby, Node e un servizio Postgres 18, poi esegue `bin/ci` (setup, rubocop, bundler-audit, yarn audit, brakeman, build asset, test del database, RSpec).
- Stampa Statistiche SPI: nuovo report PDF (Prawn, A4 orizzontale) a specchio di Stampa Statistiche, con copertina dinamica, pagina Legenda SPI opzionale (da testo ricco), pagine Totali Iscritti-Deleghe (con grafico a barre raggruppate), Deleghe Multiple, Tipologie Delega (con grafico a barre per categoria e uno raggruppato per comprensorio), Cessazioni (con grafici a torta), Provvisorie (con grafici a torta) e Classi di Età per decine (grafico regionale prominente più uno per comprensorio, etichette abbreviate nei grafici comprensoriali), controcopertina, e ripetizione automatica del report (preceduto da una pagina di intestazione con logo CGIL+SPI) per ciascun comprensorio quando l'azzonamento scelto è regionale.
- Statistiche SPI: nuova sezione "Provvisorie" con tabella (Regionale e Comprensori, percentuale sul totale deleghe del periodo) e grafici a torta — a livello Regionale, Provvisorie contro Deleghe Confermate; a livello Comprensori, un'unica torta con una fetta colorata per ciascun comprensorio (percentuale reale, non ri-normalizzata) più la quota aggregata di Deleghe Confermate.
- Statistiche SPI: nuova sezione "Cessazioni" con tabella (Regionale e Comprensori) che conta le cessazioni per motivo (Altra Motivazione Ente, Cambio Situazione Pensionistica, Cessazione Posizione Pensionistica, Chiusura Iscrizione Provvisoria, Decesso, Revoca) e la relativa percentuale sul totale deleghe del periodo.
- Statistiche SPI: nuova sezione "Tipologie Delega" con tabella (Regionale e Comprensori) che conta le deleghe per tipologia (Ordinaria, Concomitante, Invalidi Civili, BreviManu, Altro), più un grafico a barre unico con tutti i comprensori raggruppati per colore e la relativa percentuale sul totale deleghe.
- Statistiche SPI: nuova sezione "Deleghe Multiple" con tabella (Regionale e Comprensori) che conta i pensionati con più di una delega nello stesso periodo (doppia/tripla/quadrupla/quintupla), riconciliati per comprensorio con la stessa tecnica DISTINCT ON usata per gli iscritti.
- Statistiche Con Integrazioni: nuova dashboard che ricalibra i conteggi di Statistiche con le integrazioni FILLEA/Cassa Edile (differenza sul dato "Ordinaria Cassa Edile") e FLC/Anagrafe (somma pura con un mese di ritardo), applicate a Totale, Comprensori, Categorie, Tipologie Delega, Attivi/Pensionati e Tipologie Iscrizione.
- Stampa Statistiche: nuovo report PDF (Prawn, A4 orizzontale) con copertina dinamica, pagina Legenda opzionale (da testo ricco), Regionale/Comprensori, Categorie, Attivi/Pensionati, Tipologie, Provvisorie/Revoche, Sesso/Nazionalità, Status Lavorativo/Fasce d'Età, controcopertina e ripetizione automatica del report per ciascun comprensorio quando l'azzonamento scelto è regionale.
- Stampa Statistiche Con Integrazioni: lo stesso report PDF di Stampa Statistiche, con i numeri ricalibrati dalle integrazioni FILLEA/FLC.
- Importazioni SPI: nuova sezione di importazione CSV a schema dinamico dedicata ai dati dei pensionati SPI, con tabella e modello separati da Importazioni.
- Statistiche SPI: nuova dashboard (Regionale/Comprensori) per i dati SPI con distinzione tra iscritti e deleghe (una persona SPI può avere più deleghe) e un unico grafico con le colonne raggruppate per colore.
- CodeGuide: guida bilingue (italiano/inglese) sul funzionamento e le decisioni di design della feature Statistiche, con un file per ciascun servizio in `app/services/statistics/`.
- Statistiche: nuova sezione "Status Lavorativo" con tabella e grafico a barre, valori dinamici dal campo `tipologia_status` (es. Dipendente, Pensionato, ...) in ordine alfabetico, sul solo anno corrente.
- Statistiche: nuova sezione "Provvisorie / Revoche" con tabella e grafico a barre sul solo anno corrente, più tabella con la percentuale sul totale iscritti a fianco del grafico.
- Statistiche: nuova sezione "Sesso" con tabella e grafico a torta (FEMMINE, MASCHI) sul solo anno corrente, senza confronto con l'anno precedente.
- Statistiche: nuova sezione "Nazionalità" con tabella e grafico a torta (ITALIANA, UE, EXTRAUE) sul solo anno corrente, senza confronto con l'anno precedente.
- Statistiche: nuova sezione "Tipologie Delega" con tabella e grafico a barre, che confronta anno su anno Ordinaria, Ordinaria C.E., NASPI, DS Agricola, Delega Tesoro, Concomitante e Conc. SPI Anno.
- Statistiche: nuova sezione "Fasce d'Età" con tabella e grafico a barre, che raggruppa gli iscritti per fascia d'età (calcolata da `data_nascita`) da GIOVANI (< 30 anni) a HIGHLANDERS (oltre 100 anni), sul solo anno corrente. Le etichette dati del grafico mostrano la percentuale sul totale iscritti anziché il conteggio.
- Statistiche: la sezione "Attivi / Pensionati" mostra ora anche una tabella con la percentuale sul totale iscritti a fianco del grafico.
- Request spec per la pagina Statistiche: header/icona dinamici e stile grassetto verde/rosso su iscritti e %.

### Modificato

- Ruby aggiornato da 4.0.1 a 4.0.10 (`.ruby-version`, `Dockerfile`) e tutte le gemme aggiornate (`bundle update`), tra cui Prawn 2.4 → 2.5 per i PDF e `image_processing` 1.x → 2.x.
- I controller rispondono ai form non validi con `:unprocessable_content` invece del deprecato `:unprocessable_entity` (stesso codice HTTP 422).
- La compilazione del CSS (`yarn build:css`, `yarn watch:css`) silenzia gli avvisi di deprecazione Sass di Bootstrap 5.3 (`--quiet-deps --silence-deprecation=import`), che richiede ancora `@import` fino a Bootstrap 6. CSS generato identico.
- Refactor dei service di stampa PDF (Attivi e SPI): intestazione di pagina, messaggi, spaziature e conversione mm → punti in `StatisticPrints::PageLayout`, stile delle tabelle in `StatisticPrints::TableStyle`, al posto delle copie ripetute in ogni pagina e tabella. Nessuna differenza nei PDF prodotti (verificato pagina per pagina su 7 fascicoli reali).
- Semplificazioni dopo l'audit di fine sessione: le card "Nazionalità" e "Sesso" di Statistiche usano un unico partial (`statistics/_single_year_pie`), l'espressione SQL che unisce "Categoria" e "Categoria Sindacale" vive solo in `Import.categoria_sql`, l'helper `build_pdf` dei test PDF è in `spec/support/pdf_helpers.rb` invece che copiato in 16 file.
- `yarn watch:css` (usato da `bin/dev`) usa ora `sass --watch` al posto di `nodemon`: in sviluppo il CSS non passa più da autoprefixer, che resta applicato da `yarn build:css` (CI, precompilazione, produzione).
- Grafici a torta (Stampa Statistiche e Stampa Statistiche SPI): le fette molto piccole mostrano ora l'etichetta all'esterno del cerchio, in colore scuro e collegata da una linea, invece che sovrapposta e illeggibile all'interno; più fette piccole consecutive si distanziano progressivamente per non sovrapporsi tra loro.
- Statistiche: le etichette percentuali nei grafici a barre (Comprensori, Categorie, Attivi/Pensionati) sono ora verdi per i valori positivi e rosse per i negativi.
- Statistiche: le colonne "iscritti" e "%" di tutte le tabelle sono in grassetto, verde se positive e rosso se negative.
- Statistiche: la card principale mostra il nome dell'azzonamento selezionato al posto dell'etichetta statica "Regionale", con icona `regionale.svg` per gli azzonamenti regionali e `comprensori.svg` per quelli provinciali.
- Statistiche: aumentati dimensione del font (12px → 14px) e margine (6px → 12px) delle etichette percentuali nei grafici a barre, per una migliore leggibilità.
- Statistiche: i grafici a torta mostrano ora valore e percentuale direttamente su ciascuna fetta.
- Statistiche: il grafico a barre della sezione "Status Lavorativo" è più largo e usa una palette di colori ciclica (con `--bs-dark` al posto di `--bs-secondary`, poco visibile nel tema Lumen).
- Rifinite l'icona e la navbar di Statistiche Con Integrazioni e di Stampa Statistiche (icona definitiva al posto del placeholder).
- Aggiornato il testo della pagina crediti.
- Statistiche SPI: le card "Iscritti"/"Deleghe" (Regionale e Comprensori) sono state unificate in un'unica card con il nome della zona/"Comprensori" in cima seguito dalle sezioni Iscritti e Deleghe, ciascuna con icona dedicata (persona/documento) e badge CGIL SPI, invece di due card separate.
- Statistiche SPI: le tabelle mostrano ora "iscritti" o "deleghe" nell'intestazione della colonna differenza, a seconda della metrica rappresentata, invece del testo fisso "iscritti".
- Statistiche SPI: rifinite icona di pagina, icona e layout delle card "Deleghe Multiple" (Regionale e Comprensori) e colori dell'icona `multiplespi.svg` (icona definitiva al posto del placeholder).

### Corretto

- Corretto il workflow CI: mancava la build degli asset JavaScript/CSS (`yarn build`/`yarn build:css`) prima dei test, per cui su un checkout pulito 42 request spec fallivano con `Propshaft::MissingAssetError` (l'asset `application.js` non esisteva) — in locale il problema restava invisibile perché `bin/dev` aveva già generato quei file in precedenza.
- Corretta una vulnerabilità moderate in `dompurify` (dipendenza transitiva di `trix`, usata per gli editor ActionText) forzando la versione patchata (`>=3.4.13`) via `resolutions` in `package.json`.
- Corretto un crash nei grafici a barre a singola serie (es. Classi di Età SPI) quando tutti i conteggi di un periodo sono zero e le percentuali risultano nulle.
- Corretta una vulnerabilità high (DoS) in `brace-expansion` (dipendenza transitiva di `nodemon`) forzando la versione patchata via `resolutions` in `package.json`.
- Aggiornato Rails a 8.1.3.1 per risolvere la CVE-2026-66066 su Active Storage.
- Corretta una vulnerabilità moderate in `postcss` (lettura di file `.map` non previsti quando `from` non è impostato) e una nuova vulnerabilità high in `brace-expansion` che aggirava la mitigazione precedente, aggiornando le versioni minime richieste rispettivamente a `^8.5.23` e `^5.0.9`.
- Statistiche Con Integrazioni: le sezioni "Attivi/Pensionati" e "Tipologie Iscrizione" non venivano ricalibrate con le correzioni FILLEA/FLC, per cui la loro somma non coincideva con il totale corretto (es. somma Categorie 40210 contro Attivi 38781). Ora la correzione viene sommata rispettivamente alla riga "Attivi" e alla riga "Delega".

### Sicurezza

- Corrette tutte le vulnerabilità segnalate da bundler-audit e yarn audit: Rails 8.1.4.1 (tra cui bypass degli Strong Parameters, IP spoofing, XSS in Action View, lettura/scrittura arbitraria di file in Active Storage), `image_processing` 2.x (esecuzione di comandi), `rack` 3.2.9, `nokogiri` 1.19.7, `loofah`, `rails-html-sanitizer`, `websocket-driver`, `view_component`, `net-ssh`, `addressable`, `msgpack`, `crass`; `dompurify` forzato a `>=3.5.0` via `resolutions`.
- Eliminata una vulnerabilità high (DoS, CVE-2026-93687) in `braces`, per la quale non esiste una versione corretta: rimosso `nodemon` e aggiornato `postcss-cli` alla 12, così `chokidar` 3 (che la richiedeva) non è più installato.
- Aggiunta la gemma `secure_headers` con header di sicurezza HTTP applicativi: HSTS, X-Frame-Options, X-Content-Type-Options, X-Download-Options, X-Permitted-Cross-Domain-Policies, Referrer-Policy, cookie con flag Secure (in produzione)/HttpOnly/SameSite, e una Content-Security-Policy (nessun asset esterno, solo risorse self-hosted).
