Introduzione
============

In questa sezione si andranno ad imparare i concetti relativi alla macro programming, una sezione non banale del linguaggio C. La macro programming sfrutta il comando del preprocessore `#define` per poter programmare in maniera ancora più flessibile rispetto alla normalità. Con la *macro programming* è possibile evitare di copia-incollare blocchi di codice simili ma non identici, blocchi di codice che normalemente non sarebbe possibile comprimere in una funzione.

Come funziona
=============

La base della macro programming è il `#define`. Tramite esso è possibile, normalmente, definire costanti usate in tutto il codice. Per esempio:

    #define BUFFER_SIZE 1000
    char buffer[BUFFER_SIZE];

Una macro è una stringa che, in fase di preprocessing, viene sostituita in maniera cieca con il corrispettivo valore. Nell'esempio di prima il preprocessore ogni volta che vede nel codice sorgente la stringa "BUFFER_SIZE" la sostituirà con la stringa "1000". Non esiste il concetto di tipo, né di funzione, né di altro.

Le macro vengono sostituite durante la **fase di preprocessing**. Quindi, quando viene evocato il compilatore vero e proprio, le macro sono già state sostituite con il corrispettivo valore. Per esempio il compilatore vedrà solo:

    char buffer[1000];

Siccome la *macro programming* è eseguita dal **preprocessore**, è importante capire che in essa non c'è alcun concetto di variabili, costanti, tipi o quant'altro; la macro programming è solo la copia bruta di pezzi di stringhe in altre stringhe. Non importa se esse siano o meno sintatticamente corrette con il C: a quello ci pensa il compilatore, non il preprocessore.

Per esempio:

    #define BUFFER_SIZE amicoBello!?
    char buffer[BUFFER_SIZE];

sorpassa con successo la fase di preprocessing, ma la fase di compilazione sarà piena di errori.

Macro funzioni
--------------

La base della macro programming sono le **function-like macros**. Esse sono macro parametrizzate. Per esempio:

    #define MAX(a, b) a > b ? a : b

Supponiamo che nel codice sorgente questa macro sia stata usata con diversi parametri. La tabella mostra cosa il preprocessore sostituisce:

