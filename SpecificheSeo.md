# SpecificheSeo.md — Regole SEO per i contenuti di Vis Logica

Regole operative che Claude Code applica a **ogni articolo e pagina** generati per
www.vislogica.com (vedi [CLAUDE.md](CLAUDE.md)). Sintetizzano i due documenti di
riferimento del cliente — *Fondamenti di SEO ITA.pdf* e *Corso seo.pdf* — più alcune
best practice aggiuntive segnalate con la sigla **[+]**.

> Principio guida (dal corso): *meno dell'1% dei clic avviene in seconda pagina → si
> deve puntare alla prima*. Ogni contenuto va scritto per **posizionarsi** e per
> **convertire**, non solo per informare.

---

## 0. Contesto di business (Main Business / Main Topic)

- **Main Business**: sviluppo software su misura, automazione e soluzioni AI per **PMI italiane**.
- **Main Topic ricorrenti**: software gestionale custom, automazione processi, integrazione/unificazione dati, AI applicata (RAG, agenti, MCP), digitalizzazione PMI, casi studio.
- **Pubblico**: titolari/manager di PMI, responsabili operations, IT/CTO di piccole realtà. Linguaggio comprensibile, orientato al beneficio di business, non iper-tecnico salvo articoli verticali.
- **Obiettivo dei contenuti**: attrarre traffico organico qualificato e generare contatti/consulenze (CTA verso `/contact/`).

---

## 1. Keyword e search intent

Distinzione fondamentale (dal corso):
- **Keyword**: termine singolo, molto competitivo, intento ambiguo. Da evitare come focus primario.
- **Keyphrase / Long tail**: frase di **3+ parole**, più specifica, meno volume ma **meno concorrenza, intento chiaro e tasso di conversione più alto**. ~70% delle ricerche sono long tail. → **Il focus di ogni articolo deve essere una long tail keyphrase.**

Regole:
1. **Una sola focus keyphrase per articolo** (long tail), che esprime un intento preciso del lettore PMI. Esempi: *"software gestionale su misura per PMI"*, *"come automatizzare la gestione del magazzino"*, *"da Excel a software custom"*.
2. **Capire e rispettare il search intent** (informazionale / commerciale / transazionale) e strutturare il contenuto di conseguenza.
3. **Definire la persona** prima di scegliere la keyphrase: lo stesso problema viene cercato con lessici diversi (es. il direttore operations scrive "come automatizzare il magazzino", non "sviluppo software custom"). Coprire le varianti reali.
4. **Index Topical Gaps**: prediligere argomenti/domande non ancora coperti dal sito o dai competitor; rispondere a domande reali (tipo *People Also Ask* / *Ricerche correlate*).
5. **Keyword secondarie/correlate (LSI)**: individuare 3–8 termini del **dominio semantico** della keyphrase (sinonimi, iponimi, iperonimi, co-occorrenze) da distribuire nel testo. La pertinenza semantica delle parole *attorno* alla keyphrase è decisiva (LSI).
6. **Peso della keyword** `W = TF/IDF`: preferire keyphrase ricercate ma non ipercompetitive (alto peso). Evitare di puntare a termini generici dominati da grandi player.

