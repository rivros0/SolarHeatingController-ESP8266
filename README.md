# SolarHeatingController-ESP8266

Controller locale per usare il surplus fotovoltaico nel riscaldamento di un climatizzatore Hisense, mantenendo priorità ai carichi domestici e alla ricarica batterie. Firmware Arduino per **NodeMCU ESP8266 e Wemos D1 Mini da 4 MB**, dashboard HTML/CSS/JS su LittleFS, SolarAssistant via MQTT, SHT31 e IRremoteESP8266. Nessun servizio cloud necessario.

**Versione 0.3.7 — da collaudare sull'impianto reale.** Compilazione e test software non certificano compatibilità IR, correttezza dei topic o protezione delle batterie. Il climatizzatore e' un Hisense CA50XS1AG con telecomando DG11L1-12; protocollo IR da acquisire. La tensione nominale del banco AGM deve essere verificata: occorre configurarli e verificare il comportamento prima di abilitare l'automazione. Il controller non sostituisce le protezioni dell'inverter.

## Funzioni

- Automazione con surplus stabile, riserva ricarica, isteresi termica e temporale, tempi minimi e arresti prioritari.
- Automatico, Forza ON con scadenza, Forza OFF e Diagnostica. Le protezioni su telemetria, temperatura e batteria rimangono attive anche in Forza ON.
- Topic configurabili per FV, carichi AC, batteria W/V/A, SOC, import/export e stato inverter. Segno di potenza e corrente batteria configurabili separatamente.
- Rifiuto dei messaggi retained nelle decisioni; scadenza di ogni misura, invalidazione alla disconnessione e attesa di nuovi messaggi live.
- IR KELON/WHIRLPOOL_AC per prove confermate; acquisizione RAW opzionale a 38 kHz. Automazione esclusivamente con due codici ON/OFF discreti verificati sul dispositivo.
- Temperatura/umidità SHT31 con filtro EMA, segnalazione errori e tentativi di recupero.
- **Assistenza UR in HEAT opzionale** (disabilitata di default): richiesta quando UR >=60%, rientro <=55%, soltanto se T < tempOff-0,5 °C e restano rispettate le protezioni energetiche/IR e i tempi. HEAT non rimuove acqua dall'aria; per vera deumidificazione occorre una modalita' DRY verificata separatamente.
- Stato comandato separato da stima, confidenza e stato sconosciuto; apprendimento guidato e riconoscimento variazioni di carico con riferimento e attesa compressore.
- Dashboard responsive **a cinque schede**, grafici senza dipendenze esterne, diagnostica, esportazione configurazione senza credenziali, storico persistente 24h (1.440 campioni al minuto) e 16 eventi in RAM.
- OTA firmware `.bin` autenticato su `/update`, controllo errori, riavvio differito e conservazione LittleFS.
- Aggiornamento da GitHub (release firmware-stable) di **firmware e interfaccia web** con controllo versione, board, HTTPS verificato e SHA256. La dashboard e' verificata per singolo file: si puo' aggiornare senza cambiare versione firmware e senza cancellare credenziali, configurazione o codici IR.
- Credenziali iniziali Wi-Fi/admin in file locale escluso da Git e configurazione IPv4 statico (gateway, subnet, DNS).
- Configurazione versionata, migrazione v1→v2, backup e sostituzione tramite file temporaneo. Nessuna formattazione automatica.

## Avvio rapido

1. Cabla i componenti secondo [HARDWARE.md](docs/HARDWARE.md). Verifica il modulo IR prima di alimentarlo. Facoltativamente copia `include/private_settings.example.h` in `include/private_settings.h` e inserisci **solo nella copia locale** credenziali Wi-Fi/admin e, se necessario, IPv4 statico. Questa configurazione vale al primo avvio, non sovrascrive le impostazioni gia\u0027 salvate in LittleFS.
2. Installa Python e PlatformIO: `python -m pip install platformio==6.2.0`.
3. Compila e carica tramite USB (scegli la scheda):

   ```sh
   pio run -e nodemcuv2
   pio run -e nodemcuv2 -t uploadfs
   pio run -e nodemcuv2 -t upload
   pio device monitor -b 115200
   ```

   Per Wemos sostituisci `nodemcuv2` con `d1_mini`. L'immagine filesystem iniziale è obbligatoria. `uploadfs` sostituisce l'intero filesystem: non usarlo come aggiornamento ordinario dopo la configurazione.
