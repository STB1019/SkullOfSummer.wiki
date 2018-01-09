Introduzione
============

`const` è una reserved word particolare in C, che spesso viene scambiata per generare una costante.
In realtà, `const` nasconde molte più insidie che quelle che fa trasparire.

Cosa è const
============

`const` è un **type qualifier** (assieme a `volatile` ed a `restrict`) che afferma che l'oggetto (leggasi valore) associato non può essere modificato tramite una modifica esplicita del suo lvalue (vedi standard 6.7.3).

Ok, è complicato. Andiamo per passi:

Un *lvalue*, informalmente, è il nome della variabile coinvolta, eventualmente accompagnata dagli operatori `[`, `]`, `&`, `++`, `--`, o `*`. Per esempio:

* `pippo` è un lvalue;
* `pippo++` è un lvalue;
* `pippo+3` non è un lvalue;

In generale un espression è un `lvalue` se può stare a sinistra dell `=` durante un assegnamento. Lo standard descrive un lvalue in sezione 6.3.2.1. Possiamo quindi dare una definizione più chiara:

> Quindi una variabile `X` qualificata con `const` **non** può essere modificata tramite un'operazione che coinvolga `lvalue` della variabile `X` stessa.

Per esempio, se `const int a=5`, allora:

* `a+4` è lecito;
* `a=4;` non lo è (perché stiamo modificando la variabile tramite lvalue);

Dichiarazione di una variabile qualificata con `const`
------------------------------------------------------

L'uso classico è `const tipo_primitivo nome_variabile`. Per esempio:

`const int a;`

Per le variabili di tipo puntatore, è possibile fare 2 distinguo:

* `const int* a` e `int const* a` indicano puntatori variabili (ossia che possono essere alterati) che puntano ad una costante intera. Non è quindi possibile fare giochi come `*a += 1`;
* `int* const a` indica un puntatore costante che punta ad una variabili intera. Quindi è possibile fare giochi come `*a+=1` ma non è possibile fare (semplicemente) `a=0xFF0432`;

Usi tipici di const
-------------------

`const` può essere molto utile nelle dichiarazione delle funzioni. Chiaramente usare `const` nella dichiarazione dei parametri di funzione di tipo diverso dal puntatore non ha molto senso, siccome sono copie per definizione. Per esempio:

```
int sum(const int a, const int b) { 
    return a+b;
}
```

i `const` qua sono inutili dato che sono già copie. Al più possono servire per evitare typo nelle comparazioni:

```
bool equalsInt(const int a, const int b) {
    if (a = b) { //const allows you to intercept this typo!!!
        return true;
    } else {
        return false;
    }
}
```

Ma anche qua, sono caratteri in più! Stessa argomentazione può essere fatta per dichiarazioni di puntatore costanti:

```
void increase(int* const a) {
    *a += 1;
}
```

Il puntatore è una copia, quindi il `const` non aiuta!
Un uso invece molto utile è per rappresentare un puntatore ad un valore costante. Per esempio:

```
int sumAndIncrease(int* base, const int* increment);

int sumAndIncrease(int* base, const int* increment) {
    *base+=*increment;
    return *base;
}
```

Senza nemmeno vedere il body della funzione, un programmatore può **immediatamente** vedere che la funzione non altera in alcun modo il valore puntato da `increment` mentre **potrebbe** modificare il valore puntato da `base`. Se stai creando una libreria puoi usare `const` per far capire allo sviluppatore quali valori sono modificati dai puntatori e quali no. 

Cosa non è const
================


lvalue
------


> An lvalue is an expression with an object type or an incomplete type other than void;53)
> if an lvalue does not designate an object when it is evaluated, the behavior is undefined.
> When an object is said to have a particular type, the type is specified by the lvalue used to
> designate the object. A modifiable lvalue is an lvalue that does not have array type, does
> not have an incomplete type, does not have a const-qualified type, and if it is a structure
> or union, does not have any member (including, recursively, any member or element of
> all contained aggregates or unions) with a const-qualified type.

> The name ‘‘lvalue’’ comes originally from the assignment expression E1 = E2, in which the left
> operand E1 is required to be a (modifiable) lvalue. It is perhaps better considered as representing an
> object ‘‘locator value’’. What is sometimes called ‘‘rvalue’’ is in this International Standard described
> as the ‘‘value of an expression’’.
> An obvious example of an lvalue is an identifier of an object. As a further example, if E is a unary
> expression that is a pointer to an object, *E is an lvalue that designates the object to which E points

> The properties associated with qualified types are meaningful only for expressions that
> are lvalues.
	
> If an attempt is made to modify an object defined with a const-qualified type through use
> of an lvalue with non-const-qualified type, the behavior is undefined

> IMO there's no point to consting the pointer itself (or any other function parameter). The constness of the pointed to area is important, it tells the reader that there are no side effects via this pointer, but the constness of the pointer itself conveys no useful information, neither for compiler nor for the programmer.

Riferimenti
===========

* [Linus Torvalds tratta di const](http://yarchive.net/comp/const.html);
* [Un commento illuminante di Patrick Schlüter](https://stackoverflow.com/a/13181696/1887602);