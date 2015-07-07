La libreria da noi scritta per la gestione del movimento è composta da due classi:
Movement e MovementHex.
Per “comunicare” con gAitano usiamo la porta seriale, questa è connessa al dispositivo Android tramite cavo OTG (microusb -> usb), a cui viene inserito un adattatore da usb a cavo seriale che verrà infine collegato al robot.

Poiché i protocolli di comunicazione tra usb e cavo seriale sono diversi, come prima cosa abbiamo utilizzato la libreria OpenSource usb-serial-for-android per riconoscere e attivare il protocollo di trasmissione su cavo seriale (di base tramite seriale si possono inviare solo array di byte).
Il nostro robot invece utilizza come metodo di comunicazione due tipi diversi di pacchetti SIM e PIP, entrambi composti da stringhe esadecimali che dovranno poi essere convertiti in byte.

### Connessione alla seriale

Per recuperare la porta seriale deve essere richiamato il metodo searchUsbSerial che si trova sulla classe Movement. Questo è preferibile farlo tramite un AsyncTask poiché il processo potrebbe richiedere del tempo o più di un ciclo per trovarla. Effettivamente, nel nostro progetto, questo viene fatto dal servizio ServiceMovimento, il quale ha il compito di ricevere dalle altre classi i movimenti assegnati e di inviarli al robot utilizzando il metodo executeCommand che si trova nella classe Movement.

Spieghiamo ora nel dettaglio i metodi per il collegamento con la seriale e l’inizializzazione della classe Movement.
Nel nostro servizio abbiamo, come detto prima, un AsyncTask in cui nel metodo doInBackground richiamiamo la funzione statica: 
Movement.searchUsbSerial(mUsbManager), questo ha il compito di recuperare i driver per le porte seriali (poiché la libreria da noi usata permette più tipi di connessione), poi tramite un ciclo for cercherà di recuperare eventuali connessioni seriali attive.
Su onPostExecute viene instanziata la classe Movement tramite l’oggetto porta trovato e poi si avvia il metodo init_connection che serve ad inizializzare effettivamente l’oggetto porta tramite i metodi sPort.open e sPort.setParameters.

### Pacchetti SIM e PIP

PIP e SIM  sono i pacchetti utilizzati per la comunicazione delle istruzioni eseguite da gAitano e sono composti da 4 parti:
[Header Byte] [Packet Count] [n Bytes of Data.....] [Check Sum]
Ogni singola parte viene scritta come stringa esadecimale e poi convertita in byte.
L’Header è una stringa sempre uguale (0x7e), si segue poi con un esadecimale che indica il numero di byte che seguiranno (escluso il CheckSum).
Si hanno poi i comandi veri e propri (spiegati più avanti) e infine il checkSum che è semplicemente l’esadecimale 0xff a cui bisogna sottrarre ogni altro esadecimale utilizzato nella “zona” Bytes of Data.
Per i movimenti base (es: svegliati, avanti, indietro, etc...) utilizziamo il pacchetto di tipo SIM, più veloce e facile da scrivere ma meno personalizzabile.
Infatti con il pacchetto di tipo PIP è possibile eseguire gli stessi comandi, ad esempio nel comando “avanti” tramite PIP è possibile scegliere di quanto viene mossa in avanti ogni zampa (per tutte uguali, non è possibile gestirle separatamente)
Inoltre si nota che ogni comando di tipo movimento è suddiviso in 4 movimenti ripetuti, ovvero per andare avanti bisognerà inviare 4 volte il comando “avanti” prima che il robot faccio effettivamente un passo avanti. Questo perchè le 6 zampe, in un movimento, sono gestite in 4 fasi.

Di seguito descriviamo un rapido esempio per far meglio comprendere la scrittura dei pacchetti da inviare.
Per il wakeUP per esempio il pacchetto sarà composto da le seguenti quattro stringhe esadecimali: "0x7e, 0x01, 0x2b, 0xd4"
Come vediamo si ha l'header, seguito da il numero di comandi (nel caso di SIM sarà sempre 1), il comando stesso, da documentazione ufficiale per "Power up hexapod" si ha il comando "+".
Si esegue quindi la conversione da ASCII a hex e si ha la stringa "0x2b"
L'ultima stringa è semplicemente "0xff - 0x2b = 0xd4"
Per inviarli devono essere concatenati, quindi la stringa ufficiale da mandare sarà: "0x7e012bd4"

### Metodi per invio comando

Il compito di inviare i comandi al robot, nel nostro progetto, è assegnato al servizio ServiceMovimento il quale possiede un istanza della classe Movement dalla quale richiamerà il metodo ExecuteCommand che, come prima cosa controlla se si è effettivamente connessi alla seriale (giusto per sicurezza) e poi chiama il metodo sPort.write(returnCommand(comando), 200).
sPort è l’oggetto di collegamento con la seriale,da cui si richiama quindi il metodo write che prende come parametri un array di byte e un intero che rappresenta i millisecondi da aspettare prima dell’invio del messaggio.
Il metodo returnCommand(comando), in cui la variabile comando è una stringa equivalente al comando da eseguire, richiama a sua volta hexStringToByteArray(map.get(command)) 
La map è una HashMap in cui abbiamo mappato ogni comando (stringa) con la sua effettiva stringa esadecimale corrispondente.
Il metodo hexStringToByteArray come da nome converte una stringa esadecimale in un array di byte, abbiamo dovuto riscriverla poichè la funzione builtin di java non funzionava correttamente (non abbiamo capito effettivamente il perchè).

### Stringhe movimento
* wakeUP
* powerOFF
* Forward
* Backward
* rotateLeft
* rotateRight
* stop
* crabLeft
* crabRight