# Flycy Party — GitHub Pages

Gioco da salotto: TV + telefoni, versione statica senza server (la logica gira nella scheda TV, i telefoni si collegano con un canale MQTT pubblico).

- TV: https://flycy07.github.io/flycy-party/tv/
- Telefoni: inquadrano il QR (https://flycy07.github.io/flycy-party/controller/)

## Come funziona la pubblicazione

Il workflow `.github/workflows/pages.yml` scarica lo zip del sito statico, controlla l'impronta SHA-256 e lo pubblica con GitHub Pages.

Nota: lo zip è su un deposito temporaneo (filebin, scade il 22 dicembre 2026). Dopo quella data, per ripubblicare, caricare altrove lo zip `flycy-party-statico.zip` e aggiornare l'indirizzo e l'impronta nel workflow.
