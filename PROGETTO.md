# PROGETTO – Defender Td5 Diag

> ⚠️ **Usare l'interfaccia solo a veicolo fermo, con quadro acceso. Mai durante la guida.**

File di progetto con tutte le informazioni aggiornate. Va aggiornato (con un commit) a ogni decisione o modifica.

Ultimo aggiornamento: 2026-12-19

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
| 1. **Versione a moduli** (senza saldature), solo centralina motore | 🔄 in corso: lista della spesa e schema dei collegamenti pronti, in attesa dell'acquisto |
| 2. Firmware (moduli + futura scheda) | da fare |
| 3. Web app iPhone (Bluefy) | da fare |
| 4. Box stampato in 3D per i moduli | dopo l'arrivo dei moduli (servono le misure reali) |
| 5. Centralina allarme (pin 8), secondo modulo linea K | eventualmente dopo |
| 6. Scheda PCB su misura assemblata in fabbrica | **rimandata**: solo se la versione a moduli piace |

## 5. Hardware – versione a moduli

### Lista della spesa (proposta, da confermare)

I prezzi sono **stime**: Amazon blocca la lettura automatica delle pagine, quindi vanno verificati al momento dell'acquisto. Gli acquisti li fa l'utente.

| # | Componente | Prodotto proposto | Dove | Stima |
|---|---|---|---|---|
| 1 | ESP32-S3 con pin già saldati + base a morsetti a vite | Lonely Binary, 3× ESP32-S3 N16R8 + basi (una a morsetti a vite). Pin maschi già saldati secondo le descrizioni | [Amazon B0FL149DGM](https://www.amazon.it/dp/B0FL149DGM) | ~30 € |
| 2 | Modulo linea K L9637 con pin già saldati | MikroE **ISO 9141 Click** (MIKROE-4331), ponticello VCC su 3V3. MikroE dichiara di spedire le Click con i pin già saldati | [DigiKey Italia](https://www.digikey.it/it/products/detail/mikroelektronika/MIKROE-4331/13404499) · [pagina MikroE](https://www.mikroe.com/iso-9141-click) | ~8 € + spedizione |
| 3 | Riduttore 12 V → 5 V con fili (nei Wago) | Be In Your Mind, 12 V → 5 V 3 A | [Amazon B085NQDF61](https://www.amazon.it/dp/B085NQDF61) | ~8 € |
| 4 | Cavo OBD maschio con fili liberi | Futheda 30 cm (in alternativa XMSJSIY 1 m, con tabella colori) | [Amazon B07WSMBSL3](https://www.amazon.it/dp/B07WSMBSL3) · [Amazon B0CSSX6LYM](https://www.amazon.it/dp/B0CSSX6LYM) | ~10 € |
| 5 | Wago a leva (2-3 da 5 poli) | Set Wago 221-412/413/415 | [Amazon B0C37CHMJJ](https://www.amazon.it/dp/B0C37CHMJJ) | ~15 € |
| 6 | Portafusibile in linea + fusibile 1 A | Portafusibile a lama con cavo 30 cm, fusibile 1 A | [Amazon B0D2WPRGYT](https://www.amazon.it/dp/B0D2WPRGYT) | ~6 € |
| 7 | Diodo TVS (protezione picchi) | 1.5KE20CA, bidirezionale: non ha un verso | [ricerca Amazon](https://www.amazon.it/s?k=1.5KE20CA) | ~6 € |
| 8 | Cavetti Dupont femmina-femmina 20 cm | Keple 40 pz | [Amazon B0D83T4841](https://www.amazon.it/dp/B0D83T4841) | ~6 € |
| 9 | Tester (multimetro) economico | Serve per verificare i colori dei fili del cavo OBD | qualsiasi | ~12 € |
| (10) | Resistenza 510 Ω | Solo se il modulo L9637 non la ha già | assortimento resistenze | ~6 € |

**Totale stimato: circa 95-110 €**, più alto dei 20-25 € previsti (vedi §11, decisioni aperte).

### Collegamenti

Schema: [`docs/img/collegamenti-moduli.jpg`](docs/img/collegamenti-moduli.jpg) (versione 1, provvisoria).

| Da | A |
|---|---|
| OBD pin 16 (+12 V) | portafusibile 1 A → Wago A |
| OBD pin 4 (massa) | Wago B |
| OBD pin 7 (linea K) | modulo L9637, morsetto K |
| Wago A (+12 V) | riduttore IN+, modulo L9637 VS, TVS |
| Wago B (massa) | riduttore IN−, modulo L9637 GND, TVS |
| Riduttore OUT+ (5 V) / OUT− | ESP32 5V / GND |
| ESP32 3V3 / GND | modulo L9637 3.3V / GND |
| ESP32 GPIO17 (TX) | modulo L9637 TX |
| ESP32 GPIO18 (RX) | modulo L9637 RX |
| Resistenza 510 Ω (se serve) | tra K e +12 V (Wago A) |

### Protezioni senza saldare
- Fusibile 1 A sul +12 V, subito dopo la spina OBD.
- TVS 1.5KE20CA tra +12 V e massa: assorbe i picchi.
- Riduttore con protezioni proprie: verificare dalla scheda prodotto l'ingresso massimo, che deve essere sopra i ~28 V di intervento del TVS.
- L'L9637 ha la linea K già protetta da sovratensioni e inversione di polarità.
- **Staccare la spina OBD quando non si usa**: il pin 16 ha sempre 12 V. Collegare l'USB al Mac solo con la spina OBD staccata dall'auto.

### Punti da verificare all'arrivo dei moduli
- Pin del modulo ISO 9141 Click effettivamente saldati; presenza di un morsetto VS e della resistenza da 510 Ω.
- Colori dei fili del cavo OBD (col tester).
- Passo della base a morsetti compatibile con l'ESP32 del kit (dovrebbe esserlo: stesso kit).

## 6. Hardware – futura scheda PCB (rimandata)

Da riprendere solo se la versione a moduli funziona e piace:
- lo schema dell'articolo senza la parte CAN;
- 2× L9637D (pin 7 e pin 8);
- TVS sui 12 V e lettura della tensione di batteria;
- presa J1962 femmina montata in fabbrica;
- Gerber, BOM e CPL per JLCPCB/AIVON.

L'ordine e i pagamenti li fa l'utente.

## 7. Firmware (Arduino / ESP32-S3)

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
| 2026-12-19 | Modulo linea K proposto: MikroE ISO 9141 Click. Sui moduli L9637D generici non si può verificare che i pin siano saldati |
| 2026-12-19 | L9637 alimentato a 3,3 V: ammesso dal datasheet (VCC 3-7 V) e usato con successo su un Td5 da un progetto open source |

### Aperte (da decidere con l'utente)
- **Budget**: la versione a moduli verificata costa circa 95-110 €, non 20-25 €. Per risparmiare si possono comprare su AliExpress i pezzi semplici (ESP32, cavetti, Wago), accettando tempi lunghi e pezzi non verificabili da qui.
- Conferma dei prodotti della lista prima dell'acquisto.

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
