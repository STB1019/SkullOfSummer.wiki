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
L'ultimo esempio è corretto, **ma solo se** `getIncrementalID` è **idempotente** (non ha effetti collaterali).

In generale la macro programming è tutta questa: essa consiste nel costruire funzioni macro che possano essere usate per semplificare il codice sorgente. 

Riferimenti
===========

1. manuale delle macro gcc. Qui c'è tutto quello che vi serve per capire l'argomento: https://gcc.gnu.org/onlinedocs/cpp/Macros.html;