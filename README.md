# Palla Folle

Gioco di equilibrio in prospettiva isometrica: guida una palla giù per percorsi di cubi sospesi nel vuoto e portala al traguardo a scacchi prima che scada il tempo.

**Gioca:** https://mikeflower.github.io/PallaFolle/

## Come si gioca

- **Telefono:** inclina il telefono. La posizione in cui lo tieni quando parte il livello vale come "piano". Il cerchietto in basso mostra quanto stai inclinando. Se la palla è difficile da controllare, nel menu o in pausa scegli **Sensibilità: Bassa**; se è troppo lenta, **Alta**. Se il sensore non è disponibile, nel menu scegli **Dito** e trascina il dito sullo schermo.
- **Computer:** frecce o W A S D, oppure trascina con il mouse. Esc mette in pausa.

Su iPhone il browser chiede il permesso di usare i sensori di movimento al primo tocco su **Gioca**: rispondi "Consenti".

## Elementi del percorso

| Elemento | Effetto |
|---|---|
| Bandierina | Checkpoint: se cadi riparti da qui |
| Cristallo | +5 secondi |
| Frecce | Discesa: la palla accelera |
| Ghiaccio | Si scivola e si controlla poco la palla |
| Riccio | Ti spinge via |
| Salto oltre 2,5 cubi | La palla si rompe |

Ci sono 5 livelli: Primi passi, La scalinata, Ghiaccio sottile, I ricci, La spirale. Il punteggio di ogni livello è il tempo che ti avanza. Record e livelli sbloccati restano salvati nel browser.

## Tecnica

Un solo file `index.html`, senza dipendenze: disegno su canvas 2D, fisica a passo fisso, audio sintetizzato con Web Audio. Il giroscopio usa `DeviceOrientationEvent`, che i browser concedono solo su HTTPS: per questo il gioco va aperto dall'indirizzo di GitHub Pages e non come file locale.
