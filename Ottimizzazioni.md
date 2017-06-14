Introduzione
============

In questa sezione andremo ad analizzare come si può ottimizzare il programma rendendolo più veloce. Un avvertimento prima di continuare: in informatica è molto facile sbagliare e creare codice incomprensibile scrivendo codice fin da subito velocissimo. Quindi è pratica buona e giusta, **scrivere prima codice corretto (anche lento) e poi ottimizzarlo**. Detto questo il compilatore fornisce dei mezzi per ottimizzare in maniera automatica e semiautomatica il proprio codice.

Elenco dei vari metodi per ottimizzare
======================================

Ci sono diversi modi per ottimizzare il proprio codice, sia in modo automatico, che semi automatico, che totalmente manuale.

Flag di compilazione
--------------------

Di default è possibile compilare il proprio codice sorgente con vari livelli di ottimizzazione: ad ogni livello il compilatore attiverà o meno alcune ottimizzazioni del codice macchina. Più ottimizzazioni attivi, più tempo il compilatore impiegherà per compilare. Tuttavia quel tempo lo spenderà a ricercare modi per evitare di eseguire istruzioni macchina senza modificare il comportamento del programma. Dato un programma `main.c`, per ottimizzare automaticamente il proprio

    gcc -c -O1 main.c
    gcc -c -O2 main.c
    gcc -c -O3 main.c //massima ottimizzazione possibile

Assicurati di attivare queste flag solo quando sei sicuro della correttezza del programma: le flag di ottimizzazione automatica non vanno affatti d'accordo con le flag di debug `-g`, quindi se hai un problema con il codice, non potrai debuggarlo con `gdb` o `valgrind`.

Variabili register
-----------------

Se hai una variabile che usi veramente spesso (sia in lettura che in scrittura) e che sia abbastanza piccola, puoi **esplicitamente** dire al compilatore di allocare quella variabile non in RAM, ma direttamente in un registro della CPU: fare ciò consente di leggere e scrivere quella variabile alla massima velocità possibile. Puoi dichiarare una qualunque variabile abbastanza piccola in questo modo. Per esempio:

    void bigAnalysis() {
        register int i = 0;
        //the function reads and writes i thousands of times!
    }

Si usa poco perché *solitamente* il compilatore (almeno il GCC) riesce ad individuare le migliori variabile da posizionare automaticamente nei registri.

Restrict reserved word
----------------------

Riferimenti
===========

* livelli di ottimizzazione: quanti ce ne sono? https://stackoverflow.com/a/1778700;
* effetti di register sul codice macchina: https://stackoverflow.com/a/2068959;
* il contratto di restrict. Perché è usato e cosa fa: http://cellperformance.beyond3d.com/articles/2006/05/demystifying-the-restrict-keyword.html;
