# Scheda Td5 – file per la fabbrica

> ⚠️ Usare la diagnosi **solo a veicolo fermo, con quadro acceso**. Staccare la chiavetta quando non si usa (il pin 16 ha i 12 V sempre presenti).

Progetto originale: **Simon Rafferty**, [Td5-Diagnostic-App](https://github.com/SimonRafferty/Td5-Diagnostic-App), licenza MIT (vedi `LICENSE-Simon-Rafferty-MIT.txt`). Usato **senza modifiche al circuito**. Abbiamo solo preparato i file nel formato di JLCPCB e assegnato il codice mancante di R3.

![Anteprima](anteprime/scheda-td5-anteprima.jpg)

## Cartelle

| Cartella | Contenuto |
|---|---|
| `produzione/Gerber_Td5_OBD2.zip` | Circuito stampato (da caricare così com'è, **senza scompattarlo**) |
| `produzione/BOM_JLCPCB.csv` | Distinta dei componenti che monta la fabbrica |
| `produzione/CPL_JLCPCB.csv` | Posizioni dei componenti sulla scheda |
| `anteprime/` | Anteprima con i pezzi da saldare evidenziati |
| `guscio-3d/` | Guscio da stampare (2 metà, STEP: Bambu Studio li apre direttamente) |
| `fonte-originale/` | Schema PDF, BOM e piazzamento originali di Rafferty |

## Chi monta cosa

- **La fabbrica (JLCPCB)** monta i 15 componenti piccoli: resistenze, condensatori, diodi, chip L9637D (linea K) e TLV3691.
- **Tu saldi** tre pezzi grandi, che compri a parte:

| Pezzo | Cosa cercare | Note |
|---|---|---|
| U4 – modulo Wi-Fi/Bluetooth | **Seeed Studio XIAO ESP32S3** | Proprio **ESP32S3**: non "C3", non "Sense". Attacca l'antennina inclusa. |
| J1 – presa OBD | **Connettore OBD2 maschio 16 pin da circuito stampato, a 90°, con guscio** | È il modello indicato da Rafferty: [AliExpress 1005006438089634](https://www.aliexpress.com/item/1005006438089634.html). Mandami la foto prima di comprarlo. |
| U2 – regolatore 5 V | **K7805-500R3** (o un regolatore compatibile a 3 piedini tipo R-78E5.0-0.5) | Ordine dei piedini: +Vin, GND, +Vout. |

Per saldare servono: saldatore a temperatura regolabile, stagno da 0,8 mm, flussante e treccia dissaldante.

## Come ordinare su JLCPCB (dal Mac, con Safari o Chrome)

L'ordine e il pagamento li fai tu. Prima di pagare, mandami gli screenshot.

1. Scarica i file della cartella `produzione/` sul Mac.
2. Vai su **jlcpcb.com**, accedi (o crea l'account) e premi **Order now**.
3. Premi **Add gerber file** e scegli `Gerber_Td5_OBD2.zip`.
4. Lascia le impostazioni proposte (2 strati, spessore 1,6 mm, quantità **5**; il colore è a tua scelta), **tranne una**: in *Surface Finish* scegli **LeadFree HASL**. Con la finitura proposta (OSP) il montaggio *Economic* non si può selezionare (verificato da Claude il 2026-12-19).
5. Più in basso attiva **PCB Assembly**:
   - tipo **Economic**;
   - lato **Top**;
   - quantità da montare: **2** (oppure 5);
   - premi **Next**.
6. Carica **BOM** = `BOM_JLCPCB.csv` e **CPL** = `CPL_JLCPCB.csv`, poi **Process BOM & CPL**.
7. Nella lista dei componenti devono risultare **15 componenti trovati**. J1, U2 e U4 non ci sono di proposito: li saldi tu.
8. Nella pagina dell'anteprima, **mandami uno screenshot**. Controllo che i chip e i diodi siano girati nel verso giusto.
9. Metti nel carrello e guarda il totale. Spedizione e IVA si vedono prima del pagamento.

## Cosa costa davvero

Verificato da Claude sul sito il 2026-12-19, senza account: il Gerber viene riconosciuto (2 strati, 37,72 × 28,19 mm) e 5 circuiti con LeadFree HASL costano **3,20 $** prima del montaggio. Il costo del montaggio compare solo dopo aver fatto l'accesso e caricato BOM e CPL.


Il "circuito da 1-2 $" è solo il circuito nudo. Si aggiungono:
- il montaggio dei componenti;
- i componenti stessi;
- eventuali costi per i componenti "extended";
- la spedizione in Italia.

Il preventivo esatto lo dà il sito al punto 9.
