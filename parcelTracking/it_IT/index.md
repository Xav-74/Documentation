---
layout: default
title: Plugin Tracciamento pacchi - Documentazione
lang: it_IT
pluginId: parcelTracking
---

# Presentazione

Questo plugin ti permette di tracciare i tuoi pacchi provenienti dai principali corrieri francesi e internazionali (La Poste, Mondial Relay, Relais Colis, Colis Privé, Aliexpress, Shein, Amazon, eBay, FedEx, UPS, ...) tramite il tuo account [**17Track**](https://www.17track.net/).

L'account gratuito 17Track consente di tracciare fino a **40 pacchi contemporaneamente**, senza limiti mensili: ogni pacco archiviato libera uno spazio. Il plugin archivia automaticamente i pacchi 15 giorni dopo la consegna.

Alcuni corrieri (Mondial Relay, Colis Privé, ...) richiedono un **codice postale** per fornire il tracciamento, che l'account 17Track non consente di trasmettere. Per questi corrieri, il plugin può utilizzare in aggiunta l'API di [**Ship24**](https://www.ship24.com) (opzionale, offre 10 pacchi gratuiti al mese).

> **Suggerimento**
>
> La **versione minima di Jeedom** necessaria per il corretto funzionamento del plugin è la **versione 4.4**
> Il plugin è già compatibile con la **versione 4.6** di Jeedom e con le **versioni Debian 12**

# Installazione

Il plugin si installa come qualsiasi altro plugin su Jeedom, tramite il Market.

# Configurazione

## Impostazioni 17track

1. Crea un account gratuito su [www.17track.net](https://www.17track.net/) oppure utilizza il tuo account esistente
2. Nella pagina di configurazione del plugin, inserisci l'**indirizzo e-mail** e la **password** del tuo account 17Track
3. Fai clic sul pulsante **Verifica**: il plugin verifica la connessione e mostra il numero di pacchi tracciati attualmente presenti sul tuo account (massimo 40)
4. L'**elenco dei corrieri** proviene direttamente da 17Track. Viene aggiornato ogni giorno tramite il cron giornaliero ed è possibile aggiornarlo in qualsiasi momento utilizzando l'apposito pulsante

## Impostazioni Ship24 (opzionale)

Ship24 viene utilizzato solo per i corrieri che richiedono un codice postale (Mondial Relay, Colis Privé, ...). Tutti gli altri pacchi vengono tracciati tramite 17Track.

1. Crea un account gratuito su [www.ship24.com](https://www.ship24.com) e attiva l'offerta gratuita nella scheda **Tracking API** (10 pacchi al mese, API inclusa)
2. Copia la tua chiave API dalla tua [dashboard Ship24](https://dashboard.ship24.com/) e incollala nella configurazione del plugin
3. Fai clic sul pulsante **Verifica**: il plugin verifica la chiave e mostra il numero di pacchi Ship24 utilizzati questo mese
4. L'**elenco dei corrieri Ship24** viene caricato automaticamente al momento del salvataggio della configurazione e aggiornato quotidianamente. Il plugin associa automaticamente i corrieri 17Track a tale elenco. È possibile aggiornarlo in qualsiasi momento tramite l'apposito pulsante

> **Suggerimento**
>
> Solo la creazione di un tracciamento consuma la quota Ship24: gli aggiornamenti successivi sono gratuiti. Una volta raggiunta la quota mensile, i nuovi pacchi vengono tracciati automaticamente tramite 17Track (senza codice postale, il tracciamento potrebbe risultare incompleto).

## Impostazioni opzionali del plugin

- **Oggetto padre predefinito**: aggiunta automatica dell'oggetto specificato durante la creazione di nuovi pacchi
- **Periodo di conservazione dell'apparecchiatura dopo la consegna (in giorni)**: eliminazione automatica dell'apparecchiatura X giorni dopo la consegna

## Impostazioni delle notifiche

Inserisci questi parametri se desideri ricevere una notifica ogni volta che si verifica un nuovo evento relativo ai tuoi pacchi.

- Le prime due righe riguardano l'invio di notifiche tramite un comando di azione di tipo messaggio

Opzione: è possibile personalizzare il messaggio utilizzando i seguenti tag: `#name#`, `#trackingId#`, `#carrier#`, `#status#`, `#lastState#`, `#date#`, `#time#`, `#location#` e `#url#`

È possibile verificare il corretto funzionamento inviando una notifica di prova
- Le ultime due righe riguardano l'invio delle notifiche tramite uno scenario

È possibile utilizzare i seguenti tag: `#name#`, `#object#`, `#trackingId#`, `#carrier#`, `#status#`, `#lastState#`, `#date#`, `#time#`, `#location#` e `#url#`

Funzionano così: `nomdusuivi=#name#`, dove nomdusuivi è il nome del tag e `#name#` il valore del tag

## Impostazioni del widget

4 opzioni disponibili:

- Nessun widget (riceverai solo le notifiche)
- Un widget per ogni pacco
- Un unico widget per tutti i pacchi
- Un widget per ogni pacco + il widget unico

Ricordatevi di **salvare** la configurazione.

![Configurazione del tracciamento dei pacchi](../images/config_parcelTracking.png)

> **Suggerimento**
>
> Per facilitare una richiesta di assistenza da remoto, si consiglia di impostare i log in **modalità debug**.

# Utilizzo

1. Avvia il plugin che si trova nella categoria **Organizzazione** del menu **Plugin**
2. Aggiungi un dispositivo, come qualsiasi altro dispositivo in Jeedom, oppure direttamente dai widget (icona <img src="../images/plus-solid.svg" class="inline-img" width="15" height="15">)
3. Inserisci il nome del tuo pacco, il numero di tracciamento e, se lo conosci, il corriere. Per trovare il corriere, digita almeno 2 caratteri nel campo di ricerca: verrà visualizzato l'elenco dei corrieri corrispondenti (una puntina indica i corrieri che richiedono un parametro aggiuntivo)
4. Se il corriere richiede un codice postale e viene inserita una chiave Ship24, compare il campo **Codice postale**: inserisci il codice postale del destinatario
5. Prima della registrazione, la riga **Tracciamento** indica tramite quale servizio verrà tracciato il pacco (17Track o Ship24) e, per Ship24, il numero di pacchi già utilizzati questo mese
6. Salvare e avviare una **registrazione** affinché il pacco venga preso in carico e assicurarsi che l'operazione sia andata a buon fine (notifica verde). La riga **Fonte attuale** indica quindi il servizio che sta effettivamente tracciando il pacco

> **Suggerimento**
>
> Se il corriere richiede un dato diverso dal codice postale (le ultime 4 cifre del numero di telefono, la data di spedizione, ecc.) o se non è stata inserita alcuna chiave Ship24, viene visualizzato un avviso: il pacco viene tracciato tramite 17Track e il tracciamento potrebbe non andare a buon fine.

> **Suggerimento**
>
> Se, al termine della prima registrazione **riuscita**, è necessario modificare il corriere, è possibile farlo tramite il pulsante di aggiornamento. Se si aggiunge o si modifica il codice postale, è sufficiente riavviare una **registrazione**: il pacco passerà a Ship24. Attenzione: a volte capita che, al termine di un aggiornamento, le informazioni di tracciamento non vengano riportate immediatamente. Attendi da 1 a 2 ore. Trascorso questo tempo, è preferibile eliminare il pacco e ricrearlo **con tutti i parametri aggiornati sin dalla prima registrazione**

![Eqt parcelTracking](../images/eqt_parcelTracking.png)

# Comandi

Attualmente esistono diversi comandi, descritti di seguito.

> **Suggerimento**
>
> Se il comando restituisce "non disponibile", significa che l'informazione corrispondente non è presente nel tracciamento del pacco.

## Informazioni

| Comando | Descrizione |
|---|---|
| **Stato del pacco** | stato del pacco: NotFound (non trovato), InfoReceived (ricevuto), InTransit (in transito), OutForDelivery (in consegna), AvailableForPickup (pronto per il ritiro), DeliveryFailure (consegna non riuscita), Delivered (consegnato), Exception, Expired (scaduto) |
| **Vettore** | nome del vettore principale |
| **Origine** | paese di origine del pacco |
| **Destinazione** | paese di destinazione del pacco |
| **Stati** | elenco di tutte le fasi della consegna |
| **Ultimo evento** | data e ora dell'ultimo evento inviato dal corriere. Utilizzato per l'invio delle notifiche |
| **Ultimo aggiornamento** | ultimo aggiornamento inviato dal corriere. Utilizzato per l'invio delle notifiche |
| **Data di consegna** | disponibile solo una volta che il pacco è stato consegnato |
| **Fonte di tracciamento** | servizio di tracciamento del pacco: 17track o ship24 |

> **Suggerimento**
>
> Gli stati **InfoReceived** e **OutForDelivery** sono disponibili solo per i pacchi tracciati tramite Ship24. L'account 17Track non trasmette queste fasi.

## Azione

| Comando | Descrizione |
|---|---|
| **Aggiorna** | aggiorna tutte le informazioni relative al pacco |

# Pannello di controllo

Il plugin include 2 widget personalizzati che consentono di visualizzare tutte le informazioni relative ai pacchi. È possibile scegliere tra:

- un widget per ogni pacco: corriere, percorso, date di spedizione e consegna, tappe e stato di avanzamento, ultimo evento e cronologia completa

![widget](../images/widget.png)

- un unico widget per tutti i pacchi, con filtri per stato (in corso, da ritirare, con problemi, consegnati)

![widget globale](../images/widget_global.png)

- i widget sopra riportati in parallelo

Su ogni widget, il logo del servizio di tracciamento (17Track o Ship24) apre direttamente la relativa dashboard. Nel widget unico, questo logo viene visualizzato anche su ogni pacco.

In ogni caso, è possibile eliminare i pacchi (icona <img src="../images/trash-solid.svg" class="inline-img" width="15" height="15">) o aggiungerne uno nuovo (icona <img src="../images/plus-solid.svg" class="inline-img" width="15" height="15">) direttamente dai widget.

> **Attenzione**
>
> Il widget unico è visibile nella pagina delle apparecchiature del plugin. Non deve essere rimosso in nessun caso. Se dovesse essere rimosso per errore, è sufficiente forzare una reinstallazione del plugin (senza perdita di dati) e il widget verrà ricreato.

# Aggiornamento

## Automatica

- Le informazioni sui pacchi vengono aggiornate **ogni 10 minuti**
- Un cron giornaliero archivia i pacchi consegnati negli ultimi 15 giorni (17Track e Ship24), elimina i pacchi in base al periodo di conservazione configurato e aggiorna gli elenchi dei corrieri e i contatori di 17Track e Ship24

## Manuale

È possibile utilizzare in qualsiasi momento il comando **Aggiorna** per aggiornare le informazioni relative ai pacchi.

# Piano d'azione e assistenza

Questo plugin si evolverà nel tempo in base alle vostre richieste e alle possibilità offerte dalle API di 17Track e Ship24.

> **Suggerimento**
>
> È possibile inviare una richiesta di miglioramento creando un ticket "enhancement" su [GitHub](https://github.com/Xav-74/parcelTracking/issues/new).
> Non esitate a partecipare alla discussione su questo plugin nella Community Jeedom!

In caso di malfunzionamento, è possibile creare direttamente un thread nella Community dalla pagina principale del plugin. Le informazioni utili relative a Jeedom e al plugin vengono aggiunte automaticamente. Non esitate a copiare anche i log di parcelTracking (modalità debug) per una risoluzione più rapida!

![Comunità](../images/community.png)
