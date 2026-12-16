# 🚐 Locridea Transfer: prenotazioni online e gestionale NCC

<p align="center">
  <img src="docs/screenshots/hero.jpg" alt="Pannello admin di Locridea Transfer su desktop e smartphone" width="100%">
</p>

<p align="center">
  <a href="https://ncc.locridea.it"><b>🌐 ncc.locridea.it</b></a> ·
  Next.js 16 · React 19 · TypeScript · Supabase · Google Maps Platform · Vercel
</p>

> **In produzione.** Il sistema è usato ogni giorno da *Locridea Viaggi*, un'azienda NCC (Noleggio Con Conducente) della Calabria ionica: il sito pubblico raccoglie le prenotazioni e il pannello admin le gestisce.
>
> **Autore.** Progettato e sviluppato da me come unico sviluppatore, su commissione del cliente.
>
> **Riservatezza.** Il codice di produzione è coperto da NDA. Questo repository descrive il prodotto, l'architettura e le scelte tecniche. Le schermate sono **mockup**: il gestionale vero è stato fotografato in locale con **dati inventati** (nessun cliente reale).

---

## Indice

1. [Il problema](#-il-problema)
2. [Cosa fa](#-cosa-fa)
3. [Schermate](#-schermate)
4. [Stack tecnologico](#-stack-tecnologico)
5. [Architettura](#-architettura)
6. [Il motore dei preventivi](#-il-motore-dei-preventivi)
7. [Sicurezza](#-sicurezza)
8. [Qualità e strumenti](#-qualità-e-strumenti)
9. [Documentazione](#-documentazione)

---

## 🎯 Il problema

Prima del progetto le prenotazioni arrivavano su WhatsApp e i preventivi si calcolavano a mano: km su Google Maps, supplementi a memoria, avvicinamento del mezzo stimato a occhio. In alta stagione questo voleva dire ore di data-entry, prezzi incoerenti tra un cliente e l'altro e il rischio di sovrapporre due corse.

**La soluzione** è una piattaforma unica che copre tutto il percorso:

```
Cliente → preventivo istantaneo → richiesta → conferma su WhatsApp → calendario dell'autista → statistiche
```

Oggi il cliente ottiene un prezzo in pochi secondi, l'azienda conferma una corsa con un tocco dallo smartphone e ogni corsa confermata finisce da sola su Google Calendar. Il sito conta oltre **400 corse** gestite.

---

## ✨ Cosa fa

### Lato cliente: prenotazione guidata

- **Preventivo immediato** calcolato sul server, dal percorso reale e dal traffico previsto per data e ora.
- **Riconoscimento automatico del servizio** dai risultati di Google Places: aeroporto, stazione, ospedale/clinica o transfer standard. Ogni tipo ha le sue regole.
- **Orario di ritiro calcolato all'indietro** dal volo o dal treno: il cliente indica l'orario di partenza, il sistema aggiunge durata del viaggio e margine di sicurezza e propone l'orario in cui passa l'autista.
- **Andata e ritorno**, con sconti dedicati e, per gli ospedali, calcolo dell'**attesa** del veicolo.
- **Dettagli del viaggio**: passeggeri (fino a 8 posti), seggiolini, bagagli, assistenza PRM per mobilità ridotta, animali con o senza trasportino.
- **Wizard in 4 passi** che riprende da dove si era rimasti dopo un refresh e salva ogni passo come bozza, così l'azienda vede anche i preventivi abbandonati.
- **5 lingue** (italiano, inglese, spagnolo, francese, tedesco) per i turisti stranieri.
- **Pacchetti turistici** (tour della Locride, Tropea, Taormina…) gestiti dal pannello.

### Lato azienda: il gestionale

| Sezione | A cosa serve |
|---|---|
| **Oggi** (dashboard) | Prossima corsa in evidenza con *Chiama / WhatsApp / Percorso*, corse del giorno, prenotazioni da confermare, avviso quando una data ha già corse confermate. |
| **Registro** | Archivio completo con filtri avanzati, export CSV, tentativi non completati, cronologia delle modifiche (audit log) e ripristino delle prenotazioni cancellate. |
| **Statistiche** | Prenotazioni e ricavi di oggi, 7 e 30 giorni; tasso di conferma, valore medio, tratte più richieste, preventivi abbandonati. |
| **Tariffe** | Tutti i parametri di prezzo modificabili senza toccare il codice, con **anteprima del preventivo** in tempo reale. |
| **Pacchetti** | Creazione, modifica, ordinamento e upload delle immagini delle card in homepage. |

Il pannello è pensato prima di tutto per lo **smartphone**, perché chi gestisce le corse spesso è al volante:

- 💬 **Conferma su WhatsApp**: confermare una corsa apre una chat con il cliente e un messaggio già scritto con orario, tratta e prezzo.
- 🗺️ **Navigazione in un tocco**: il tasto *Percorso* apre Google Maps con partenza e arrivo già impostati.
- 📅 **Google Calendar automatico**: ogni corsa confermata (e la sua tratta di ritorno) diventa un evento nel calendario aziendale; modifiche e cancellazioni lo aggiornano.
- ✏️ **Modifica completa** di indirizzi, orari, voli/treni, passeggeri e prezzo, con traccia di ogni cambiamento.
- 📱 **App Android** (Expo / React Native) con le stesse funzioni, collegata alle API del gestionale.

---

## 📸 Schermate

> Mockup realizzati fotografando l'applicazione vera, avviata in locale su un database finto con dati inventati.

### Prenotazione dal telefono

<img src="docs/screenshots/booking-mobile.jpg" alt="Home, riepilogo del viaggio e preventivo sul telefono" width="100%">

Ricerca della tratta, orario di ritiro calcolato dal volo, distanza e km di rimessa, prezzo finale calcolato dal server.

### Gestionale su smartphone

<img src="docs/screenshots/admin-mobile.jpg" alt="Dashboard Oggi e scheda prenotazione aperta sul telefono" width="100%">

La dashboard “Oggi” e una scheda aperta: volo, tratta con durata, contatti, rimessa, bagagli, prezzo e conferma via WhatsApp.

### Registro prenotazioni

<img src="docs/screenshots/history.jpg" alt="Registro prenotazioni con riepilogo e filtri" width="100%">

### Statistiche

<img src="docs/screenshots/statistics.jpg" alt="Statistiche: prenotazioni, ricavi e tratte più richieste" width="100%">

### Tariffe e parametri di calcolo

<img src="docs/screenshots/tariffe.jpg" alt="Pagina tariffe con parametri e anteprima preventivo" width="100%">

---

## 🛠 Stack tecnologico

| Area | Tecnologie |
|---|---|
| **Framework** | Next.js 16 (App Router) · React 19 · TypeScript in modalità `strict` |
| **UI** | Tailwind CSS 4 · componenti propri con `class-variance-authority` · Lucide icons |
| **Backend** | Server Actions per sito e pannello · API REST (`/api/admin/*`) per l'app Android |
| **Dati** | Supabase (PostgreSQL, Row Level Security, Storage per le immagini) |
| **Mappe** | Google Maps Platform: Places Autocomplete nel browser; Distance Matrix e Directions **solo lato server** |
| **Validazione** | Zod 4 sul server · React Hook Form · `libphonenumber-js` |
| **Integrazioni** | Google Calendar API (service account) · email via Nodemailer · deep link WhatsApp/Maps |
| **App mobile** | Expo 57 · React Native 0.86 · Expo SecureStore |
| **Hosting** | Vercel (deploy da GitHub, Vercel Cron) |
| **Test** | Jest · Testing Library · Playwright per gli script di automazione |

---

## 🧠 Architettura

```mermaid
flowchart LR
  subgraph Browser
    Home[Sito pubblico<br/>wizard di prenotazione]
    Admin[Pannello admin]
  end
  Android[App Android]

  subgraph Next[Next.js su Vercel]
    SA[Server Actions]
    API[API REST admin]
    Cron[Cron ogni 2 minuti]
  end

  subgraph Esterni[Servizi esterni]
    SB[(Supabase<br/>PostgreSQL + Storage)]
    GM[Google Maps<br/>Distance Matrix · Directions]
    GC[Google Calendar]
    Mail[SMTP]
  end

  Home --> SA
  Admin --> SA
  Android -->|token HMAC| API
  SA --> GM
  SA --> SB
  SA --> Mail
  API --> SB
  Cron -->|coda calendar_sync_jobs| GC
  Cron --> SB
```

**Scelte principali**

- **Calcoli sul server.** Prezzo, distanze e orari di ritiro si calcolano in una Server Action. Il browser non vede la chiave Google del server; all'invio la prenotazione viene rivalidata con Zod e un prezzo incoerente con la distanza viene respinto.
- **Server Actions al posto di un'API REST** per sito e pannello: chiamate tipizzate da un capo all'altro, senza endpoint da mantenere. L'API REST esiste solo dove serve davvero, cioè per l'app Android.
- **Sincronizzazione calendario con una coda.** Confermare, modificare o cancellare una corsa inserisce un job nella tabella `calendar_sync_jobs`. Un cron Vercel ogni 2 minuti prende un blocco di job in modo atomico (funzione SQL), li invia a Google Calendar e ritenta quelli falliti fino a un massimo di tentativi. Se Google risponde lento, la conferma della corsa non aspetta.
- **Cache dei dati admin e prefetch.** Le pagine del pannello condividono una cache. La barra di navigazione avvia il caricamento già al passaggio del mouse o al tocco, così le pagine si aprono senza scheletri di caricamento.

### Design pattern (`lib/patterns/`)

| Pattern | Implementazione | Ruolo |
|---|---|---|
| **Strategy** | `IPricingStrategy` → `StandardPricingStrategy`, `FlatPricingStrategy`, `DiscountPricingStrategy`, con `PricingContext` | Calcolo del prezzo intercambiabile; la strategia standard è quella usata in produzione. |
| **Repository** | `BookingRepository` | Accesso a prenotazioni e audit log (`findAll`, `updateStatus`, `softDelete`, `restore`, `logAudit`…), separato dalla logica di business. |
| **Factory** | `SupabaseClientFactory`, `SupabaseServerFactory` | Creazione dei client Supabase: browser, server con cookie SSR, service role solo dopo l'autenticazione admin. |
| **Singleton** | `Logger` | Logging centralizzato, con logger figli per modulo (`logger.child("TripLogic")`). |
| **Observer** | `NotificationManager` + hook `useNotifications` | Notifiche all'utente senza dipendenze tra i componenti. |

---

## 💶 Il motore dei preventivi

`calculateTrip` (Server Action) costruisce il prezzo così:

1. **Distance Matrix 3×3** tra *sede → partenza → arrivo → sede*, con modello di traffico per data e ora: durata della corsa e km di **rimessa** (avvicinamento e rientro del mezzo). Se la partenza è entro circa 3 km dalla sede, la rimessa è zero.
2. **Directions API** sulla tratta, scegliendo l'alternativa più veloce.
3. **Tariffa a fasce km** (0–55 / 55–110 / oltre 110 km) più una componente a tempo, con minimo e tetto massimo per aeroporti e stazioni.
4. **Supplementi**: notte e festivi (con percentuale dedicata alle tratte brevi), passeggeri extra, animali (azzerato se viaggiano nel trasportino).
5. **Andata e ritorno**: sconto diverso per tratte brevi e lunghe; per ospedali e cliniche sconto sul ritorno più costo orario dell'attesa.
6. **Arrotondamento** alla decina superiore, perché il cliente veda un prezzo pulito.

Tutti i parametri stanno nella tabella `pricing_settings` e si modificano dalla pagina **Tariffe** del pannello, senza rilasciare nuovo codice.

---

## 🔒 Sicurezza

- **Database chiuso** con doppia barriera, privilegi revocati più Row Level Security: con la chiave pubblica si leggono solo pacchetti attivi e tariffe. Tutto il resto, anche l'inserimento delle prenotazioni, passa dal server con la service role; le operazioni admin solo dopo `checkAdminAuth()`.
- **Sessione admin firmata**: cookie `httpOnly` con token HMAC-SHA256 a scadenza; password admin salvata come hash **scrypt** e confrontata in tempo costante.
- **Proxy** (`proxy.ts`, il middleware di Next.js 16): blocca le pagine `/admin` senza sessione valida, limita i tentativi di login (5 ogni 15 minuti per IP) e gestisce la modalità manutenzione.
- **Input**: validazione Zod sul server, sanitizzazione delle stringhe, HTML escapato nelle email, blocco delle email usa e getta, controllo dei numeri di telefono.
- **Script di verifica** (`npm run check:db`): prova cosa si può fare con la chiave anon pubblica, senza modificare dati, e fallisce se qualcosa che dovrebbe essere chiuso risulta aperto.

---

## 🧪 Qualità e strumenti

- **86 file di test e oltre 1.000 casi** con Jest e Testing Library: Server Actions, motore dei prezzi, hook, componenti del wizard e del pannello. Soglia di copertura dei rami al 75%.
- **ESLint a zero avvisi** e TypeScript `strict`.
- **Script Playwright** per i materiali marketing: video promozionale del flusso di prenotazione dentro un iPhone 3D con voce fuori campo, e immagine di anteprima per i social.
- **SEO**: dati strutturati JSON-LD (LocalBusiness), sitemap, metadati Open Graph.

---

## 📄 Documentazione

- [`docs/LocrideaNCC.pdf`](docs/LocrideaNCC.pdf): documento di analisi tecnica e architetturale scritto in fase di progettazione.
- [`docs/screenshots/`](docs/screenshots/): i mockup di questa pagina.

---

<p align="center"><sub>Codice sorgente riservato (NDA) · Mockup con dati inventati · © Locridea Viaggi</sub></p>
