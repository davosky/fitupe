# Aggiornamento in produzione: Ruby 4.0.10, gemme e avvisi di deprecazione

Guida passo passo per portare la produzione dal commit `c939eb5` (o `7c623f6`,
che aggiorna solo il grafo graphify) al commit `9045271`, che contiene:

| Commit | Contenuto |
|---|---|
| `f630ece` | Ruby 4.0.1 → **4.0.10**, aggiornamento di **tutte** le gemme, `image_processing` 1.x → 2.x, `dompurify` ≥ 3.5.0, `:unprocessable_entity` → `:unprocessable_content`, avvisi Sass di Bootstrap silenziati |
| `957cc71` | Solo `CLAUDE.md` (nessun effetto in produzione) |
| `9045271` | Solo grafo graphify (nessun effetto in produzione) |

Rispetto ai deploy precedenti questo **non è un normale `git pull`**: cambia
la versione di Ruby, e il percorso di Ruby è scritto a mano nella
configurazione di Apache/Passenger. Se si fa solo `git pull` + `bundle install`
l'applicazione non riparte o riparte con il Ruby vecchio.

---

## Indice

0. [Segnaposto usati in questa guida](#0-segnaposto-usati-in-questa-guida)
1. [Cosa cambia e perché la procedura è diversa dal solito](#1-cosa-cambia-e-perché-la-procedura-è-diversa-dal-solito)
2. [Preparazione sulla macchina locale](#2-preparazione-sulla-macchina-locale)
3. [Verifiche sul server (nessuna modifica)](#3-verifiche-sul-server-nessuna-modifica)
4. [Backup](#4-backup)
5. [Installazione di Ruby 4.0.10 (senza interruzione del servizio)](#5-installazione-di-ruby-4010-senza-interruzione-del-servizio)
6. [Aggiornamento del codice](#6-aggiornamento-del-codice)
7. [Dipendenze Ruby e JavaScript](#7-dipendenze-ruby-e-javascript)
8. [Database](#8-database)
9. [Precompilazione asset](#9-precompilazione-asset)
10. [Passenger: puntare al nuovo Ruby](#10-passenger-puntare-al-nuovo-ruby)
11. [Solid Queue: riavvio del worker](#11-solid-queue-riavvio-del-worker)
12. [Ruby di default dell'utente applicativo](#12-ruby-di-default-dellutente-applicativo)
13. [Verifiche finali](#13-verifiche-finali)
14. [Rollback](#14-rollback)
15. [Pulizia (dopo una settimana senza problemi)](#15-pulizia-dopo-una-settimana-senza-problemi)
16. [Problemi possibili e soluzioni](#16-problemi-possibili-e-soluzioni)
17. [Nota per il futuro passaggio a Ruby 4.1](#17-nota-per-il-futuro-passaggio-a-ruby-41)

---

## 0. Segnaposto usati in questa guida

Questo file è nel repository pubblico: dominio, IP, nome dell'utente
applicativo e percorsi reali **non** sono scritti qui. Prima di iniziare,
sostituisci mentalmente (o con trova/sostituisci in una copia locale non
versionata) questi segnaposto:

| Segnaposto | Significato | Dove trovarlo |
|---|---|---|
| `<APP_USER>` | Utente Linux che esegue l'applicazione | Guida di installazione privata, oppure `ps -o user= -C ruby` sul server |
| `<APP_HOME>` | Home dell'utente applicativo (es. `/home/<APP_USER>`) | `getent passwd <APP_USER>` |
| `<APP_DIR>` | Cartella dell'applicazione (checkout git) | `PassengerAppRoot` nel VirtualHost Apache |
| `<DOMINIO>` | Dominio pubblico dell'applicazione | `ServerName` nel VirtualHost Apache |
| `<COMMIT_IN_PRODUZIONE>` | Commit attualmente in produzione | Passo 3.1 |

Convenzione per i comandi:

- **[app]** → da eseguire come utente applicativo: `sudo -iu <APP_USER>`
- **[root]** → da eseguire con `sudo` da un utente amministratore

Il server è Debian 13 "trixie" con Apache + Phusion Passenger Community,
Ruby gestito da **rbenv** nella home dell'utente applicativo, PostgreSQL,
Solid Queue come servizio systemd `fitupe-jobs`.

**Tempo stimato:** 30–45 minuti, di cui 5–15 per compilare Ruby (passo 5, fatto
mentre l'applicazione resta online). L'interruzione vera e propria va dal
passo 6 al passo 10: pochi minuti. Meglio farla fuori dall'orario d'ufficio.

---

## 1. Cosa cambia e perché la procedura è diversa dal solito

### 1.1 Ruby 4.0.1 → 4.0.10

Patch release della stessa serie 4.0: solo correzioni di bug e di sicurezza,
nessun cambio di linguaggio. Il file `.ruby-version` del progetto ora dice
`4.0.10`.

Tre punti del server dipendono dalla versione di Ruby, e vanno gestiti in modo
diverso:

| Dove | Come sceglie Ruby | Cosa fare |
|---|---|---|
| Shell dell'utente applicativo dentro `<APP_DIR>` | rbenv legge `.ruby-version` | Niente: dopo il `git pull` usa da solo la 4.0.10 (se è installata) |
| Servizio `fitupe-jobs` (Solid Queue) | `ExecStart` usa lo **shim** di rbenv, che legge `.ruby-version` dalla `WorkingDirectory` | Basta riavviarlo (passo 11) |
| Apache/Passenger | **Percorso scritto a mano**: `PassengerDefaultRuby` in `passenger.conf` e `PassengerRuby` nel VirtualHost puntano a `.../versions/4.0.1/bin/ruby` | **Va modificato a mano** (passo 10) |

Se Ruby 4.0.10 non è installato quando si fa il `git pull`, rbenv si rifiuta di
eseguire qualunque comando dentro `<APP_DIR>` (`rbenv: version '4.0.10' is not
installed`): per questo Ruby si installa **prima** di aggiornare il codice.

Ruby 4.0.1 e 4.0.10 condividono la stessa ABI (`4.0.0`): le gemme sono
installate in `vendor/bundle/ruby/4.0.0/` per entrambe, quindi le estensioni
native già compilate restano compatibili. Ruby 4.0.1 resta comunque installato
fino alla pulizia finale (passo 15), così il rollback è immediato.

### 1.2 Gemme

`bundle update` completo. Le più importanti:

| Gemma | Prima | Dopo | Perché conta |
|---|---|---|---|
| rails | 8.1.3.1 | 8.1.4.1 | Vulnerabilità alte in Action Pack (bypass Strong Parameters, IP spoofing), XSS in Action View, critica in Active Storage |
| rack | 3.2.6 | 3.2.9 | DoS sul parser multipart (usato dagli upload CSV) |
| puma | 8.0.2 | 8.2.0 | Solo sviluppo: in produzione serve Passenger |
| nokogiri | 1.19.4 | 1.19.7 | Use-after-free, mutation XSS |
| pg | 1.6.3 | 1.7.1 | Driver PostgreSQL |
| prawn | 2.4.0 | 2.5.0 | **Generazione PDF**: i test passano, ma va controllato l'aspetto (passo 13.3) |
| image_processing | 1.14.0 | 2.3.1 | Due vulnerabilità critiche nella 1.x; l'app non la usa attivamente |
| view_component | 4.12.0 | 4.25.0 | Fuga di stato tra componenti |
| brakeman | 8.1.0 | 8.1.1 | Solo sviluppo/CI |

`Gemfile.lock` è stato creato con **Bundler 4.0.11** (`BUNDLED WITH`): va
installato sul server per il nuovo Ruby (passo 5.5).

### 1.3 JavaScript

Solo `yarn.lock`: `dompurify` (usato dall'editor Trix) forzato a ≥ 3.5.0 per un
avviso di sicurezza alto. Nessun nuovo pacchetto, stesso Node (≥ 22) e stessa
Yarn 1.22.22.

### 1.4 Codice

- 10 controller rispondono ai form non validi con `:unprocessable_content`
  invece di `:unprocessable_entity`. **Stesso codice HTTP 422**, cambia solo il
  nome del simbolo (quello vecchio è deprecato in Rack).
- Gli script `build:css` passano a Sass `--quiet-deps
  --silence-deprecation=import`: il CSS prodotto è **identico byte per byte**.

### 1.5 Cosa NON cambia

- **Migrazioni:** nessuna.
- **Route:** nessuna nuova.
- **Configurazione Rails, credenziali, `.env`:** invariati.
- **Node, Yarn, PostgreSQL, Apache:** stesse versioni.

---

## 2. Preparazione sulla macchina locale

### 2.1 Il codice da portare è su GitHub e la CI è verde

```bash
cd <cartella locale del progetto>
git status                     # deve essere pulito
git fetch origin
git log origin/main..main      # deve essere vuoto: tutto pushato
git log -1 --oneline origin/main   # atteso: 9045271
```

Controlla su GitHub (scheda **Actions**) che il workflow **CI** del commit
`9045271` sia verde. Se è rosso, **non procedere**.

### 2.2 Prova finale in locale (facoltativa ma consigliata)

```bash
ruby -v        # 4.0.10
bin/ci         # deve finire con "Continuous Integration passed"
```

### 2.3 Tieni a portata di mano

- Questa guida.
- La guida privata di installazione del server (percorsi reali, nome utente,
  dominio).
- Un utente di prova **admin**, uno **manager** e uno **regular** per le
  verifiche finali.

---

## 3. Verifiche sul server (nessuna modifica)

Questi comandi leggono soltanto. Annota l'output: serve per il rollback.

### 3.1 Commit attuale — **[app]**

```bash
sudo -iu <APP_USER>
cd <APP_DIR>
git log -1 --oneline
```

Atteso: `c939eb5` o `7c623f6`. Annota il valore come
`<COMMIT_IN_PRODUZIONE>`.

> Se il commit è **più vecchio** di `c939eb5`, ci sono aggiornamenti precedenti
> mai applicati: rileggi le note di quei deploy prima di continuare, e fai
> anche le loro verifiche manuali alla fine.

### 3.2 Stato di git pulito — **[app]**

```bash
git status
git config core.fileMode      # deve stampare: false
```

`git status` deve essere pulito. Se mostra file modificati, guarda cosa sono
con `git diff` **prima** di fare qualsiasi altra cosa. Se le modifiche sono
solo di permessi (`old mode 100644 / new mode 100755`) e `core.fileMode` non è
`false`, impostalo: `git config core.fileMode false`.

### 3.3 Versioni attuali — **[app]**

```bash
cd <APP_DIR>
rbenv versions          # atteso: * 4.0.1 (e nient'altro, o versioni vecchie)
ruby -v                 # atteso: ruby 4.0.1
gem list bundler        # annota la versione
node -v                 # atteso: v22 o superiore (v24.x)
yarn --version          # atteso: 1.22.x  (NON 4.x)
bundle config           # annota: deployment=true, without=development:test
```

### 3.4 Dove Passenger legge il percorso di Ruby — **[root]**

```bash
sudo grep -rn "PassengerRuby\|PassengerDefaultRuby" /etc/apache2/
```

Annota **tutte** le righe trovate. Di solito sono:

- `/etc/apache2/mods-available/passenger.conf` → `PassengerDefaultRuby`
- il file del VirtualHost `:443` → `PassengerRuby`. Attenzione: Certbot può
  aver creato un file separato (es. `...-le-ssl.conf`), quindi le righe possono
  essere in più file. Vanno aggiornate **tutte** al passo 10.

### 3.5 Servizio Solid Queue — **[root]**

```bash
sudo systemctl status fitupe-jobs --no-pager
sudo systemctl cat fitupe-jobs | grep -E "ExecStart|WorkingDirectory"
```

Atteso: `active (running)`, e `ExecStart` che usa
`<APP_HOME>/.rbenv/shims/bundle`. Se invece contiene un percorso esplicito
`.../versions/4.0.1/...`, va aggiornato anche quello al passo 11.

### 3.6 Spazio su disco e librerie di compilazione — **[root]**

```bash
df -h <APP_HOME> /tmp     # servono almeno 2 GB liberi per compilare Ruby
dpkg -l build-essential libssl-dev libyaml-dev libreadline-dev zlib1g-dev \
        libffi-dev libgdbm-dev libjemalloc-dev | grep -E "^ii" | wc -l
```

L'ultimo comando deve stampare `8`. Se stampa meno, installa quelle mancanti:

```bash
sudo apt update
sudo apt install -y build-essential libssl-dev libyaml-dev libreadline-dev \
  zlib1g-dev libffi-dev libgdbm-dev libjemalloc-dev
```

### 3.7 Libreria per `image_processing` 2.x — **[root]**

```bash
dpkg -l | grep -E "libvips42|libvips-tools"
```

Deve comparire almeno `libvips42`. L'applicazione oggi non elabora immagini,
ma la gemma deve poter caricare la libreria se un giorno servirà. Se manca:
`sudo apt install -y libvips-tools`.

---

## 4. Backup

### 4.1 Database — **[root]**

```bash
sudo mkdir -p <APP_HOME>/backups
sudo chown <APP_USER>:<APP_USER> <APP_HOME>/backups
sudo -iu postgres pg_dump fitupe_production \
  | gzip > <APP_HOME>/backups/fitupe_production_$(date +%Y%m%d_%H%M).sql.gz
ls -lh <APP_HOME>/backups/ | tail -3
```

Il file appena creato **non deve essere di pochi byte**. Non ci sono
migrazioni, quindi il backup è solo una precauzione: costa poco.

### 4.2 Configurazione Apache — **[root]**

```bash
sudo mkdir -p /root/backup-apache-$(date +%Y%m%d)
sudo cp -a /etc/apache2/mods-available/passenger.conf \
           /etc/apache2/sites-available/ \
           /root/backup-apache-$(date +%Y%m%d)/
sudo ls -R /root/backup-apache-$(date +%Y%m%d)
```

### 4.3 Configurazione Bundler — **[app]**

```bash
cd <APP_DIR>
cp .bundle/config ~/bundle-config-$(date +%Y%m%d).bak
```

---

## 5. Installazione di Ruby 4.0.10 (senza interruzione del servizio)

Questo passo **non tocca** l'applicazione in esecuzione: installa la nuova
versione accanto alla 4.0.1.

### 5.1 Aggiorna `ruby-build` — **[app]**

`ruby-build` è il plugin di rbenv che conosce le versioni installabili. Senza
aggiornarlo, la 4.0.10 non è nell'elenco.

```bash
sudo -iu <APP_USER>
cd "$(rbenv root)/plugins/ruby-build"
git pull
rbenv install --list-all | grep -x "4.0.10"    # deve stampare: 4.0.10
```

### 5.2 Compila e installa Ruby 4.0.10 — **[app]**

```bash
cd ~          # NON dentro <APP_DIR>
RUBY_CONFIGURE_OPTS="--with-jemalloc" rbenv install 4.0.10
```

Richiede 5–15 minuti. Deve finire con `Installed ruby-4.0.10 to ...`.

> `--with-jemalloc` usa l'allocatore di memoria jemalloc (installato con
> `libjemalloc-dev`), che riduce l'uso di RAM dei processi Rails. Se in origine
> la 4.0.1 era stata compilata senza, puoi ometterlo: per verificarlo,
> `~/.rbenv/versions/4.0.1/bin/ruby -r rbconfig -e 'puts RbConfig::CONFIG["MAINLIBS"]'`
> contiene `-ljemalloc` se era attivo.

### 5.3 Verifica che Ruby sia completo — **[app]**

```bash
~/.rbenv/versions/4.0.10/bin/ruby -v
# atteso: ruby 4.0.10 (2026-11-19 revision a704b7cd95) +PRISM [x86_64-linux]

~/.rbenv/versions/4.0.10/bin/ruby -ropenssl -ryaml -rreadline -rzlib -e \
  'puts "OpenSSL: #{OpenSSL::OPENSSL_LIBRARY_VERSION}"; puts "moduli OK"'
```

Deve stampare la versione di OpenSSL e `moduli OK`. Un errore `cannot load
such file -- openssl` (o `yaml`) vuol dire che mancava una libreria al passo
3.6: installala, poi `rbenv uninstall -f 4.0.10` e ripeti il passo 5.2.

### 5.4 Ruby di default: NON cambiarlo ancora — **[app]**

```bash
rbenv global          # deve restare 4.0.1 per ora
```

Lo cambieremo solo alla fine (passo 12), quando tutto funziona.

### 5.5 Bundler per il nuovo Ruby — **[app]**

`Gemfile.lock` richiede Bundler 4.0.11. Installalo esplicitamente per la
4.0.10 (Bundler lo scaricherebbe da solo al primo `bundle install`, ma così
eventuali errori di rete emergono adesso, non a metà deploy):

```bash
RBENV_VERSION=4.0.10 gem install bundler -v 4.0.11
rbenv rehash
RBENV_VERSION=4.0.10 bundle -v       # atteso: Bundler version 4.0.11
```

**Fine della parte senza interruzione.** Da qui in poi procedi senza pause
lunghe fino al passo 10.

---

## 6. Aggiornamento del codice

### 6.1 Scarica e controlla — **[app]**

```bash
cd <APP_DIR>
git status                            # di nuovo: deve essere pulito
git fetch origin
git log --oneline HEAD..origin/main   # deve elencare f630ece, 957cc71, 9045271
                                      # (più eventuali commit intermedi)
```

### 6.2 Applica — **[app]**

```bash
git pull origin main
git log -1 --oneline                  # atteso: 9045271
cat .ruby-version                     # atteso: 4.0.10
```

### 6.3 Verifica che rbenv usi il nuovo Ruby nella cartella dell'app — **[app]**

```bash
cd <APP_DIR>
rbenv version     # atteso: 4.0.10 (set by <APP_DIR>/.ruby-version)
ruby -v           # atteso: ruby 4.0.10
bundle -v         # atteso: Bundler version 4.0.11
```

Se `rbenv version` dice `4.0.10 is not installed`, il passo 5 non è andato a
buon fine: torna al passo 5.2.

> Da questo momento, fino al passo 10, il codice su disco è nuovo ma i processi
> Passenger già avviati girano ancora con il codice vecchio caricato in
> memoria. Un processo Passenger **nuovo** (avviato per un picco di traffico)
> potrebbe fallire perché le gemme nuove non sono ancora installate: è per
> questo che i passi 7–10 vanno fatti di seguito.

---

## 7. Dipendenze Ruby e JavaScript

### 7.1 Controlla la configurazione di Bundler — **[app]**

```bash
cd <APP_DIR>
bundle config
```

Devono esserci `deployment: "true"` e `without: [:development, :test]`
(come annotato al passo 3.3). Se mancano, ripristinali:

```bash
bundle config set --local deployment 'true'
bundle config set --local without 'development test'
```

### 7.2 Installa le gemme — **[app]**

```bash
bundle install
```

Deve finire con `Bundle complete!` (o `Bundled gems are installed into
./vendor/bundle`). Le gemme con estensioni native (`pg`, `nokogiri`, `bcrypt`,
`bootsnap`, `msgpack`, `ruby-vips` …) possono richiedere qualche minuto.

### 7.3 Verifica le versioni caricate — **[app]**

```bash
bundle exec ruby -v                          # ruby 4.0.10
bundle exec ruby -e 'require "rails"; puts Rails.version'   # 8.1.4.1
bundle list | grep -E " (rails|rack|prawn|nokogiri|pg|image_processing) "
bundle check                                 # The Gemfile's dependencies are satisfied
```

### 7.4 Controllo di avvio dell'applicazione — **[app]**

```bash
RAILS_ENV=production bin/rails runner 'puts "boot OK - Ruby #{RUBY_VERSION}, Rails #{Rails.version}"'
```

Atteso: `boot OK - Ruby 4.0.10, Rails 8.1.4.1`. Se fallisce, **fermati**: l'app
in esecuzione funziona ancora con il vecchio codice in memoria, quindi c'è
tempo per leggere l'errore (vedi sezione 16) o per fare rollback (sezione 14).

### 7.5 Pacchetti JavaScript — **[app]**

```bash
yarn --version                    # deve essere 1.22.x
yarn install --frozen-lockfile
git status                        # yarn.lock NON deve risultare modificato
```

Se compaiono `.yarnrc.yml`, `.yarn/` o `yarn.lock` modificato, è stata usata
Yarn 4 per errore: `git checkout yarn.lock && rm -rf .yarn .yarnrc.yml` e
ripeti con la 1.x.

---

## 8. Database

### 8.1 Migrazioni — **[app]**

Non ci sono migrazioni nuove, ma il comando va eseguito comunque (è innocuo e
conferma che la connessione al database funziona con il nuovo driver `pg`):

```bash
cd <APP_DIR>
RAILS_ENV=production bin/rails db:prepare
RAILS_ENV=production bin/rails db:migrate:status | tail -5   # tutte "up"
```

---

## 9. Precompilazione asset

### 9.1 Compila — **[app]**

```bash
cd <APP_DIR>
RAILS_ENV=production SECRET_KEY_BASE_DUMMY=1 bin/rails assets:precompile
```

Lancia da solo `yarn build` e `yarn build:css`. Con i nuovi flag di Sass
**non** devono più comparire centinaia di righe `DEPRECATION WARNING`: è il
segno che `package.json` è aggiornato.

### 9.2 Verifica — **[app]**

```bash
ls -lt public/assets | head -5     # file con data/ora di adesso
```

---

## 10. Passenger: puntare al nuovo Ruby

Questo è il passo che rende effettivo il cambio di Ruby per il sito web.

### 10.1 Aggiorna i percorsi — **[root]**

Per **ogni** file trovato al passo 3.4, sostituisci `versions/4.0.1/` con
`versions/4.0.10/`. Con `sed` (crea anche una copia `.bak` accanto al file):

```bash
sudo sed -i.bak 's|/.rbenv/versions/4\.0\.1/|/.rbenv/versions/4.0.10/|g' \
  /etc/apache2/mods-available/passenger.conf

sudo sed -i.bak 's|/.rbenv/versions/4\.0\.1/|/.rbenv/versions/4.0.10/|g' \
  /etc/apache2/sites-available/<FILE_VIRTUALHOST>.conf
# ripeti per eventuali altri file del passo 3.4 (es. ...-le-ssl.conf)
```

> Il punto prima di `1/` è scritto `\.` e la regola finisce con `/`: così
> `4.0.1/` viene sostituito ma un eventuale `4.0.10/` già presente no.

> **Attenzione ai `.bak` in `sites-available/`:** Apache carica solo i file
> abilitati in `sites-enabled/` (link simbolici), quindi i `.bak` non vengono
> letti. Li togliamo comunque al passo 15.

### 10.2 Verifica le modifiche — **[root]**

```bash
sudo grep -rn "PassengerRuby\|PassengerDefaultRuby" /etc/apache2/ | grep -v "\.bak:"
```

**Tutte** le righe devono ora contenere `versions/4.0.10/bin/ruby`. Nessuna
deve contenere ancora `4.0.1/`.

```bash
sudo ls -l <APP_HOME>/.rbenv/versions/4.0.10/bin/ruby    # il file esiste
```

### 10.3 Controlla la sintassi e ricarica Apache — **[root]**

```bash
sudo apache2ctl configtest          # deve stampare: Syntax OK
```

Solo se dice `Syntax OK`:

```bash
sudo systemctl reload apache2
```

`reload` (e non `restart`) applica la nuova configurazione senza
interrompere le connessioni in corso. Qui **serve** ricaricare Apache: il
solito `passenger-config restart-app` non rilegge `PassengerRuby`.

### 10.4 Riavvia l'applicazione — **[root]**

```bash
sudo passenger-config restart-app <APP_DIR> --ignore-app-not-running
```

### 10.5 Fai partire un processo e controlla che usi il nuovo Ruby — **[root]**

```bash
curl -sSI https://<DOMINIO>/ | head -1        # atteso: HTTP/2 302 (verso il login)
sudo passenger-status --show=xml 2>/dev/null | grep -o "<ruby>[^<]*</ruby>" | head -1
```

Se `passenger-status` non mostra il campo `<ruby>`, controlla il processo
direttamente:

```bash
for pid in $(pgrep -f "Passenger RubyApp"); do sudo readlink /proc/$pid/exe; done
```

Atteso: `<APP_HOME>/.rbenv/versions/4.0.10/bin/ruby`. Se compare ancora
`4.0.1`, Apache non ha riletto la configurazione: ripeti 10.2 e 10.3.

---

## 11. Solid Queue: riavvio del worker

### 11.1 Riavvia — **[root]**

Se al passo 3.5 `ExecStart` usava lo shim di rbenv (caso normale), basta
riavviare: lo shim legge `.ruby-version` e sceglie la 4.0.10.

```bash
sudo systemctl restart fitupe-jobs
sudo systemctl status fitupe-jobs --no-pager    # active (running)
```

> Se invece `ExecStart` conteneva un percorso esplicito `versions/4.0.1/`,
> modifica l'unità con `sudo systemctl edit --full fitupe-jobs`, sostituisci
> `4.0.1` con `4.0.10`, poi `sudo systemctl daemon-reload` e il restart sopra.

### 11.2 Verifica la versione di Ruby del worker — **[root]**

```bash
sleep 10
sudo journalctl -u fitupe-jobs -n 30 --no-pager      # nessun errore
for pid in $(pgrep -u <APP_USER> -f "solid-queue|bin/jobs"); do
  sudo readlink /proc/$pid/exe
done
```

Atteso: `.../versions/4.0.10/bin/ruby`. Se il servizio continua a riavviarsi
(`activating (auto-restart)` in `status`), leggi `journalctl` e vedi la
sezione 16.

---

## 12. Ruby di default dell'utente applicativo

Ora che sito e worker funzionano con la 4.0.10, allinea anche il Ruby usato
dall'utente fuori dalla cartella dell'applicazione (shell, cron, console):

```bash
# [app]
rbenv global 4.0.10
cd ~ && ruby -v          # ruby 4.0.10
```

---

## 13. Verifiche finali

### 13.1 Tecniche — **[root]**

```bash
curl -sSI https://<DOMINIO>/ | head -1
curl -sSI https://<DOMINIO>/ | grep -iE "strict-transport|x-frame|content-security"
curl -sSI https://<DOMINIO>/ | grep -i "x-powered-by"      # NON deve stampare nulla
sudo tail -n 50 /var/log/apache2/fitupe_error.log
sudo systemctl status fitupe-jobs --no-pager
```

- [ ] Risposta `302` verso `/users/sign_in` (o `200`), nessun `500`.
- [ ] I tre header di sicurezza sono presenti; `X-Powered-By` è assente.
- [ ] Nessun errore **recente** nel log di Apache (guarda l'orario delle righe:
      quelle vecchie non riguardano questo deploy).
- [ ] `fitupe-jobs` è `active (running)`.

### 13.2 Funzionali generali (dal browser)

- [ ] Login con un utente reale.
- [ ] Login con password **sbagliata**: compare il messaggio d'errore (verifica
      Devise con Rails 8.1.4).
- [ ] Home, menu e pagine hanno lo stesso aspetto di prima (font, colori
      Lumen): il CSS è identico a prima, quindi qualsiasi differenza indica
      un problema di asset (passo 9).

### 13.3 PDF (Prawn 2.4 → 2.5) — la verifica più importante

I test automatici controllano il **testo** dei PDF, non la grafica. Genera e
sfoglia per intero:

- [ ] **Stampa Statistiche** (un azzonamento regionale, un mese con dati):
      copertina, legenda, pagine divisorie, tutte le pagine di contenuto,
      retro di copertina.
- [ ] **Stampa Statistiche Con Integrazioni**: stesso controllo.
- [ ] **Stampa Statistiche SPI**: stesso controllo, compresa la pagina
      **Classi di Età** (in passato ha avuto il problema delle pagine bianche).

Per ogni fascicolo controlla: nessuna pagina bianca in più, tabelle non
tagliate a fine pagina, grafici a torta e a barre al loro posto, icone (Sesso,
Nazionalità) visibili, font Asap Condensed, colori delle intestazioni.

Se possibile, confronta con un PDF dello stesso mese scaricato **prima** del
deploy (salvane uno al passo 3 se non ne hai).

### 13.4 Form e caricamenti (Rack e `:unprocessable_content`)

- [ ] Apri **Nuovo Azzonamento** (o Legenda) e salva il form **vuoto**: deve
      ricomparire il form con i messaggi d'errore, senza pagina d'errore
      (risposta 422).
- [ ] Ripeti con Integrazione FILLEA o FLC.
- [ ] **Importazione CSV**: caricane uno piccolo di prova e verifica che il
      job venga eseguito (Solid Queue) e che il risultato sia corretto.
- [ ] Se usi **Anagrafe FLC**, carica un file e controlla il confronto.

### 13.5 Editor di testo (dompurify / Trix)

- [ ] Apri una **Legenda** in modifica: l'editor mostra la barra strumenti
      (grassetto, sottolineato, giustifica, linea orizzontale), il testo si
      salva e si rivede uguale.

### 13.6 Permessi

- [ ] Con un utente **manager**: Azzonamenti, Integrazioni FILLEA/FLC,
      Legenda, Legenda SPI accessibili come prima.
- [ ] Con un utente **regular**: le stesse voci restano negate.
- [ ] Pannello **admin** (`/admin`) accessibile solo all'admin.

Se tutto è a posto, l'aggiornamento è concluso. Tieni la 4.0.1 installata per
una settimana prima della pulizia (passo 15).

---

## 14. Rollback

Da usare se qualcosa di serio non funziona e non si risolve in pochi minuti.
Non ci sono migrazioni, quindi il database **non** va toccato.

### 14.1 Codice e gemme — **[app]**

```bash
cd <APP_DIR>
git checkout <COMMIT_IN_PRODUZIONE>
cat .ruby-version              # torna 4.0.1
ruby -v                        # ruby 4.0.1 (ancora installato)
bundle install
yarn install --frozen-lockfile
RAILS_ENV=production SECRET_KEY_BASE_DUMMY=1 bin/rails assets:precompile
rbenv global 4.0.1             # solo se avevi già fatto il passo 12
```

### 14.2 Passenger di nuovo sul Ruby vecchio — **[root]**

```bash
sudo sed -i 's|/.rbenv/versions/4\.0\.10/|/.rbenv/versions/4.0.1/|g' \
  /etc/apache2/mods-available/passenger.conf \
  /etc/apache2/sites-available/<FILE_VIRTUALHOST>.conf
# più eventuali altri file del passo 3.4
sudo grep -rn "PassengerRuby\|PassengerDefaultRuby" /etc/apache2/ | grep -v "\.bak:"
sudo apache2ctl configtest && sudo systemctl reload apache2
sudo passenger-config restart-app <APP_DIR> --ignore-app-not-running
sudo systemctl restart fitupe-jobs
```

In alternativa alla `sed`, ricopia i file salvati al passo 4.2.

### 14.3 Verifica

Ripeti le verifiche del passo 13.1 e 10.5 (atteso `versions/4.0.1/`).

### 14.4 Dopo il rollback

Il checkout di un commit lascia git in "HEAD staccato". Prima del prossimo
deploy torna sul branch: `git checkout main` (poi `git pull` farà di nuovo
l'aggiornamento, quindi solo quando il problema è risolto).

Annota cosa è andato storto (comando, messaggio d'errore completo) per
analizzarlo in locale.

---

## 15. Pulizia (dopo una settimana senza problemi)

### 15.1 Rimuovi Ruby 4.0.1 — **[app]**

```bash
rbenv versions             # conferma che * 4.0.10 è quella in uso
rbenv uninstall 4.0.1
```

### 15.2 Rimuovi le gemme non più usate — **[app]**

```bash
cd <APP_DIR>
bundle clean               # toglie da vendor/bundle le versioni vecchie
```

### 15.3 Rimuovi le copie di configurazione — **[root]**

```bash
sudo rm /etc/apache2/mods-available/passenger.conf.bak
sudo rm /etc/apache2/sites-available/*.conf.bak
```

Il backup in `/root/backup-apache-<data>/` e il dump del database in
`<APP_HOME>/backups/` puoi tenerli o eliminarli secondo la tua politica di
conservazione.

### 15.4 Aggiorna la documentazione privata

Nella guida di installazione privata, sostituisci `4.0.1` con `4.0.10` nei
comandi `rbenv install`, `rbenv global`, `PassengerDefaultRuby`,
`PassengerRuby` e nella tabella dei pacchetti, così una reinstallazione da
zero parte già dalla versione giusta.

---

## 16. Problemi possibili e soluzioni

| Sintomo | Causa probabile | Soluzione |
|---|---|---|
| `rbenv install --list-all` non mostra `4.0.10` | `ruby-build` non aggiornato | Passo 5.1: `git pull` dentro `$(rbenv root)/plugins/ruby-build` |
| `rbenv install` fallisce con `BUILD FAILED` e cita `openssl`, `yaml`, `readline` o `ffi` | Manca una libreria di sviluppo | Installa quelle del passo 3.6, poi `rbenv uninstall -f 4.0.10` e ripeti 5.2. Il log completo è in `/tmp/ruby-build.*.log` |
| `rbenv install` interrotto per spazio esaurito | Meno di 2 GB liberi | Libera spazio (es. `sudo apt clean`, vecchi log), poi ripeti |
| Dentro `<APP_DIR>`: `rbenv: version '4.0.10' is not installed` | `git pull` fatto prima di installare Ruby | Torna al passo 5.2 (si può fare anche dopo il pull) |
| `bundle install`: `Could not find 'bundler' (4.0.11)` | Bundler non installato per la 4.0.10 | Passo 5.5 |
| `bundle install` vuole installare anche gemme di sviluppo (rubocop, rspec…) | Configurazione Bundler persa | Passo 7.1 |
| Errore `incompatible library version` o `undefined symbol` caricando `pg`, `nokogiri`, `bcrypt`… | Estensione nativa compilata per un Ruby diverso | `bundle pristine <nome_gemma>` (o `bundle pristine` per tutte), poi ripeti 7.4 |
| Errore caricando `vips` / `image_processing` | Manca `libvips42` | `sudo apt install -y libvips-tools` (passo 3.7) |
| Il sito dà errore 500 / pagina "We're sorry" dopo il passo 10 | Gemme non installate o codice che non si avvia | `sudo tail -n 100 /var/log/apache2/fitupe_error.log`; prova `RAILS_ENV=production bin/rails runner 'puts :ok'` come **[app]** |
| Passenger: `Cannot execute .../versions/4.0.10/bin/ruby` o `No such file` | Percorso scritto male in `PassengerRuby` | Passo 10.2: controlla il percorso esatto con `ls`; attenzione a spazi o `4.0.10/` ripetuto |
| Passenger usa ancora 4.0.1 (passo 10.5) | Apache non ricaricato o una riga non aggiornata | Passo 10.2 con `grep`, poi 10.3 |
| `apache2ctl configtest` dà errore | Modifica sbagliata in un file di configurazione | Ricopia il file da `/root/backup-apache-<data>/` (o dal `.bak`), riprova la modifica |
| `fitupe-jobs` in `activating (auto-restart)` | Il worker non parte con il nuovo Ruby/gemme | `sudo journalctl -u fitupe-jobs -n 100 --no-pager`; quasi sempre è lo stesso errore del passo 7.4 |
| `git pull` rifiuta: "le tue modifiche locali verrebbero sovrascritte" ma `git diff` mostra solo cambi di permessi | Bit di esecuzione cambiati sul server | `git config core.fileMode false` (passo 3.2) |
| `yarn install` fallisce con `EPERM: operation not permitted, chmod` | Residuo di un'installazione interrotta in `node_modules` | `rm -rf node_modules && yarn install --frozen-lockfile` |
| `yarn install` fallisce con `The engine "node" is incompatible` | Node troppo vecchio | Node ≥ 22 richiesto (passo 3.3) |
| A video lo stile è rotto o mancano icone | Asset non ricompilati | Passo 9, poi ricarica il browser senza cache |
| PDF con pagine bianche in più o tabelle tagliate | Differenza di impaginazione in Prawn 2.5 | Rollback (sezione 14) e segnalazione con il PDF di esempio: va corretto in locale |

---

## 17. Nota per il futuro passaggio a Ruby 4.1

Ruby 4.1.0 esce di norma il 25 dicembre. Quando il progetto passerà alla 4.1
la procedura sarà **la stessa**, con due differenze:

1. **Cambia l'ABI** (`4.1.0` invece di `4.0.0`): `bundle install` installerà
   tutte le gemme da zero in `vendor/bundle/ruby/4.1.0/` e ricompilerà tutte
   le estensioni native. Il passo 7.2 sarà più lungo, ed è più probabile che
   qualche gemma nativa richieda una versione più recente.
2. Nella `sed` del passo 10.1 sostituisci `4\.0\.10/` con il nuovo numero di
   versione.

Conviene aspettare che la CI del progetto sia verde con la 4.1 e, per
prudenza, la prima patch release (4.1.1).
