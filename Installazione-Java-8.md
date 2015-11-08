# Come installare Java 8
***
Prima di installare Java, bisogna sapere se il sistema operativo è a 32 o 64 bit. Un metodo veloce per scoprirlo è andare su *Risorse del Computer* --> */C:* e controllare se ci sono due cartelle una chiamata *Programmi* e l'altra *Programmi(x86)*, in tal caso avete un sistema operativo a 64 bit, se invece avete solo la cartella *Programmi* è a 32 bit.

Un altro modo di capire a quanti bit è il vostro sistema operativo è andare su *Pannello di Controllo* --> *Sistema e Sicurezza* --> *Sistema* e qui troverete la voce *Tipo Sistema:...* che vi indicherà il numero di bit del sistema operativo.

Istruzioni per l'installazione:

1. Cercate *Prompt dei Comandi* nel menù Start di Windows e apritelo (non è necessario che lo eseguiate come amministratore). Digitate *java -version* (attenzione a mettere uno spazio tra *java* e *-version*) e premete invio; se non avete Java installato vi darà un errore (tipo *comando non riconosciuto*), altrimenti vi mostrerà 3 voci, quella che voi dovete controllare è la prima della lista che dice *java version*: se il numero che vi indica di seguito inizia con 1.8. avete Java 8, se inizia con 1.7. allora avete Java 7 e dovete aggiornarlo. 
1. Se avete già una versione di Java installata, è consigliabile disinstallarla prima di installare la versione aggiornata. Per farlo andate su *Pannello di Controllo* --> *Disinstalla un programma* --> Cercate Java e disinstallatelo.
1. [Scaricate Java 8 dal sito ufficiale Oracle](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html), e cercate nella tabella il titolo che che ha nel nome *jre-8u* il numero maggiore dopo la "u". Selezionate *Accept License Agreement* e scaricate la versione per Windows x64 se avete un sistema operativo a 64 bit, quella per Windows x86 se avete un sistema a 32 bit. Non c'è differenza nel risultato finale se scegliete la versione Online o Offline.
1. Installate la versione di Java appena scaricata e avrete Java 8 sul vostro computer.