4. Al primo avvio, il seriale mostra una password casuale unica da 24 caratteri. Collegati alla rete WPA `SolarHeat-<chipid>` con questa password; apri `http://192.168.4.1`, utente `admin`, stessa password. Conservala: viene mostrata solo durante la prima inizializzazione.
5. Configura Wi-Fi, broker e topic. Salva; in Diagnostica conferma che il climatizzatore sia fisicamente spento, poi riavvia. La conferma fisica non invia IR. La rete AP viene disattivata quando la station è connessa; torna disponibile se la station è assente dopo 30 s dall'avvio.
6. Trova l'indirizzo locale nel DHCP del router. Verifica i valori MQTT, le unità, la distinzione fra carico totale e altre potenze e le convenzioni del segno. Se i messaggi arrivano solo come retained, l'automazione resta bloccata: configurare pubblicazioni periodiche live sul broker.
7. Configura il sensore e le soglie AGM adatte al tuo banco. Non copiare soglie di tensione da impianti con tensione nominale diversa.
8. Esegui [COMMISSIONING.md](docs/COMMISSIONING.md), verifica i comandi IR e abilita l'automazione soltanto dopo le prove.
9. Per verificare nuovi firmware direttamente da GitHub apri `/update`, consulta il canale firmware-stable e scegli l'installazione. Vedere [OTA.md](docs/OTA.md).

Al riavvio il controller entra sempre in **Forza OFF con stato fisico sconosciuto**. Non invia un toggle e non presume che il climatizzatore sia spento. Se dispone già di codici discreti verificati, Forza OFF o una protezione possono inviare un unico OFF preventivo anche da stato sconosciuto. L'ultima modalità richiesta è salvata a fini diagnostici; la ripartenza automatica dopo un reset richiede una nuova conferma fisica o un comando OFF discreto. Questa scelta evita avvii e inversioni inattesi dopo OTA o interruzioni di alimentazione.

## Applicare davvero i topic MQTT sul dispositivo già configurato

La release del firmware **NON** sostituisce `/config.json`.
Se il monitor mostra `MQTT: SI`, ma `pv/load/battery` sono tutti vuoti,
è necessario assegnare i topic nella configurazione **persistente**.
Si può fare dalla dashboard con il pulsante **Applica profilo MQTT**;
se la dashboard non è aggiornata, utilizzare lo script da VS Code:

```bash
cd ~/Documenti/Bionic/SolarHeatingController-ESP8266-v021
git pull --ff-only origin main

# Anteprima, soltanto letture:
python3 scripts/apply_solarassistant_profile.py --check

# Applica e riavvia, dopo conferma fisica OFF nei popup:
python3 scripts/apply_solarassistant_profile.py --host 192.168.1.242

# Verifica l'acquisizione reale dopo il riavvio:
python3 scripts/diagnose_mqtt.py --host 192.168.1.242 --seconds 15
```

Lo script utilizza solo le **credenziali WEB** della dashboard,
richieste senza eco. Non occorre immettere la password MQTT: il firmware
la conserva. Sono richieste conferme dello **stato fisico OFF** tramite
finestra `kdialog` o `zenity` prima del salvataggio e del riavvio;
se non è disponibile un ambiente grafico, la procedura si blocca.
Su Kubuntu, se mancante, installare `kdialog` con
`sudo apt install kdialog`.

Il programma legge prima la configurazione corrente, mostra le
differenze, imposta il broker `192.168.1.240:1883`, i **sette topic
effettivamente osservati**, il filtro wildcard vuoto, l'interpretazione
di potenza e corrente negative come scarica e **disabilita
l'automazione**. Preserva credenziali, impostazioni IR, soglie e rete.
Usa la conferma OFF autenticata, il POST di configurazione con CSRF,
riavvia via API e verifica che la configurazione sia effettivamente
salvata dopo il riavvio. Non esegue `uploadfs` e non scrive
le credenziali in chiaro su file o log.

L'operazione può essere ripetuta: se il profilo è già corretto,
la procedura termina senza inviare POST. In quel caso il problema
non è più la mappatura persistente, e va diagnosticato tramite
`scripts/diagnose_mqtt.py`, che legge lo stato SUBACK e i campioni.

## Diagnosi ricezione MQTT senza effettuare flash

Se la dashboard visualizza `—` nonostante il broker SolarAssistant
pubblichi valori live, utilizzare **prima** il diagnostico in sola lettura:

```bash
cd ~/Documenti/Bionic/SolarHeatingController-ESP8266-v021
git pull --ff-only origin main
python3 scripts/diagnose_mqtt.py --host 192.168.1.242
```

Per un **HTTP 401** o un **timeout** durante la diagnosi, effettuare prima
il controllo rapido della sola API di stato:

```bash
python3 scripts/diagnose_mqtt.py --host 192.168.1.242 --quick --timeout 25
```

Ogni richiesta mostra l'endpoint, i byte ricevuti e il tempo di risposta:
il terminale identifica la rotta che va in timeout. Un HTTP 401
significa credenziali web respinte, non password MQTT errata.
Il browser puo' mantenere in cache credenziali diverse da quelle
digitate nel terminale. Verificare il nome utente web configurato;
non e' necessariamente `admin`.

