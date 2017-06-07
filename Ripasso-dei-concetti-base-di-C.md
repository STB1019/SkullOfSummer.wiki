Introduzione
============

In questa sezione si andranno a ripassare tutti i concetti basilari di C. Il ripasso serve a rispolverare concetti che già dovreste sapere, giusto per essere sicuri di avere delle basi comuni.

Funzione main
-------------

La main function è quella funzione da cui il computer parte ad eseguire il programma. In un eseguibile, ci può essere uno ed una sola funzione chiamata `main`. Normalmente `main` ha il seguente *prototipo*:

`int main(const int argc, const char* args[]);`

dove:

* `int` è il tipo di ritorno del main e rappresenta il valore che verrà ritornato dall'esecuzione dell'eseguibile (se siete in bash questo valore verrà salvato in `$?`). Solitamente rappresenta l'exit status della vostra applicazione. 0 solitamente indica che il programma è terminato correttamente. Valori diversi da 0 indicano in generale un errore;
* argc indica il numero di stringhe separate da almeno un " " nella riga di comando **più 1**;
* args contiene le stringhe date in pasto al programma **più il comando eseguito per lanciare il programma stesso**;

Per esempio:

    int main(int argc, const char* args[]) {
        printf("%d\n", argc);
        for (int i=0; i<argc; i++) {
            printf("%d %s\n", i, args[i]);
        }
        printf("DONE\n");
    }

Eseguito tramite:

    ./a.out ciao bello 5

Darà il seguente output:

    4
    0 ./a.out
    1 ciao
    2 bello
    3 5
    DONE

Funzioni
--------

In C una funzione è un insieme ordinato di istruzioni con degli input ed al più un output:

