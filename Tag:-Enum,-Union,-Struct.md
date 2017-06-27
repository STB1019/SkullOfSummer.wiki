Tutte le dichiatazioni di `struct`, `union` e tutti i tipi numerabili (come `enum`) che sono dotati dello stesso scope ed usano lo stesso tag, indicano la dichiarazione del medesimo tipo. La dichiarazione del tipo di dato è incompleta sino alla chiusura della graffa, che conclude la lista di attributi.

**Ciascuna di queste dichiarazioni, non dovrebbe contenere al suo interno una ulteriore dichiarazione di ulteriori Tag**. _Ma è possibile utilizzare come attributi, puntatori a tali strutture_.

## Vincoli

1. Un tipo specifico deve essere dichiarato al più una sola volta.
2. Se due dichiarazioni che utilizzano lo stesso tag per dichiarare lo stesso tipo, allora necessariamente devono entrambe utilizzare una delle seguenti keyword `struct`, `union` o `enum`.

# Enum

`enum` permette di dichiarare _enumeration_, ovvero un array composto da _enumeratori_, a cui viene assegnato un valore intero specifico. Tale valore può essere assegnato esplicitamente, oppure implicitamente associando il valore numerico successivo al precedente enumeratore.
> **enum** _nome-enumerations_ **{**_nome-enumeratore-0_**,**_nome-enumeratore-1_**,**_..._**}**

##Dichiarazione implicita, esplicita e mista

È possibile assegnare dei valori specifici ai singoli enumeratori e, successivamente lasciare che sia il compilatore ad associare ai restanti enumeratori, i valori successivi.

_Dichiarazione esplicita del valore degli enumeratori_

    enum numerations_esplicita {a=30,b=11,c=34,d=27,e=4};
    ...
    printf("%d %d %d",a,b,c);       //30 11 34
    ...

_Dichiarazione implicita del valore degli enumeratori_

    enum numerations_implicita {a,b,c,d,e};
    ...
    printf("%d %d %d",a,b,c);      //0 1 2
    ...

_Dichiarazione mista_

    enum numerations_implicita {a,b=14,c,d=-2,e};
    ...
    printf("%d %d %d %d %d",a,b,c,d,e);      //0 14 13 -2 -1
    ...


## Leggibilità

Come visto per i `typedef` ([wiki](https://github.com/STB1019/SkullOfSummer/wiki/Typedef)), l'uso degli enum aumenta notevolmente la leggibilità del codice, ed ancor di più la sua _manutenibilità_.

# Union

`union` permette di definire una struttura dati specifica: è possibile salvare al più il valore di uno solo dei suoi attributi. Una variabile definita definita come `union` è sufficiente per contenere il più grande tra i suoi attributi. 
Un puntatore ad una variabile `union`, opportunamente convertito, punta a ciascuno dei suoi attributi.

> **union** _nome-union_ {
>      _dichiarazione variabile a_;
>      _dichiarazione variabile b_;
>      _dichiarazione variabile c_;
> };

## Esempio

    union val{
       int a[2];
       float b;
       char c[2];
    };
    ...
    union val prova;
    ...
    prova.a[0]=1;
    printf("%d %d %f %c=%d %c=%d\n",prova.a[0],prova.a[1],prova.b,prova.c[0],prova.c[0],prova.c[1],prova.c[1]);
    prova.a[1]=2;
    printf("%d %d %f %c=%d %c=%d\n",prova.a[0],prova.a[1],prova.b,prova.c[0],prova.c[0],prova.c[1],prova.c[1]);
    prova.b=0.1234;
    printf("%d %d %f %c=%d %c=%d\n",prova.a[0],prova.a[1],prova.b,prova.c[0],prova.c[0],prova.c[1],prova.c[1]);
    prova.c[0]='A';
    printf("%d %d %f %c=%d %c=%d\n",prova.a[0],prova.a[1],prova.b,prova.c[0],prova.c[0],prova.c[1],prova.c[1]);
    prova.c[1]='B';
    printf("%d %d %f %c=%d %c=%d\n",prova.a[0],prova.a[1],prova.b,prova.c[0],prova.c[0],prova.c[1],prova.c[1]);

_Questo è l'output_

    1 0 0.000000 =1 =0
    1 2 0.000000 =1 =0
    1039972644 2 0.123400 $=36 \271=185
    1039972673 2 0.123400 A=65 \271=185
    1039942209 2 0.123173 A=65 B=66

## Dark Side

Codice curioso  

### 5 Linee diverse
    ...
    union
    {
        int j;
        float f;
        unsigned int i;
    } u;
    
    u.f = 3.0f;
    for(int i=0;i<5;i++){
        printf("As integer: %d %08x As float: %f %08x\n",u.i, u.i,u.f,u.f);
    }
    ....

_output differente_


    union
    {
        int j;
        float f;
        unsigned int i;
    } u;
    
    u.j = 3.0f;
    for(int i=0;i<5;i++){
        printf("As integer: %d %08x As unsigned integer: %d %08x As float: %f %08x\n",u.j,u.j, u.i, u.i,u.f,u.f);
    }

_Spiegazione plausibile_ [incipit](https://stackoverflow.com/a/42182558)
# Struct
_coming soon_