Lo script chiede soltanto le credenziali **dell'interfaccia web**
(non quelle MQTT) e consulta `/api/config`, `/api/state` e
`/api/diagnostics` su due istanti distanti 12 secondi.

Controlla esattamente quali topic sono salvati, se un riavvio e'
ancora richiesto, stato Wi-Fi/MQTT, validita' ed eta' delle sei
metriche, quanti messaggi sono stati rifiutati e la differenza
nel contatore *retained ignored*. Non stampa password né token CSRF
e non invia richieste POST, non scrive su LittleFS e non modifica
climatizzatore o automazione.

**Interpretazione:** `mqtt=true` certifica il collegamento al broker
ma non la sottoscrizione effettiva ai topic. Se i topic coincidono e
le metriche restano invalide, il firmware attuale non mostra gli
acknowledgement SUBACK. Servira' aggiungere tale diagnostica
specifica, oppure controllare i topic realmente ricevuti in
`/api/diagnostics`. Quest'ultima memorizza soltanto 12 topic
e l'assenza di un topic dalla lista NON ne dimostra la mancata ricezione.

Non lanciare un nuovo `uploadfs` per correggere una misura mancante:
cancellerebbe configurazione, credenziali e catture IR.

## Grafici con storico persistente 24 ore (v0.3.7)

Il controller conserva **fino a 1.440 campioni**, uno al minuto per
24 ore, utilizzando circa **31 KiB di LittleFS** anziche' una grande
allocazione RAM. I 26 piccoli file orari in rotazione si chiamano
`/hist_00.bin` ... `/hist_25.bin` e sono indipendenti dalla
configurazione, dalle credenziali e dai codici IR. Non vengono rimossi
all'aggiornamento OTA selettivo.

Lo storico e' **persistente attraverso i riavvii**. Ogni record contiene
timestamp UTC (sincronizzato via NTP), produzione FV, carico, potenza
batteria, temperatura, umidita' e stato IR comandato/dichiarato.
Un valore MQTT o ambientale assente viene riportato come `null`:
i grafici mostrano un vero intervallo vuoto, senza inventare valori.
La linea e' interrotta quando mancano almeno due minuti di dati.
Se NTP non e' ancora disponibile, non si salvano campioni con un
orario inventato: il sistema continua a funzionare e registra
quando riceve finalmente l'ora valida.

La scheda **Grafici** dispone di finestre **1, 6, 12 e 24 ore**
(default 24h). Gli orari sono mostrati nel fuso locale del browser.
La dashboard scarica lo storico solo aprendo Grafici e al massimo
una volta al minuto, riducendo il carico HTTP della NodeMCU.

Il campo di configurazione `historyMs` ora ha predefinito `60000`.
Le vecchie configurazioni salvate con `30000` restano valide:
il firmware applica comunque **minimo 60.000 ms**, senza modificarle.
Valori volontariamente superiori a un minuto continuano a essere
rispettati e riducono la densita' dei campioni.

L'archivio viene creato gradualmente: subito dopo l'aggiornamento
non potranno esistere 24 ore di dati retroattivi. Dopo 24 ore di
alimentazione, con NTP disponibile, sara' popolato completamente.
Una interruzione di alimentazione produce lacune, non linee simulate.

**Aggiornamento:** dal firmware 0.3.6 passare alla 0.3.7 tramite
`/update` e includere i tre file web selettivi. Non eseguire
`uploadfs`, che sovrascriverebbe anche lo storico e la configurazione.
Il solo `pio run -t upload` aggiorna il firmware ma NON la dashboard.

## Correzione ricezione MQTT, duplicati e diagnosi SUBACK (v0.3.6)

Sul dispositivo reale la connessione al broker risultava **MQTT: SI**,
ma le sei misure rimanevano invalide, con 82 messaggi rifiutati,
75 retained ignorati e risposta HTTP /api/state di circa 17 secondi.
Questo e' un indizio, **non** una conferma della causa esatta.

La 0.3.6 introduce:
- Ricomposizione sicura dei PUBLISH MQTT frammentati fino a 127 byte:
  la 0.3.5 scartava in blocco i messaggi frammentati, anche validi.
- Una sola sottoscrizione per ogni topic energetico necessario;
  il **profilo SolarAssistant** disattiva il filtro diagnostico generale
  `solar_assistant/#`, per non ricevere decine di topic estranei o duplicati.
  Il filtro resta **opzionale** e riattivabile manualmente.
- Verifica dell'esito di ogni richiesta di sottoscrizione via SUBACK
  della libreria AsyncMqttClient (confermata, in attesa o rifiutata).
- Conteggi distinti per messaggi ricevuti, riconosciuti, accettati,
  non associati, frammentati, troppo grandi e non validi.