> Strumenti di supporto (dal corso, da usare se disponibili/manualmente dall'utente):
> Google autocomplete, *People Also Ask*, Ricerche correlate, Google Keyword Planner,
> Search Console, AnswerThePublic, AlsoAsked, Ubersuggest, Keyword Surfer.

---

## 2. Posizionamento della keyphrase (on-page)

La focus keyphrase **deve** comparire, in modo naturale, in:
- [x] **Titolo (H1 / `title` del post)** — il più possibile **all'inizio**.
- [x] **Titolo SEO Yoast** (`_yoast_wpseo_title`) — keyphrase in testa.
- [x] **URL / slug** — breve, con la keyphrase, path corto, senza stopword inutili.
- [x] **Primo paragrafo** (entro le prime ~100 parole).
- [x] **Almeno un sottotitolo H2**.
- [x] **Meta description** (`_yoast_wpseo_metadesc`).
- [x] **Alt text dell'immagine** in evidenza.
- [x] **Conclusione**.

**Densità (term frequency)**: presenza keyphrase tra **1% e 3%**, **ottimo ~2%**.
**Mai keyword stuffing**: priorità alla naturalezza; usare varianti e sinonimi (LSI)
invece di ripetere la stessa stringa.

**[+] Keyword Prominence / Proximity**: posizionare la keyphrase in punti prominenti
(inizio titolo, inizio paragrafo) e tenere vicine tra loro le parole che la compongono.

---

## 3. Struttura del contenuto (Content Outline)

Prima di scrivere, definire l'outline: titoli, sottotitoli, distribuzione keyword, link.

- **Lunghezza**: **minimo 300 parole** (soglia tecnica del corso); **target consigliato
  1000–1500+ parole** per articoli che competono. Un testo lungo e di qualità non è penalizzato.
- **Un solo H1** (il titolo). Sezioni in **H2**, sottosezioni in **H3**. Gerarchia coerente.
- **Heading con keyword**: è buona norma che i sottotitoli (almeno alcuni) contengano la keyphrase o sue varianti semantiche.
- **Struttura tipo articolo**:
  1. H1 con keyphrase.
  2. Introduzione (hook + problema del lettore PMI, keyphrase entro le prime righe).
  3. N sezioni H2 (problema → soluzione → vantaggi → come si fa → quando conviene).
  4. Conclusione con sintesi + keyphrase.
  5. **CTA** finale verso `/contact/`.

---

## 4. Leggibilità (readability)

Una migliore leggibilità aumenta tempo di permanenza, riduce il bounce e favorisce il ranking.
- **Paragrafi brevi** (2–4 frasi).
- **Sottotitoli descrittivi** che anticipano il contenuto della sezione.
- **Liste puntate/numerate** per elenchi e vantaggi.
- **Frasi non troppo lunghe**, vocabolario accessibile al pubblico PMI (evitare gergo non spiegato).
- **[+] Grassetti** sui concetti chiave per la scansione visiva; **[+] frasi di transizione** tra i paragrafi.

---

## 5. Link interni ed esterni

**Link interni** (obbligatori in ogni articolo):
- Collegare ad almeno **1–3 pagine/articoli pertinenti** del sito (es. `/services/`,
  `/contact/`, articoli correlati su AI/automazione).
- **Anchor text descrittivo e contestuale** (mai "clicca qui"): deve anticipare il contenuto di destinazione.
- Scopo: distribuire link equity, aiutare la scoperta delle pagine, rafforzare la struttura tematica.

**Link esterni**:
- Inserire **1–2 link** verso **fonti autorevoli e pertinenti** (es. documentazione ufficiale, ricerche, enti) quando arricchiscono il contenuto.
- Devono essere coerenti col tema e di qualità (migliorano credibilità ed E‑E‑A‑T).
- **[+]** Per i link esterni considerare `rel="nofollow"`/`sponsored` solo se opportuno; i link editoriali a fonti affidabili restano dofollow.

---

## 6. Ottimizzazione immagini

Le immagini sono fattore di ranking ma **invisibili al crawler**: vanno descritte.
- **Nome file** descrittivo con la keyphrase (es. `software-su-misura-pmi.jpg`), parole separate da trattini, minuscolo, senza spazi/accenti.
- **Alt text** descrittivo contenente la keyphrase (es. *"software gestionale su misura per PMI"*).
- **[+]** Compilare anche **titolo** e **didascalia** del media; usare formato adeguato e peso contenuto per la velocità.
- **Stile visivo** (vedi anche CLAUDE.md §6): fotorealistico, professionale, **toni blu del brand**, soggetti coerenti col tema (ufficio PMI, dati, software, automazione), **senza testo** nell'immagine.

---

## 7. Campi SEO da compilare in WordPress/Yoast

Per ogni articolo/pagina, compilare via API (mu-plugin attivo) **tutti** questi campi:

| Campo | Meta Yoast | Regola |
|---|---|---|
| Titolo SEO | `_yoast_wpseo_title` | Keyphrase a inizio, **≤ ~60 caratteri**, formato `{Titolo} | Vis Logica`. |
| Meta description | `_yoast_wpseo_metadesc` | **120–156 caratteri**, contiene la keyphrase + beneficio + micro‑CTA. Accattivante (alza il CTR). |
| Focus keyphrase | `_yoast_wpseo_focuskw` | La long tail scelta. |
| OG title | `_yoast_wpseo_opengraph-title` | Titolo ottimizzato per condivisione social. |
| OG description | `_yoast_wpseo_opengraph-description` | Descrizione per social (può differire dalla meta). |
| Canonical | `_yoast_wpseo_canonical` | Solo se serve evitare duplicati (vedi §8). |

Inoltre, sui campi nativi WordPress:
- **Slug** breve con keyphrase · **Excerpt** curato (riassunto, fallback descrizione) ·
  **Categoria** pertinente · **Tag** pertinenti (in WordPress i tag aiutano la struttura) ·
  **Immagine in evidenza** con alt text.
- Yoast genera automaticamente lo **schema Article** e i breadcrumb: verificare in
  `yoast_head_json` che titolo, descrizione e immagine siano corretti.

---

## 8. Originalità e contenuti duplicati

- **Contenuto 100% originale**: i contenuti duplicati sono un illecito, vengono ignorati dai crawler e penalizzano il sito.
- Niente copia-incolla da altre fonti; rielaborare e citare.
- **[+]** In caso di temi simili già presenti sul sito, evitare cannibalizzazione: differenziare l'intento/keyphrase o usare **canonical** / eventuale **redirect 301** per gestire i duplicati.
- Strumento di verifica suggerito dal corso: Copyscape.

---

## 9. SEO tecnica (promemoria, in parte fuori dal controllo via API)

- **Mobile-friendly**, **velocità di caricamento**, **HTTPS/sicurezza** (gestiti dal tema Astra/hosting — non degradarli con immagini pesanti o markup sporco).
- **Sitemap XML** e **robots.txt** corretti (gestiti da SureRank/Yoast); le nuove pagine/post vi rientrano automaticamente.
- **[+]** URL puliti, niente parametri inutili; evitare pagine orfane (sempre almeno un link interno in ingresso).

---

## 10. Tono di voce e stile testuale

> **Regola prioritaria**: la scrittura deve essere **umana, non "da AI"**, ed empatica.
> Le regole complete sono in [CLAUDE.md](CLAUDE.md) → sezione *★ Tone of Voice*. Qui sotto i punti essenziali.

- **Tono**: professionale ma accessibile; Vis Logica come **partner tecnologico**, mai venditore aggressivo.
- **Punto di vista**: "noi" (Vis Logica) che parla a "tu" (il lettore PMI).
- **Italiano** ortograficamente corretto, accenti inclusi.
- **Evitare**: claim non supportati, gergo eccessivo non spiegato, promesse irrealistiche, riempitivi.
- **Valore prima della vendita**: l'articolo deve essere utile di per sé; la CTA arriva come naturale passo successivo.

---

## 11. Checklist finale pre-pubblicazione (Claude la verifica sempre)

- [ ] Focus keyphrase long tail definita e con intento chiaro
- [ ] Keyphrase in: titolo (inizio), titolo SEO, slug, primo paragrafo, ≥1 H2, meta description, alt immagine, conclusione
- [ ] Densità keyphrase ~1–2%, nessuno stuffing; presenti sinonimi/LSI
- [ ] ≥ 300 parole (target 1000–1500+), un solo H1, gerarchia H2/H3 corretta
- [ ] Paragrafi brevi, liste, sottotitoli descrittivi, grassetti sui concetti chiave
- [ ] 1–3 link interni con anchor descrittivo + 1–2 link esterni autorevoli
- [ ] Immagine in evidenza: nome file con keyphrase + alt + titolo + didascalia, stile brand
- [ ] Tutti i campi Yoast compilati (titolo SEO ≤60, meta 120–156, focus kw, OG)
- [ ] Excerpt, categoria, tag impostati
- [ ] Contenuto originale (no duplicati/cannibalizzazione)
- [ ] CTA verso `/contact/` presente
- [ ] Creato come **bozza**; pubblicazione solo dopo conferma utente
