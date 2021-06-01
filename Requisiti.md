# Requisiti funzionali
## Requisiti utente
* L’utente potrà scegliere tra “PC preassemblati” e “Assembla il tuo PC”:
** nel primo caso, l’utente visualizzerà le configurazioni disponibili: queste potranno essere filtrate attraverso l’indicazione di budget e/o utilizzo finale del PC, in modo tale da adempiere ai gusti e bisogni dell’utente
** nel secondo caso, l’utente selezionerà i componenti del PC che preferisce, al fine di ottenere una configurazione ottimale
* Sempre nel secondo caso, una volta che l’utente avrà completato la configurazione del suo PC, il sistema verificherà la compatibilità dei vari componenti
* L’admin potrà modificare, aggiungere ed eliminare i componenti presenti sul sito, con il prerequisito che effettui il login

## Requisiti di sistema 
* L’admin avrà bisogno di un nome utente e di una password per poter accedere al sito per poter modificare, aggiungere ed eliminare i componenti, mentre l’utente non ne avrà bisogno; i dati sensibili non verranno memorizzati
* Nella sezione “PC preassemblato”, l’utente potrà filtrare i risultati spuntando la casella di budget e/o di utilizzo finale del PC
* Nella sezione “Assembla il tuo PC”, l’utente dovrà selezionare in sequenza: Case, CPU, scheda madre, RAM, GPU, Storage, CPU cooler e alimentatore; alla selezione di un nuovo componente, il sistema aggiornerà la compatibilità della configurazione scelta nella medesima sezione

# Requisiti non funzionali
## Requisiti del prodotto
Realizzazione di un sistema per la configurazione di computer assemblati. L’utente dovrà poter combinare le componenti che desidera (processore, memoria, scheda grafica. . . ) tra un elenco di scelte possibile. Il sistema dovrà̀ verificare che la configurazione scelta rispetti vincoli di compatibilità̀ configurabili. Altre caratteristiche: 
* interfaccia per la gestione dell’archivio dei componenti
* calcolo del costo finale
* base di dati
* configurazione automatica con ottimizzazione dei costi, delle prestazioni, etc. 
* interfaccia per la definizione dei vincoli 
* applicazione web: 
** in lingua italiana
** intuitiva e di facile navigazione
** design minimale in questa versione
** filtri per la semplificazione della visualizzazione dei prodotti

## Requisiti organizzativi
* Il progetto verrà realizzato in linguaggio Java per il lato back-end
* Il progetto sarà ospitato su server Heroku
* Verrà utilizzato MySQL per la memorizzazione dei dati: il database sarà automaticamente generato tramite Hibernate (il linguaggio con cui verranno eseguite le interrogazioni nel sorgente sarà HQL)
* Verrà utilizzato il framework Spring Boot per la progettazione del back-end e delle API
* Verrà utilizzato il tool Postman per eseguire building e interrogazioni sulle API;  la documentazione relativa alle API verrà invece prodotta tramite editor Swagger    
* Verrà utilizzato il framework Angular (con relative estensioni) per la progettazione e gestione della web app
* La pagina web sarà utilizzabile contemporaneamente da più utenti attraverso l’uso dei browser moderni (momentaneamente su localhost:4200)

## Requisiti di dominio
* Verrà usato l'euro per indicare il prezzo di ogni componente e prodotto finito
* Il consumo energetico totale dei componenti deve essere del 20% inferiore rispetto alla potenza dell’alimentatore

## Requisiti esterni
Non sono per il momento previsti requisiti esterni