- Nella scheda Diagnostica: tabella SUBACK, validita' per metrica,
  età del campione e statistiche dettagliate.
- Lo script `scripts/diagnose_mqtt.py` mostra anche questi dati.

La logica di sicurezza resta invariata: i retained non autorizzano
decisioni energetiche e l'automazione rimane disabilitata fino al
collaudo dei valori reali.

**Applicazione su dispositivi esistenti:** la sola installazione del
firmware NON sovrascrive `/config.json`. Dopo aggiornamento firmware
e dashboard da `/update`, premere **Configurazione → Applica profilo
MQTT SolarAssistant**, confermare OFF nel popup e usare **Riavvia
e applica**. Questa operazione conserva credenziali e catture IR,
ma ripristina espressamente i topic del profilo e disattiva il wildcard.
Non usare `uploadfs` per installare l'aggiornamento se si desidera
preservare LittleFS.

## Profilo MQTT SolarAssistant dell'impianto domestico (v0.3.5)

Sono state verificate le pubblicazioni live del broker MQTT
`192.168.1.240:1883`. La scheda **Configurazione** include ora il pulsante
**Applica profilo MQTT SolarAssistant (192.168.1.240)**:

| Parametro | Topic verificato nel log MQTT |
| --- | --- |
| Produzione FV | `solar_assistant/inverter_1/pv_power/state` |
| Carico abitazione | `solar_assistant/inverter_1/load_power/state` |
| Potenza batteria | `solar_assistant/total/battery_power/state` |
| Tensione batteria | `solar_assistant/battery_1/voltage/state` |
| Corrente batteria | `solar_assistant/battery_1/current/state` |
| SOC batteria | `solar_assistant/total/battery_state_of_charge/state` |
| Stato inverter | `solar_assistant/inverter_1/device_mode/state` |
| Import ed export | Non associati: `grid_power` e' una sola misura da interpretare |

Per le batterie **potenza e corrente negative indicano scarica**:
il profilo disabilita le opzioni `negativeCharge` e
`negativeCurrentCharge`. L'automazione viene sempre **disabilitata**
al momento dell'applicazione e dovra' essere riabilitata soltanto
dopo la verifica di telemetria e protezioni.

Il pulsante salva il profilo sul dispositivo passando per un popup
che richiede l'accertamento fisico dello stato OFF. Le credenziali
Wi-Fi/MQTT, l'utente amministratore, le impostazioni IR e tutte le altre
soglie rimangono invariate. **Premere quindi «Riavvia e applica»**
per effettuare le nuove sottoscrizioni MQTT.

Anche un dispositivo senza configurazione precedente usa questi
topic come valori iniziali. Le configurazioni gia' salvate su
LittleFS **non vengono sovrascritte** dall'aggiornamento del
firmware: per correggere i topic gia' persistenti bisogna
premere il pulsante esplicito della dashboard.

**Aggiornamento da 0.3.4:** aprire `/update`,
verificare aggiornamenti GitHub e installare sia firmware sia file web,
senza `uploadfs`. In alternativa usare USB per il solo firmware e
GitHub OTA per la pagina web. Verificare poi `/api/state`, scheda
Diagnostica e i valori reali prima di attivare l'automazione.

## Conferma fisica OFF contestuale (v0.3.4)

Non occorre più cercare il pulsante di conferma nella scheda
Infrarossi/Diagnostica. Le operazioni che richiedono la verifica
dello spegnimento aprono **direttamente un popup contestuale**:

- **Salva configurazione** e **Riavvia e applica**;
- **Automatico/Forza ON**, quando lo stato fisico e' sconosciuto;
- **Salva codici infrarossi HEAT ON/OFF**;
- **Apprendimento: riferimento e salvataggio finale**;
- **Aggiornamento da GitHub e caricamento .bin** (popup OTA gia' presente).

Il popup richiede di aver **osservato realmente lo stato fisico OFF**
del climatizzatore. Il pulsante **Annulla** impedisce l'operazione
e non modifica lo stato del controller. Con OK la dashboard chiama
l'endpoint autenticato e protetto CSRF
`POST /api/confirm-physical-off`. Questo endpoint registra
esclusivamente la dichiarazione dell'operatore: **non invia comandi IR**
e non aggira le verifiche di sicurezza di ciascuna operazione.
La modalita' Forza OFF, che invia un comando di arresto quando possibile,
non richiede di attestare anticipatamente che il clima sia gia' spento.

Le conferme manuali opzionali della scheda Infrarossi restano
disponibili per le prove e la diagnostica; non sono piu' un
prerequisito da cercare in un'altra sezione.

**Installazione:** il backend dell'endpoint e' nel firmware 0.3.4,
i nuovi popup nella dashboard LittleFS. Dalla 0.3.3 usare
**Installa aggiornamenti da GitHub** per aggiornare entrambi;
in alternativa caricare il firmware USB e poi aggiornare l'interfaccia
tramite la stessa pagina OTA. L'OTA selettivo web conserva
configurazioni, credenziali e IR RAW. `uploadfs`, invece, sovrascrive
il filesystem completo.

## Correzione manifest OTA GitHub (v0.3.3)

La 0.3.2 poteva mostrare **"Manifest firmware JSON non valido"**
anche quando il manifest remoto era valido: il parser leggeva il flusso
TCP/TLS grezzo invece del corpo HTTP verificato. La 0.3.3 usa
`HTTPClient::writeToStream()`, verifica la lunghezza del download
prima di analizzare JSON e distingue errori di rete/trasferimento
incompleto/parser. Lo stesso controllo completo e la verifica SHA256
del file **realmente scritto** si applicano anche ai download dei
file della dashboard e del firmware.

**Primo ripristino da 0.3.2:** quando la verifica GitHub restituisce
questo errore, installare la 0.3.3 via **USB** oppure mediante
upload manuale del solo firmware `.bin` dalla pagina `/update`.
Non eseguire `uploadfs`: configurazione Wi-Fi/MQTT e codici IR vengono
conservati. Poi riaprire `/update`, ripetere **Verifica aggiornamenti** e
installare la dashboard da GitHub.

## OTA integrato firmware e interfaccia web (v0.3.2)

Il pulsante **Installa aggiornamenti da GitHub** permette ora di aggiornare
**entrambe le componenti**:

| Componente | Quando viene installata | Dati conservati |
| --- | --- | --- |
| Firmware | Se GitHub pubblica una versione superiore | LittleFS |
| Dashboard HTML/JS/CSS | Quando SHA256 o dimensione sono differenti | Configurazioni, password, topic, IR RAW |

La pagina OTA mostra separatamente firmware e dashboard, anche quando il
firmware e' gia' aggiornato. La release `firmware-stable` pubblica
`web-index.html`, `web-app.js`, `web-style.css` oltre ai firmware `.bin`.
I file sono verificati SHA256 prima di sostituire
`/index.html`, `/app.js`, `/style.css` uno per uno in LittleFS.
Non viene caricato `littlefs.bin` e non avviene alcuna formattazione:
`config.json`, password MQTT/Wi-Fi, impostazioni e codici RAW IR
restano intatti.

**Primo passaggio da 0.3.1 a 0.3.2:** la versione 0.3.1 puo'
gia' aggiornare il **firmware** dal pulsante GitHub, ma ignora ancora
gli asset web. Se Wi-Fi e Internet sono stabili, installare prima
il firmware 0.3.2 da GitHub; dopo il riavvio, aprire nuovamente
`/update` e installare l'eventuale aggiornamento della dashboard.
In alternativa usare USB o il caricamento manuale `.bin` per
il primo passaggio. **Non utilizzare `uploadfs`**.
In seguito gli aggiornamenti firmware e web saranno indipendenti.
L'aggiornamento della sola UI non forza un riavvio; ricaricare
la pagina con `Ctrl+Shift+R`. Il download e' autenticato
e la conferma fisica OFF resta obbligatoria.

Per limiti, staging, recupero e compatibilita' vedere
[docs/OTA.md](docs/OTA.md).

## Aggiornamento OTA: conferma OFF nella pagina (v0.3.1)

La pagina **Aggiorna firmware** apre un popup prima di **Installa da
GitHub** e prima dell'**upload manuale .bin**. L'operatore deve aver
verificato personalmente che il climatizzatore sia spento. Dopo OK la
pagina registra tramite API autenticata lo stato fisico dichiarato OFF
e imposta **Forza OFF**; nessun comando infrarosso viene inviato per
questa operazione. Con **Annulla** l'installazione non inizia.

I controlli di sicurezza nel firmware restano attivi indipendentemente
dal popup; la conferma non bypassa la validazione della release, del file
BIN, del CSRF o della scheda. Il comportamento precedente della
telemetria, dei sensori, dell'IR e delle automazioni non cambia.

Il nuovo popup viene letto da `data/update.html` **durante la
compilazione** e incorporato nel firmware come risorsa PROGMEM. Di
conseguenza basta il **solo upload USB del firmware 0.3.1** per aggiornare
anche la pagina `/update`. Non serve `uploadfs`: le impostazioni Wi-Fi,
MQTT e gli eventuali codici RAW su LittleFS rimangono intatti. La dashboard
a schede continua a essere servita da LittleFS, ma dalla **0.3.2**
si aggiorna anche tramite OTA GitHub, senza `uploadfs`.

## Ricevitore IR G / R / Y (GND / 3V3 / D6)

E' stato individuato un ricevitore IR a tre pin marcati **G**, **R**, **Y**.
Sul modulo di questo tipo il cablaggio previsto e':
**G → GND**, **R → 3V3**, **Y → D6 (GPIO12)**.
La corrispondenza della sigla all'effettivo piedino va **verificata sul modulo
disalimentato**: forma e serigrafia non garantiscono da sole una piedinatura
universale. Verificare alimentazione a 3,3 V prima di collegare la NodeMCU.

La scheda **Infrarossi** contiene ora una guida espandibile ai collegamenti e
un riepilogo dell'ultima cattura RAW (`protocol`, `length`, lunghezze degli
slot HEAT ON e OFF). Il JSON completo e' ancora consultabile senza perdere
i dati tecnici. Per usare il ricevitore, abilitare **Ricevitore GPIO12** in
**Configurazione → Infrarossi**, salvare e riavviare, poi leggere la cattura
con il tasto **Leggi acquisizione**.

