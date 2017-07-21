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
* Senza alcuna specifica, Valgrind ha lanciato il tool **MemCheck** al fine di individuare inconsistenze relative alla memoria, dato che è il tool di default per Valgrind. Al più si può specificarne l'uso con l'opzione `--tool=memcheck`, in caso di combinazioni particolari.
* È presente l'output del programma (in questo caso non è presente il `PID` del processo)

_coming soon_
## Tool Usati
### Memcheck

> Fonte: [Manuale](http://valgrind.org/docs/manual/mc-manual.html#mc-manual.overview)

Memcheck si occupa di individuare gli errori relativi alla memoria, tematica comune per programmi in C e C++.
* Accessi illeciti ad indirizzi di memoria, causati ad esempio da:
  * gestendo direttamente un set di blocchi di memoria
  * sovvrascrivendo aree di memoria non appartenenti al programma 
  * accesso a memoria precedentemente libera
* Utilizzo di valori non definiti, ad esempio
  * variabili che non son state inizializzate
  * variabili inizializzate da altre contenenti valore indefinito.
* Liberare non correttamente la memoria, ripetendo l'operazione o liberando aree di memoria appartenenti ad altri programmi, ad esempio : `malloc/new/new[]` e `free/delete/delete[]`
* Sovvrascrivere i puntatori `src` e `dst` in funzioni come `memcpy`.
* Fornire un valore equivoco (negativo ad esempio) al valore per dimensionare la funzione di allocazione memoria.
* Perdite di memoria

Memcheck fornisce anche Il profilo della memoria per l'Execution Trees, aggiungendo l'opzione `--xtree-memory` ed il comando `xtmemory`.