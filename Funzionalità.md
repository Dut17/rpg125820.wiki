# Funzionalità

Il gioco è un gioco di ruolo a turni: un eroe affronta in sequenza i nemici di un'arena.

## Ruoli

| Ruolo | Vita | Attacco | Difesa | Abilità speciale | Costo mana | Danno speciale |
|---|---|---|---|---|---|---|
| Guerriero | 120 | 12 | 6 | Colpo potente | 10 | 2 x attacco |
| Mago | 70 | 18 | 1 | Palla di fuoco | 15 | 3 x attacco |
| Cacciatore | 90 | 15 | 3 | Doppio colpo | 8 | 2 x attacco + 5 |

Ogni eroe parte con 20 di mana e 3 pozioni. Una pozione cura 30 punti vita, senza superare la vita massima.

## Arena

L'unica arena disponibile è la Foresta, con tre nemici da affrontare in ordine.

| Nemico | Vita | Attacco | Difesa | Esperienza |
|---|---|---|---|---|
| Goblin | 30 | 8 | 2 | 10 |
| Orco | 50 | 12 | 3 | 20 |
| Troll (boss) | 80 | 16 | 4 | 40 |

## Regole del turno

- A ogni turno l'eroe sceglie tra Attacco, Abilità speciale e Pozione.
- Dopo l'azione dell'eroe, se il nemico è ancora vivo, contrattacca.
- Il danno subito è il danno dell'attaccante meno la difesa di chi lo subisce, con un minimo di 1.
- L'abilità speciale richiede mana sufficiente, la pozione richiede almeno una pozione.

## Esperienza e livelli

Sconfiggere un nemico dà esperienza. Il livello massimo è 5. Le soglie di esperienza sono 20 (livello 2), 50 (livello 3), 100 (livello 4) e 160 (livello 5). A ogni livello guadagnato l'eroe recupera tutta la vita e tutto il mana. Completando l'arena si ottengono 70 punti esperienza, quindi il livello 3.

## Fine della partita

La partita termina con la vittoria, se tutti i nemici sono sconfitti, o con la sconfitta, se l'eroe muore.

## Salvataggio

Durante la partita il pulsante Salva registra lo stato dell'eroe in un file JSON. Dalla schermata iniziale, Continua riprende l'ultima partita salvata. Il nemico corrente riparte con la vita piena.

## Interfaccia grafica

- **Schermata iniziale:** nome dell'eroe, scelta del ruolo, Nuova partita e Continua.
- **Schermata di battaglia:** statistiche di eroe e nemico, azioni, salvataggio e registro degli eventi. I pulsanti non disponibili sono disattivati. A fine partita compare il pulsante per tornare al menu.