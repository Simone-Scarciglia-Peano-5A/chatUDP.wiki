# MODIFICHE EFFETTUATE ESERCIZIO 1
Per realizzare l'esercizio 1 consegnatoci dal prof. Palitto ho, innanzitutto, modificato il file _**SendUserInputToServer.java**_ inserendo un _**System.out.println()**_ che chiede di inserire l'username di colui che vuole accedere alla chat UDP. Dopodichè nel ciclo _do_ ho modificato il codice inserendo una _**System.out.println()**_ dove chiedo l'username. Una volta che l'utente inserisce l'username lo salvo in una variabile con il comando **_Scanner_**. Infine faccio scrivere all'utente il messaggio da tastiera e attraverso una **_System.out.println()_** visualizzo l'username dell'utente affiancato dal messaggio precedentemente scritto.

# MODIFICHE EFFETTUATE ESERCIZIO 2

# MODIFICHE EFFETTUATE ESERCIZIO 3
Per realizzare l'esercizio 3 consegnatoci dal prof. Palitto ho creato una _linkedList_ che salva gli ultimi **10 messaggi** inviati dai vari utenti della chat al server. Dopodichè ho aggiunto un ciclo _**for**_ che permette di mandare, a ogni client nuovo che si immette nella chat, un pacchetto _**datagramPacket**_ che ho chiamato _answer_.
for(int i = 0; i > linkedList.size(); i++){
    answer = new DatagramPacket(linkedList.get(i).getBytes(), linkedList.get(i).getBytes().length, client.addr, client.port);
    socket.send(answer);    
}
