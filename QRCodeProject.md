Per quanto riguarda la lettura dei QRcode abbiamo utilizzato un intent che richiama il client dell’applicazione zxing, che impiega l’omonima libreria in modo efficace e performante, per la lettura di QRcode. Il client zxing, se presente sul device, viene richiamato in modo trasparente all’utente, in caso contrario viene scaricato dal marker al link:
 "market://details?id=com.google.zxing.client.android".
Più nello specifico l’activity QRcode al click sul bottone richiamerà la funzione qrCerca() che inizializza con i parametri necessari l’intent del client zxing, il quale, non appena individua un QRcode si chiuderà restituendo la stringa corrispondente grazie a
 	data.getStringExtra("SCAN_RESULT").
Viene inviato un Bundle al servizio serviceMovimento contenente una stringa preliminare “gAitano” e “QRProject”, viene poi aggiunta la stringa contenente i comandi.
Il servizio, riconosciuta la prima stringa “QR” si occuperà della gestione della stringa di comandi veri e propri.
Dopo ogni sequenza di riconoscimento verrà lanciata nuovamente la funzione qrCerca(), garantendo così la possibilità di inviare uno flusso continuo di istruzioni a gAitano.
