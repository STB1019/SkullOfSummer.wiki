Introduzione
============

L'ingegneria del software ha, come uno dei suoi principi, il riuso del codice come modo per velocizzare e standardizzare il prodotto software. Grazie al riuso di codice, infatti, è possibile *evitare di reinventare la ruota* e sfruttare ciò che già altri hanno progettato ed implementato. Dato un programma risulta spesso comodo riusare del codice ed è quindi importante referenziale codice preesistente: una soluzione sarebbe quella di copiare ed incollare i sorgenti header e c direttamente nel progetto in corso ma ciò creerebbe una copia da dover gestire esplicitamente nel proprio codice.
Una soluzione molto più sensata è quella di creare delle **librerie**.

Librerie
========

Le librerie sono collegate ad un programma in fase di compilazione dal **linker**. Quando si vuole **usare** una libreria in uno dei propri programmi è necessario conoscere 2 flag del `gcc`:

1. `-L` ti permette di definire **dove andare a cercare le librerie** che ti interessano. Oltre alle directory specificate da `-L`, il `gcc` cerca anche in altre cartelle di sistema (per esempio `/usr/lib`). Tuttavia, se tu hai posizionato una libreria in una cartella del file system non convenzionale, questa flag ti permette di notificarlo al `gcc`;

2. `-l` ti permette di definire **qual'è la libreria** che ti interessa utilizzare. Questo flag è opportuno metterlo sempre alla fine del comando `gcc` (l'ordine dei comandi impartiti al `gcc` **ha** importanza) e **senza** spazi.

Il codice di questi esempi è reperibile qui.

Librerie statiche
-----------------

Le librerie statiche sono collezioni di file "\*.o" (codice macchina) aggregato in un unico file avente come estensione "\*.a". Le librerie statiche sono linkate in un programma eseguibile dal **linker** e il loro codice viene inserito all'interno dell'eseguibile stesso. Ne consegue che i programmi linkati a librerie statiche saranno più pesanti in termini di dimensione. Una problematica degli eseguibili linkati a librerie statiche è che non c'è condivisione di codice: se hai 100 programmi che usano la stessa libreria statica, il codice della libreria statica sarà ripetuto 100 volte in memoria (quindi con un consumo di spazio). Il vantaggio della libreria statica è che il codice della libreria sarà direttamente reperibile all'interno dell'eseguibile: l'accesso ad una funzione della libreria avrà lo stesso costo, in termini di tempo, di una qualunque funzione definita all'interno del programma stesso.

### Come si costruiscono? ###

Creare una libreria statica è semplice: Compila tutti i file oggetto ("\*.o") normalmente, quindi chiama il comando `ar` per costruire la libreria statica. Per esempio:

    gcc -g -c mathutils.c -o mathutils.o
    gcc -g -c randutils.c -o randutils.o
    ar -rc libawesomestatic.a mathutils.o randutils.o

Ricorda che all'interno della libreria sarà presente soltanto il codice relativo della libreria, ma **nessun** header: gli header devono essere manualmente salvati all'interno di una cartella di sistema (per esempio `/usr/local/include`)

### Come si usano? ###

Per usare una libreria è necessario eseguire i seguenti comandi:

    gcc -g -c useawesome.c -o userawesome.o #costruzione del nostro eseguibile
    gcc -g useawesome.o -L. -lawesomestatic -o useawesomeStatic #linking alla libreria statica

Librerie dinamiche
------------------

Le librerie dinamiche sono anch'esse collezioni di file "\*.o" aggregate in un unico file con estensione \"*.so". Le librerie dinamiche sono anch'esse associate ad un codice in compilazione durante la fase di linking

Riferimenti
===========

* Inclusione di header in una static library: https://stackoverflow.com/q/27660713/1887602;
*