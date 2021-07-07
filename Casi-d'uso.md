# Caso d'uso 1: configurazione di un PC

* **Scopo**: assemblaggio di un PC in modo autonomo
* **Livello**: obiettivo dell'utente
* **Attore primario**: utente
* **Stakeholders e interessi**:
  *  **Utente**: assemblare un PC che soddisfi le sue esigenze e in modo tale che ogni componente sia compatibile con gli altri
* **Precondizioni**: l’utente accede al sito
* **Successo**: l’utente assembla il PC da lui desiderato in modo efficiente, facile e veloce

## Scenario di successo principale
N.B. Dopo ognuna delle selezioni, il software aggiorna in automatico la lista dei componenti compatibili
1. L’utente seleziona il case; da questo momento in avanti, il software aggiornerà il prezzo totale e il consumo energetico totale dei varie componenti dopo ogni scelta
2. L’utente seleziona il tipo di CPU
3. L’utente seleziona la scheda madre
4. L’utente seleziona i banchi di RAM
5. L’utente seleziona la scheda grafica
6. L’utente seleziona il tipo di storage
7. L’utente seleziona il tipo di CPU cooler
8. L’utente seleziona l’alimentatore
9. L’utente conferma le scelte effettuate
10. Il software verifica che il consumo energetico totale sia inferiore del 20% rispetto a quello dell'alimentatore
11. Il software convalida la configurazione scelta, mostra il prezzo finale e chiede conferma all'utente mediante un dialog box

## Scenari alternativi
### Modifica di un componente
Può succedere che l'utente decida di cambiare uno o più dei componenti scelti. In tal caso:
1. L'utente rimuove il componente che non gradisce
2. L'utente seleziona il componente sostitutivo
3. Il sistema aggiorna la lista dei componenti compatibili
4. L'utente procede con la selezione degli altri componenti, seguendo l'ordine dello scenario di successo principale

### Completamento automatico della configurazione
Il sistema sceglierà automaticamente dei componenti, seguendo i vincoli di compatibilità. Si può generare un'intera configurazione oppure si può completare una configurazione con componenti già selezionati dall'utente.

### Configurazione non compatibile
Alla fine della scelta, il software segnala delle incongruenze nel setup e suggerisce delle possibili modifiche. Finché il setup non sarà idoneo, non sarà possibile procedere alla conferma dell'ordine.
In particolare, il sistema segnalerà all'utente se il consumo energetico totale del sistema eccede l'80% della potenza dell'alimentatore.

## Requisiti speciali
## Varianti tecnologiche e dei dati
La piattaforma deve essere accessibile da Google Chrome.

## Frequenza di ripetizione
Ogni volta che un utente vuole accedere al servizio.

## Varie

# Caso d'uso 2: scelta di un PC preassemblato

* **Scopo**: scelta di un PC preassemblato
* **Livello**: obiettivo dell'utente
* **Attore primario**: utente
* **Stakeholders e interessi**:
  *  **Utente**: selezionare un PC preassemblato che soddisfi le sue esigenze di utilizzo e di budget
* **Precondizioni**: l’utente accede al sito
* **Successo**: l’utente seleziona il miglior PC secondo le sue preferenze di budget e di utilizzo

## Scenario di successo principale

1. Il software mostra a video tutte le configurazioni preassemblate
2. L’utente sceglie la configurazione che preferisce

## Scenari alternativi
### Filtraggio delle configurazioni
L'utente può filtrare le configurazioni in base al loro prezzo e in base all'utilizzo finale (casa, gaming, workstation). In tal caso, dopo l'applicazione di ogni filtro, la pagina si aggiornerà in automatico, mostrando le configurazioni che corrispondono ai filtri.

## Requisiti speciali
## Varianti tecnologiche e dei dati
La piattaforma deve essere accessibile da Google Chrome.

## Frequenza di ripetizione
Ogni volta che un utente vuole accedere al servizio.

## Varie

# Caso d'uso 3: operazione su DB

* **Scopo**: modifica del DB da parte del gestore del sito
* **Livello**: obiettivo del gestore
* **Attore primario**: gestore
* **Stakeholders e interessi**:
  *  **Gestore**: aggiornare il DB aggiungendo, rimuovendo o modificando i componenti, creando nuove configurazioni da poter selezionare e aggiungendo nuovi vincoli di compatibilità
* **Precondizioni**: il gestore accede al DB
* **Successo**: il gestore porta a compimento tutte le modifiche da lui volute

## Scenario di successo principale
1. Il gestore inserisce le proprie credenziali
2. Il gestore accede all'area _prodotti_ del sistema (non accessibile dall'esterno)
3. Il gestore effettua le modifiche (N.B. quando si cancella un componente, vengono cancellati anche i preassemblati che lo utilizzano)
4. Il software del DB controlla la validità
5. Le modifiche sono accettate ed eseguite

## Scenari alternativi
### Credenziali errate
Nel caso in cui l'admin inserisca delle credenziali errate (username e/o password), il sistema lo inviterà a reinserirle finché non verranno inserite quelle corrette.

### Problemi con le operazioni
In caso di problemi, il software segnala la presenza di malfunzionamenti.

### Modifiche non valide
In caso di modifiche che violano i vincoli d'integrità, il software del DB segnalerà al gestore le modifiche da effettuare per rispettarli mediante la console del browser.

## Requisiti speciali
## Varianti tecnologiche e dei dati
La base dati dovrà essere accessibile tramite una maschera web, non accessibile dagli utenti del sito, attraverso il browser Google Chrome.

## Frequenza di ripetizione
Ogni volta che il gestore deve effettuare manutenzione del DB o manipolazione dei dati.

## Varie
