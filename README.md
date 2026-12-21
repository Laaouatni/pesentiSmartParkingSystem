# Pesenti Smart Parking System

Repository contenitore per il prototipo di parcheggio automatizzato sviluppato
come progetto di gruppo per l'esame di maturità in Meccatronica del 2025.

Il sistema integra quattro repository autonome: un'app browser che usa la
fotocamera per rilevare i posti, un telecomando web, un middleware WebSocket
Node.js e il firmware client per ESP32. Le repository originali mantengono
storia Git, codice e README separati; questa repository le collega come
Git submodule e documenta come collaborano.

Il prototipo modella nove posti auto in una griglia 3×3, due cancelli comandati
da servomotori e indicatori NeoPixel. Il rilevamento viene eseguito nel browser
del dispositivo che ospita la fotocamera; l'ESP32 riceve i risultati e i
comandi attraverso il middleware.

> **Nota:** è un prototipo scolastico, non un sistema di controllo accessi
> pronto per l'uso reale. La comunicazione applicativa non autentica i client e
> il firmware presenta limiti di configurazione e validazione. Non collegare
> attuatori pericolosi né usare il sistema per proteggere persone o veicoli
> senza una progettazione di sicurezza, interblocchi e verifiche hardware
> adeguate.

## Architettura

[![Architecture diagram of laaouatni/pesentismartparkingsystem](https://gitdiagram.com/laaouatni/pesentismartparkingsystem/diagram.png)](https://gitdiagram.com/laaouatni/pesentismartparkingsystem?utm_source=readme&utm_medium=picture)

```mermaid
flowchart LR
    Camera["App camera nel browser<br/>HTML, CSS, JavaScript"]
    Remote["Telecomando nel browser<br/>HTML, CSS, JavaScript"]
    Middleware["Middleware<br/>Node.js, TypeScript, ws"]
    ESP["Client ESP32<br/>C++, Arduino, PlatformIO"]
    Slots["9 posti<br/>striscia NeoPixel"]
    Gates["2 cancelli<br/>servomotori"]

    Camera -->|"slotsCameraInput:0,1,..."| Middleware
    Camera -->|"cancelloCameraInput:0,1"| Middleware
    Remote -->|"ingresso:0/1<br/>uscita:0/1"| Middleware
    Middleware -->|"broadcast agli altri client"| Camera
    Middleware -->|"broadcast agli altri client"| Remote
    Middleware -->|"broadcast agli altri client"| ESP
    ESP --> Slots
    ESP --> Gates
```

Il middleware inoltra i payload WebSocket agli altri client connessi, senza
interpretarli. La fotocamera produce gli stati dei posti e dei cancelli; il
telecomando invia comandi manuali e reagisce agli avvisi della camera; l'ESP32
aggiorna i LED e muove i servi.

## Componenti

| Componente | Repository | Responsabilità |
| --- | --- | --- |
| App camera | [pesentiCameraParcheggioApp](https://github.com/Laaouatni/pesentiCameraParcheggioApp) | Acquisisce il video, analizza pixel RGB su Canvas e trasmette gli stati rilevati. |
| Telecomando | [pesentiTelecomandoParcheggio](https://github.com/Laaouatni/pesentiTelecomandoParcheggio) | Mostra i due cancelli, invia comandi manuali e gestisce gli avvisi camera. |
| Middleware | [pesentiNodeJsWsMiddleware](https://github.com/Laaouatni/pesentiNodeJsWsMiddleware) | Accetta connessioni WebSocket e inoltra ogni messaggio agli altri client. |
| Firmware | [pesentiEsp32ClientParcheggio](https://github.com/Laaouatni/pesentiEsp32ClientParcheggio) | Riceve i messaggi, aggiorna la striscia NeoPixel e comanda i servomotori. |

### Codice e documentazione delle componenti

- [README dell'app camera](pesentiCameraParcheggioApp/README.md)
- [README del telecomando](pesentiTelecomandoParcheggio/README.md)
- [README del middleware](pesentiNodeJsWsMiddleware/README.md)
- [README del firmware ESP32](pesentiEsp32ClientParcheggio/README.md)

Le README delle componenti descrivono i rispettivi dettagli di sorgente,
configurazione, protocollo e limiti.

## Flusso di funzionamento

### Rilevamento dei posti

1. L'app camera chiede al browser il permesso di usare la fotocamera.
2. Il video viene disegnato su un Canvas 2D.
3. Ogni frame, fino a 30 volte al secondo secondo la configurazione, il codice
   analizza le aree rettangolari sovrapposte ai nove posti.
4. L'algoritmo confronta i valori RGB con riferimenti configurabili per nero e
   bianco, applica una tolleranza cromatica e usa una soglia percentuale di
   pixel colorati.
5. Ogni posto viene classificato come libero (`0`) o occupato (`1`).
6. La camera invia un aggiornamento quando il payload è diverso dall'ultimo
   inviato.
7. Il middleware lo inoltra agli altri client. Il firmware converte `0` in
   verde e `1` in rosso per i nove LED configurati.

Il rilevamento è un'analisi cromatica semplice: non usa un modello di computer
vision e non riconosce oggetti. Ombre, riflessi, colori del modello, posizione
della camera e illuminazione influiscono sul risultato.

### Avvisi e cancelli

La camera analizza anche due aree rettangolari per i cancelli. Il primo valore
rappresenta l'ingresso, il secondo l'uscita. Il telecomando interpreta un
valore `1` come avviso attivo, apre il cancello corrispondente e impedisce
temporaneamente il comando manuale su quel cancello.

I comandi manuali del telecomando e gli avvisi camera attraversano lo stesso
middleware. Il firmware ESP32 riceve i comandi e porta il servo all'angolo
configurato per lo stato aperto o chiuso.

La chiusura automatica è implementata nel JavaScript del telecomando, non nel
middleware né come timer autonomo del firmware. Si veda la sezione [comportamento
e limiti del protocollo](#protocollo-websocket-e-stati).

## Protocollo WebSocket

I payload sono stringhe UTF-8 testuali nel formato `chiave:valore`. Il
middleware non li valida, non li converte in JSON e non ne conserva una copia:
esclude il mittente e invia il payload agli altri WebSocket connessi.

| Payload | Origine | Destinazione/effetto |
| --- | --- | --- |
| `slotsCameraInput:0,1,0,0,1,0,0,1,0` | App camera | ESP32: nove stati dei posti, nell'ordine degli elementi DOM. `0` libero, `1` occupato. |
| `cancelloCameraInput:0,1` | App camera | Telecomando: avviso ingresso `0`, avviso uscita `1`. |
| `ingresso:1` | Telecomando | ESP32: apre il cancello d'ingresso. |
| `ingresso:0` | Telecomando | ESP32: chiude il cancello d'ingresso. |
| `uscita:1` | Telecomando | ESP32: apre il cancello d'uscita. |
| `uscita:0` | Telecomando | ESP32: chiude il cancello d'uscita. |

### Collegamento tra valori e hardware

Nel firmware attuale:

- NeoPixel: 60 LED dichiarati, pin dati GPIO 4, luminosità 10.
- Nove indicatori: indici `50, 47, 43, 30, 26, 23, 10, 6, 3`.
- Posto libero (`0`): verde; posto occupato (`1`): rosso.
- Servo ingresso: GPIO 15, aperto a 90°, chiuso a 0°.
- Servo uscita: GPIO 2, aperto a 90°, chiuso a 180°.

Il firmware consuma questi messaggi; nel sorgente attuale non invia al server
uno stato applicativo di conferma dei cancelli o dei LED.

### Limiti rilevanti nella gestione degli avvisi

Il telecomando avvia un timer di due secondi quando riceve un avviso attivo.
Alla scadenza, il timer chiude il cancello solo se l'avviso risulta nel
frattempo inattivo. Se l'avviso è ancora attivo, il timer termina; la successiva
transizione a inattivo non avvia un nuovo timer nel codice attuale. Perciò la
chiusura automatica dopo la scomparsa dell'oggetto non è garantita in tutti i
casi e va verificata/corretta prima di fare affidamento su di essa.

Inoltre:

- la camera invia solo quando cambia la stringa rilevata; non trasmette un
  heartbeat continuo;
- il middleware non conferma la ricezione o l'esecuzione di un comando;
- il telecomando aggiorna il proprio stato visuale in base alla logica locale,
  non a una lettura del servo;
- non c'è una sincronizzazione iniziale esplicita dello stato fisico;
- gli aggiornamenti iniziali della camera e del telecomando possono influire
  sui valori visualizzati o inviati.

## Layout fisico e scelte di progetto

Il prototipo rappresenta nove posti in una griglia 3×3, con spazio dedicato ai
cancelli. Questa disposizione rende la mappa facile da rappresentare come
matrice nel software.

Il gruppo aveva inizialmente considerato una fotocellula per ogni posto, ma le
prove con le macchinine mostrarono una rilevazione inaffidabile sulle basi
nere. La fotocamera dello smartphone è stata scelta come alternativa: il
dispositivo esegue l'elaborazione nel browser e l'ESP32 resta dedicato agli
attuatori e agli indicatori.

Altre decisioni documentate durante lo sviluppo:

- WebSocket ha sostituito richieste HTTP frequenti dopo problemi di blocco
  osservati sull'ESP32 durante le prove.
- `MediaStreamTrackProcessor` è stato abbandonato dopo problemi di prestazioni
  e stabilità su alcuni dispositivi Android; l'app usa il percorso video e
  Canvas.
- I servi sono comandati con angoli configurati e sganciati dopo circa 250 ms
  tramite `Ticker`, per non lasciarli alimentati continuamente.
- La calibrazione meccanica dei servi deve avvenire prima di fissare i bracci.
- Le applicazioni browser sono state progettate per funzionare senza
  installazione nativa.

Queste sono scelte del prototipo e non attestazioni di affidabilità o
certificazione per un impianto reale.

## Clonare il sistema

I quattro componenti sono Git submodule. Per clonare la repository contenitore
insieme alle revisioni registrate:

```bash
git clone --recurse-submodules https://github.com/Laaouatni/pesentiSmartParkingSystem.git
cd pesentiSmartParkingSystem
```

Se la repository è già stata clonata senza submodule:

```bash
git submodule update --init --recursive
```

I submodule sono repository Git indipendenti. La repository contenitore registra
un commit preciso (gitlink) per ognuno: eseguire `git pull` nella cartella
contenitore non aggiorna automaticamente il codice interno dei componenti.
Per vedere lo stato:

```bash
git submodule status
```

Per aggiornare deliberatamente un componente al branch `main`:

```bash
git submodule update --remote <percorso-del-submodule>
git add <percorso-del-submodule>
git commit -m "Update <componente> submodule"
```

L'aggiornamento del gitlink cambia la revisione del componente usata dal
contenitore; non modifica né fonde la sua storia.

## Avvio dei componenti

Non esiste un unico comando per avviare tutto. Ogni submodule ha il proprio
ambiente di esecuzione.

### 1. Middleware

Il middleware si avvia con Node.js e le dipendenze definite da `package.json`.
Dalla directory `pesentiNodeJsWsMiddleware`:

```bash
pnpm install
pnpm start
```

Lo script compila TypeScript e avvia il server WebSocket. La porta è
`process.env.PORT` oppure `8080` in locale. Heroku assegna la variabile `PORT`
al processo web.

Il client deve puntare all'host del middleware. Nei sorgenti attuali di camera,
telecomando e firmware è impostato l'host Heroku
`pesentiws-43f6274c0f11.herokuapp.com`; la configurazione non è centralizzata.

### 2. Firmware ESP32

Aprire `pesentiEsp32ClientParcheggio` con PlatformIO. Impostare nel sorgente le
credenziali Wi-Fi prima della compilazione, poi usare:

```bash
pio run
pio run --target upload
pio device monitor --baud 115200
```

**Non inserire credenziali reali in commit pubblici.** Il codice firmware
attuale stampa SSID e password sul monitor seriale: rimuovere o correggere
questa stampa prima di usare una rete reale.

### 3. App camera e telecomando

Entrambe le app sono HTML, CSS e JavaScript senza build step o dipendenze npm.
Avviare ogni directory con un server statico e aprire l'URL nel browser. Per
esempio:

```bash
python3 -m http.server 5501
```

La camera richiede permesso di accesso e un contesto sicuro per
`getUserMedia()`: usare HTTPS o `localhost`. L'orientamento fullscreen e la
Wake Lock API dipendono dal browser e dal dispositivo.

## Requisiti hardware documentati

- Scheda ESP32 compatibile con il profilo PlatformIO `esp32dev`.
- Striscia NeoPixel da 60 LED.
- Due servomotori.
- Alimentazione adatta alla scheda, ai servi e alla striscia.
- Smartphone o dispositivo con fotocamera e browser compatibile.
- Accesso Wi-Fi e raggiungibilità del middleware.

Pin e angoli sono specifici del prototipo e potrebbero non corrispondere a una
revisione hardware diversa. Alimentare i servi e la striscia con una sorgente
adeguata, non direttamente dai GPIO, e predisporre una massa comune secondo
le specifiche dei componenti.

## Sicurezza e limiti del prototipo

- Il middleware accetta connessioni senza autenticazione o autorizzazione e
  inoltra messaggi senza validazione.
- Chi può connettersi al server può inviare payload ai client; i comandi
  `ingresso:1` e `uscita:1` possono raggiungere l'ESP32.
- L'host WebSocket è hard-coded nelle app e nel firmware.
- Il middleware mantiene i client solo in memoria e non offre conferme,
  persistenza, rate limit o isolamento per ruoli.
- Il firmware attende il collegamento Wi-Fi senza timeout.
- Il firmware non valida completamente i payload ricevuti; la gestione di
  messaggi malformati non è robusta.
- Il parser WebSocket firmware non filtra il tipo di evento e non ricompone
  esplicitamente messaggi frammentati.
- Il firmware non restituisce conferma applicativa dello stato fisico.
- La rilevazione della camera è basata su colore e soglie, non su riconoscimento
  di oggetti; può essere influenzata da luce e superfici.
- La connessione WebSocket del middleware non aggiunge TLS direttamente:
  l'endpoint WSS dipende dalla terminazione TLS della piattaforma di hosting.
- Non sono presenti test end-to-end o un simulatore del sistema completo.
- Alcuni repository sono prototipi scolastici e non hanno una pipeline di
  release o test automatici.

Prima di un deployment esposto a Internet, aggiungere autenticazione,
autorizzazione, validazione e limiti dei messaggi, gestione esplicita delle
connessioni e un comportamento fail-safe dei cancelli. Per un impianto reale
servono inoltre dispositivi di sicurezza indipendenti dal software, come
interblocchi e sensori adeguati.

## Documentazione di progetto

Il progetto è accompagnato da materiali che raccontano la progettazione e lo
sviluppo:

- [Documento di progetto e diario dello sviluppo](https://docs.google.com/document/d/1FFdVeKuMIhmwBgXV3jw8s4W6VjJ6XbyIKw_SbB01VEA/edit?usp=drivesdk)
- [Video dimostrativo, dal minuto 4](https://drive.google.com/file/d/1PUMeuo5cah0uh3Rg1nmGI6J3yx-ZBISG/view?usp=drivesdk#t=240)
- [Cartella con video e materiali](https://drive.google.com/drive/folders/1ncvyAmWnHh66GQ1X4D6j5L6-yxsa5lMu)

## Storia e stato

Il progetto nasce come prototipo di gruppo per l'esame di maturità 2025. I
componenti sono stati sviluppati e versionati separatamente, con checkpoint di
lavoro nelle repository originali. Questa repository esiste per riunirli come
un unico sistema navigabile, non per duplicarne il codice.

Il README descrive il comportamento dei sorgenti nelle revisioni collegate
attualmente. Per usare una modifica più recente di un submodule, aggiornare e
registrare esplicitamente il relativo gitlink in questa repository.

