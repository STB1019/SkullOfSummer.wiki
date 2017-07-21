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

## Unintialized Value 

Dichiariamo due variabili inizializzando la seconda con la prima, senza che venga assegnato alcun valore a quest'ultima.

### Sorgente
### Compilazione ed Output

    $:~# gcc a_unintialized_value.c -o a_01.out
    a_unintialized_value.c: In function 'main':
    a_unintialized_value.c:12:5: warning: implicit declaration of function 't_1' [-Wimplicit-function-declaration]
        t_1();
        ^
    a_unintialized_value.c: At top level:
    a_unintialized_value.c:15:6: warning: conflicting types for 't_1'
     void t_1() {
          ^
    a_unintialized_value.c:12:5: note: previous implicit declaration of 't_1' was here
        t_1();
        ^
    $:~# ./a_01.out 
    b=4195376
    $:~# ./a_01.out 
    b=4195376

_Per scrupolo ho scelto di ripetere due volte l'esecuzione del programma: il valore di b non dipende dall'esecuzione._

## Output con Valgrind

	==170== Memcheck, a memory error detector
	==170== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al. 
	==170== Using Valgrind-3.13.0 and LibVEX; rerun with -h for copyright info
	==170== Command: ./a_01.out
	==170== 
	==170== Conditional jump or move depends on uninitialised value(s)
	==170==    at 0x4E87B83: vfprintf (vfprintf.c:1631)
	==170==    by 0x4E8F898: printf (printf.c:33)
	==170==    by 0x40055C: t_1 (in /root/a_01.out)
	==170==    by 0x400533: main (in /root/a_01.out)
	==170== 
	==170== Use of uninitialised value of size 8
	==170==    at 0x4E8476B: _itoa_word (_itoa.c:179)
	==170==    by 0x4E8812C: vfprintf (vfprintf.c:1631)
	==170==    by 0x4E8F898: printf (printf.c:33)
	==170==    by 0x40055C: t_1 (in /root/a_01.out)
	==170==    by 0x400533: main (in /root/a_01.out)
	==170== 
	==170== Conditional jump or move depends on uninitialised value(s)
	==170==    at 0x4E84775: _itoa_word (_itoa.c:179)
	==170==    by 0x4E8812C: vfprintf (vfprintf.c:1631)
	==170==    by 0x4E8F898: printf (printf.c:33)
	==170==    by 0x40055C: t_1 (in /root/a_01.out)
	==170==    by 0x400533: main (in /root/a_01.out)
	==170== 
	==170== Conditional jump or move depends on uninitialised value(s)
	==170==    at 0x4E881AF: vfprintf (vfprintf.c:1631)
	==170==    by 0x4E8F898: printf (printf.c:33)
	==170==    by 0x40055C: t_1 (in /root/a_01.out)
	==170==    by 0x400533: main (in /root/a_01.out)
	==170== 
	==170== Conditional jump or move depends on uninitialised value(s)
	==170==    at 0x4E87C59: vfprintf (vfprintf.c:1631)
	==170==    by 0x4E8F898: printf (printf.c:33)
	==170==    by 0x40055C: t_1 (in /root/a_01.out)
	==170==    by 0x400533: main (in /root/a_01.out)
	==170== 
	==170== Conditional jump or move depends on uninitialised value(s)
	==170==    at 0x4E8841A: vfprintf (vfprintf.c:1631)
	==170==    by 0x4E8F898: printf (printf.c:33)
	==170==    by 0x40055C: t_1 (in /root/a_01.out)
	==170==    by 0x400533: main (in /root/a_01.out)
	==170== 
	==170== Conditional jump or move depends on uninitialised value(s)
	==170==    at 0x4E87CAB: vfprintf (vfprintf.c:1631)
	==170==    by 0x4E8F898: printf (printf.c:33)
	==170==    by 0x40055C: t_1 (in /root/a_01.out)
	==170==    by 0x400533: main (in /root/a_01.out)
	==170== 
	==170== Conditional jump or move depends on uninitialised value(s)
	==170==    at 0x4E87CE2: vfprintf (vfprintf.c:1631)
	==170==    by 0x4E8F898: printf (printf.c:33)
	==170==    by 0x40055C: t_1 (in /root/a_01.out)
	==170==    by 0x400533: main (in /root/a_01.out)
	==170== 
	b=4195376
	==170== 
	==170== HEAP SUMMARY:
	==170==     in use at exit: 0 bytes in 0 blocks
	==170==   total heap usage: 1 allocs, 1 frees, 1,024 bytes allocated
	==170== 
	==170== All heap blocks were freed -- no leaks are possible
	==170== 
	==170== For counts of detected and suppressed errors, rerun with: -v
	==170== Use --track-origins=yes to see where uninitialised values come from
	==170== ERROR SUMMARY: 20 errors from 8 contexts (suppressed: 0 from 0)

* Le prime 5 righe di output svolgono la funzione di intestazione: ignorabili dato che il sorgente è chiaro e sopratutto è in nostro possesso.
* `==170== Conditional jump or move depends on uninitialised value(s)` non è indicata a quale istruzione si riferisca, ed è presto spiegato: stiamo operando sull'output di compilazione, non sul sorgente. 
  * Con questo messaggio, Valgrind indica una probabile causa di malfunzionamento, _ovvero un errore logico_. Memcheck osserva il programma durante le fasi di acquisizione dati (input, ndr), senza interagire con esso o la sua esecuzione. Memcheck agisce solamente quando tenta di utilizzare un dato non inizializzato il cui utilizzo ha ripercussioni sul comportamento del programma (output, ndr).
  * In questo caso, `a` non è inizializzata, e di conseguenza lo è `b`. Memcheck osserva che il valore passato a \_IO\_printf e quindi a \_IO_vfrprintf ma non solleva alcuna osservazione. Di fatti, Memcheck interviene solamente quando in \_IO_Vfprintf si debba esaminare `b` per convertire il suo valore nel corrispondente ASCII, sollevando una osservazione
  * _Prova a lanciare `valgrind gcc file.c` e confronta l'output con `valgrind ./file.o` (prima devi lanciare `gcc file.c -o file.o`). Cosa cambia?_
* `==170== Use of uninitialised value of size 8` indica la natura del problema: la libreria [itoa.c](https://gist.github.com/mandrews/200846) permette di convertire un valore intero in una stringa (array di char terminante con un un null-pointer, ndr). Memcheck solleva l'eccezione durante la prima conversione (si veda la libreria). 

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