![](https://makeuseof.com/wp-content/uploads/2011/10/a-function.png?x73577)

Ogni funzione ha un nome; ogni input e l'output possiedono un particolare tipo. Per esempio:

    int sum(int a, int b) {
        return a + b;
    }

la funzione ha come nome "sum", possiede 2 input, uno chiamato "a" di tipo "int" ed uno chiamato "b" di tipo "int". "sum" ritorna un valore di tipo "int".

E' possibile chiamare la funzione usando la seguente sintassi:

    int five = 5;
    int ten = 10;
    int result = sum(five, ten); //result vale 15

Importante: Ogni parametri di input viene passato alla funzione **per valore**. Ciò significa che i valori delle variabili iniettate in "sum" ("five" e "ten") vengono copiate brutalmente nelle variabili temporanee "a" e "b":

1. viene creata in memoria una variabile di tipo "int" chiamata "a";
2. viene creata in memoria una variabile di tipo "int" chiamata "b";
3. il contenuto della variabile "five" viene travasato nella variabile "a";
4. il contenuto della variabile "ten" viene travasato nella variabile "b";
5. viene eseguita la funzione "sum";

La modifica del valore delle variabili "a" e "b" quindi non ha effetti al di fuori della funzione. Quindi:

    int fakeSum(int a, int b) {
        a = 100;
        return a + b;
    }

"a" all'interno della funzione varrà 100 dopo l'assegnamento, ma "five" sarà sempre uguale a 5!

Interazione con l'utente
------------------------

### stampa su console ###

Per stampare informazioni sullo schermo si utilizza la funzione `printf`:

    printf("Hello world!\n"); //stampa la stringa "Hello world!", quindi va a capo

`printf` è una variadic function, quindi accetta un numero indefinito di input (basta che il numero di input sia compatibile con il numero di "%" presenti nella prima stringa). Per esempio:

    printf("Hello %s %s! The sum of %d and %d is %d!\n", "Marco", "Rossi", 2, 4, sum(2, 4));

### Lettura da console ###

Molti potrebbero voler usare `scanf`, ma essa ha una potenziale pericolosità quando si effettuano conversioni stringa-intero automatiche. `fgets` è un'alternativa molto più sicura:

    #include <stdio.h>
    #include <stdlib.h>
    #define BUFFERSIZE 100

    int main(const int argc, const char* args[]) {
        char buffer[BUFFERSIZE];
        int yourAge;
        int yourWeight;
        if (fgets(buffer, BUFFERSIZE , stdin) == NULL) {
             fprintf(stderr, "Can't read from command line!\n");
        }
        //now buffer contains the line requested. If you want you can use sscanf to safely perform conversions (if you need them)
        if (sscanf(buffer, "%d %d", &yourAge, &yourWeight) != 2) { //2 perché gli argomenti da convertire sono 2
            fprintf(stderr, "Error while trying to convert age and weight from your line!");
        }

        printf("age: %d weight: %d\n", yourAge, yourWeight);
        
    }

Puoi provare te stesso: grazie a questo meccanismo inserendo "12 13" tutto funziona perfettamente, mentre cose del tipo "1213" o "qw12 13" vengono identificate subito ed il buffer non viene sporcato!

Tipi
----

Abbiamo parlato di variabili. Ogni variabile ha un tipo. Un tipo permette al compilatore di capire quali sono i possibili valori che una variabile può avere. Per esempio una variabile `int`  non può essere assegnata a "5.6" (in questo modo si possono intercettare molti più errori!). Una variabile può essere di uno ed un solo tipo. Una informazione **importantissima** che il tipo invia è che dal tipo (e solo dal tipo) è possibile ricavare quanti byte quella variabile occupa in memoria (puoi scoprirlo attraverso `sizeof` oppure l'header `<stdint.h>`): tieni a mente questo fatto per capire meglio i **puntatori**.
I tipi possono essere **primitivi** o **strutturati**. Per esempio:

| tipo                             |   tipologia   | lunghezza (B)*    |esempio                             |
|:--------------------------------:|:-------------:|:-----------------:|------------------------------------|
|char                              | primitivo     | **1**             | char a = 3;                        |
|short                             | primitivo     | 2                 | short a = 5;                       |
|int                               | primitivo     | 4                 | int a = 5;                         |
|long                              | primitivo     | 8                 | long a = 6;                        |
|unsigned char                     | primitivo     | **1**             | char a = 3;                        |
|unsigned short                    | primitivo     | 2                 | short a = 5;                       |
|unsigned int                      | primitivo     | 4                 | int a = 5;                         |
|unsigned long                     | primitivo     | 8                 | long a = 6;                        |
|float                             | primitivo     | 4                 | float a = 5.6;                     |
|double                            | primitivo     | 8                 | double a = 5.6;                    |
|long double                       | primitivo     | 16                | double a = 5.6;                    |
|struct Foo{ int a; int b;}        | strutturato   | 4 + 4             | struct Foo foo = {4,5};            |

Notare che **C99** non specifica la dimensione dei tipi primitivi (non specifica nemmeno il numero di bit in un byte!). L'unica certezza è che `char` è un byte, e che `char <= short <= int <= long`.

I tipi strutturati sono `struct`, `enum` e `union`.

Modificatori di flusso
----------------------

I modificatori di flusso ti permettono di modificare la sequenza delle istruzioni che il programma esegue.

### If ###

La condizione è un'espressione booleana. Se la condizione è diversa da 0 allora il programma eseguirà solo le istruzioni in *ALPHA*, altrimenti eseguiraà solo le istruzioni in *BETA*. **Ricorda: in C lo 0 è "Falso" mentre ogni altro numero è "Vero"**.

    if (condizione) {
        //ALPHA: codice da eseguire se la condizione è vera
    } else {
        //BETA: codice da eseguire se la condizione è falsa
    }

Puoi scrivere `elseif` in questo modo:

    if (condizione1) {
        ...
    } else if (condizione2) {
        ...
    } else if (condizione3) {
        ...
    } else {
        ...
    }

### While ###

Il ciclo `while` esegue una lista di istruzioni fino a che la condizione non diventa falsa (quindi 0):

    while (condizione) {
        ...
    }

Esiste anche il ciclo `do while` che la stessa identica cosa tranne che è assicurato che il ciclo venga eseguito **almeno una volta**:

    do {
        ...
    } while (condizione);

Quando la condizione è falsa (o 0) il computer esce dal ciclo.

### For loop ###

Il `for loop` è sintatticamente definito in questo modo:

    for (statements1; expression1; statements2) {
        ...
    }



Riferimenti
===========

* Cosa è una funzione: https://www.tutorialspoint.com/cprogramming/c_functions.htm;
* Perché scanf non è sicura: https://stackoverflow.com/questions/2430303/disadvantages-of-scanf#answer-2430978;
* Dimensioni dei tipi primitivi: https://stackoverflow.com/a/1738591/1887602;
* Problemi causati da diversi `sizeof` di interi: https://stackoverflow.com/questions/28469893/how-to-know-the-size-of-primitive-types-in-c-in-different-architectures-before-p;










