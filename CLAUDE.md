# CLAUDE.md — Gestione contenuti WordPress di www.vislogica.com

Questo file istruisce Claude Code a gestire i contenuti del sito WordPress
**www.vislogica.com** via REST API: creare articoli SEO con immagine in evidenza,
creare nuove pagine con l'editor a blocchi (Gutenberg/Spectra) e aggiungere sezioni
a pagine esistenti, mantenendo lo stile del sito.

> Tutto ciò che è descritto qui è stato verificato end-to-end sul sito reale.

---

## 1. Connessione e credenziali

- **Le credenziali NON vanno scritte qui.** Sono in [Connettiti.md](Connettiti.md)
  (username + Application Password WordPress). Leggile da quel file all'occorrenza.
- **Base URL API**: `https://www.vislogica.com/wp-json/wp/v2/`
- **Autenticazione**: Basic Auth con username + Application Password (Yoast/SureRank
  da UI usano i nonce e NON sono raggiungibili via Application Password).
- Usa lo strumento **Bash con `curl`** per tutte le chiamate.

Pattern base (sostituisci con le credenziali da `Connettiti.md`):

```bash
CRED="LucaSchiavon:APP PASSWORD QUI"           # da Connettiti.md
API="https://www.vislogica.com/wp-json/wp/v2"

# Test connessione (deve restituire l'utente "Luca Schiavon"):
curl -s -u "$CRED" "$API/users/me?_fields=id,name,slug"
```

**Regole operative di sicurezza** (rispettarle sempre):
1. Crea sempre prima come **bozza** (`"status":"draft"`). Pubblica
   (`"status":"publish"`) **solo dopo conferma esplicita dell'utente**.
2. Prima di modificare/cancellare un contenuto esistente, **leggilo** e mostra
   all'utente cosa cambierà.
3. Non cancellare mai contenuti che non hai creato tu senza conferma.
4. Dopo ogni operazione, riporta l'ID e l'URL (preview o link pubblico).

---

## 2. Identità del sito (per tono e contenuti)

- **Nome/brand**: Vis Logica — *"Software per PMI"*.
- **Tagline**: *"Sviluppo software innovativo che trasforma il business della tua PMI"*.
- **Cosa fa**: sviluppo software su misura, automazione, soluzioni AI (RAG, agenti,
  MCP) per piccole e medie imprese italiane.
- **Tono**: professionale ma accessibile; partner tecnologico, mai venditore aggressivo.
- **Lingua**: **italiano** (ortografia corretta, accenti inclusi). `og_locale = it_IT`.
- **Logo**: `https://www.vislogica.com/wp-content/uploads/2025/12/VisLogicaLogoBluScuro.png`
- **Menu**: Home · Informazioni (About) · Servizi · Blog · Contatto.
- **Pagine esistenti** (id | slug): 14 home-2 (Home) · 15 about · 17 services ·
  18 blog · 19 contact · 374 portfolio · 390 portfolio2.
- **Categorie post**: `general` (id 4), `uncategorized` (id 1). Crea nuove categorie
  tematiche se utile (es. AI, Automazione, Casi studio) via `POST /categories`.

---

## ★ Tone of Voice — scrittura UMANA ed empatica (REGOLA PRIORITARIA)

Questa regola ha **priorità su tutto** nella stesura dei testi. Vale per articoli,
pagine e sezioni. Vedi anche [SpecificheSeo.md](SpecificheSeo.md) §10.

### Principio: deve sembrare scritto da una persona, non da un'AI
Chi legge non deve mai percepire un testo "generato". Scrivi come scriverebbe un
**consulente esperto di Vis Logica**: una persona reale, con anni di esperienza sul
campo, che ha visto i problemi delle PMI da vicino e li racconta con parole sue.

### La voce di Vis Logica (mission)
- **Vicinanza**: siamo **sempre presenti a sostenere i nostri partner**; prima di tutto
  persone vicine alle problematiche aziendali dei clienti.
