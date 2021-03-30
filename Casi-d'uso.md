# Caso d'uso 1: configurazione di un sistema

* **Scopo**: Assemblaggio di un PC in modo autonomo
* **Attore primario**: Utente
* **Stakeholders e interessi**:
  *  **Utente**: assemblare un PC con la tecnologia più attuale disponibile ed in modo tale che ogni componente sia compatibile con gli altri.
* **Precondizioni**: l’utente accede al sito
* **Successo**: l’utente assembla il PC da lui desiderato in modo efficiente, facile e veloce.

## Scenario di successo principale
1. L’utente sceglie il tipo di processore (AMD, Intel).
2. L’utente seleziona la CPU disponibile.
3. L’utente seleziona il tipo di raffreddatore per la CPU.
4. L’utente seleziona il case.
5. L’utente seleziona la scheda madre.
6. L’utente seleziona i banchi di RAM.
7. L’utente seleziona la scheda grafica.
8. L’utente seleziona il tipo di storage (massimo 2).
9. L’utente seleziona l’alimentatore
10. L’utente seleziona il sistema operativo da installare.
11. L’utente conferma le scelte effettuate.
12. Il software verifica la compatibilità tra i componenti scelti.
13. Il software convalida la configurazione scelta.

## Scenari alternativi
### Configurazione non compatibile
Alla fine della scelta, il software segnala delle incongruenze nel setup e suggerisce delle possibili modifiche. Finché il setup non sarà idoneo, non sarà possibile procedere alla conferma dell'ordine.

# Caso d'uso 2: acquisto di un preassemblato

## Scenario di successo principale

L'utente accede al sito e si trova davanti a due possibilità: scegliere manualmente i componenti oppure scegliere un preassemblato preconfigurato in base alle sue necessità(prezzo, workstation, gaming e casa) e successivamente modificabile. L'utente sceglie il preassemblato preconfigurato impostando un budget e l'utilizzo finale(workstation, gaming, casa). A questo punto l'utente acquista la configurazione così com'è.

## Scenari alternativi

1. Se l'utente decide di modificare la configurazione, il sistema controlla e conferma la validità della configurazione.

2. Alla fine della scelta, il sistema segnala delle incongruenze nel setup e suggerisce delle possibili modifiche. Finché il setup non sarà idoneo, non sarà possibile procedere alla conferma dell'ordine.

# Caso d'uso 3: operazione su DB

## Scenario di successo principale

Il gestore del DB modifica (aggiungere, eliminare o effettua altre operazioni) i componenti inseriti.

## Scenari alternativi

1. In caso di problemi il DB segnala la presenza di malfunzionamenti.

