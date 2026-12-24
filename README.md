# SVILUPPO-----PC-Anna-1.0: sviluppo condiviso

## Questo ambiente
- **A cosa serve:** provare insieme i progetti prima della Produzione.
- **Chi scrive:** chi è abilitato da un admin.
- **Sito:** https://parcogiochi-claude-anna.github.io/SVILUPPO-----PC-Anna-1.0/

## Come si lavora qui
- È condiviso: tocca solo le cartelle dei tuoi progetti.
- Prima di modificare, guarda lo storico per vedere cosa è cambiato.

## Scheda dell'ambiente
In `index.html` (nella pagina principale di questo repository), subito sotto la riga `viewport`:

```html
<meta name="spazio" content="SVILUPPO-----PC-Anna-1.0">
<meta name="descrizione" content="Sviluppo condiviso: proviamo insieme">
<meta name="versione" content="v1.0">
```

## Aggiungere o modificare un progetto
1. Crea la cartella `autore-nomeprogetto/` con `index.html` e `info.json`.
2. In `info.json` compila `titolo`, `autore`, `data` e `modifica` (esempio completo nelle convenzioni).
3. Commit: `nomeprogetto: cosa è cambiato`.
4. Controlla la pagina: `SVILUPPO-----PC-Anna-1.0/autore-nomeprogetto/`.

L'elenco si aggiorna da solo: per un progetto nuovo non toccare l'`index.html` principale.

## Regole comuni
Meta, `info.json`, codice e stati: [CONVENZIONI.md](https://github.com/Parcogiochi-Claude-Anna/Main-Home/blob/main/CONVENZIONI.md). Se usi un'AI, passale questo README e quel file.
