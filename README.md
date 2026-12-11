# Sport's Center 2 · sito web

Sito ufficiale della palestra **ASD Sport's Center Due Cadeo** di Roveleto di Cadeo (PC): sala pesi, zona cardio, sala corsi e area outdoor con stazione Triform.

**Anteprima:** https://pippodosko.github.io/Sito-Palestra/

## Cosa contiene

- **Home** con lo stato di apertura in tempo reale ("Aperto ora · chiudiamo alle 21:30") e i collegamenti rapidi.
- **I nostri spazi**: le sale con le foto e una galleria con ingrandimento.
- **I corsi**: il calendario settimanale (Pump, Pilates, Triform, Step) e le schede dei corsi.
- **Il personale**: lo staff con i rispettivi ruoli.
- **Listino prezzi**: abbonamenti, ingressi e tariffe ragazzi, per soci e non soci.
- **Dove trovarci**: orari, contatti e mappa satellitare.
- **Privacy e cookie**: l'informativa per i visitatori.

## Caratteristiche

- Tema scuro con i colori del logo della palestra, pensato prima di tutto per il telefono.
- Animazioni sobrie, ridotte automaticamente per chi ha attivato "riduci movimento".
- Pagine leggere (pochi KB ciascuna) e immagini WebP in più misure.
- **Nessun cookie** e nessun collegamento a servizi esterni: font e mappa sono ospitati nel sito, la mappa satellitare di Esri si carica solo nella pagina Dove trovarci e non usa cookie. Per questo non serve il banner dei cookie.
- Sito statico in HTML, CSS e JavaScript, senza framework, pubblicato con GitHub Pages.

## Come si modifica

- `src/pages/` contiene il testo di ogni pagina.
- `src/script.js`: in cima ci sono orari di apertura, orari dei corsi e telefono.
- `src/styles.css`: colori, caratteri e impaginazione.
- `src/img/`: logo e foto originali. Per cambiare una foto basta sostituire il file.

Poi si rigenera il sito:

```bash
pip install pillow
python3 build.py
```

Lo script crea la cartella `docs/`, che è quella pubblicata da GitHub Pages, ottimizzando le immagini e aggiornando le versioni di stile e script.

Finché il sito è una bozza, `NOINDEX = True` in `build.py` chiede a Google di non indicizzarlo.

## Privacy

Il sito non usa cookie. Se si aggiungono servizi esterni (statistiche, video incorporati, moduli) va aggiornata `src/pages/privacy.html` e, se quei servizi usano cookie, serve un banner per il consenso.

## Crediti

Progetto e realizzazione: Filippo Dosi.

Font: Big Shoulders Display, Manrope e Chivo Mono (licenza SIL Open Font License, in `src/fonts`). Mappa: [Leaflet](https://leafletjs.com) (licenza BSD), immagini satellitari © Esri.
