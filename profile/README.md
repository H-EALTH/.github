# H-EALTH

**Un ecosistema di cura, prevenzione e innovazione centrata sulla persona.**

H-EALTH è il progetto di [H-FARM](https://www.h-farm.com/en/h-ealth-health-healthcare-medicine-prevention-treatment-longevity-seniors-wellbeing-doctors-clinicians-technology-ai-training) dedicato alle tecnologie per la salute: investiamo in innovazione per **prevenzione**, **cura** e **longevità**, unendo ricerca, impresa e pratica clinica.

I robot entrano nelle sale operatorie, dispositivi indossabili e sensori domestici riconoscono possibili malattie prima dei sintomi, l'intelligenza artificiale trasforma i dati in soluzioni per vivere meglio. La medicina non è mai stata così avanzata, ma il cuore della cura resta umano.

Crediamo in una tecnologia che amplia le capacità umane e sostiene medici e pazienti. Con l'aumento dell'aspettativa di vita, la vera sfida non è solo vivere più a lungo, ma vivere meglio.

## Cosa trovi qui

Progettiamo e sviluppiamo software per le aziende sanitarie: applicazioni a supporto delle attività cliniche e organizzative, con particolare attenzione ad affidabilità, tracciabilità e conformità alla normativa di settore.

In questa organizzazione trovi due tipi di repository:

- **Repository di progetto**: il codice dei prodotti e delle applicazioni che realizziamo, dal backend alle interfacce, insieme a documentazione, configurazioni e pipeline di rilascio.
- **Librerie open source**: componenti riutilizzabili sviluppati da noi e nati dal lavoro sui progetti, che pubblichiamo perché possano essere utili anche ad altri team che lavorano in ambito sanitario.

Alcuni repository di progetto sono privati, perché contengono software realizzato per singole aziende sanitarie. Le librerie open source e i file comuni dell'organizzazione restano invece pubblici: segnalazioni, suggerimenti e contributi sono benvenuti.

## La piattaforma

La piattaforma H-EALTH gira **dentro la struttura sanitaria**, su server installati presso l'azienda: i dati non escono dal suo perimetro. Ogni server è uguale agli altri e offre gli stessi servizi di base: un ingresso unico, il monitoraggio, il registro dei modelli e un portale da cui le persone accedono ai prodotti attivi nella loro struttura.

Sopra la piattaforma girano i **prodotti**: applicazioni indipendenti, ciascuna nel suo repository, che rispettano lo stesso contratto per essere installate su qualunque server.

Sui server non si lanciano comandi. Ogni versione di piattaforma e prodotti è pubblicata come pacchetto su GHCR; un repository dichiara quale versione va su quale server, e il server si allinea da solo (GitOps con Flux). Installare, aggiornare e tornare indietro sono la stessa operazione: una pull request.

## Come si collegano i repository

<img src="files/repository.svg" alt="Come si collegano i repository H-EALTH" width="100%">

`infra` prepara il server. `platform` e i prodotti pubblicano le loro versioni; `fleet` sceglie quali vanno su ogni server, e il server le installa da solo.

| Repository | Ruolo |
|---|---|
| `infra` | Porta un computer vuoto a essere un server della piattaforma: Ubuntu, messa in sicurezza, Kubernetes (k3s) e Flux. Il suo compito finisce lì. |
| `platform` | Ciò che è uguale su ogni server: ingresso unico (Traefik), monitoraggio (Grafana), registro dei modelli (MLflow) e portale. Solo configurazione, pubblicata come pacchetto a ogni versione. |
| `portal` | La pagina d'ingresso del server: la persona accede, vede i prodotti della struttura e li apre. Fa parte della piattaforma, e la sua versione si sceglie in `platform`. |
| `fleet` | L'elenco dei server e di cosa ci deve girare: versione della piattaforma, prodotti installati e personalizzazioni. È l'unico repository in cui compare un cliente. |
| `product-template` | Lo stampo da cui nasce ogni prodotto: struttura del repository, convenzioni, documenti di qualità e contratto con la piattaforma. |
| `shared-workflows` | I workflow di CI/CD comuni a tutti i prodotti: controlli, immagini, record di qualità e pacchetto di installazione. Una scelta che vale per tutti si cambia qui, una volta. |
| `docs-kit` | Tema, icone e generatore dei diagrammi della documentazione, uguali in tutti i repository. |

Il percorso di una modifica è sempre lo stesso:

1. **Sviluppo**: una pull request nel repository del prodotto, controllata dalla pipeline di `shared-workflows`.
2. **Rilascio**: un tag pubblica immagini, pacchetto di installazione e record di qualità. Pubblicare non cambia nessun server.
3. **Messa in esercizio**: una pull request in `fleet` scrive la versione nella cartella del server; Flux la installa entro pochi minuti.

## Contatti

Per collaborazioni scrivi a [info@h-farm.com](mailto:info@h-farm.com) o visita la [pagina H-EALTH](https://www.h-farm.com/en/h-ealth-health-healthcare-medicine-prevention-treatment-longevity-seniors-wellbeing-doctors-clinicians-technology-ai-training) su h-farm.com.

## Sicurezza

Per segnalare una vulnerabilità segui le indicazioni in [SECURITY.md](https://github.com/H-EALTH/.github/blob/main/SECURITY.md). Non aprire issue pubbliche.