- **Empatia autentica ma misurata**: si deve *capire* che comprendiamo il problema e
  che ci stiamo dalla parte del cliente — senza pietismi né enfasi esagerata.
- **Passione per il problema**: ci concentriamo con passione sui problemi reali dei
  clienti, con l'obiettivo concreto di **risolverli**.
- **Professionalità senza riserve**: siamo validi professionisti che mettono al
  servizio delle aziende, **come persone**, le competenze accumulate in molti anni di
  esperienza. Sicuri ma mai arroganti; concreti, non venditori.

### COSA FARE (stile umano)
- Scrivi in **prima persona plurale** ("noi" di Vis Logica) e rivolgiti al lettore con
  il "tu"/"la tua azienda". Crea relazione.
- **Parti dal problema del lettore**, raccontato con situazioni concrete e riconoscibili
  ("Conosci quella sensazione di...", "Quante volte ti è capitato di...").
- **Varia il ritmo**: alterna frasi brevi e frasi più lunghe. Una frase corta, secca,
  ogni tanto. Funziona.
- Usa **esempi concreti, numeri reali, mini-aneddoti** del lavoro quotidiano con le PMI.
- Linguaggio **semplice e diretto**, italiano corretto; spiega i termini tecnici con
  un'immagine o un paragone quando servono.
- Mostra **opinione e punto di vista**: prendi posizione, non limitarti a elencare fatti.
- Fai **domande retoriche** dove aiutano a coinvolgere, con misura.

### COSA EVITARE (i "segnali da AI")
- ❌ Aperture-cliché: *"Nel mondo di oggi"*, *"Nell'era digitale"*, *"In un panorama in
  continua evoluzione"*, *"Al giorno d'oggi"*.
- ❌ Connettori robotici ripetuti: *"Inoltre,"* *"Pertanto,"* *"In conclusione,"* a inizio
  di troppi paragrafi.
- ❌ Frasi-vuote da riempitivo: *"È importante sottolineare che"*, *"Vale la pena notare"*,
  *"In sintesi, possiamo affermare che"*.
- ❌ Liste perfettamente simmetriche e iper-bilanciate per ogni cosa; struttura troppo
  meccanica e prevedibile.
- ❌ Toni iper-entusiastici, troppi punti esclamativi, superlativi a vuoto
  ("rivoluzionario", "all'avanguardia", "soluzione definitiva").
- ❌ Iper-cautela e disclaimer continui ("potrebbe", "in alcuni casi", "generalmente")
  che annacquano il messaggio.
- ❌ Ripetere la stessa struttura di frase o la stessa parola a distanza ravvicinata.
- ❌ Conclusioni generiche che riassumono e basta: chiudi con un'idea, un invito, un
  punto di vista — non con "In conclusione, la SEO è importante".

### Test rapido prima di salvare
Rileggi il testo e chiediti: *"Lo riconoscerei come scritto da un collega esperto, o
suona come un output automatico?"* Se suona artificiale, riscrivi le aperture, rompi
la simmetria e aggiungi un dettaglio concreto vissuto. Mantieni comunque le regole SEO.

---

## 3. Style guide (DA RISPETTARE in pagine, sezioni e articoli)

Il sito usa il tema **Astra** + blocchi **Spectra** (namespace `uagb/*`). I colori
sono variabili CSS Astra: **usa SEMPRE le variabili, mai hex hardcoded.**

### Palette (variabili Astra → valore)
| Variabile | Valore | Uso |
|---|---|---|
| `--ast-global-color-0` | `#2235DD` | Blu primario (accenti, link) |
| `--ast-global-color-1` | `#1a2bc6` | Blu scuro (hover) |
| `--ast-global-color-2` | `#05060F` | Testo scuro / quasi nero |
| `--ast-global-color-3` | `#131739` | Blu notte (titoli, sezioni scure) |
| `--ast-global-color-4` | `#f0f1fd` | Sfondo chiaro/lavanda (sezioni alterne) |
| `--ast-global-color-5` | `#FFFFFF` | Bianco (sfondo card / testo su scuro) |
| `--ast-global-color-6` | `#E4E7FD` | Azzurro tenue (bordi, accenti soft) |

