# NotchBrim-# NotchBrim

**Il notch del tuo Mac, finalmente utile.**

NotchBrim trasforma il notch in una piccola isola nera che mostra cosa sta succedendo: la musica, l'uso di Claude, il prossimo evento, il meteo, le batterie. Passaci sopra con il cursore e si apre. Quando non ti serve resta lì, discreta.

## Cosa fa

- **Musica.** Copertina, titolo e barre che si muovono a ritmo. Scorri con due dita per cambiare brano. Con Spotify collegato metti il cuore ai brani direttamente dall'isola.
- **Claude.** Un anello mostra quanto ti resta del blocco di 5 ore e della settimana di Claude Code. Se vuoi, NotchBrim ti avvisa quando Claude finisce un lavoro o aspetta una tua risposta.
- **Calendario.** Il prossimo evento sempre a portata di occhio, con un avviso qualche minuto prima che inizi.
- **Meteo, batterie, CPU e memoria.** Scorri con due dita sull'isola chiusa per passare da una vista all'altra.
- **Avvisi.** Una notifica breve sull'isola quando colleghi le cuffie, attacchi il caricatore, la batteria scende sotto il 20% o un timer finisce.
- **Schermata di blocco.** Il player con meteo, batteria del Mac e delle cuffie, anche a Mac bloccato.

Ogni vista e ogni avviso si accende o si spegne dalle Impostazioni.

## Requisiti

- macOS 26.6 o successivo
- Funziona al meglio sui Mac con il notch. Sugli schermi senza notch l'isola compare comunque in alto al centro.

## Installazione

1. Scarica `NotchBrim-x.x.zip` dall'ultima versione nella pagina **[Releases](../../releases/latest)**.
2. Apri lo zip e trascina **NotchBrim** nella cartella **Applicazioni**.
3. **La prima volta** fai clic destro su NotchBrim → **Apri** → **Apri**.
   L'app non passa dall'App Store, quindi macOS chiede una conferma solo al primo avvio.
   Se non compare il pulsante Apri: **Impostazioni di Sistema → Privacy e sicurezza**, scorri in basso e scegli **Apri comunque**.

NotchBrim vive nella barra dei menu, in alto a destra: da lì apri le Impostazioni o esci dall'app. Per farla partire da sola: **Impostazioni → Generale → Apri all'avvio del Mac**.

## Aggiornamenti

NotchBrim controlla da sola se c'è una nuova versione e ti chiede se vuoi installarla. Puoi controllare anche a mano da **Impostazioni → Generale → Cerca aggiornamenti…**

## Permessi

macOS te li chiede la prima volta che servono. Puoi dire di no a quelli che non ti interessano: la funzione relativa resta semplicemente spenta.

| Permesso | A cosa serve |
|---|---|
| Automazione (Spotify) | Leggere il brano in riproduzione |
| Registrazione audio | Far muovere le barre a ritmo di musica. **Non registra nulla** |
| Calendari | Mostrare il prossimo evento e avvisarti prima che inizi |
| Posizione | Il meteo della tua zona (posizione approssimativa) |
| Bluetooth | La batteria delle cuffie |

Niente di tutto questo esce dal tuo Mac.

## Collegare Spotify (facoltativo)

Serve solo per il cuore «Brani che ti piacciono». Per vedere il brano in riproduzione non serve.

1. Vai su [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard) e crea un'app (serve Spotify Premium). Come API scegli **Web API**.
2. In **Redirect URI** incolla l'indirizzo che trovi in **NotchBrim → Impostazioni → Spotify**.
3. Copia il **Client ID** dell'app Spotify, incollalo nelle Impostazioni di NotchBrim e premi **Collega**.

## Avvisi di Claude Code (facoltativo)

Per vedere sull'isola quando Claude Code ha finito o aspetta una tua risposta, aggiungi questi hook al file `~/.claude/settings.json`:

```json
"hooks": {
  "Stop": [
    { "hooks": [ { "type": "command", "command": "open -g \"notchbrim://claude?event=done&project=$(basename \"$CLAUDE_PROJECT_DIR\" | sed 's/ /%20/g')\" 2>/dev/null || true" } ] }
  ],
  "Notification": [
    { "hooks": [ { "type": "command", "command": "open -g \"notchbrim://claude?event=waiting&project=$(basename \"$CLAUDE_PROJECT_DIR\" | sed 's/ /%20/g')\" 2>/dev/null || true" } ] }
  ]
}
```

Se il file ha già una sezione `"hooks"`, aggiungi solo `Stop` e `Notification` dentro quella esistente.

L'anello dell'uso è una stima calcolata dai log di Claude Code sul tuo Mac e non conta l'uso da claude.ai. Se ti sembra basso, abbassa il tetto in **Impostazioni → Claude**.

## Come si usa

- **Cursore sul notch:** l'isola si apre.
- **Due dita a destra o a sinistra sull'isola chiusa:** cambi vista. Con la musica, cambi brano.
- **Barra dei menu:** Impostazioni ed Esci.

## Disinstallare

Esci da NotchBrim dalla barra dei menu e sposta l'app dalla cartella Applicazioni al Cestino. Se avevi aggiunto gli hook di Claude, toglili da `~/.claude/settings.json`.
