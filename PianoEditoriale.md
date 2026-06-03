# Piano Editoriale — Vis Logica (Blog)

Piano basato su **Keywords_and_descriptionOfArticles.pdf** (keyword + idee raccolte da
AnswerThePublic). Cadenza: **2 articoli a settimana**. Ogni articolo segue
[CLAUDE.md](CLAUDE.md) (tone of voice umano, intento informazionale **+ transazionale**)
e [SpecificheSeo.md](SpecificheSeo.md). Sempre creato come **bozza** → revisione → pubblicazione.

> **Impostazioni confermate**:
> - **Cadenza**: 2 articoli/settimana, **martedì e giovedì 08:00 (Europe/Rome)**.
> - **Modalità**: **bozza + revisione utente** — la bozza viene creata in stato "pending";
>   l'utente riceve un'**email** (snippet WPCode attivo, id 584) e pubblica dopo revisione.
> - **Inizio**: **martedì 2 giugno 2026** (articolo #1).
> - **Automazione attiva**: routine `/schedule` `trig_01XtLpzvNuEGiEMdoae8iCri`
>   (cron `0 6 * * 2,4`, modello Opus). Gestione/pausa/eliminazione:
>   https://claude.ai/code/routines/trig_01XtLpzvNuEGiEMdoae8iCri
> - L'agente cloud sceglie il prossimo articolo controllando gli slug già esistenti su
>   WordPress (non usa questo file), seguendo l'ordine del calendario sotto.

---

## Articolo "pilastro" già pubblicato (anchor per i link interni)
- **Post 579** — *Software su misura per PMI: addio ai fogli Excel che non si parlano*
  (`/software-su-misura-pmi/`). I nuovi articoli del cluster "Software su misura" devono
  linkare a questo e differenziarsene per intento.

---

## Calendario (19 articoli su 10 settimane)

Cadenza martedì/giovedì. Cluster bilanciati per evitare due temi simili nella stessa
settimana (anti-cannibalizzazione).

| # | Data | Focus keyphrase | Vol. | Cluster | Titolo di lavoro |
|---|------|-----------------|------|---------|------------------|
| 1 | mar 02/06 | software gestionale pmi | 95 | C – Software su misura | Software gestionale per PMI: standard o su misura? Guida alla scelta |
| 2 | gio 04/06 | voucher digitalizzazione pmi 2026 | 210 | B – Incentivi 2026 | Voucher digitalizzazione PMI 2026: cosa sono e come ottenerli |
| 3 | mar 09/06 | digitalizzazione pmi | 79 | A – Digital transformation | Digitalizzazione PMI: i passi strategici per partire (senza sprechi) |
| 4 | gio 11/06 | ai customer care | 90 | E – AI vendite/assistenza | AI nel customer care: come le PMI riducono i tempi di risposta |
| 5 | mar 16/06 | transizione 5.0 2026 | 61 | B – Incentivi 2026 | Transizione 5.0 nel 2026: guida pratica agli investimenti agevolati |
| 6 | gio 18/06 | chatbot assistenza clienti | 30 | E – AI vendite/assistenza | Chatbot per l'assistenza clienti: supporto h24 a misura di PMI |
| 7 | mar 23/06 | intelligenza artificiale pmi | n/d | A – Digital transformation | Intelligenza artificiale per PMI: da dove iniziare davvero |
| 8 | gio 25/06 | protezione dati aziendali | 48 | F – Sicurezza | Protezione dei dati aziendali: la guida pratica per le PMI |
| 9 | mar 30/06 | sviluppo custom vs software preconfezionato | n/d | C – Software su misura | Sviluppo custom o software preconfezionato? Come decidere |
| 10 | gio 02/07 | credito imposta digitalizzazione | 16 | B – Incentivi 2026 | Credito d'imposta per la digitalizzazione: come non perderlo nel 2026 |
| 11 | mar 07/07 | trasformazione digitale pmi | 23 | A – Digital transformation | Trasformazione digitale di una PMI: fasi, errori e risultati |
| 12 | gio 09/07 | crm automatizzato pmi | n/d | E – AI vendite/assistenza | CRM automatizzato per PMI: gestire i lead senza ampliare il team |
| 13 | mar 14/07 | software su misura vs saas | n/d | C – Software su misura | Software su misura o SaaS? Pro, contro e quando conviene |
| 14 | gio 16/07 | sicurezza informatica pmi | 10 | F – Sicurezza | Sicurezza informatica per PMI: i rischi reali e come prevenirli |
| 15 | mar 21/07 | sviluppatore on demand | n/d | D – Dev On Demand | Sviluppatore on demand: cos'è e quando conviene a una PMI |
| 16 | gio 23/07 | lead management ai | n/d | E – AI vendite/assistenza | Lead management con l'AI: dal contatto alla conversione |
| 17 | mar 28/07 | esternalizzare sviluppo software | n/d | D – Dev On Demand | Esternalizzare lo sviluppo software: pro, contro e checklist |
| 18 | gio 30/07 | upskill team it | n/d | G – Formazione | Upskilling del team IT: il piano per le competenze 2026 |
| 19 | mar 04/08 | formazione digitale dipendenti | n/d | G – Formazione | Formazione digitale dei dipendenti: un piano concreto per la PMI |

> **Nota agosto**: settimana 10 cade a inizio agosto (mese tipicamente di ferie in Italia).
> Valutare se posticipare o accorpare. Da concordare.

---

## Cluster tematici (per link interni e topical authority)

- **A – Digital transformation**: digitalizzazione pmi · trasformazione digitale pmi · intelligenza artificiale pmi
- **B – Incentivi 2026** (timely/stagionali): voucher digitalizzazione pmi 2026 · transizione 5.0 2026 · credito imposta digitalizzazione
- **C – Software su misura** (pilastro: post 579): software gestionale pmi · sviluppo custom vs software preconfezionato · software su misura vs saas
- **D – Dev On Demand / outsourcing**: sviluppatore on demand · esternalizzare sviluppo software
- **E – AI vendite & assistenza**: ai customer care · chatbot assistenza clienti · crm automatizzato pmi · lead management ai
- **F – Sicurezza** (servizio Tech Guard Premium): protezione dati aziendali · sicurezza informatica pmi
- **G – Formazione**: upskill team it · formazione digitale dipendenti

**Regola anti-cannibalizzazione**: gli articoli dello stesso cluster devono avere focus
keyphrase e intento **distinti**, linkarsi tra loro e (per il cluster C) linkare al post 579.
Le due keyword "voucher digitalizzazione pmi" e "voucher digitalizzazione pmi 2026"
(stessa query, vol. 210) sono **unite** nell'articolo #2.

---

## Agganci ai servizi Vis Logica (per il carattere transazionale)

Ogni articolo orienta verso il servizio pertinente + CTA a `/contact/`:
- Cluster C/D → sviluppo software su misura, **Dev On Demand**
- Cluster E → soluzioni **AI** (chatbot, agenti, automazione lead/CRM)
- Cluster F → **Tech Guard Premium** (manutenzione proattiva e protezione)
- Cluster G → **corsi di formazione tecnologica**
- Cluster B → consulenza per accedere agli **incentivi** (software/AI ammissibili)
- Cluster A → assessment/strategia di digitalizzazione

---

## Workflow per ogni uscita
1. Prendere la riga del calendario (keyword + idea + pertinenza dal PDF).
2. Scrivere l'articolo seguendo SpecificheSeo.md + tone of voice (CLAUDE.md).
3. Generare e caricare l'immagine in evidenza (Pollinations) con alt = focus keyphrase.
4. Compilare tutti i campi Yoast + tag + categoria + link interni di cluster.
5. Creare come **bozza**, avvisare l'utente per la revisione.
6. Pubblicare solo dopo OK (o automaticamente, se la modalità scelta lo prevede).
7. Aggiornare la colonna "Stato" di questo file.

## Stato avanzamento
Aggiornare qui man mano: ⬜ da fare · 🟡 bozza pronta · ✅ pubblicato.
- Pilastro: post 579 ✅ pubblicato
- #1 software-gestionale-pmi: ✅ **pubblicato** (post 587)
- #2 voucher-digitalizzazione-pmi-2026: ✅ **pubblicato** (post 592)
- #3 digitalizzazione-pmi: 🟡 **bozza corretta dall'utente (post 600, pending)** — accenti finali sistemati a mano. In attesa di pubblicazione.
  - ⚠️ Alla pubblicazione: aggiungere i link "Approfondimenti correlati" verso 600 dagli articoli 579/587/592 (rimossi ora perché 600 era 404 da bozza).
- #4–#19: ⬜ (la routine procede da martedì 2/6, prossimo: ai-customer-care-pmi)

> ⚠️ **Accenti**: il prompt della routine è stato rafforzato (regola accenti + auto-verifica
> al PASSO 5) perché il #3 era uscito senza accenti finali. Controllare l'esito sul #4.

> Automazione **verificata e funzionante** dopo aver sbloccato la network policy
> dell'ambiente cloud (allowlist: `www.vislogica.com`, `*.vislogica.com`, `image.pollinations.ai`).

> Quando le keyword di questo documento saranno esaurite, l'utente fornirà un nuovo
> file di keyword e il piano proseguirà con le stesse regole.
