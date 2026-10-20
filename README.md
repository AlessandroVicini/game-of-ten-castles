# Game of Ten Castles

Videogioco strategico medievale a turni, giocabile nel browser anche su smartphone. Progetto sperimentale ambientato nella Valleriana (Toscana), con dieci castella, fazioni, truppe, economia, assedi e diplomazia.

**Lingua:** italiano. **Tecnologia:** HTML, CSS e JavaScript puro, senza framework, build o richieste a server esterni.

## Avvio

Aprire `index.html` con un browser moderno oppure utilizzare un server statico locale:

```bash
python -m http.server 8000
```

Poi visitare `http://localhost:8000/`.

## Pubblicazione con GitHub Pages

1. Crea un repository GitHub pubblico, ad esempio `game-of-ten-castles`.
2. Carica **tutto il contenuto di questa cartella** nella radice del repository (non soltanto `index.html`).
3. Apri **Settings → Pages** nel repository.
4. In **Build and deployment**, scegli **Deploy from a branch**, poi `main` e cartella `/ (root)`. Salva.
5. Attendi l'avvenuta pubblicazione (di norma qualche minuto): il gioco sarà accessibile all'indirizzo `https://<nome-utente>.github.io/game-of-ten-castles/`.

Se usi Git da terminale:

```bash
git init
git add .
git commit -m "Pubblica Game of Ten Castles"
git branch -M main
git remote add origin https://github.com/<nome-utente>/game-of-ten-castles.git
git push -u origin main
```

Sostituisci `<nome-utente>` con il tuo username GitHub.

## Modalità di gioco

- Tocca un castello di tua proprietà sulla mappa e poi un castello confinante: il gioco muove o attacca automaticamente.
- Gestisci oro, viveri, legname, ferro, prestigio, tasse e ordini per turno.
- Recluta fanteria, arcieri e cavalleria; costruisci opere, negozia tregue e affronta assedi.
- Puoi consultare il Consiglio dei Saggi nella scheda del tuo regno.
- Salvataggio locale nel browser: non è sincronizzato tra dispositivi e può andare perduto cancellando la memoria del browser.

## Struttura

- `index.html`: pagina del gioco.
- `css/stile.css`: grafica responsive.
- `js/gioco.js`: regole, logica e interazioni.
- `assets/mappa/`: mappa illustrata.
- `assets/castelli/`: i 10 castelli in italiano.
- `assets/consiglieri/`: 8 ritratti e consigli.
- `assets/unita/`: eserciti e mezzi.
- `assets/risorse/`: risorse e azioni.

## Note

Il gioco è una **simulazione creativa**, non una ricostruzione scientifica della storia della Valleriana. I nomi e la geografia si ispirano alle immagini fornite per il progetto. Le immagini del gioco sono illustrazioni realizzate per questa versione; non vanno intese come fotografie o ricostruzioni fedeli dei singoli monumenti. Al momento non è stata scelta una licenza open source.
