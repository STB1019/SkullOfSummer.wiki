Reference: ISO/IEC 9899 T3

La keyword `typedef` non crea alcun nuovo tipo di variabile, ma ne rinomina uno specifico (creandone un sinonimo) al fine di migliorare la leggibilità del codice  e, alla bisogna, rendere portabile l'algoritmo rispetto alla tipologia di dato trattato.

# Sintassi

> **typedef** _tipo da rinominare_ _sinonimo_**;**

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

    typedef struct {
        char nome[255],cognome[255];
        //TODO ADD MAGIC NODE
    }subject;  
    ...
    subject user_1,user_2;
    ...