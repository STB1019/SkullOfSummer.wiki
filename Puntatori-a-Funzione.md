# Puntatori a funzione

Nelle altre pagine della wiki sono presenti vari esempi di puntatori(aritmetica, vettori, variabili, strutture,etc...).
In questa sezione verrà esposto l'uso dei puntatori a funzione.

La sintassi è

le parentesi extra sono necessarie, infatti questa dichiarazione

identifica una funzione che ritorna un puntatore ad int.

si può anche definire un tipo con la keyword typedef:

Si supponga di definire una funzione che interessa altre funzione nell'esecuzione del suo compito.
Questa, in dipendenza dal compito, può essere scritta in modo più generale, con un parametro puntatore
a funzione in modo da avere un comportamento diverso a seconda del contesto o delle necessità.
Un esempio chiarificatore è la funzione qsort definita in stdlib:
il suo prototipo è

ciò significa che definendo più funzioni comparator, è possibile ordinare un vettori in modi diversi.
qsort è una funzione molto generale in questo senso, è in grado di ordinare non soltanto vettori di interi
ma anche di tipi di dato complessi, in funzione di un dato puntatore a funzione che definisce la relazione
tra due tipi del vettore.

link al sorgente di qsort che implementa con SWAP e QuickSort