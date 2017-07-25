# Direttive Al Preprocessore

Come già visto nelle altre pagine della wiki, il preprocessore è un componente 
ausiliario al compilatore che rende la fase di scrittura del codice piu agevole
ai programmatori. Di fatto si permette di direzionare il compilatore verso il risultato
desiderato. Sono alla base della macro-programming e si rivelano molto utili, specie
all'aumentare della complessità, dimensione e dispersione del codice.

Sono presenti esempi della direttiva #define nelle altre pagine della wiki, un breve ripasso:

    #define PROGRAM int main(){ printf("Hello World");}

Quando questa direttiva viene richiamata in un sorgente, il preprocessore 
si occuperà di sostituire il contenuto al nome richiamato.
Di fondamentale importanza l'attenzione all'uso, se si dovesse sostituire

#define MAX(x,y) x>y?x:y;

in una condizione if

...
if(MAX(var1,var2)>57)
...

si incapperebbe in un errore di compilazione.

Come visto le direttive iniziano sempre per "#", inoltre terminano alla prima sequenza "\n" trovata ed è 

### Compilazione condizionale

Altri esempi di direttive sono quelle che permettono la compilazione condizionale:
può infatti presentarsi l'esigenza di compilare il proprio programma sotto determinate condizioni ad esempio la presenza o meno di macro dichiarate o altre dipendenze specifiche.
#ifndef, #if e le rispettive #else, #elif sono specifiche per questo compito.

ESEMPIO

Quando la condizione all'interno della direttiva non si verifica, il preprocessore
informa il compilatore di saltare il blocco di codice che segue la direttiva fino ad #endif.

# Guardie

Un problema di notevole importanza è quello della "eredità multipla":
Si supponga di definire uno o più header che implementano la stessa macro

    //file myheader.h
    #define NUMBER 59

    //file anotherHeader.h
    #define NUMBER 70

    //file mySource.c
    #include "myheader.h"
    #include "anotherHeader.h"

si genera un errore di compilazione dovuto al fatto che la macro NUMBER è stata inclusa due volte.
gli header qui sopra devono essere corretti:

    #ifndef NUMBER
     #define NUMBER 59
    #endif

che è un esempio di quelle che in C sono dette _guardie_



Le direttive #PRAGMA definiscono azioni specifiche per il compilatore, come ad esempio
startup
exit

La prima funzione verrà eseguita per prima all'avvio del programma(ad esempio un prompt in caso argv sia null),
la seconda verrà eseguita prima del termine del programma,ad esempio per assicurare un salvataggio.

la notazione __attribute__((constructor)) è necessaria per compilare con GCC,
vi sono alcune #PRAGMA supportate su più compilatori(GCC, Clang, Pelles), come
#PRAGMA once
che fondamentalmente è una guardia.
Per altre, come le due sopra, é necessaria una adeguata sintassi.
Informazioni,uso e sintassi sulle pragma sono rintracciabili nelle documentazioni ufficiali

Come già spiegato, il preprocessore opera sul codice sorgente per poi passarlo al compilatore, 
nel caso di gcc è possibile visualizzare il suo output utilizzando il comando

gcc -E miosorgente.c
