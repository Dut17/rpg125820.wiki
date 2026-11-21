# RPG - Metodologie di Programmazione

Gioco di ruolo a turni in Java, sviluppato per l'esame di Metodologie di Programmazione (Università di Camerino, A.A. 2025/26).

Il giocatore sceglie un eroe tra Guerriero, Mago e Cacciatore, e affronta in sequenza i nemici di un'arena. A ogni turno può attaccare, usare l'abilità speciale o bere una pozione. L'eroe guadagna esperienza, sale di livello e la partita può essere salvata e ripresa.

Repository: [Dut17/rpg125820](https://github.com/Dut17/rpg125820)

## Indice

- [[Funzionalità]]: cosa fa il gioco, ruoli, arena e regole.
- [[Architettura e classi]]: package, classi e interfacce con le loro responsabilità.
- [[Dati e persistenza]]: organizzazione dei dati e salvataggio.
- [[Estensioni]]: come aggiungere ruoli, arene, formati di salvataggio e nuove interfacce.
- [[Dichiarazione uso AI]]: uso di strumenti di AI nello sviluppo del progetto.

## Esecuzione rapida

```bash
git clone [https://github.com/Dut17/rpg125820.git](https://github.com/Dut17/rpg125820.git)
cd rpg125820
./gradlew build
./gradlew run
```

Su Windows usare `.\gradlew` al posto di `./gradlew`. Requisiti: Java 25.

## Tecnologie

- Java 25 e Gradle
- JavaFX per l'interfaccia grafica
- Gson per il salvataggio in formato JSON
- JUnit per i test
