# BlackMix

Mix e master automatici per Mac di canzoni registrate in multitraccia.
In Logic esporti tutte le tracce (File › Esporta › Tutte le tracce come file audio) e apri la cartella:
BlackMix riconosce strumenti, voci, voci da film ed effetti sonori, tempo, tonalità, strofe e ritornelli e **genere**, e crea più
**versioni finali** da ascoltare a confronto, ognuna pronta per lo **streaming** e per il **CD**.

## Scarica

Dalla pagina [Releases](https://github.com/SculptWorksLTD/BlackMix/releases/latest):

- `BlackMix-x.y.z-arm64.pkg` — Mac con Apple Silicon (M1, M2, M3…), macOS 12.3 o successivo
- `BlackMix-x.y.z-x86_64.pkg` — Mac con processore Intel, da macOS 10.15 Catalina

Apri il pacchetto e segui l'Installer: BlackMix finisce in Applicazioni.
La prima volta macOS potrebbe bloccarlo: Impostazioni di Sistema › Privacy e
sicurezza › «Apri comunque» (su Catalina: clic destro sul pacchetto › Apri).

Gli aggiornamenti arrivano direttamente dall'app. Il manuale d'uso è dentro
l'app (pulsante «Manuale»).

## Cosa fa

- Controlla come hai esportato le tracce da Logic e ti dice cosa correggere.
- Riconosce il genere (dagli strumenti e dal suono) e propone i più probabili; puoi crearne di tuoi da una cartella di brani.
- Voce cavalcata parola per parola, sidechain cassa/basso, compressione parallela della batteria, EQ dinamica, risonanze, riverberi e delay a tempo, ritornelli più aperti.
- Brano di riferimento: porta il mix verso il suono di un pezzo che ti piace.
- 3 o 6 versioni per canzone, anteprime sul ritornello, confronto allo stesso volume, ★ per la preferita: BlackMix impara i tuoi gusti.
- Master streaming (24 bit, ≤ −1 dBTP, prova di codifica AAC) e CD (16 bit 44,1 kHz con dither, CUE con ISRC), immagine di un album intero.
- Semaforo di controllo su picchi, loudness, dinamica, fase/mono, bassi, asprezza.

Il riconoscimento di genere e strumenti usa il modello PANNs MobileNetV2 di Kong et al.
(«PANNs: Large-Scale Pretrained Audio Neural Networks for Audio Pattern Recognition», 2020),
pesi con licenza CC BY 4.0, eseguito sul Mac.

---
© 2026 Enrico Migliorati - SculptWorks. Tutti i diritti riservati. Vedi [LICENSE](LICENSE).