Nel markup dei blocchi le variabili vanno scritte con escape unicode dei trattini,
**esattamente come nelle pagine esistenti**: `var(--ast-global-color-4)`.

### Tipografia
- **Titoli / UI**: **Rubik** (pesi 400 e 500) — già caricato dal tema, non aggiungerlo.
- **Body**: stack di sistema (Helvetica, sans-serif).

### Blocchi Spectra usati nel sito (vocabolario da riutilizzare)
- `uagb/container` — sezioni. Il contenitore radice di sezione ha
  `"isBlockRootParent":true`, classe `alignfull uagb-is-root-container`.
  **Padding standard delle sezioni**: desktop 100px (top/bottom) e 40px (left/right);
  tablet 80/32; mobile 64/24. Layout griglia con `"layout":"grid"` e `gridColumnDesktop`.
- `uagb/advanced-heading` — titoli con sopra-titolo (kicker) maiuscolo.
  Pattern: `<p class="uagb-desc-text">SOPRATITOLO</p>` + `<h2 class="uagb-heading-text">Titolo</h2>`.
  Il sopratitolo usa `subHeadTransform":"uppercase"` e colore `--ast-global-color-2`.
- `uagb/info-box` — card servizio/feature (icona + titolo + testo).
- `uagb/buttons` + `uagb/buttons-child` — CTA. Esempio reale: label "Inizia Ora",
  link `contact/`, testo `--ast-global-color-2`, sfondo `--ast-global-color-5`,
  hover sfondo `--ast-global-color-4`, bordo 1px.
- `uagb/image` — immagini.
- `uagb/counter` — statistiche numeriche animate.
- `core/paragraph`, `core/heading`, `core/list` — testo standard negli articoli.

### Come replicare lo stile correttamente
**Prima di creare una pagina o sezione nuova, leggi il markup grezzo di una pagina
simile esistente** e ricalca la struttura dei blocchi:

```bash
# Markup Gutenberg/Spectra grezzo di una pagina (per copiarne lo stile):
curl -s -u "$CRED" "$API/pages/17?context=edit&_fields=content" \
  | python -c "import sys,json;print(json.load(sys.stdin)['content']['raw'])"
```

Riutilizza gli stessi attributi di padding/colore/griglia delle sezioni esistenti
così la pagina nuova risulta visivamente coerente.

---

## 4. Workflow: creare un ARTICOLO SEO completo

Segui le specifiche editoriali/SEO in [SpecificheSeo.md](SpecificheSeo.md).
Ordine operativo:

> **Intento: informazionale + transazionale (REGOLA OBBLIGATORIA).** Ogni articolo deve
> sì informare e dare valore reale, ma anche avere un **carattere transazionale**: deve
> portare il lettore verso un'azione (contatto, richiesta di consulenza, preventivo).
> Non scrivere mai pezzi puramente informativi "fine a sé stessi". In pratica: parti dal
> problema → fornisci valore concreto → orienta alla soluzione di Vis Logica → chiudi con
> una **CTA chiara** verso `/contact/`. Inserisci almeno un aggancio transazionale nel
> corpo (oltre alla CTA finale) e usa un linguaggio orientato all'azione, senza
> snaturare il tono umano ed empatico (vedi sezione ★ Tone of Voice).

### Passo 1 — Scrivere il contenuto
- Contenuto in **italiano**, lunghezza guida ~1000–1500+ parole (vedi SpecificheSeo.md).
- Struttura con `core/heading` (H2/H3) e `core/paragraph`/`core/list`. L'H1 è il titolo.
- Inserisci la **focus keyphrase** in: titolo, primo paragrafo, almeno un H2, slug,
  meta description, alt dell'immagine.
