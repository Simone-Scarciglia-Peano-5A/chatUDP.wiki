# _**FUNZIONAMENTO ESERCIZIO**_
L'esercizio **simula una chat** tra vari _client_ e un _server_ utilizzando, come **WhatsApp**, un' _interfaccia grafica_ semplificando il tutto.

# _**TEORIA DEL PROTOCOLLO UDP**_
Il **protocollo** _**UDP**_ (**User Datagram Protocol**) è un protocollo di trasporto non orientato alla connessione e viene utilizzato quando i dati inviati non necessitano di una particolare conferma. 

Con il **protocollo** **_UDP_** vengono implementati i _socket_, che sono un canale di comunicazione che permette di **inviare** e **ricevere** dati tra _due o più host_ tramite un **indirizzo IP** e una **porta**.

Nel lato **_client_** si crea il socket attraverso il codice riportato qui sotto:

`DatagramSocket datagramSocket = new DatagramSocket();`

Mentre nel lato **_server_**:

`DatagramSocket datagramSocket = new DatagramSocket(_portaDelServer_);`

Il **protocollo** _**UDP**_ e un protocollo molto "_semplice_" perché non sono inviate _conferme_ e non vi è uno scambio di dati per instaurare e chiudere le sessioni (cosa che avviene nel protocollo **TCP**), e, inoltre, il protocollo _**UDP**_ permette, all'applicazione che lo utilizza, di inviare dati in _broadcast_.

Attraverso il protocollo UDP, per inviare un messaggio si utilizza:

`Socket.send(...);`

Invece per mettersi in ascolto si utilizza:

`Socket.receive(...);`

# _**FUNZIONAMENTO LATO CLIENT**_
Nel lato _Client_ abbiamo **4** classi:
* _ChatUDPClient_, 
* _InterfacciaGrafica_,
* _ReceiveFromServerAndPrint_,
* _SendUserInputToServer_.

La classe _ChatUDPClient_ crea un **thread** per salvare i messaggi da inviare e ricevere. 

La classe _ReceiveFromServerAndPrint_ crea un **DatagramSocket** che ha la funzione di ricevere i pacchetti inviati dal _Server_, e rimane in ascolto finchè non si "_ferma_" il _**main**_ (_ChatUDPClient_). 

La classe _InterfacciaGrafica_, molto semplicemente, crea l'interfaccia grafica che l'utente vedrà a schermo.

Infine la classe _SendUserInputToServer_, serve per _leggere_ il messaggio che l'utente vuole inviare. Costruisce un **DatagramPacket**, specifica la _**porta**_ e l'**_indirizzo_** del _Server_ e viene salvato in un **Buffer**. Infine invia il pacchetto completo al _Server_.

# _**FUNZIONAMENTO LATO SERVER**_
Nel lato _Server_ abbiamo **2** classi:
* _ServerUDPEcho_;
* _UDPEcho_;

La classe _ServerUDPEcho_, molto semplicemente, avvia la connessione del **Server** (definendo un _indirizzo_ _IP_) e, non appena riceve un messaggio da un qualsiasi utente (_Client_), lo **ristampa** e lo manda in _broadcast_ a **tutti** gli utenti connessi a quel server.

Infine la classe _UDPEcho_ permette di **ricevere** ed **inviare** i messaggi tramite un _DatagramSocket_ e un _DatagramPacket_.

# _**MODIFICHE EFFETTUATE PER L' ESERCIZIO**_
Per realizzare l'esercizio consegnatoci dal prof. Palitto ho, innanzitutto modificato, nel Client, la classe _**SendUserInputToServer.java**_ inserendo un _**System.out.println()**_ che chiede di inserire l'username di colui che vuole accedere alla chat UDP. 

Dopodichè nel ciclo _do_ ho modificato il codice inserendo una _**System.out.println()**_ dove chiedo l'username. Una volta che l'utente inserisce l'username lo salvo in una variabile con il comando **_Scanner_**.

Infine faccio scrivere all'utente il messaggio da tastiera e attraverso un codice visualizzo l'username dell'utente affiancato dal messaggio precedentemente scritto.

`messaggio = username + ": " + tastiera.nextLine();`

Qui sopra vi è la riga di codice che serve a visualizzare su schermo il messaggio scritto, dove _tastiera.nextLine()_ è il messaggio che l'utente scrive da tastiera.


***


Per fare in modo che si visualizzino gli ultimi **10** **messaggi** inviati dai vari utenti in una chat, ho creato una _linkedList_ che li _salva_:

`LinkedList<String> linkedList = new LinkedList<String>();`

Dopodichè ho aggiunto un ciclo _**for**_ che permette di mandare, a ogni client nuovo che si immette nella chat, un pacchetto _**datagramPacket**_ che ho chiamato _answer_:

        for(int i = 0; i > linkedList.size(); i++){
                answer = new DatagramPacket(linkedList.get(i).getBytes(), linkedList.get(i).getBytes().length, client.addr, client.port);
                socket.send(answer);
        }

Nel caso in cui lo stesso client invia un nuovo messaggio e la **_LinkedList_** contiene _già_ 10 messaggi, viene **_eliminato_** il _primo_ inviato e viene **_inserito_** _l'ultimo_ inserito.

## INTERFACCIA GRAFICA

Come ultima modifica ho creato, aiutandomi con un _JFrame_ _Form_, l'interfaccia grafica che l'utente **visualizzerà** sullo schermo e gli darà la **capacità di inserire** in un campo "__Username__" il proprio username, e il proprio messaggio da inviare attraverso un campo "_Messaggio_".



***
