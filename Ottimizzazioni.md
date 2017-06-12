Introduzione
============

In questa sezione andremo ad analizzare come si può ottimizzare il programma rendendolo più veloce. Un avvertimento prima di continuare: in informatica è molto facile sbagliare e creare codice incomprensibile scrivendo codice fin da subito velocissimo. Quindi è pratica buona e giusta, **scrivere prima codice corretto (anche lento) e poi ottimizzarlo**. Detto questo il compilatore fornisce dei mezzi per ottimizzare in maniera automatica e semiautomatica il proprio codice.

Flag di compilazione
--------------------

Di default è possibile compilare il proprio codice sorgente con 3 diversi livelli di ottimizzazione: ad ogni livello il compilatore ci metterà sempre di più per compilare, ma quel tempo lo spenderà a ricercare modi per evitare di eseguire istruzioni macchina senza modificare il comportamento del programma. Dato un programma `main.c`, per ottimizzare automaticamente il proprio

    gcc -O1 main.c

