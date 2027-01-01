# La Primula – demo web

## File
- `index.html`: pagina cliente con link ai menu ufficiali, ordine WhatsApp e richiesta prenotazione WhatsApp.
- `admin.html`: pannello dimostrativo per inserire manualmente richieste, accettare/rifiutare, inviare messaggio WhatsApp ed esportare CSV.

## Pubblicazione GitHub Pages
1. Crea un repository GitHub (es. `la-primula-app`).
2. Carica entrambi i file HTML e questo README nella cartella principale (`main`).
3. Vai in Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.
4. Apri l'indirizzo GitHub Pages.

## Limiti da risolvere prima dell'uso reale
Questa è una demo statica. I moduli aprono WhatsApp con il testo precompilato; non inviano automaticamente le richieste a un database. Il pannello admin salva solo sul browser/dispositivo in cui viene usato, non è protetto da autenticazione e non riceve i messaggi WhatsApp. Non gestisce disponibilità tavoli in tempo reale, pagamenti, consegne o robot telefonico. Per produzione servono backend, database condiviso, autenticazione, integrazione WhatsApp Business e provider di telefonia. Verificare numero WhatsApp, telefono fisso, indirizzo, menu, prezzi e autorizzazione del ristorante prima della pubblicazione.