Per la modalita' **DRY** si puo' eseguire una lettura diagnostica, **ma non
salvarla negli slot HEAT ON/OFF**: il firmware non dispone ancora di uno slot
DRY e un salvataggio sostituirebbe un segnale precedentemente verificato.

Le modifiche di questa sezione riguardano documentazione e dashboard, non
richiedono una nuova versione del firmware. Per visualizzarle sul dispositivo
e' necessario aggiornare i file in LittleFS. **Non eseguire `uploadfs` senza
prima aver salvato configurazioni e codici IR**: l'operazione sovrascrive
l'intero filesystem, comprese password e catture. Un export della dashboard
non contiene le password ne' i file RAW.

Per la procedura elettrica e di collaudo, vedere
[docs/HARDWARE.md](docs/HARDWARE.md#modulo-a-tre-pin-g--r--y-ricevitore-ir-trovato-durante-il-collaudo).

## Dashboard a schede (aggiornamento interfaccia 0.3.0)

La stessa dashboard locale e' suddivisa in cinque schede, senza alterare
le API, le modalita' di controllo e la persistenza della configurazione:

- **Panoramica**: valori FV, carichi, batterie, surplus, temperatura/UR,
  modalita' Auto/Forza ON/Forza OFF/Diagnostica e stato del clima.
- **Grafici**: energia e storico ambiente con due assi °C/UR e fascia
  ON/OFF/ignoto; i grafici vengono ridisegnati all'apertura della scheda.
  Entrambi riportano sull'asse X **orari locali espliciti** (HH:mm, HH:mm:ss
  su intervalli brevi), con meno tacche sui display stretti. L'orario e'
  ricostruito dai secondi dall'avvio dell'ESP e dall'orologio del browser,
  quindi e' indicativo, non un timestamp certificato dal microcontrollore.
- **Configurazione**: impostazioni Wi-Fi, MQTT, mappatura topic, soglie
  energetiche/ambientali e IR, in gruppi espandibili; salva, riavvia,
  esportazione redatta e cancellazione password MQTT invariati.
- **Infrarossi**: conferma fisica, singoli test, ricezione/salvataggio RAW
  e apprendimento consumi.
- **Diagnostica**: eventi, topic MQTT, stato della rete e risorse.

La navigazione utilizza un hash locale (`#overview`, `#charts`,
`#settings`, `#infrared`, `#diagnostics`) ed e' utilizzabile con
tastiera e su smartphone. Gli ID dei 37 controlli originali sono protetti
da un test automatico: `node scripts/test_web_ui.mjs`.

**Installazione su dispositivo gia' configurato:** le modifiche riguardano
esclusivamente i file web in `data/`. Per applicarle serve aggiornare
**LittleFS** con `pio run -e nodemcuv2 -t uploadfs --upload-port /dev/ttyUSB0`.
**Importante:** questo comando sostituisce l'intero filesystem e cancella
`config.json`, le credenziali Wi-Fi/MQTT e i codici IR RAW persistenti.
Prima salvare l'esportazione redatta, annotare le password separatamente e
mettere al sicuro le catture IR, se presenti; dopo il caricamento reinserire
le impostazioni. Il normale upload del solo firmware non aggiorna i file web.
Non e' stato modificato lo schema di configurazione ne' il firmware in questa
revisione della sola interfaccia.

## Diagnostica seriale USB (versione 0.2.1)

La porta seriale del firmware utilizza **115200 baud**. Con la NodeMCU collegata via USB:

```sh
pio device monitor --port /dev/ttyUSB0 --baud 115200 --rts 0 --dtr 0 --filter time
```

