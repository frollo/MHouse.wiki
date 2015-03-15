Welcome to the MHouse wiki!

Il forno ha queste properties

* current time
* cooking duration (0 vuol dire "spegni")
* cooking target time
* target temperature
* current temperature (RO)
* heater status (bool, on/off, RO)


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
