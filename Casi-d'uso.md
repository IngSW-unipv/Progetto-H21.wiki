# Caso d'uso 1: configurazione di un PC

* **Scopo**: assemblaggio di un PC in modo autonomo
* **Livello**: obiettivo dell'utente
* **Attore primario**: utente
* **Stakeholders e interessi**:
  *  **Utente**: assemblare un PC che soddisfi le sue esigenze e in modo tale che ogni componente sia compatibile con gli altri
* **Precondizioni**: l’utente accede al sito
* **Successo**: l’utente assembla il PC da lui desiderato in modo efficiente, facile e veloce

## Scenario di successo principale
1. L’utente sceglie il tipo di processore (AMD, Intel)
2. L’utente seleziona la CPU disponibile; da questo momento in avanti, il software aggiornerà il prezzo totale dopo ogni scelta
3. L’utente seleziona il case
4. L’utente seleziona la scheda madre
5. L’utente seleziona i banchi di RAM
6. L’utente seleziona le schede grafiche
7. L’utente seleziona il tipo di storage (massimo 2)
8. L’utente seleziona il tipo di CPU cooler
9. L’utente seleziona l’alimentatore
10. L’utente seleziona il sistema operativo da installare
11. L’utente conferma le scelte effettuate
12. Il software verifica la compatibilità tra i componenti scelti
13. Il software convalida la configurazione scelta e mostra il prezzo finale

## Scenari alternativi
### Configurazione non compatibile
Alla fine della scelta, il software segnala delle incongruenze nel setup e suggerisce delle possibili modifiche. Finché il setup non sarà idoneo, non sarà possibile procedere alla conferma dell'ordine.

## Requisiti speciali
## Varianti tecnologiche e dei dati
La piattaforma deve essere accessibile dai moderni browser.

## Frequenza di ripetizione
Ogni volta che un utente vuole accedere al servizio.

## Varie

# Caso d'uso 2: scelta di un PC preassemblato

* **Scopo**: scelta di un PC preassemblato con possibilità di modifica dei componenti
* **Livello**: obiettivo dell'utente
* **Attore primario**: utente
* **Stakeholders e interessi**:
  *  **Utente**: selezionare un PC preassemblato che soddisfi le sue esigenze e spendendo il meno possibile
* **Precondizioni**: l’utente accede al sito
* **Successo**: l’utente seleziona il miglior PC secondo le sue preferenze di budget e di utilizzo con la possibilità di fare modifiche

## Scenario di successo principale

1. L’utente indica il budget
2. L’utente indica l’utilizzo finale del PC (casa, workstation, gaming)
3. L’algoritmo seleziona le migliori configurazioni disponibili
4. Il software visualizza le migliori scelte
5. L’utente sceglie la configurazione che preferisce

## Scenari alternativi
### Utente che decide di modificare la configurazione
Il sistema controlla e conferma la validità della configurazione. In caso di incongruenze nel setup, questo suggerisce delle possibili modifiche. Finché il setup non sarà idoneo, non sarà possibile procedere alla conferma dell'ordine.

## Requisiti speciali
## Varianti tecnologiche e dei dati
La piattaforma deve essere accessibile dai moderni browser.

## Frequenza di ripetizione
Ogni volta che un utente vuole accedere al servizio.

## Varie

# Caso d'uso 3: operazione su DB

* **Scopo**: modifica del DB da parte del gestore del sito
* **Livello**: obiettivo del gestore
* **Attore primario**: gestore
* **Stakeholders e interessi**:
  *  **Gestore**: aggiornare in modo semplice il DB modificando i componenti (aggiungere, rimuovere, modificare) e creare nuove configurazioni da poter selezionare
* **Precondizioni**: il gestore accede al DB
* **Successo**: il gestore porta a compimento tutte le modifiche da lui volute

## Scenario di successo principale

1. Il gestore accede all'area riservata
2. Il gestore inserisce le proprie credenziali
3. Il gestore inserisce le modifiche
4. Il software del DB controlla la validità
5. Le modifiche sono accettate ed eseguite

## Scenari alternativi
### Problemi con le operazioni
In caso di problemi, il software segnala la presenza di malfunzionamenti

## Requisiti speciali
## Varianti tecnologiche e dei dati
La base dati dovrà essere accessibile tramite una maschera web, non accessibile dagli utenti del sito.

## Frequenza di ripetizione
Ogni volta che il gestore deve effettuare manutenzione del DB o manipolazione dei dati.

## Varie