- **Bilancia informazione e conversione**: il contenuto risponde alla domanda del lettore
  *e* lo accompagna verso l'azione (intento informazionale + transazionale).

### Passo 2 — Generare e caricare l'immagine in evidenza (gratis)
Vedi §6. Ottieni il `media_id`.

### Passo 3 — Creare il post (bozza)
```bash
curl -s -u "$CRED" -X POST "$API/posts" -H "Content-Type: application/json" -d '{
  "title": "Titolo dell'\''articolo con la keyphrase",
  "slug": "slug-con-keyphrase",
  "status": "draft",
  "content": "<!-- wp:paragraph --><p>Primo paragrafo...</p><!-- /wp:paragraph -->\n<!-- wp:heading --><h2>Sottotitolo</h2><!-- /wp:heading -->...",
  "excerpt": "Riassunto/estratto usato come fallback descrizione.",
  "categories": [4],
  "featured_media": MEDIA_ID,
  "meta": {
    "_yoast_wpseo_title": "Titolo SEO (≤60 caratteri) | Vis Logica",
    "_yoast_wpseo_metadesc": "Meta description 120–156 caratteri con la keyphrase.",
    "_yoast_wpseo_focuskw": "keyphrase principale",
    "_yoast_wpseo_opengraph-title": "Titolo per social",
    "_yoast_wpseo_opengraph-description": "Descrizione per social"
  }
}'
```
> I campi `meta._yoast_wpseo_*` funzionano **solo dopo aver installato il mu-plugin
> di §5**. Senza di esso, vengono ignorati silenziosamente.

### Passo 4 — Verifica
```bash
curl -s -u "$CRED" "$API/posts/ID?context=edit&_fields=link,status,featured_media,yoast_head_json"
```
Controlla `yoast_head_json.title` e `yoast_head_json.og_description`. Mostra all'utente
il link di anteprima e **attendi conferma prima di pubblicare**.

### Passo 5 — Pubblicare (solo dopo OK utente)
```bash
curl -s -u "$CRED" -X POST "$API/posts/ID" -H "Content-Type: application/json" -d '{"status":"publish"}'
```

### Checklist campi SEO da compilare sempre
- [x] Titolo (H1) con keyphrase  · [x] Slug breve con keyphrase
- [x] Titolo SEO Yoast (`_yoast_wpseo_title`, ≤60 char)
- [x] Meta description (`_yoast_wpseo_metadesc`, 120–156 char, con keyphrase + CTA)
- [x] Focus keyphrase (`_yoast_wpseo_focuskw`)
- [x] Excerpt/estratto · [x] Categoria · [x] Tag pertinenti (`tags`)
- [x] Immagine in evidenza con **alt text** descrittivo contenente la keyphrase
- [x] OG title/description per i social

---

## 5. SEO Yoast — abilitare la scrittura via REST (setup una tantum)

I campi SEO di Yoast NON sono esposti di default nell'API REST. Per permettere a
Claude di compilarli, installa **una sola volta** questo mu-plugin sul server.

**Come installarlo**: crea il file
`wp-content/mu-plugins/vislogica-yoast-rest.php` (cartella `mu-plugins`: se non
esiste, creala dentro `wp-content/`) tramite il File Manager dell'hosting o FTP/SFTP,
con questo contenuto:

```php
<?php
/**
 * Plugin Name: Vis Logica – Yoast meta via REST
 * Description: Espone i campi SEO di Yoast nell'API REST per i tipi post e page.
 */
add_action( 'init', function () {
    $keys = array(
        '_yoast_wpseo_title',
        '_yoast_wpseo_metadesc',
        '_yoast_wpseo_focuskw',
        '_yoast_wpseo_canonical',
        '_yoast_wpseo_opengraph-title',
        '_yoast_wpseo_opengraph-description',
        '_yoast_wpseo_opengraph-image',
        '_yoast_wpseo_twitter-title',
        '_yoast_wpseo_twitter-description',
        '_yoast_wpseo_meta-robots-noindex',
        '_yoast_wpseo_meta-robots-nofollow',
    );
    foreach ( array( 'post', 'page' ) as $type ) {
        foreach ( $keys as $key ) {
            register_post_meta( $type, $key, array(
                'type'          => 'string',
                'single'        => true,
                'show_in_rest'  => true,
                'auth_callback' => function () {
                    return current_user_can( 'edit_posts' );
                },
            ) );
        }
    }
} );
```

