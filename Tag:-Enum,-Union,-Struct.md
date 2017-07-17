Tutte le dichiatazioni di `struct`, `union` e tutti i tipi numerabili (come `enum`) che sono dotati dello stesso scope ed usano lo stesso tag, indicano la dichiarazione del medesimo tipo. La dichiarazione del tipo di dato è incompleta sino alla chiusura della graffa, che conclude la lista di attributi.

**Ciascuna di queste dichiarazioni, non dovrebbe contenere al suo interno una ulteriore dichiarazione di ulteriori Tag**. _Ma è possibile utilizzare come attributi, puntatori a tali strutture_.

## Vincoli

1. Un tipo specifico deve essere dichiarato al più una sola volta.
2. Se due dichiarazioni che utilizzano lo stesso tag per dichiarare lo stesso tipo, allora necessariamente devono entrambe utilizzare una delle seguenti keyword `struct`, `union` o `enum`.

# Enum

`enum` permette di dichiarare _enumeration_, ovvero un array composto da _enumeratori_, a cui viene assegnato un valore intero specifico. Tale valore può essere assegnato esplicitamente, oppure implicitamente associando il valore numerico successivo al precedente enumeratore.
> **enum** _nome-enumerations_ **{**_nome-enumeratore-0_**,**_nome-enumeratore-1_**,**_..._**}**

## Dichiarazione implicita, esplicita e mista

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

_Spiegazione plausibile_ [ref](https://stackoverflow.com/a/42182558)

> I'm assuming that when you say "my particular hardware", you are referring to an Intel processor using SSE floating point. But in fact, that architecture has a different rule, according to the Intel® 64 and IA-32 Architectures Software Developer's Manual. Here's a summary of Table 4.7 ("Rules for handling NaNs") from Volume 1 of that documentation, which describes the handling of NaNs in arithmetic operations: (QNaN is a quiet NaN; SNaN is a signalling NaN; I've only included information about two-operand instructions)
> * SNaN and QNaN
>   * x87 FPU — QNaN source operand.
>   * SSE — First source operand, converted to a QNaN.
> * Two SNaNs
>   * x87 FPU — SNaN source operand with the larger significand, converted to a QNaN
>   * SSE — First source operand, converted to a QNaN.
> * Two QNaNs
>   * x87 FPU — QNaN source operand with the larger significand
>   * SSE — First source operand
> * NaN and a floating-point value
>   * x87/SSE — NaN source operand, converted to a QNaN.

> SSE floating point machine instructions generally have the form op xmm1, xmm2/m32, where the first operand is the destination register and the second operand is either a register or a memory location. The instruction will then do, in effect, xmm1 <- xmm1 (op) xmm2/m32, so the first operand is both the left-hand operand of the operation and the destination. That's the meaningof "first operand" in the above chart. AVX adds three-operand instructions, where the destination might be a different register; it is then the third operand and does not figure in the above chart. The x87 FPU uses a stack-based architecture, where the top of the stack is always one of the operands and the result replaces either the top of the stack or the other operand; in the above chart, it will be noted that the rules do not attempt to decide which operand is "first", relying instead on a simple comparison.
> Now, suppose we're generating code for an SSE machine, and we have to handle the C statement:

    a = b + c;

> where none of those variables are in a register. That means we might emit code something like this: (I'm not using real instructions here, but the principle is the same)

    LOAD  r1, b  (r1 <- b)
    ADD   r1, c  (r1 <- r1 + c)
    STORE r1, a  (a  <- r1)

> But we could also do this, with (almost) the same result:

    LOAD  r1, c  (r1 <- c)
    ADD   r1, b  (r1 <- r1 + b)
    STORE r1, a  (a  <- r1)`

> That will have precisely the same effect, except for additions involving NaNs (and only when using SSE). Since arithmetic involving NaNs is unspecified by the C standard, there is no reason why the compiler should care which of these two options it chooses. In particular, if r1 happened to already have the value c in it, the compiler would probably choose the second option, since it saves a load instruction. (And who is going to complain? We all want the compiler to generate code which runs as quickly as possible, no?)
>So, in short, the order of the operands of the ADD instruction will vary with the intricate details of how the compiler chooses to optimize the code, and the particular state of the registers at the moment in which the addition operator is being emitted. It is possible that this will be effected by the use of a union, but it is equally or more likely that it has to do with the fact that in your code using the union, the values being added are arguments to the function and therefore are already placed in registers.
>Indeed, different versions of gcc, and different optimization settings, produce different results for your code. And forcing the compiler to emit x87 FPU instructions produces yet different results, because the hardware operates according to a different logic.

# Struct
_coming soon_