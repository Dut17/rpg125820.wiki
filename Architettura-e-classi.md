# Architettura e classi

Il codice è diviso in package, ognuno con una responsabilità precisa. La logica di gioco non dipende dall'interfaccia grafica: ne è separata dal controller.

## Package

| Package | Responsabilità |
|---|---|
| `combat` | Contratto comune dei combattenti |
| `model` | Personaggi, ruoli, abilità, nemici, arene |
| `battle` | Scontro a turni e partita |
| `persistence` | Salvataggio e caricamento |
| `controller` | Collegamento tra interfaccia e logica |
| `ui` | Interfaccia grafica JavaFX |

## Classi e interfacce

| Classe o interfaccia | Responsabilità |
|---|---|
| `Combatant` | Interfaccia di chi può combattere: nome, vita, attacco, riceve danno |
| `GameCharacter` | Parte comune a eroi e nemici: nome, vita, attacco, difesa, calcolo del danno ricevuto, cure |
| `Hero` | Eroe del giocatore: mana, pozioni, livello, esperienza, abilità speciale, ripristino dello stato salvato |
| `Warrior`, `Mage`, `Hunter` | I tre ruoli: definiscono solo i valori e l'abilità |
| `Ability` | Interfaccia dell'abilità speciale: nome, costo in mana, formula del danno |
| `PowerStrike`, `Fireball`, `DoubleShot` | Le abilità dei tre ruoli |
| `HeroType` | Elenco dei ruoli, sa creare l'eroe corrispondente |
| `Enemy` | Nemico: aggiunge il premio di esperienza |
| `EnemyTemplate` | Descrizione dei dati di un nemico, da cui si creano nemici nuovi |
| `Arena`, `Arenas` | Un luogo di combattimento con la lista dei nemici; `Arenas` contiene le arene disponibili |
| `Battle` | Uno scontro tra un eroe e un nemico, un turno alla volta |
| `Game` | La partita: sequenza dei nemici, esperienza, stato finale |
| `HeroAction`, `GameState`, `TurnResult` | Azione scelta, stato della partita (in corso, vittoria, sconfitta), resoconto di un turno |
| `GameController` | Collega l'interfaccia alla logica: nuova partita, carica, salva, gioca un turno, dice se un'azione è possibile |
| `SaveRepository`, `JsonSaveRepository` | Interfaccia di salvataggio e sua implementazione su file JSON |
| `SaveService` | Trasforma una partita in uno stato salvabile e viceversa |
| `GameSnapshot`, `LoadedGame` | Dati minimi per riprendere una partita e il risultato del caricamento |
| `RpgApplication`, `StartView`, `BattleView` | Avvio dell'app e le due schermate |

## Scelte di progetto

- **Responsabilità separate:** `Battle` gestisce un solo scontro, `Game` la sequenza di scontri e l'esperienza, `GameController` fa da ponte con l'interfaccia.
- **Aperto all'estensione:** ruoli, abilità e arene si aggiungono con nuove classi o nuovi dati, senza modificare la logica esistente.
- **Dipendenza da interfacce:** il controller usa `SaveService`, che dipende da `SaveRepository` e non da un formato preciso.
- **Logica senza interfaccia:** `Game`, `Battle` e il controller non usano JavaFX, quindi un'altra interfaccia (web o mobile) può riusarli.