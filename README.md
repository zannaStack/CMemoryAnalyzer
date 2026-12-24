# C Memory Leak Detector

Un piccolo tracciatore di allocazioni dinamiche e rilevatore di memory leak scritto in C99 puro, senza dipendenze esterne.

## Perché l'ho scritto
Mentre studiavo per l'esame di Informatica 1 all'Università di Bologna, uno dei problemi più frequenti con liste, code e alberi era dimenticare qualche `free()`. Su Linux si usa Valgrind, ma lavorando su Windows con MinGW/GCC volevo qualcosa di immediato da compilare senza dover passare da WSL.

L'idea è semplice: includi l'header, compili `leak_detector.c` insieme al tuo progetto (senza cambiare le chiamate a `malloc`/`free`) e a fine programma ottieni un riepilogo con file, riga e byte rimasti allocati.

## Come funziona
1. **Macro del preprocessore**: in `include/leak_detector.h` le chiamate a `malloc`, `calloc`, `realloc` e `free` vengono intercettate passando `__FILE__` e `__LINE__`:
   ```c
   #define malloc(size)  leak_malloc(size, __FILE__, __LINE__)
   #define free(ptr)     leak_free(ptr, __FILE__, __LINE__)
   ```
2. **Lista dei blocchi attivi**: ogni allocazione aggiunge un nodo interno (indirizzo, dimensione, file, riga); ogni `free` lo rimuove. I nodi rimasti alla chiusura del programma sono i leak.

## Esempio di output
Eseguendo il file di prova (`src/main.c`), che testa un'allocazione corretta e una lista con un nodo lasciato intenzionalmente orfano:

```text
==================================================
       DEMO: C Memory Leak Detector
==================================================

[Test 1] Allocazione di un vettore dinamico e rilascio corretto...
         Array popolato con successo.
         Memoria liberata correttamente tramite free().

[Test 2] Creazione di una lista dinamica e simulazione di un leak...
         Liberati solo 2 elementi su 3 (1 nodo lasciato intenzionalmente orfano).

==================================================
             REPORT STATISTICHE MEMORIA           
==================================================
 Allocazioni effettuate : 5 (184 byte totali)
 Deallocazioni eseguite : 4 (168 byte liberati)
 Picco di memoria usato : 184 byte
--------------------------------------------------
 [!] ATTENZIONE: Rilevati blocchi non liberati:

  #1 -> 16 byte dimenticati
         Allocato in : src/main.c, riga 32
         Indirizzo   : 000002166e5714e0

 Totale memoria persa : 16 byte in 1 blocchi.
==================================================
```

## Compilazione ed esecuzione

Con GCC (Windows / Linux / macOS):
```bash
gcc -Wall -Wextra -std=c99 -Iinclude src/main.c src/leak_detector.c -o leak_detector
./leak_detector
```

Con `make`:
```bash
make run
```

Su Windows (senza `make`):
```cmd
build.bat
```

## Uso in un altro progetto
1. Copia `include/leak_detector.h` e `src/leak_detector.c` nel progetto.
2. Includi `#include "leak_detector.h"` nei sorgenti.
3. Chiama `leak_report()` prima del `return 0;` nel `main()`.
4. Compila includendo `src/leak_detector.c`.
