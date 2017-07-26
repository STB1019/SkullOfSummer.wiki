In progetti complessi, dove occorre implementare diverse funzionalità per poter offrire un set specifico di servizi, risulta comodo suddividere in più file l'intero programma. Tali suddivisioni prendono il nome di _Moduli_, del tutto indipendenti gli uni dagli altri.

Lo sviluppatore ha a disposizione due tipologie di file in cui poter distribuire il codice: l'**header** file, caratterizzato dall'estensione `.h` ed ulteriori file `.c`. _De facto_ si utilizza l'header file per dichiarare, lasciando al file c il compito di assegnare valori (nel caso di variabili) o definire la funzionalità (nel caso delle funzioni).

## Bon-ton dell'Header

Durante l'implementazione, non è sempre facile mantenere uno stile corretto e coerente; specie durante la suddivisione dei moduli per le varie cartelle del nostro programma. Pertanto, ecco in [soccorso l'articolo scritto da Michael Barr](http://embeddedgurus.com/barr-code/2010/11/what-belongs-in-a-c-h-header-file/):

* __Un header, un modulo__ Solo così è possibile mantenere l'indipendenza tra i moduli. Pertanto ogni modulo deve implementare una singola funzionalità del sistema.

* __Prototipi di funzioni pubbliche__ Come in altri linguaggi, è buona norma adottare una nomenclatura completa (ma prolissa), per le funzioni pubbliche (ovvero quelle prive dell'attributo `static`). _Ad es. nel file header io.h, potrebbe aver protipi come `io_build()`,`io_cast_integer()`,`io_display_refresh()` o`io_pointer_reader()`, etc._

* __Black Box__ Non devono esistere riferimenti ad altri moduli impliciti; il solo ed unico modo per recuperare funzioni di altri moduli è attraverso l'inclusione del rispettivo file header.

* __Non solo prototipi__ Per alcune funzioni conviene esplicitarne il corpo direttamente nel file header, purché si rispettino le seguenti indicazioni ([suggerimento da parte di Michale Barr](http://embeddedgurus.com/barr-code/2011/03/do-inline-function-bodies-belong-in-c-header-files/)):
  * La funzione è utilizzata solo ed esclusivamente all'interno di altre funzioni prototipate dal file header.
  * La funzione è privata
  * La funzione rende più snello e facile da leggere il codice

* __`extern` è l'ultima scelta__ Se fosse necessario utilizzare l'attributo `extern` per rendere accessibile una variabile al di fuori del suo modulo, _allora è necessario rivedere il codice sviluppato_. 

> **Commento** Come Studenti, riteniamo necessario vietare l'uso dell'extern per aumentare la qualità di progettazione del software. Riteniamo che il solo caso in cui riteniamo opportuno utilizzare tale attributo, sia dovuto all'inclusione di moduli il cui stesso inserimento nel programma in progettazione, potrebbe comportare malfunzionamenti e/o problematiche di compatibilità (o permessi) specifici.

* __`static` è la prima opzione__ Le variabili "private", non accessibili al di fuori del modulo devono implementare l'attributo `static`. 

* _Dati strutturati_ L'header deve contenere solo il riferimento alla struttura, senza che vi sia alcuna specifica di questa. Pertanto non vi sarà mai `struct { .. } asd;`, lasciando che la specifica sia data in input da terzi. Piuttosto, nell'header sarà opportuno inserire un suo sinonimo `typedef struct foo mod_k_tipo`, rispettando la convenzione di indicare l'appartenenza.



