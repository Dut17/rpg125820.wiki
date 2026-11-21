# Dati e persistenza

## Organizzazione dei dati

- I dati dei nemici e delle arene sono dati, non classi: `EnemyTemplate` descrive un nemico (nome, vita, attacco, difesa, esperienza) e `Arena` contiene la lista ordinata dei modelli. `Arenas` raccoglie le arene disponibili.
- Ogni volta che serve, l'arena crea nemici nuovi con la vita piena a partire dai modelli, così lo stato di uno scontro non modifica i dati originali.
- Lo stato mutabile dell'eroe (vita, mana, pozioni, livello, esperienza) sta in `Hero`, mentre i valori fissi del ruolo sono costanti nelle classi dei ruoli.

## Cosa viene salvato

Il salvataggio è un `GameSnapshot`, un record con soli valori e nessuna logica:

| Campo | Significato |
|---|---|
| `heroType` | Ruolo scelto (Guerriero, Mago, Cacciatore) |
| `heroName` | Nome dell'eroe |
| `level`, `experience` | Livello ed esperienza |
| `health`, `mana`, `potions` | Vita, mana e pozioni rimaste |
| `defeatedEnemies` | Numero di nemici già sconfitti |

Il nemico corrente non viene salvato: alla ripresa riparte con la vita piena.

## Come è garantita la persistenza

La persistenza è divisa in tre livelli, ognuno con una sola responsabilità:

1. `SaveService` trasforma una `Game` in un `GameSnapshot` e viceversa. Non sa dove o come i dati sono scritti.
2. `SaveRepository` è l'interfaccia con due operazioni: salvare uno snapshot e caricare l'ultimo, se esiste.
3. `JsonSaveRepository` implementa l'interfaccia scrivendo un file JSON con la libreria Gson. Il file è `saves/partita.json`, creato nella cartella da cui si lancia il gioco, e la cartella `saves/` è esclusa da Git.

## Controlli e gestione degli errori

- Si può salvare solo una partita in corso.
- Se il file non esiste, caricare restituisce un risultato vuoto e l'interfaccia mostra "Nessun salvataggio trovato".
- Se il file è vuoto, illeggibile o incoerente con le regole del gioco (per esempio livello o vita non validi), il caricamento segnala un errore e la partita corrente resta invariata.
- I valori dello snapshot sono validati alla creazione: nome non vuoto, livello da 1 in su, numeri non negativi.