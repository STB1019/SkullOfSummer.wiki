Tutte le dichiatazioni di `struct`, `union` e tutti i tipi numerabili (come `enum`) che sono dotati dello stesso scope ed usano lo stesso tag, indicano la dichiarazione del medesimo tipo. La dichiarazione del tipo di dato è incompleta sino alla chiusura della graffa, che conclude la lista di attributi.

**Ciascuna di queste dichiarazioni, non dovrebbe contenere al suo interno una ulteriore dichiarazione di ulteriori Tag**. _Ma è possibile utilizzare come attributi, puntatori a tali strutture_.

## Vincoli

1. Un tipo specifico deve essere dichiarato al più una sola volta.
2. Se due dichiarazioni che utilizzano lo stesso tag per dichiarare lo stesso tipo, allora necessariamente devono entrambe utilizzare una delle seguenti keyword `struct`, `union` o `enum`.

# Enum

`enum` permette di dichiarare _enumeration_, ovvero un array composto da _enumeratori_, a cui viene assegnato un valore intero specifico. Tale valore può essere assegnato esplicitamente, oppure implicitamente associando il valore numerico successivo al precedente enumeratore.
> **enum** _nome-enumerations_ **{**_nome-enumeratore-0_**,**_nome-enumeratore-1_**,**_..._**}**


# Union
_coming soon_

# Struct
_coming soon_