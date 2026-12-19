# Protocollo diagnostico Td5 – riferimento di progetto

> ⚠️ Usare l'interfaccia solo a veicolo fermo, con quadro acceso.

Raccolta delle informazioni necessarie al firmware, ricavate da progetti open source
(vedi "Fonti"). Ogni valore va confermato sul nostro Defender: dove una fonte dice
"non verificato" lo riportiamo come tale.

## Livello fisico
- Linea K centralina motore: presa OBD pin 7. Centralina allarme: pin 8.
- 10400 baud, 8N1, half-duplex: ogni byte trasmesso torna indietro come eco e va scartato.
- Transceiver L9637D, pull-up 510 Ω dalla linea K al +12 V.
- Riferimento funzionante con ESP32: L9637D con VCC a 3,3 V, TX dell'ESP32 tramite 1 kΩ,
  RX diretto (progetto Simon Rafferty, MIT). Da confermare comunque sul datasheet ST.

## Sequenza di avvio (centralina motore)
| Passo | Richiesta | Risposta attesa |
|---|---|---|
| Linea a riposo alta ≥ 300 ms, poi 25 ms bassa + 25 ms alta (fast init) | – | – |
| StartCommunication | `81 13 F7 81 0C` | `03 C1 57 8F AA` |
| Sessione diagnostica | `02 10 A0 B2` | `02 50 A0 F2` |
| Richiesta seed | `02 27 01 2A` | `04 67 01 SH SL CS` |
| Invio key | `04 27 02 KH KL CS` | `02 67 02 6B` |

- Checksum: somma di tutti i byte precedenti, modulo 256.
- Formato dopo l'avvio: `[lunghezza] [servizio] [dati…] [checksum]`.
- Seed-key: algoritmo di pajacobson/td5keygen (licenza BSD 2-Clause, da citare nel firmware).

## Mantenimento della sessione
- Tester Present `01 3E 3F` → `01 7E 7F`, almeno ogni 1,5 s, altrimenti la centralina chiude la sessione.
- Pausa tra le richieste ≥ 25 ms (consigliati 100 ms). Timeout risposta 500 ms.

## Dati live (servizio 0x21, risposta 0x61), tutti big-endian
| PID | Contenuto | Decodifica |
|---|---|---|
| 0x09 | Giri motore | uint16 = rpm |
| 0x0D | Velocità | uint8 = km/h |
| 0x10 | Tensione batteria (+ riferimento) | uint16 / 1000 = V |
| 0x1A | Temperatura acqua, pressione collettore | acqua: (raw − 2732) / 10 °C; MAP: raw / 100 kPa |
| 0x1B | Pedale acceleratore (tracce 1-4, alimentazione 5 V) | raw / 1000 = V |
| 0x1C | Temperatura aria aspirata, temperatura gasolio | parzialmente decodificato, da verificare |
| 0x1E | Interruttori (freno, frizione, cruise, A/C, ridotte) | bit, attivi bassi |
| 0x23 | Pressione ambiente | raw / 100 kPa |
| 0x37 / 0x38 | Posizione EGR / wastegate | raw / 100 % |
| 0x40 | Bilanciamento 5 iniettori | 5 × int16 con segno |

Quantità di gasolio iniettata: PID non ancora individuato nelle fonti, da ricercare.

## Errori
- Lettura: `02 21 3B` → bitfield di 35 byte; ogni bit corrisponde a un codice "gruppo-numero"
  (es. 2-4 "battery volts"), con descrizioni nel progetto Ekaitza_Itzali.
- Cancellazione: richiesta di routine `31 DD` (riportata da Ekaitza_Itzali). Sarà disponibile
  solo con doppia conferma esplicita dell'utente.

## Comandi vietati nel nostro firmware
Test attuatori (servizio 0x30), apprendimento/scrittura impostazioni, codifica iniettori,
riprogrammazione: bloccati nel codice, nessun comando li espone.

## Centralina allarme (pin 8)
Protocollo poco documentato nelle fonti trovate: da studiare a parte.

## Fonti
- Simon Rafferty, Land-Rover-Td5-Arduino-Diagnostics (MIT) – `TD5_PROTOCOL_REFERENCE.md`
- pajacobson/td5keygen (BSD 2-Clause) – algoritmo seed-key
- EA2EGA/Ekaitza_Itzali – lettura/cancellazione errori, elenco codici (nessuna licenza dichiarata: usato solo come riferimento, nessun codice copiato)
- BennehBoy/LRDuinoTD5 – gestione comunicazione su L9637D