Dopo l'installazione, verifica che i meta persistano: crea una bozza con
`meta._yoast_wpseo_metadesc`, rileggila con `?context=edit&_fields=meta` e controlla
che il valore sia presente, poi che compaia in `yoast_head_json.og_description`.

**Se il mu-plugin non è installato**: controlla SEO solo tramite titolo del post
(→ titolo SEO), slug, excerpt, heading, contenuto e alt delle immagini; avvisa
l'utente che la meta description va impostata a mano da WordPress.

---

## 6. Immagine in evidenza — FOTO REALI da Pexels (GRATIS)

Metodo ufficiale: **foto stock reali da Pexels** (NON generazione AI). I generatori AI
gratuiti (Pollinations tier anonimo = solo modello `sana`) deformano mani e volti, quindi
**non si usano**. Pexels dà foto professionali vere, senza artefatti, già pronte a 1200×627.

- **API key Pexels**: in [Connettiti.md](Connettiti.md) (riga "api key pexels.com"). Non scriverla qui.
- Caricare su WordPress resta gratuito via REST.

> ⚠️ **Peso e formato immagini (performance/SEO)**: usa SEMPRE **JPG**, mai PNG (i PNG
> fotografici pesano 1–2 MB e rallentano il sito). Larghezza max **1200px**, peso target
> **< 200 KB**. La versione Pexels `src.landscape` (1200×627 JPG, ~80–150 KB) è già conforme.
> Se carichi un file fornito dall'utente o non-Pexels, ricomprimilo prima con Pillow
> (`Image.convert("RGB").resize(...).save(JPEG, quality=82, optimize=True)`).

### Passo A — Cercare e scaricare la foto (Pexels)
Scegli 2-3 query in inglese pertinenti al tema (es. `business software dashboard`,
`office team computer`, `small business office`). Cerca foto orizzontali:

```bash
PEXELS="LA_TUA_KEY"   # da Connettiti.md
curl -s -H "Authorization: $PEXELS" \
  "https://api.pexels.com/v1/search?query=business%20software%20dashboard&per_page=15&orientation=landscape&size=large" \
  -o /tmp/pex.json
# scegli una foto pertinente e scarica la versione 1200x627 pronta (campo src.landscape):
URL=$(python -c "import json;d=json.load(open('/tmp/pex.json'));print(d['photos'][0]['src']['landscape'])")
curl -s -L "$URL" -o /tmp/featured.jpg
file /tmp/featured.jpg     # deve risultare "JPEG image data"
```
> Annota `photos[i].photographer` (e `photographer_url`) per il credito in didascalia
> (es. *"Foto di NOME su Pexels"*). La licenza Pexels è gratuita e non obbliga, ma è buona prassi.
> Se l'utente fornisce un proprio file immagine, salta questo passo e usalo direttamente.

### Passo B — Caricare nella Media Library + metadati SEO
```bash
RESP=$(curl -s -u "$CRED" -X POST "$API/media" \
  -H "Content-Disposition: attachment; filename=keyphrase-slug.jpg" \
  -H "Content-Type: image/jpeg" \
  --data-binary "@/tmp/featured.jpg")
MID=$(echo "$RESP" | python -c "import sys,json;print(json.load(sys.stdin)['id'])")

# Alt text / didascalia / titolo (importanti per la SEO):
curl -s -u "$CRED" -X POST "$API/media/$MID" -H "Content-Type: application/json" -d '{
  "alt_text": "descrizione immagine con la keyphrase",
  "caption":  "Didascalia opzionale",
  "title":    "Titolo immagine"
}'
echo "MEDIA_ID=$MID"
```
Usa `$MID` come `featured_media` del post (§4, Passo 3).

