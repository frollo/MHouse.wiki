Welcome to the MHouse wiki!

# Forno

Il forno ha queste properties

* current time
* cooking duration (0 vuol dire "spegni")
* cooking target time
* target temperature
* current temperature (RO)
* heater status (bool, on/off, RO)

# Frigo

Il frigo ha due "action" ("perform" nel protocollo)

* get inventory (full inventory!)
* set item (all properties, of quantity is 0 is a remove)

Il frigo ha due property:

* led color
* lcd string

Il client e le things hanno delle property obbligatorie:

* id con valore client indica che il messaggio sta venendo spedito da un client se è una thing allora non ha questo campo
* thingid identifica l'id della thing se è una thing altrimenti se è un client identifica la thing con cui si vuole comunicare
* action identifica la action che si vuole eseguire sulla thing o sul client


# Cloud Server

Il protocollo per parlare con il cloud server e' un semplice json su websocket.

Ogni messaggio da parte di un client deve contenere due property:
* "client-id": indica che questo messaggio viene da un client (in realta' il server non guarda l'id, gestisce tutti i client allo stesso modo)
* "thing-id": indica la thing a cui si riferisce il messaggio:
  - se viene dal client, la thing a cui e' destinato
  - se viene da una thing, indica che thing e'

La sola funzione del server e' fare da router:
- se un messaggio viene da un client, viene mandato alla thing richiesta
- se un messaggio viene da una thing, viene mandato a tutti i client (per semplicita', per ora...)
