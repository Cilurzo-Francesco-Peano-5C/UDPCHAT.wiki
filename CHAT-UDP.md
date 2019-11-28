# CHAT_UDP

## Protocollo UDP
Lo User Datagram Protocol, abbreviato UDP, è un protocollo che consente l’invio senza connessione di datagrammi nelle reti basate su IP. Per raggiungere i servizi desiderati sugli host di destinazione, il protocollo ricorre alle porte elencate come uno dei componenti principali nell’intestazione UDP. Come molti altri protocolli di rete, UDP rientra nella famiglia di protocolli Internet, sebbene questo vada classificato nel livello di trasporto e quindi come istanza intermediaria tra il livello di rete e quello di applicazione. Con lo User Datagram Protocol un’applicazione può inviare delle informazioni molto velocemente, in quanto non occorre creare una connessione con il destinatario né attendere una risposta. Tuttavia, non vi sono garanzie che i pacchetti arrivino interi enella stessa sequenza in cui sono stati inviati. Inoltre, questo protocollo è esposto a manipolazioni o accessi di terzi. I pacchetti difettosi sono riconoscibili da una checksum (somma di controllo) opzionale (obbligatoria in combinazione all’IPv6).

### Caratteristiche
Per comprendere in dettaglio il funzionamento della trasmissione a pacchetto con il protocollo, è importante esaminare con più esattezza le caratteristiche menzionate in merito allo User Datagram Protocol.
1. UDP è senza connessione: il trasporto di dati mediante protocollo UDP si contraddistingue per il fatto che avviene senza stabilire una connessione tra mittente e destinatario. I rispettivi pacchetti sono inviati in sequenza all’indirizzo IP preferito, indicando la porta di destinazione, senza che il computer che si cela dietro di essa debba fornire una risposta. Se vanno rispediti anche dei pacchetti al mittente, l’intestazione UDP può contenere opzionalmente anche la porta sorgente.
2. UDP utilizza le porte: UDP ricorre come TCP alle porte per trasmettere i pacchetti ai giusti protocolli successivi o le applicazioni desiderate al sistema di destinazione. Le porte sono definite secondo il modello comprovato per numeri, laddove i numeri compresi tra 0 e 1023 sono assegnati a servizi fissi.
3. UDP consente una comunicazione rapida e senza ritardi: il protocollo di trasporto è adatto a una trasmissione rapida dei dati, in quanto basato su una configurazione senza connessione. Ciò deriva dal fatto che la perdita di singoli pacchetti influisce solo sulla qualità della trasmissione. Nei collegamenti TCP, i pacchetti persi vengono richiesti nuovamente in automatico, causando il ristagno dell’intero processo di trasmissione.
4. UDP non offre alcuna garanzia in merito alla sicurezza e alla genuinità dei dati: la rinuncia a un'autenticazione reciproca di mittente e destinatario permette la straordinaria velocità del protocollo UDP, ma questo non garantisce né la completezza né la sicurezza dei pacchetti di dati. Anche l'invio dei pacchetti in sequenza corretta non è garantito. Pertanto, i servizi che si avvalgono dell’UDP mettono a disposizione misure di correzione e protezione proprie.


# CLIENT
Il client è gestito da un interfaccia grafica che richiamata nel main, che permette l'esecuzione del progetto.
Nel client viene utilizzato un socket per creare la connessione nel quale sono specificate indirizzo IP e porta
del server in ascolto. Inoltre implementiamo un datagramsocket per effettuare la comunicazione.
Ho creato due classi ClientSend e ClientReceive per inviare e ricevere messaggi tra server e client.
Tutto questo è gestito da un interfaccia grafica che permette di inserire un username ed il rispettivo messaggi.-


# SERVER
Anche nel server ho creato un socket tramite DatagramSocket ed inseriamo il numero di porta(IMPORTANTE che i numeri di porta siano tutti uguali per il corretto funzionamento).
Dopo ho creato un pacchetto per contenere i messaggi tramite datagrampacket  passando il buffer per determinare la grandezza. Proprio per questo ho anche creato un buffer tramite l'utilizzo di byte[].
Infine tutto è gestito da un interfaccia grafica che gestisce i messaggi che arrivo e salva indirizzo ip e username dell'utente che invia il messaggio.
Se l'ip è nuovo il server lo salva.