- **A ogni avvio** il firmware stampa un banner `[BOOT]` con versione, motivo e dettaglio del reset, memoria flash, dimensione dello sketch e RAM libera. I messaggi `[INIT]`, `[FS]`, `[CONFIG]`, `[SENSOR]` e `[WIFI]` mostrano l'avanzamento dell'inizializzazione anche quando esiste gia' `/config.json`.
- Gli eventi registrati nella dashboard sono riportati anche sulla USB con prefisso `[EVENT +Ns]`: questo include le variazioni di modalita', gli invii IR, gli eventi MQTT e l'esito OTA.
- Ogni **30 secondi** appare un riepilogo `[STATUS]`, `[WIFI]`, `[MQTT]`, `[SENSOR]`, `[ENERGY]`, `[IR]`, con uptime, RAM libera, stato rete, IP/RSSI se connesso, temperatura/umidita' e misure energetiche valide. I campioni assenti o scaduti sono indicati come `n/d`. La potenza `batteria_raw` mantiene il segno originale ricevuto via MQTT.
- Le transizioni Wi-Fi e MQTT producono un messaggio immediato, controllato a intervalli di un secondo. Il riepilogo continua anche quando la configurazione non e' disponibile.
- **Non** vengono ripetute le credenziali nei riepiloghi. Solo il **primo avvio con password generata** stampa la password iniziale, come gia' previsto dalla procedura di configurazione: conservare il log seriale in modo riservato.

**Attenzione:** il bootloader ROM dell'ESP8266 trasmette brevemente a **74880 baud**; sono quindi normali alcuni caratteri incomprensibili *prima* del banner `[BOOT]` leggibile a 115200 baud. Se il banner ricompare continuamente, confrontare il campo `Reset` e verificare alimentazione, RST e collegamenti esterni.

Per aggiornare il firmware dalla USB dopo la prima installazione e' sufficiente `pio run -e nodemcuv2 -t upload --upload-port /dev/ttyUSB0`. **Non ripetere `uploadfs`**: sostituisce il filesystem e cancella credenziali, configurazioni e codici IR acquisiti. La diagnostica seriale non modifica le decisioni energetiche o la sicurezza delle trasmissioni IR.

## Controllo comfort igrometrico (v0.3.0)

La scheda **Configurazione → Ambiente** permette di attivare l'opzione
`energy.humidityAssist`, impostando `energy.humidityOn` (60% predefinito)
e `energy.humidityOff` (55%). Le soglie devono rispettare
`30 <= humidityOff <= 70` e `humidityOff + 3 <= humidityOn <= 85`.
L'opzione e' **inizialmente disabilitata** anche quando si aggiorna
una configurazione v2 gia' esistente.

In Automatico, con telemetria live, codici discreti verificati e riserva
energetica sufficiente, un'umidita' elevata puo' richiedere riscaldamento
solo sotto `tempOff-0,5 °C`. Non scavalca mai il limite `tempOff`.
Una richiesta termica (`T < tempOn`) prevale e conserva la normale
isteresi termica. Se il ciclo era stato avviato esclusivamente per UR,
l'arresto avviene dopo rientro sotto `humidityOff` e rispetto del tempo
minimo di funzionamento. Sensore UR assente o dati scaduti non provocano
nuovi avvii per umidita'; il controllo termico preesistente continua.

**Limite fisico importante:** riscaldare riduce l'umidita' *relativa*,
ma non sottrae vapore all'ambiente. Per correggere umidita' persistente
serve ventilazione o una modalita' DRY/deumidificatore dedicato, con
controlli IR specifici non implementati in questa versione.

Il grafico **Temperatura, umidita' e stato climatizzatore** separa
gli assi °C e % UR e visualizza una fascia ON/OFF/ignoto del comando
climatizzatore. Non e' una misura fisica indipendente. Lo storico tiene
fino a 1.440 campioni al minuto su LittleFS, coprendo le ultime 24 ore
anche dopo il riavvio. I campioni senza lettura producono intervalli vuoti.

**Aggiornamento dalla v0.2.1:** il nuovo grafico e i nuovi controlli web
richiedono anche il caricamento del nuovo LittleFS. Prima di `uploadfs`
annotare/esportare le impostazioni e conservare le credenziali e i
codici RAW IR: `uploadfs` cancella la configurazione del dispositivo.
Non usarlo per un aggiornamento esclusivamente del firmware.

## Logica energetica

```text
surplus_dopo_riserva = produzione_FV - carico_AC_totale - riserva_carica

Spento: surplus_dopo_riserva >= potenza_prevista_clima
Acceso: surplus_dopo_riserva >= 0  (il clima è già nel carico AC)

In entrambi i casi: carica_batteria_normalizzata >= riserva_carica
Importazione > 50 W: veto all'avvio / arresto dopo il filtro temporale
```

