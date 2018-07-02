Introduzione
============

I tripgraph sono delle sequenze di caratteri che in compile time vengono sotituite con dei caratteri assenti in alcune vecchie tastiere. Ai giorni nostri i trigraph sono per lo più inutilizzati ma quando appaiono nel codice generano sempre perplessità e (a volte) errori.

Definizione
===========

I trigraph sono sequenze di caratteri che vengono intepretate e sotituiti da altri caratteri. Tutti i trigraph iniziano con **??** più un carattere di uso comune. Detto con le parole dello standard C99, i trigraph sono:

> The trigraph sequences enable the input of characters that are not defined in the Invariant Code Set as
> described in ISO/IEC 646, which is a subset of the seven-bit US ASCII code set.

Lo standard C99 definisce esattamente questi trigraph:

Trigraph | Viene sostituito con
---------|------------
??=      | #
??(      | [
??/      | \
??)      | ]
??'      | ˆ
??<      | {
??!      | \|
??>      | }
??-      | ˜

Quindi per esempio, in C, scrivere `[` o `??(` è la stessa cosa.

Curiosità
=========

I trigraph generano, solitamente, perplessità, come nel seguente esempio:

```
!ErrorHasOccured() ??!??! HandleError();
```

Che in realtà significa semplicemente (`??!` vuol dire `|`):

```
!ErrorHasOccured() || HandleError();
```

Riferimenti
===========

1. ISO /IEC 9899:1999, sezione 5.2.1.1 "Trigraph sequences";
2. [I trigraph generano perplessità](https://stackoverflow.com/q/7825055/1887602)
3. [I trigraph generano errori](http://www.gotw.ca/gotw/086.htm)


