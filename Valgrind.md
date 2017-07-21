> **Fonte**: [Documentazione](http://valgrind.org/docs/manual/manual.html)

**Valgrind** è un framework di sturmenti per realizzare all'occorrenza strumenti di analisi. Vi sono diverse funzionalità che permettono di rappresentare la gestione della memoria ed analizzare i bug con grande precisione. Ovviamente, Valgrind permette l'analisi delle prestazioni del tuo programma in molti dettagli. Infine, puoi espandere le funzionalità di Valgrind ed adattarle alle tue esigenze.

Attualmente (2017) Valgrind include sei validi strumenti: 

* Memory Error Detector
* Two thread error detectors
* A cache and branch-prediction profiler
* A call-graph generating cache and branch-prediction profiler
* heap profiler.

Ed altri tre in fase sperimentale:
* A stack/global array overrun detector
* A second heap profiler that examines how heap blocks are used
* A SimPoint basic block vector generator.

# Tutorial Valgrind

Tutto ciò che serve per usare valgrind è una singola riga di comando strutturata come segue:

> **valgrind** _options_ _your-program_

_Non verranno presentate tutte le opzioni disponibili, ma solo alcune: per un elenco completo prova `valgrind --help`_

## HelloWorld

Vediamo insieme un set di risultati dati dalla valutazione di valgrind del **file compilato** del nostro programma.

### Sorgente
Il seguente 

    #include <stdio.h>
    int main(){`
        printf("Hello world\n");`
        return 0;`
    }

### Compilazione ed Output

    $:~# gcc helloworld.c -o helloworld
    $:~# ./helloworld 
    Hello world

Tutto bene!

### Output con Valgrind

Lanciando il comando `valgrind ./helloworld` otteniamo

    ==152== Memcheck, a memory error detector
    ==152== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
    ==152== Using Valgrind-3.13.0 and LibVEX; rerun with -h for copyright info
    ==152== Command: ./helloworld
    ==152== 
    Hello world
    ==152== 
    ==152== HEAP SUMMARY:
    ==152==     in use at exit: 0 bytes in 0 blocks
    ==152==   total heap usage: 1 allocs, 1 frees, 1,024 bytes allocated
    ==152== 
    ==152== All heap blocks were freed -- no leaks are possible
    ==152== 
    ==152== For counts of detected and suppressed errors, rerun with: -v
    ==152== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)

* Il numero ad inizio riga indica il `PID` del processo. Utile in caso rimanesse "appeso" nella nostra macchina (specie se su server).
* Senza alcuna specifica, Valgrind ha lanciato il tool **MemCheck** al fine di individuare inconsistenze relative alla memoria.
* È presente l'output del programma (in questo caso non è presente il `PID` del processo)


_coming soon_