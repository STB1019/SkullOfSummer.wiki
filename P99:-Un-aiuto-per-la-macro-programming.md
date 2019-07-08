Introduzione
============

La macro programming può essere vista come un modo per effettuare "code generation", ossia programmi che creano **codice sorgente**, anziché eseguibile. Per esempio, la macro:

```
#define _CAT(x, y) x ## y
#define CAT(x,y) _CAT(x, y)
#define GENERATE_LIST_CELL(type) \
struct CAT(type, _cell) { \
    type payload; \
    struct CAT(type, _cell)* next; \
}
```

permette di generate strutture che possono essere utilizzate in una "forward list":

```
GENERATE_LIST_CELL(int)
struct int_cell {
    int payload;
    struct int_cell* next;
}

GENERATE_LIST_CELL(long)
struct long_cell {
    long payload;
    struct long_cell* next;
}
```

La programmazione macro è potente, ma a volte mentre la si usa si vorrebbe avere a disposizione delle funzioni che normalmente non si sa. Un esempio è ottenere il numero di argomenti all'interno di una macro variadica:

```
FOO(1,2,3,4) # return 4
FOO(a, b, c, d, e) # return 5
FOO() # return 0
```

**P99** è un progetto opensource essenziale se si vuole utilizzare al massimo la macro programming.

P99
===

P99 è un progetto disponibile:

 - su [github](https://github.com/jweyrich/p99)
 - la cui documentazione è disponibile presso [documentazione p99](http://p99.gforge.inria.fr/p99-html/)

P99 è un progetto enorme, ma noi discuteremo soltanto di alcuni funzioni particolarmente utili.

Gestione delle macro variadiche
-------------------------------

Uno dei principali usi di P99 

