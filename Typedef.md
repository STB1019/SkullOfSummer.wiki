> **Fonte** : WG14/N1256 Committee Draft — Septermber 7, 2007 ISO/IEC 9899:TC3 (ISO 31−11, ISO/IEC 646, ISO/IEC 2382−1:1993, ISO 4217, ISO 8601, ISO/IEC 10646,  IEC 60559:1989)[Link](http://www.open-std.org/jtc1/sc22/wg14/www/docs/n1256.pdf)

La keyword `typedef` non crea alcun nuovo tipo di variabile, ma ne rinomina uno specifico (creandone un sinonimo) al fine di migliorare la leggibilità del codice  e, alla bisogna, rendere portabile l'algoritmo rispetto alla tipologia di dato trattato.

# Sintassi

> **typedef** _tipo da rinominare_ _identificativo_**;**

Ciascun identificativo è univoco: non è permessa l'omonimia.

## Esempio

    ...
    typedef long int intero;
    long int a=4294967295;
    intero b=1;
    printf("%u + %u = %u",a,b,a+b);
    ...

Di fatto `a` e `b` sono del medesimo tipo e non differiscono per alcunché se non che, qualsiasi dichiarazione di variabile successiva sarà certamente più comoda e pratica, utilizzanto `intero` anziché `long int`.

# Leggibilità

Il vantaggio implicito di `typedef` è palese utilizzando tipi di dato più complessi:

    typedef struct anagrafe{
        char nome[255],cognome[255];
    };  
    ...
    struct anagrafe user_1;
    ...
    strcpy(user_1.nome,"Gastaldo");
    ...

In un secondo momento, posso liberamente modificare la mia struttura, purché definisca quest'ultima con l'identificativo `subject`:

    typedef struct {
       char nome[120],cognome[120];
       char indirizzo[255],citta[255],provincia[255],regione[255],nazione[255];
    }subject;
    ...
    subject user_1;
    ...
    strcpy(user_1.nome,"Gastaldo");
    ...

**Vantaggio:** anziché utilizzare `struct anagrafe` per la dichiarazione di nuove variabili, è più conveniente usare `subject` avendo dichiarato precedentemente `typedef struct {...} subject`.

**Vantaggio:** l'aggiunta di nuovi attributi, non implica la modifica di quelli preesistenti; pertanto è possibile espandere la struttura con maggior facilità, senza compromettere la validità del codice esistente.

# Compatibilità

In virtù della leggibilità del codice, `typedef` è estremamente comodo con tipologie di dato simili (per non dire identiche).

## Stessa tipologia

Di seguito dichiariamo due sinonimi per la medesima struttura

    typedef struct {int value;} primo;
    typedef struct {int value;} secondo;
    ...
    primo a;
    secondo b;
    ...
    a.value=5;
    b.value=6;
    printf("%d",a.value+b.value); //11

La dichiarazione del sinonimo `secondo` può essere scritta riutilizzando `primo`, e non cambierebbe alcunchè all'interno del programma.

## Puntatori

Il `typedef` è estremamente interessante in combinazione ai puntatori.

    typedef struct collection list;
    typedef *list p_list;
    ...
    collection tree,*pointer_tree;
    p_list pointer=&tree;
    *pointer_tree=&tree;
    ...

L'utilizzo di `p_list` anziché di `*pointer_tree` favorisce la leggibilità (banale) ed ancor di più in caso ricorsivo di puntatori a puntatori.

    typedef struct collection list;
    typedef *list p_list;
    ...
    collection tree,*pointer_tree,**pointer_pointer_tree;
    p_list pointer=&tree,*p_pointer;
    *pointer_tree=&tree;
    ...
    **pointer_pointer_tree=&pointer_tree;
    *p_pointer=&pointer;
    ...

# Dark Side

Alcuni esempi di che cosa sia possibile fare con il `typedef`. Tali frammenti di codice sono puramente dimostrativi.

## Funzioni
Definita una funzione (anche solo la sua firma), tramite `typedef` è possibile definire un sinonimo, al fine di rendere "portabile" le chiamate della funzione all'interno del programma.

    void check(char *,char *,int *);
    ....
    typedef void (*g)(char *,char *, int *);
    g eq=&check;
    ....
    eq("string_1","string_2",res);
    check("string_1","string_2",res);
