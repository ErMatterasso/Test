# Quota — app percentuali per Android

Web app mobile in HTML/CSS/JavaScript, senza framework e senza server applicativo.

## Pubblicazione su GitHub Pages
1. Crea un repository GitHub (può essere pubblico).
2. Carica `index.html`, `manifest.webmanifest`, `sw.js` e `shared-lists.json` nella cartella principale.
3. Apri **Settings → Pages**.
4. In **Build and deployment**, scegli **Deploy from a branch**, seleziona `main` e `/ (root)`, quindi salva.
5. Attendi la pubblicazione e apri l'indirizzo GitHub Pages generato.

## Installazione su Android
Apri l'indirizzo GitHub Pages con Chrome su Android, premi il menu ⋮ e scegli **Installa app** oppure **Aggiungi a schermata Home** (la dicitura dipende dalla versione di Chrome). La PWA usa HTTPS e può essere memorizzata per l'uso offline dopo il primo caricamento.

## Come funzionano i salvataggi
- **Elenchi personali:** salvati nel `localStorage` del browser/dispositivo. Non vengono caricati automaticamente su GitHub e non sono visibili agli altri.
- **Backup/trasferimento:** usa Esporta tutti (JSON) e poi Importa JSON su un altro dispositivo.
- **Elenchi pubblici condivisi:** modifica `shared-lists.json` nel repository e fai commit/push. Tutti gli utenti dell'app potranno premere “Carica elenchi condivisi” e importare uno degli elenchi pubblicati. Il file di esempio è già incluso.

### Esempio di `shared-lists.json`
```json
{
  "version": 1,
  "lists": [
    {
      "name": "Listino esempio",
      "rows": [
        {"name": "Articolo A", "value": "120"},
        {"name": "Articolo B", "value": "80"}
      ]
    }
  ]
}
```

## È possibile salvare gli elenchi direttamente nel progetto GitHub?
Sì, ma non scrivendo direttamente dal sito statico senza autenticazione. Questa versione adotta un metodo semplice e sicuro: l'amministratore aggiorna `shared-lists.json` nel repository e gli altri utenti possono leggerlo. Per permettere agli utenti di pubblicare autonomamente elenchi servirebbe un backend/API con autenticazione (ad esempio GitHub OAuth + server, oppure un database con regole di accesso). **Non inserire mai un token GitHub personale dentro `index.html` o nel JavaScript pubblico**: chiunque potrebbe copiarlo.

## Funzioni
- Percentuale di ogni valore sul totale, con barra visuale.
- Calcolo inverso: valore necessario per una percentuale desiderata.
- Calcolo della percentuale rappresentata da un valore.
- Aggiunta/rimozione di voci, salvataggio, apertura, rinomina e cancellazione.
- Importazione/esportazione JSON e lettura elenchi condivisi.
- Interfaccia responsive per smartphone.

## Nota
Per i calcoli i valori negativi sono ammessi, ma le barre visuali sono limitate all'intervallo 0–100%. Se il totale è zero la percentuale non è definita.
