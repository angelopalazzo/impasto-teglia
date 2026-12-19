# Impasto per la teglia

Calcolatore dell'impasto per pizza e focaccia. Inserisci lati o diametro della teglia, scegli il tipo di risultato e ottieni i grammi di impasto.

## Funzioni

- **Calcola**: teglia rettangolare o quadrata (lati interni) oppure tonda (diametro). Il risultato mostra grammi, formula, superficie e g/cm² equivalenti, con una vista della teglia in scala.
- **Teglie**: schede di riferimento per quattro teglie comuni, con i valori per ogni tipo di risultato. Un tocco carica la teglia nel calcolatore.
- **Calibra**: annota spessore, alveolatura e croccantezza di ogni prova. Il coefficiente sale o scende di un passo, e un coefficiente "equilibrato" si salva come riferimento per la ricetta.

## Formule

- Rettangolare o quadrata: `impasto (g) = lato 1 × lato 2 ÷ divisore`
- Tonda: `impasto (g) = diametro × diametro × 0,785 ÷ divisore`

| Tipo di risultato | Divisore | g/cm² |
|---|---:|---:|
| Pizza sottile | 2,5 | 0,40 |
| Pizza in teglia classica | 2 | 0,50 |
| Focaccia / pizza alta e soffice | 1,67 | 0,60 |
| Focaccia molto alta | 1,43 | 0,70 |

Divisore più piccolo, più impasto, più spessore.

## Usarla sul telefono

L'app è una web app installabile (PWA):

- **Android (Chrome)**: apri il link, poi tocca "Installa" nel banner o dal menu ⋮ → "Installa app".
- **iPhone (Safari)**: apri il link, tocca Condividi → "Aggiungi a schermata Home".

Dopo la prima apertura funziona anche senza rete.

## Pubblicarla su GitHub Pages

1. Su GitHub, crea un repository e carica questi file nella branch `main`.
2. Vai in **Settings → Pages**, scegli **Deploy from a branch**, branch `main`, cartella `/ (root)`.
3. Dopo qualche minuto l'app è online all'indirizzo `https://<tuo-utente>.github.io/<nome-repository>/`.

I riferimenti e lo storico delle prove restano salvati nel browser del dispositivo.

## Struttura

```
index.html              app (HTML, CSS e JavaScript in un file)
manifest.webmanifest    nome, colori e icone per l'installazione
sw.js                   service worker per l'uso offline
icons/                  icona a forma di teglia (192, 512, 180 px)
```

## Icone

Le icone sono generate da `icons/icon.svg`. Per rigenerare i PNG:

```
rsvg-convert -w 192 -h 192 icons/icon.svg -o icons/icon-192.png
rsvg-convert -w 512 -h 512 icons/icon.svg -o icons/icon-512.png
rsvg-convert -w 180 -h 180 icons/icon.svg -o icons/apple-touch-icon.png
```
