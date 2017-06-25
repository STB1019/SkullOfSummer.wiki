Reference: ISO/IEC 9899 T3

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

    typedef struct {
        char nome[255],cognome[255];
    }subject;  
    ...
    subject user_1;
    ...
    strcpy(user_1.nome,"Gastaldo");
    ...

In un secondo momento, posso liberamente modificare la mia struttura, purché definisca quest'ultima con l'identificativo `subject`:

    typedef struct **anagrafe**{
       char nome[120],cognome[120];
       char indirizzo[255],citta[255],provincia[255],regione[255],nazione[255];
    }subject;
    ...
    subject user_1;
    ...
    strcpy(user_1.nome,"Gastaldo");
    ...

**Vantaggio:** posso ampliare la struttura, senza modificare alcunché sia stato definito in precedenza per gli attributi preesistenti.

# Dark Side

Alcuni esempi di che cosa sia possibile fare con il `typedef`. Tali frammenti di codice sono puramente dimostrativi.