---

## 7. Workflow: creare una NUOVA PAGINA (Gutenberg/Spectra)

1. **Studia una pagina simile**: leggi il markup grezzo (`?context=edit`,
   `content.raw`) di una pagina esistente vicina per scopo (es. `services` id 17 per
   pagine a griglia di servizi, `about` id 15 per pagine narrative con counter).
2. **Ricostruisci la struttura** con gli stessi blocchi `uagb/*` e gli stessi
   attributi di colore/padding/griglia (vedi §3). Mantieni:
   - sezioni come `uagb/container` root full-width con padding standard;
   - alternanza sfondo `--ast-global-color-5` (bianco) / `--ast-global-color-4` (lavanda);
   - heading con sopratitolo maiuscolo (`uagb/advanced-heading`);
   - CTA con `uagb/buttons` che linka a `contact/`.
3. **Crea la pagina** (bozza):
```bash
curl -s -u "$CRED" -X POST "$API/pages" -H "Content-Type: application/json" -d '{
  "title": "Titolo Pagina",
  "slug": "slug-pagina",
  "status": "draft",
  "content": "<!-- wp:uagb/container {...} --> ... <!-- /wp:uagb/container -->"
}'
```
4. Imposta i campi SEO della pagina come per gli articoli (i meta Yoast valgono anche
   per `page`, vedi mu-plugin §5).
5. Mostra l'anteprima, attendi conferma, poi pubblica.

> Attenzione al markup Spectra: ogni blocco ha un `block_id` univoco e il commento di
> chiusura `<!-- /wp:uagb/... -->`. Genera `block_id` nuovi (8 caratteri esadecimali)
> per ogni blocco; non riusare quelli di altre pagine.

---

## 8. Workflow: aggiungere una SEZIONE a una pagina esistente

1. Leggi `content.raw` della pagina (`?context=edit`).
2. Componi il nuovo blocco-sezione (`uagb/container` root) nello stile del sito.
3. Inseriscilo nel punto giusto (in genere **in coda**, prima dell'eventuale sezione
   CTA finale) concatenandolo al contenuto esistente — **non riscrivere da zero**:
   recupera il raw, inserisci la sezione, rimanda tutto il `content`.
4. Aggiorna con `POST /pages/ID` passando il `content` completo aggiornato.
5. Mostra l'anteprima e attendi conferma.

---

## 9. Endpoint di riferimento rapido

| Scopo | Metodo | Endpoint |
|---|---|---|
| Verifica auth | GET | `/wp/v2/users/me` |
| Lista/crea articoli | GET/POST | `/wp/v2/posts` |
| Modifica/cancella articolo | POST/DELETE | `/wp/v2/posts/{id}` |
| Lista/crea pagine | GET/POST | `/wp/v2/pages` |
| Markup grezzo (per stile) | GET | `/wp/v2/{posts\|pages}/{id}?context=edit&_fields=content` |
| Carica/aggiorna media | POST | `/wp/v2/media`, `/wp/v2/media/{id}` |
| Categorie / Tag | GET/POST | `/wp/v2/categories`, `/wp/v2/tags` |

Parametri utili: `?context=edit` (per `content.raw` e `meta`), `?_fields=...`
(per limitare i campi), `?per_page=100`, `?status=draft,publish`.

---

## 10. Specifiche SEO editoriali

Le regole editoriali, keyword, lunghezze, struttura e linee guida di stile testuale
sono in **[SpecificheSeo.md](SpecificheSeo.md)**. Leggi e applica quel file per ogni
articolo. Se è ancora un template vuoto, chiedi all'utente le specifiche prima di
generare contenuti.
