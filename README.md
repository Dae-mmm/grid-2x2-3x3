# Grid 2x2 / 3x3

Applicazione web per creare facilmente collage di foto in griglia 2x2 o 3x3, personalizzabili e pronti da esportare come immagine.

## Descrizione

Questo progetto è una piccola app front-end in HTML, CSS e JavaScript che permette di:

- caricare fino a 9 foto;
- creare automaticamente una griglia 2x2 (fino a 4 foto) o 3x3 (da 5 a 9 foto);
- riordinare le immagini tramite drag & drop;
- personalizzare bordi, spazi interni, colore di sfondo e sfumature;
- attivare bordi arrotondati e ombre;
- esportare il risultato come PNG;
- condividere direttamente l'immagine tramite Web Share API quando supportato dal browser.

## Demo

Il progetto è disponibile online qui:

- https://grid-2x2-3x3.vercel.app

## Funzionalità

- Upload multiplo di immagini
- Griglia dinamica 2x2 / 3x3
- Drag & drop per scambiare foto tra celle
- Impostazioni di stile:
  - bordo esterno
  - gap interno
  - colore sfondo/bordo
  - bordi arrotondati
  - ombre esterne/interni
- Anteprima live
- Download PNG dell'immagine finale
- Condivisione nativa da browser

## Tecnologie usate

- HTML5
- CSS3
- JavaScript
- Tailwind CSS (via CDN)
- html-to-image

## Come usare

### Opzione 1: aprire direttamente nel browser

1. Scarica o clona il repository
2. Apri `index.html` nel tuo browser

### Opzione 2: usare un server locale

Puoi anche avviare un semplice server statico:

```bash
python3 -m http.server 8000
```

Poi apri nel browser:

```text
http://localhost:8000
```

## Struttura del progetto

```text
.
├── index.html
├── README.md
└── assets/ (se aggiunte in futuro)
```

## Esempio di utilizzo

1. Carica le tue foto
2. Personalizza il layout e lo stile
3. Regola i parametri di bordo, gap, ombre e arrotondamenti
4. Anteprima in tempo reale
5. Scarica o condividi il risultato finale

## Note

Questo progetto è pensato come applicazione front-end semplice e leggera, senza backend o database. Tutto il lavoro avviene lato browser.

## Licenza

Questo progetto non specifica una licenza esplicita nel repository.
