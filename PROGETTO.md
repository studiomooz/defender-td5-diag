# PROGETTO – Defender Td5 Diag

> ⚠️ **Usare l'interfaccia solo a veicolo fermo, con quadro acceso. Mai durante la guida.**

File di progetto con tutte le informazioni aggiornate. Va aggiornato (con un commit) a ogni decisione o modifica.

Ultimo aggiornamento: 2026-12-19 (lista AliExpress, ESP32 classico, modulo LINTTL3)

---

## 1. Obiettivo

Interfaccia di diagnostica per il **Land Rover Defender 90 Td5 (2004)**:
- legge i dati live e gli errori della centralina motore;
- in seguito anche lo stato della centralina allarme;
- si usa da **iPhone**: web app su GitHub Pages, aperta nel browser **Bluefy** (Bluetooth). In alternativa c'è il Wi-Fi da Safari.

Tutto lo sviluppo e le istruzioni sono pensati per **Mac**. L'utente non salda e non crimpa: solo collegamenti a innesto, morsetti a vite e Wago a leva.

## 2. Riferimento

Articolo di partenza: [DIY ESP32 CAN Bus OBD-II Scanner with BLE & Android App](https://how2electronics.com/diy-esp32-can-bus-obd-ii-scanner-with-ble-android-app/) (how2electronics, video YouTube con lo stesso titolo).
- Loro usano un ESP32-S3 + CAN su una BMW X1 2019. Hardware: ESP32-S3-WROOM, CP2104 con auto-programmazione (2× MMBT2222A), buck TPS542021 a 3,3 V, Schottky SS3H10, fusibile 1 A, CAN SN65HVD233 + NUP2105.
- Firmware V5.1: BLE Nordic UART Service, comandi testuali (HELLO, INFO, STATUS, START, STOP, DTC…), risposte a righe CSV, solo lettura.
- Scaricati e conservati per riferimento: schema, Gerber, BOM, file di piazzamento (scheda EasyEDA Pro, 2 strati, 50,9 × 32,3 mm).

**Differenza fondamentale:** il Td5 **non ha il CAN**. Usa la **linea K** con protocollo Land Rover (KWP2000 / ISO 14230, fast init a 10400 baud, sblocco seed-key). Le richieste OBD standard non funzionano. Dettagli in [`docs/protocollo-td5.md`](docs/protocollo-td5.md).

## 3. Presa diagnosi del Defender Td5

J1962 a 16 pin, vicino alla leva delle ridotte, sotto il cubby box.

| Pin | Funzione |
|---|---|
| 4, 5 | Massa |
| 7 | Linea K centralina motore (Td5 ECU) |
| 8 | Linea K centralina allarme |
| 16 | +12 V batteria, **sempre presente anche a quadro spento** |

## 4. Fasi

| Fase | Stato |
|---|---|
| 0. Ricerca protocollo Td5 e repo | ✅ fatta (`docs/protocollo-td5.md`) |
| 1. **Versione a moduli** (senza saldature), solo centralina motore | 🔄 in corso: componenti scelti dall'utente su AliExpress, schema v2 pronto, in attesa dell'acquisto |
| 2. Firmware (moduli + futura scheda) | da fare |
| 3. Web app iPhone (Bluefy) | da fare |
| 4. Box stampato in 3D per i moduli | dopo l'arrivo dei moduli (servono le misure reali) |
| 5. Centralina allarme (pin 8), secondo modulo linea K | eventualmente dopo |
| 6. Scheda PCB su misura assemblata in fabbrica | **rimandata**: solo se la versione a moduli piace |

## 5. Hardware – versione a moduli

### Lista della spesa (scelta dall'utente su AliExpress, 2026-12-19)

| # | Componente | Link | Note |
|---|---|---|---|
| 1 | ESP32-DevKitC (ESP32 classico) USB-C + kit di espansione | [AliExpress 1005012262800360](https://it.aliexpress.com/item/1005012262800360.html) | ESP32 classico invece dell'S3: va bene (Bluetooth LE e Wi-Fi ci sono) |
| 2 | Modulo LIN/K-line Eletechsup **LINTTL3**, morsetti a vite, VIN 12 V | [AliExpress 1005006353798088](https://it.aliexpress.com/item/1005006353798088.html) | Chip TJA1021 (o il compatibile SIT1021T) |
| 3 | Riduttore 12 V → 5 V 3 A con uscita USB-C | [AliExpress 1005007820939213](https://it.aliexpress.com/item/1005007820939213.html) | Alimenta l'ESP32 dalla sua presa USB-C |
| 4 | Cavo OBD2 maschio, fili liberi, 30 cm | [AliExpress 1005013695658170](https://it.aliexpress.com/item/1005013695658170.html) | Colori dei fili da verificare |
| 5 | Connettori a leva | [AliExpress 1005004838747840](https://it.aliexpress.com/item/1005004838747840.html) | Servono 2 da 5 poli |
| 6 | Cavetti Dupont | [AliExpress 1005001621766415](https://it.aliexpress.com/item/1005001621766415.html) | Servono anche maschio-femmina, per i morsetti a vite del modulo |
| 7 | Portafusibile volante + fusibile 1 A | – | |
| Da aggiungere | Cavo corto USB-C ↔ USB-C | – | Dal riduttore all'ESP32, se il riduttore non lo ha già |
| Consigliato | Diodo TVS 1.5KE20CA (bidirezionale) | – | Protezione dai picchi, si infila nelle leve |
| Consigliato | Tester (multimetro) economico | – | Per i colori dei fili OBD e per le misure prima del primo collegamento |
| Solo se serve | Resistenza 1 kΩ | – | Tra LIN e +12 V, se il modulo non ha il ponticello "master" |

Le pagine AliExpress non sono leggibili dal server cloud: AliExpress lo rimanda al login. Le verifiche sotto vengono dalle schede tecniche dei chip e dai manuali del modulo trovati in rete.

### Verifica (a): il chip LIN regge il fast init del Td5?
- Il fast init tiene la linea K bassa per 25 ms (±1 ms).
- I transceiver LIN spengono il trasmettitore se TX resta basso troppo a lungo (timeout "TXD dominant").
- **TJA1021** (NXP): timeout di 27 ms minimo, 55 ms tipico, 90 ms massimo.
- **SIT1021**: 27 / 52 / 90 ms.
- Quindi **25 ms < 27 ms minimo: il fast init passa**, con poco margine. Il firmware terrà l'impulso a 25 ms esatti; l'ESP32 ha una temporizzazione precisa.
- Un utente del forum Macchina conferma che il TJA1021 funziona col fast init ISO 14230, ma non con lo slow init a 5 baud, che al Td5 non serve.
- ⚠️ **Il vecchio TJA1020 ha un timeout più corto** (NXP lo dice nella nota AH1103) e potrebbe non andare. Alcune inserzioni scrivono "TJA1020" nel titolo, ma le specifiche dicono TJA1021. **All'arrivo va letta la sigla sul chip**: serve 1021.

### Verifica (b): colori dei fili del cavo OBD
- Non verificabili dalla pagina. Ogni venditore usa colori diversi.
- Procedura: tester in modalità continuità (bip), un puntale nel foro del pin della spina e l'altro sul filo, per i pin 16, 4 e 7.
- In alternativa basta la tabella colori del venditore (screenshot), confermata col tester.

### Collegamenti

Schema: [`docs/img/collegamenti-moduli.jpg`](docs/img/collegamenti-moduli.jpg) (versione 2, da confermare con i moduli in mano).

| Da | A |
|---|---|
| OBD pin 16 (+12 V) | portafusibile 1 A → leva A |
| OBD pin 4 (massa) | leva B |
| OBD pin 7 (linea K) | modulo LINTTL3, morsetto LIN |
| Leva A (+12 V) | riduttore IN+, modulo VIN, (TVS) |
| Leva B (massa) | riduttore IN−, modulo GND, (TVS) |
| Riduttore USB-C | ESP32 USB-C (cavo USB-C ↔ USB-C) |
| ESP32 3V3 | modulo SLP (modulo sempre attivo) |
| ESP32 GND | modulo GND (lato logica) |
| ESP32 GPIO17 (TX2) | modulo RX (ingresso del modulo) |
| ESP32 GPIO16 (RX2) | modulo TX (uscita del modulo) |
| Modulo INH | non collegato |

Il verso TX/RX va confermato dalla serigrafia del modulo. Secondo il manuale, il TX del modulo va all'RX del microcontrollore.

### Controlli da fare all'arrivo, prima di collegare l'ESP32
1. Sigla del chip sul modulo: TJA1021 o SIT1021 (non TJA1020).
2. **Tensione sul pin TX del modulo**, alimentato a 12 V e con SLP a 3,3 V: deve essere **≤ 3,3 V**. L'ESP32 non tollera 5 V. Se è 5 V, ci fermiamo e troviamo una soluzione.
3. Se c'è un ponticello "master", per la linea K va messo su master. Se non c'è, si aggiunge la resistenza da 1 kΩ tra LIN e +12 V.
4. Colori dei fili del cavo OBD (tester).
5. Pin dell'ESP32 già saldati e compatibili con la scheda di espansione.

### Protezioni senza saldare
- Fusibile 1 A sul +12 V, subito dopo la spina OBD.
- TVS 1.5KE20CA tra +12 V e massa (consigliato: assorbe i picchi del Defender).
- Il chip TJA1021 regge sulla linea LIN fino a ±40 V. Il riduttore va verificato sull'ingresso massimo dichiarato.
- **Staccare la spina OBD quando non si usa**: il pin 16 ha sempre 12 V.
- Per programmare: USB-C dal Mac all'ESP32, con la spina OBD staccata dall'auto.

## 6. Hardware – futura scheda PCB (rimandata)

Da riprendere solo se la versione a moduli funziona e piace:
- lo schema dell'articolo senza la parte CAN;
- 2× L9637D (pin 7 e pin 8);
- TVS sui 12 V e lettura della tensione di batteria;
- presa J1962 femmina montata in fabbrica;
- Gerber, BOM e CPL per JLCPCB/AIVON.

L'ordine e i pagamenti li fa l'utente.

## 7. Firmware (Arduino / ESP32-S3)

- Scheda di questa fase: **ESP32 classico** (UART2: GPIO17 TX, GPIO16 RX). La futura scheda PCB userà l'ESP32-S3: cambia solo il file di configurazione.
- Struttura come l'articolo: BLE Nordic UART Service, nome **"TD5 Diagnostic"**, comandi testuali e risposte a righe di testo.
- Linea K: fast init, StartCommunication, sessione diagnostica, seed-key, keep-alive ogni ≤ 1,5 s, eco scartato.
- Dati live: giri, temperature (acqua, gasolio, aria), pressione turbo/collettore, tensione batteria, acceleratore, bilanciamento dei 5 iniettori. Il PID del gasolio iniettato è ancora da trovare.
- Errori motore: lettura. Cancellazione solo con doppia conferma esplicita, e solo se sicura.
- **Vietato**: rimappature, codifica iniettori, test attuatori, qualsiasi scrittura in centralina.
- Wi-Fi alternativo: access point + stessa interfaccia da Safari.
- **Un solo firmware per moduli e PCB**: i pin e le funzioni dipendono da un file di configurazione della scheda (`BOARD_MODULI` / `BOARD_PCB`).
- Sulla versione a moduli non c'è un partitore per la batteria: la tensione si legge dalla centralina (PID 0x10).
- Istruzioni passo passo per caricare il firmware dal Mac via USB-C.

## 8. Web app per iPhone

- Web app installabile sulla schermata Home, pubblicata su GitHub Pages (HTTPS).
- Collegamento Bluetooth da Bluefy (Safari non supporta Web Bluetooth).
- Schermate: cruscotto live, iniettori, errori, allarme, stato della connessione.
- Grafica pulita e leggibile in auto, anche al sole.

## 9. Box stampato in 3D

- Stampante Bambu Lab A1, PETG, progetto in OpenSCAD con parametri.
- Fissaggio nel cubby box **col velcro** (fondo piatto).
- Passaggio per il cavo OBD e accesso all'USB dell'ESP32.
- Da disegnare **solo dopo** l'arrivo dei moduli definitivi (servono le misure reali).
- Consegna: STL + anteprima JPG di ogni pezzo, in un'unica cartella zippata.

## 10. Regole

- Repo indipendente `studiomooz/defender-td5-diag`, nessun altro progetto toccato, niente Firebase.
- Tutte le operazioni su GitHub le fa Claude.
- Nessuna modifica non richiesta (misure, posizioni, scritte): prima si chiede.
- Claude non ordina e non attiva nulla a pagamento.
- Ricordare sempre: uso solo da fermo, con quadro acceso.

## 11. Decisioni

| Data | Decisione |
|---|---|
| 2026-12-19 | Nome Bluetooth: "TD5 Diagnostic" |
| 2026-12-19 | Fissaggio del box col velcro |
| 2026-12-19 | Interfaccia collegata solo quando si usa (non fissa): niente pulsante di risveglio; deep sleep solo come protezione |
| 2026-12-19 | Prima la versione a moduli; PCB su misura rimandato |
| 2026-12-19 | Solo centralina motore (pin 7) per ora |
| 2026-12-19 | ~~Modulo MikroE ISO 9141 Click~~ sostituito: l'utente sceglie i componenti su AliExpress |
| 2026-12-19 | ESP32 classico DevKitC invece dell'S3 per la versione a moduli |
| 2026-12-19 | Linea K con modulo LIN Eletechsup LINTTL3 (TJA1021): il fast init da 25 ms è compatibile (timeout minimo 27 ms) |
| 2026-12-19 | ESP32 alimentato dal riduttore tramite USB-C |

### Aperte (da decidere con l'utente)
- Aggiungere il TVS 1.5KE20CA e un tester? (consigliati)
- Cavo USB-C ↔ USB-C per alimentare l'ESP32 dal riduttore.

## 12. Cose ancora da fare
- [ ] Acquisto dei moduli (utente)
- [ ] Firmware v1: test seriale della linea K (avvio, seed-key, giri, temperatura acqua)
- [ ] Guida per caricare il firmware dal Mac
- [ ] Firmware completo BLE + Wi-Fi
- [ ] Web app per iPhone
- [ ] Trovare il PID della quantità di gasolio iniettata
- [ ] Box 3D (dopo l'arrivo dei moduli)
- [ ] Centralina allarme (pin 8)

## 13. Fonti tecniche
Vedi [`docs/protocollo-td5.md`](docs/protocollo-td5.md): Simon Rafferty (MIT), pajacobson/td5keygen (BSD-2), EA2EGA/Ekaitza_Itzali, BennehBoy/LRDuinoTD5. Datasheet ST L9637.