| macro nel codice sorgente | valore di a | valore di b        | stringa che il preprocessore sostituisce nel codice |
|---------------------------|:-----------:|:------------------:|-----------------------------------------------------|
|MAX(4,5)                   | 4           | 5                  | 4 > 5 ? 4 : 5                                       |
|MAX(10.5, 6)               | 10.5        | 6                  | 10.5 > 6 ? 10.5 : 6                                 |
|MAX(int, 6)                | int         | 6                  | int > 6 ? int : 6                                   |
|MAX(6, cosa)               | 6           | cosa               | 6 > cosa ? 6 : cosa                                 |
|MAX(6, &grafo->node[5]     | 6           | &grafo->node[5]    | 6 > &grafo->node[5] ? 6 : &grafo->node[5]           |
|MAX(6, getIncrementalID(7) | 6           | getIncrementalID(7)| 6 > getIncrementalID(7) ? 6 : getIncrementalID(7)   |

Puoi ben capire che il primo ed il secondo esempio sono corretti; il terzo esempio darà un evidente errore in fase di compilazione. Il quarto esempio funzionerà **solo** se lo sviluppatore ha definito una variabile chiamata "cosa". Il quinto esempio funzionerà solo se esisterà una variabile "grafo" su cui è possibile applicare le operazioni (&, ->, node, [5]).
L'ultimo esempio è corretto, **ma solo se** `getIncrementalID` è **idempotente** (non ha effetti collaterali) (vedi più avanti).

In generale la macro programming è tutta questa: essa consiste nel costruire funzioni macro che possano essere usate per semplificare il codice sorgente.

Giusto per semplicità, volendo è possibile estendere il `#define` di una funzione macro su più righe, facendo in modo che l'ultimo carattere della linea sia `\`, ad esempio:

    #define MAX(a,b)  \
        return a > b  \
            ? a       \
            : b

L'ultima riga **non** deve avere `\`.

Pitfalls
--------

Una cosa apparentemente semplice come la macro programming nasconde in realtà incredibili insidie nascoste. Ne vediamo le più importanti.

### Duplication of side effects ###

Consideriamo la nostra macro:

    #define MAX(a,b) a > b ? a : b

ed applichiamo al codice sorgente:

    MAX(1, getIncrementalID())

dove `getIncrementalID` è:

   int getIncrementalID() {
       static int id = 0;
       id++;
       return id;
   }

Questa è una funzione **con** effetti collaterali, nel senso che la sua esecuzione con gli stessi parametri di ingressi da effetti collaterali (in questo caso la variabile statica `id` aumenta sempre):

    getIncrementalID(); //da 1
    getIncrementalID(); //da 2
    getIncrementalID(); //da 3

In questo caso eseguire la macro darà il risultato 2! Perché? Perché la macro viene espansa in:

    1 > getIncrementalID() ? 1 :  getIncrementalID()

La prima volta `getIncrementalID()` darà 1, `1 > 1` sarà falso; ciò implica che verrà scelto come valore di ritorno `getIncrementalID()`, che però ora darà 2. Bisogna quindi stare attenti al fatto che l'input di una macro potrebbe essere una **funzione non idempotente**: in questo caso una soluzione è assegnare un valore temporaneo alle variabili:

    #define MAX(a,b) \
        int _a = a;  \
        int _b = b;  \
        return _a > _b ? _a : _b

### precedenze errate ###

Consideriamo sempre la nostra funzione macro `MAX`:

    #define MAX(a,b) a > b ? a : b

Ora, consideriamo questo pezzo di codice:

    printf("%d\n", MAX(5,4));
    printf("%d\n", MAX(5,4)*2);

Se si prova ad eseguirlo, il programma darà il seguente output:

    5
    5

Il primo risultato va bene, mentre il secondo no: noi vogliamo stampare il doppio del massimo tra 4 e 5, ed invece otteniamo il 5. Questa pitfall è causata dal fatto che, nell'espandere la macro, la seconda chiamata diventa:

    printf("%d\n", 5 > 4 ? 5 : 4*2);

Dove il `*2` non è più applicato al massimo, ma solo al 4!
Una soluzione a questo è l'aggiunta di parentesi all'output della funzione `MAX`:

    #define MAX(a,b) (a > b ? a : b)

Anzi, spesso per evitare lo stesso problema negli input, si mettono parentesi anche intorno agli input stessi:

    #define MAX(a,b) ((a) > (b) ? (a) : (b))

Un esempio
----------

la macro `MAX` non è così utile: una banale funzione può benissimo sostituire la macro. Consideriamo un esempio più sensato. 

Supponiamo di avere un buffer di 1000 elementi. Nel nostro programma supponiamo di dover scansionare questo buffer tantissime volte. Scrivere ogni volta un ciclo che lo scansioni è lungo. Quindi vogliamo scrivere una macro che lo "nasconda". Lo possiamo fare per esempio:

    #define ITERATE_BUFFER() \
        for(int i=0; i<1000; i++)

In questo modo possiamo scansionare il buffer in questo modo:

    ITERATE_BUFFER() {
        printf("buffer value is %d = %d\n", i , buffer[i]);
    }

Ok, carino 

Esercizi
--------

1. Scrivi la macro MIN(a,b) che calcola il minimo tra 2 numeri;
2. Supponi di avere un buffer grande 1000. Scrivi una 

Riferimenti
===========

1. manuale delle macro gcc. Qui c'è tutto quello che vi serve per capire l'argomento: https://gcc.gnu.org/onlinedocs/cpp/Macros.html;
2. https://gcc.gnu.org/onlinedocs/cpp/Operator-Precedence-Problems.html#Operator-Precedence-Problems;
3. pitfall delle macro al MIT: http://web.mit.edu/rhel-doc/3/rhel-cpp-en-3/macro-pitfalls.html;
4. Uso delle parentesi nelle macro: https://stackoverflow.com/questions/10820340/the-need-for-parentheses-in-macros-in-c