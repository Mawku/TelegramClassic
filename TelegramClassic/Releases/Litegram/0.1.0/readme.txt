<p align="center">
  <img src="./Litegram-114.png" width="114" height="114" alt="Icona di Litegram">
</p>

# Litegram 0.1.0

Litegram è un client Telegram non ufficiale per iOS 6. È pensato per leggere e scrivere messaggi, scambiare foto e ricevere notifiche sull’**iPod touch di quarta generazione**. Si collega direttamente a Telegram via Wi-Fi, senza server intermedio. Dopo l’installazione puoi spegnere il PC.

Basato su [LegacyTG 3.1](https://github.com/bla1r1/LegacyTG/tree/3.1) e TDLib, Litegram usa un’interfaccia in Objective-C progettata per il display da 3,5 pollici, il processore Apple A4 e i 256 MB di RAM dell’iPod.

## Installazione

La versione 0.1.0 è stata provata su **iPod touch 4G con iOS 6.1.6 e jailbreak**. Il pacchetto è ARMv7 e richiede un dispositivo che accetti IPA firmate localmente. La compatibilità con altri modelli non è stata verificata.

1. Procurati il file `Litegram-0.1.0-armv7.ipa` e installalo con un gestore IPA compatibile con il tuo dispositivo.
2. Collega l’iPod al Wi-Fi, verifica data e ora e apri **Litegram**.
3. Inserisci il numero con prefisso internazionale. Controlla il codice sul dispositivo dove usi già Telegram e inserisci la password di verifica in due passaggi, se richiesta.
4. Attendi la sincronizzazione iniziale. Per provare testo e foto puoi usare **Messaggi salvati**.

> **Se hai già LegacyTG**, Litegram usa lo stesso identificativo `org.legacy.itg` e sostituisce l’app esistente. Per conservare i dati locali, installa l’IPA come aggiornamento. La disinstallazione può richiedere un nuovo accesso e cancellare le chat segrete presenti sul dispositivo.

## Uso quotidiano

| Funzione | Come usarla |
| --- | --- |
| Chat e archivio | Passa da una scheda all’altra. Trascina l’elenco verso il basso per aggiornarlo. |
| Cronologia | Tocca **Carica precedenti** per leggere i messaggi più vecchi. La freccia di aggiornamento riporta ai più recenti. |
| Tastiera Lite | Tocca **Messaggio** per scrivere. **123** mostra numeri e accenti. **iOS** apre la tastiera di sistema per selezionare e incollare testo. |
| Invio | **Fine** chiude la tastiera. **Invia** spedisce il messaggio. Le bozze restano in memoria solo finché l’app rimane aperta. |
| Foto | Tocca **Foto**, scegli un’immagine dal rullino e verifica il destinatario prima di premere **Invia**. Tocca una foto ricevuta per aprirla e ingrandiscila con due dita. |
| Spunte | L’orologio indica un invio in corso, una spunta grigia un messaggio inviato e due spunte blu la lettura. Il punto esclamativo rosso segnala un errore. |

Nei gruppi le spunte non identificano i singoli lettori. In **Messaggi salvati** la doppia spunta compare automaticamente dopo l’invio.

## Notifiche

Apri **☰ → Impostazioni** in alto a sinistra. Gli interruttori **Messaggi privati** e **Gruppi** sono indipendenti e inizialmente attivi. Puoi lasciarne acceso uno solo oppure spegnerli entrambi per disattivare gli avvisi e la connessione in background. Le preferenze valgono solo per l’iPod.

Per verificare gli avvisi di iOS, tocca **Prova notifica** e premi subito Home. Dopo otto secondi dovrebbe apparire una notifica locale. Se non appare, controlla **Impostazioni di iOS → Notifiche → Litegram** e la modalità Non disturbare.

Quando arriva un messaggio in background, l’avviso indica se è privato o di gruppo e nasconde nome e testo. Toccalo per aprire la conversazione. I canali, le chat silenziate e **Messaggi salvati** non generano avvisi.

**Batteria e affidabilità.** La connessione in background usa il ciclo audio silenzioso di LegacyTG e consuma più batteria. Se iOS sospende o termina il processo, oppure chiudi Litegram dal multitasking, l’app non può generare nuovi avvisi finché non la riapri.

## Prestazioni e limiti

- La cronologia viene caricata in pagine da 12 messaggi, con un massimo di 72 righe in memoria. La sincronizzazione iniziale e le riconnessioni possono causare rallentamenti.
- Le miniature hanno un lato massimo di 320 pixel e una cache da 2 MiB per conversazione. Il visualizzatore decodifica le foto fino a 1280 pixel sul lato lungo.
- Puoi inviare una foto alla volta, fino a 6 megapixel. Litegram prepara un JPEG con lato lungo massimo di 960 pixel e lascia invariato l’originale.
- Canali e forum sono in sola lettura. Questa versione non include storie, personalizzazione del profilo, ricerca, video, album multipli o visualizzazione delle foto temporanee.

## Privacy

Litegram conserva la gestione dell’account e il controllo aggiornamenti di LegacyTG. Il [codice del controllo aggiornamenti](https://github.com/bla1r1/LegacyTG/blob/3.1/src/Core/Stores/TGUpdateStore.m) prevede richieste periodiche al bot dello sviluppatore con un identificatore generato dall’app e dati tecnici, tra cui modello, lingua e stato del jailbreak.

## Sviluppo e licenza

Il modulo usa UIKit, CoreGraphics, ImageIO e GCD. Il [Makefile](./Makefile) è configurato per Theos, ARMv7 e SDK iPhoneOS 6.1. Per creare l’IPA servono anche `ldid`, Python 3 e la base italiana `LegacyTG-3.1-iPod4-IT.ipa` nella cartella superiore. Con questi prerequisiti, esegui `make ipa` dalla cartella del modulo. I dettagli sono nella [guida tecnica](./LEGGIMI.md).

La versione **0.1.0** identifica Litegram e compare in **☰ → Informazioni**. iOS può mostrare la versione della base, 3.1 build 11.

**SHA-256 dell’IPA distribuita**

```text
852a16c437fbec5c001a9fd9c3a92780f511a921adc149ccdea5c27deeb17344
```

[Mawku · Litegram](https://github.com/Mawku/TelegramClassic) · [LegacyTG di bla1r1](https://github.com/bla1r1/LegacyTG) · [TDLib](https://github.com/tdlib/td) · GPLv3
