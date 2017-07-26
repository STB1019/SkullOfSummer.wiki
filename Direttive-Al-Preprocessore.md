# Direttive al Preprocessore

Come già visto nelle altre pagine della wiki, il preprocessore è un componente 
ausiliario al compilatore che rende la fase di scrittura del codice piu agevole
ai programmatori. Di fatto permette di direzionare il compilatore verso il risultato
desiderato. Sono alla base della macro-programming e si rivelano molto utili, specie
all'aumentare della complessità, dimensione e dispersione del codice.
## #include
Questa è la direttiva fondamentale che permette di includere file header all'interno del vostro sorgente:

    #include <stdio.h>
    #include <limits.h>
    #include "myHeader.h"

particolare attenzione ai file header non-predefiniti, magari nella stessa cartella del vostro progetto C.
I file header sono utilizzati per dichiarare prototipi di funzioni, macro numeriche, logiche o condizionali, 
allo scopo di rendere più snello il sorgente contenente l'Entry Point, oppure semplicemente per utilizzare
codice scritto da altri(ad esempio l'enorme libreria libgc).
Se ogni header file contiene dichiarazioni e prototipi, ad ognuno di essi è associato un sorgente .c che le implementa(e che include il vostro sorgente)

    //file myHeader.h
    #define Number_Three 3
    int returnThree();


    //file myHeader.c
    #include "myHeader.h"
    int returnThree()
    {
     return Number_Three;
    }

Se i concetti di Header e Sorgenti sono diversi agli occhi di un programmatore, non lo sono dal punto di vista del compilatore dato che è una pura convenzione;
il preprocessore si limita a un copy-paste del contenuto degli header prima della compilazione effettiva.
Attenzione alla sintassi della direttiva: nel caso di GCC `#include <stdio.h>` cercherà l'header specificato nelle cartelle di sistema (su bash è disponibile il comando `locate stdio.h`, solitamente /usr/include).
`#include "myHeader.h"` cercherà invece anche nella working directory, nel path di sistema e nei path specificati dopo l'opzione -i quando richiamate il compiler.


## #define

Sono presenti esempi della direttiva #define nelle altre pagine della wiki, un breve ripasso:

    #define PROGRAM int main(){ printf("Hello World");}

Quando questa direttiva viene richiamata in un sorgente, il preprocessore 
si occuperà di sostituire il contenuto al nome richiamato.
Di seguito un esempio di una macro con parametri:

    #define SQUARE(x)((x)*(x))

Di fondamentale importanza l'attenzione all'uso, se si dovesse sostituire

    #define MAX(x,y) x>y?x:y;

in una condizione if

    ...
    if(MAX(var1,var2)>57)
    ...

si incapperebbe in un errore di compilazione.

Come visto le direttive iniziano sempre per "#", inoltre terminano alla prima sequenza "\n" trovata anche se è possibile 
espanderle su più linee mettendo a fine riga un carattere "\"

## #undef

Può presentarsi l'esigenza di eliminare o ridefinire una macro:

    #undef MYMACRO
    #define MYMACRO 59

Questo esempio autoesplicativo ridefinisce la `MYMACRO` come 59 

## Compilazione condizionale

Altri esempi di direttive sono quelle che permettono la compilazione condizionale:
può infatti presentarsi l'esigenza di compilare il proprio programma sotto determinate condizioni ad esempio la presenza o meno di macro dichiarate o altre dipendenze specifiche.
`#ifndef`, `#if` e le rispettive `#else`, `#elif` (else if) sono specifiche per questo compito.

    #ifdef(MYMACRO)
     #undef MYMACRO
     #define MYMACRO 59
    #else
     #define MYMACRO 59

Quando la condizione all'interno della direttiva non si verifica, il preprocessore
informa il compilatore di saltare il blocco di codice che segue la direttiva fino ad `#endif`.
Un'altro esempio per verificare che una macro sia definita usando la direttiva `#define` è

    #if !defined (MYMACRO)
     #define MYMACRO "Now I'm Defined!"
    #endif

## Guardie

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

che è un esempio di quelle che in C sono dette _guardie_, pattern utile per evitare questa condizione di eredità multipla.

## Direttive Pragma

Le direttive #PRAGMA definiscono azioni **specifiche** per il compilatore, come ad esempio

    #pragma startup __attribute__((constructor)) fun1;
    #pragma exit __attribute__((constructor)) fun2;

    void fun1();
    void fun2();

La prima funzione verrà eseguita per prima all'avvio del programma(ad esempio un prompt in caso argv sia null),
la seconda verrà eseguita prima del termine del programma,ad esempio per assicurare un salvataggio.

la notazione __attribute__((constructor)) è necessaria per compilare con GCC, ma
vi sono alcune #PRAGMA supportate su più compilatori(GCC, Clang, Pelles), come
    
    #PRAGMA once

che è l'equivalente di una guardia.
Per altre, come le due sopra, é necessaria una adeguata sintassi rintracciabili nelle documentazioni ufficiali del proprio compilatore.

## flag -E

Come già visto nelle altre sezioni della wiki è possibile richiamare il proprio compilatore per visionare l'output del preprocessore: nel caso di gcc

    gcc -E mySource.c >> preprocessorOutput__mySource.c

restituisce il sorgente c che verrà usato in fase di compilazione, con tutte le macro sostituite e gli header inclusi(in dipendenza dagli header aggiunti potrebbe risultare più o meno complicato, si provi a includere `<stdio.h>`)

Di seguito un semplice esempio completo:

    //file header.h
    #ifndef number    
    #define number 23
    int returnThree();


    //file headerImplementation.c
    #include "header.h"
    int returnThree(){return 3;}

    //file aSimpleProgram.c
    #include "header.h"
    void main(){return number+returnThree();}

il comando da eseguire è

    gcc -E aSimpleProgram.c headerImplementation.c

e l'output sarà

    # 1 "aSimpleProgram.c"
    # 1 "<built-in>"
    # 1 "<command-line>"
    # 31 "<command-line>"
    # 1 "/usr/include/stdc-predef.h" 1 3 4
    # 32 "<command-line>" 2
    # 1 "aSimpleProgram.c"
    # 1 "header.h" 1
    
    
    int returnThree();
    # 2 "aSimpleProgram.c" 2
    
    void main()
    {
     return 23 +returnThree();
    }
    # 1 "headerImplementation.c"
    # 1 "<built-in>"
    # 1 "<command-line>"
    # 31 "<command-line>"
    # 1 "/usr/include/stdc-predef.h" 1 3 4
    # 32 "<command-line>" 2
    # 1 "headerImplementation.c"
    # 1 "header.h" 1


    int returnThree();
    # 2 "headerImplementation.c" 2

    int returnThree()
    {
     return 3;
    }

Come esercizio, provate a leggere l'output del preprocessore del classico programma helloWorld.
## Fonti

https://www.tutorialspoint.com/cprogramming/c_preprocessors.htm;

https://stackoverflow.com/questions/5904530/how-do-header-and-source-files-in-c-work

https://stackoverflow.com/a/21276389/1887602
