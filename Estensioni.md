# Estensioni

Il progetto è stato pensato per poter essere esteso senza riscrivere la logica esistente.

## Aggiungere un nuovo ruolo

1. Creare una classe che implementa `Ability` per l'abilità speciale (nome, costo in mana, formula del danno).
2. Creare una classe che estende `Hero` e passa al costruttore i valori del ruolo e la nuova abilità.
3. Aggiungere il valore in `HeroType`, associandolo al costruttore della nuova classe.
4. Aggiungere il testo in italiano nella schermata iniziale. Il compilatore segnala il punto da aggiornare, perché la scelta del testo usa uno `switch` sull'elenco dei ruoli.

Il salvataggio funziona senza modifiche, perché usa `HeroType`.

## Aggiungere una nuova arena

Basta aggiungere un nuovo metodo in `Arenas` con un nome e la lista di `EnemyTemplate`. Per renderla scegliibile dal giocatore va aggiunta una selezione nella schermata iniziale, perché oggi l'applicazione usa sempre la Foresta.

## Cambiare il formato di salvataggio

Si crea una nuova implementazione di `SaveRepository` (per esempio su database) e la si passa a `SaveService` al posto di `JsonSaveRepository`. Il resto del gioco non cambia.

## Aggiungere un'altra interfaccia (web, mobile)

`GameController`, `Game` e `Battle` non usano JavaFX. Una nuova interfaccia crea un `GameController` e ne usa i metodi: iniziare o caricare una partita, giocare un turno, chiedere se un'azione è possibile, salvare.

## Aggiungere una nuova azione

Serve un nuovo valore in `HeroAction`, la gestione nello scontro in `Battle`, la regola di disponibilità in `GameController` e il pulsante nella schermata di battaglia.