La potenza batteria non è sottratta nuovamente dal bilancio: costituisce una verifica indipendente della ricarica effettiva. L'export, quando associato, deve essere aggiornato, ma non viene sommato al surplus già derivato da FV e carichi: sarebbe un doppio conteggio. Questa stima è deliberatamente conservativa e non sfrutta energia FV non misurata per limitazione dell'inverter.

Esempio: FV 4000 W, carico 1000 W, riserva 500 W → 2500 W disponibili prima di avviare un carico da 1200 W. Dopo l'avvio, carico 2200 W → 1300 W di margine dopo la riserva. La ricarica reale deve restare sufficiente.

La scarica oltre soglia, la tensione sotto limite, la corrente di scarica eccessiva, la perdita di dati/sensore e la temperatura massima provocano OFF senza attendere il minimo di funzionamento. Un calo non critico attende sia la verifica temporale sia il minimo di funzionamento. SOC è informativo e non autorizza da solo l'accensione.

Valori iniziali: 19/21 °C, riserva 500 W, carico clima 1200 W, stabilità 10 min, verifica calo 5 min, anti-riavvio 10 min, funzionamento minimo 5 min. Scarica critica 100 W; protezioni V/A disattivate finché non impostate consapevolmente. L'isteresi è `tempOff - tempOn`.

## Documentazione e verifiche

- [Collegamenti e dimensionamento IR](docs/HARDWARE.md)
- [Configurazione, API e limiti delle risorse](docs/API.md)
- [Messa in servizio e prove sull'impianto](docs/COMMISSIONING.md)
- [Aggiornamento OTA e recupero USB](docs/OTA.md)
- [Architettura e limiti](docs/ARCHITECTURE.md)
- [Requisiti e corrispondenza implementazione](docs/REQUIREMENTS.md)
- [Valutazione estensione raffrescamento HEAT/COOL](docs/COOLING_DESIGN.md) (proposta, non attiva in 0.1.0)
- [Esito verifiche software](docs/VALIDATION.md)

```sh
sh scripts/test.sh              # C++17, controlli con Address/Undefined Sanitizer
pio run                        # entrambe le schede
pio run -t buildfs              # entrambe le immagini LittleFS
node --check data/app.js        # verifica sintassi dashboard
```

Nel sandbox Codex, LeakSanitizer non può operare sotto ptrace: usare `ASAN_OPTIONS=detect_leaks=0 sh scripts/test.sh`; AddressSanitizer e UndefinedBehaviorSanitizer restano attivi. CI GitHub esegue i test e produce firmware/LittleFS per entrambe le schede.

## Storico persistente senza usura flash

Il dispositivo mantiene solo il breve termine in RAM, con intervallo configurabile. Per archiviazione persistente usa un computer della LAN/VPN, con durata e frequenza configurabili:

```sh
python scripts/history_logger.py http://192.168.1.50 --interval 30 --hours 24 --output solar-history.csv
```

La password viene richiesta interattivamente. Non è salvata nel CSV. Non modificare la configurazione per ogni misura: il salvataggio flash è riservato alle operazioni esplicite dell'utente. L'esportazione configurazione esclude tutte le password (inclusa quella Wi-Fi) e deve essere completata manualmente con le credenziali su un nuovo dispositivo.

## Sicurezza di rete

HTTP Basic e MQTT in questa versione non sono cifrati. Usare una LAN fidata o una VPN terminata su router/gateway (ad esempio Tailscale sul gateway), con TLS/autenticazione aggiuntiva se necessario. Non installare Tailscale direttamente sull'ESP8266 e non fare port forwarding dell'OTA o della dashboard. Tutte le API richiedono autenticazione; le mutazioni richiedono inoltre un token CSRF generato a ogni avvio.

Credenziali conservate in chiaro nella flash, mai incluse negli export. L'accesso fisico può consentirne la lettura. I log dei topic sono solo dati ricevuti dal broker: usare un filtro ristretto a SolarAssistant per evitare di registrare messaggi sensibili di altri dispositivi. La conferma dei codici IR richiede verifica fisica; la stima dei consumi non vale come conferma.

## Contributi e licenza

Contributi tramite issue e pull request. Per nuovi climatizzatori includere modello esatto, telecomando, protocollo, natura toggle/discreta e catture riproducibili senza credenziali. Il codice fino al commit `53074feb8f03d31d0d80d9e33179fa751a157797` resta disponibile sotto MIT (vedere `LICENSE-MIT-LEGACY`). Questa proposta riserva le nuove contribuzioni originali successive, quando espressamente concesse sotto tali termini dai rispettivi titolari, a uso personale e didattico non commerciale; gli altri usi richiedono un accordo scritto. Vedere `LICENSE` per ambito, eccezioni e condizioni. Le librerie dipendenti mantengono le rispettive licenze (fra cui LGPL di IRremoteESP8266). Prima di distribuire binari, rispettare anche gli obblighi delle librerie collegate.
