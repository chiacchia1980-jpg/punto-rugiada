# Punto di rugiada

App web per calcolare il punto di rugiada a partire da temperatura e umidità relativa (formula di Magnus, coefficienti di Alduchov ed Eskridge).

**Apri l'app:** https://chiacchia1980-jpg.github.io/punto-rugiada/

## Installarla su Android

1. Apri il link qui sopra con Chrome sul telefono.
2. Tocca **Installa** nella pagina, oppure apri il menu ⋮ e scegli **Installa app** (o **Aggiungi a schermata Home**).

Una volta installata si apre a schermo intero, funziona anche senza connessione e ricorda gli ultimi valori inseriti.

## Cosa calcola

- Punto di rugiada in °C o °F
- Sensazione di comfort e rischio di condensa (o brina sotto zero)
- Scarto tra temperatura e rugiada, pressione di vapore e di saturazione, umidità assoluta
- Punto di rugiada alla stessa temperatura per umidità dal 30% al 100%

Tutti i calcoli avvengono sul dispositivo: nessun dato viene inviato.

## File

- `index.html`: l'app
- `manifest.webmanifest`: nome, colori e icone per l'installazione
- `sw.js`: service worker per il funzionamento offline
- `icons/`: icone dell'app
