# Documentazione dell'app Eventopia

## Introduzione
Eventopia è un'applicazione sviluppata in Flutter che offre agli utenti un accesso intuitivo a una piattaforma di eventi. L'applicazione fornisce funzionalità di registrazione e accesso tramite API proprietarie, consentendo agli utenti di visualizzare una lista di eventi disponibili. Inoltre, Eventopia si impegna a migliorare l'esperienza dell'utente introducendo nuove funzionalità, inclusa la possibilità di aggiungere post, cercare post con criteri specifici, visualizzare le informazioni dell'utente loggato e approfondire le informazioni sugli eventi.

## Funzionalità Principali
### 1. Accesso e Registrazione
Eventopia offre agli utenti un processo semplice e intuitivo per accedere o registrarsi all'applicazione.
- *Pagina di Accesso*: Gli utenti possono inserire le proprie credenziali (nome utente e password) per accedere al loro account.
- *Pagina di Registrazione*: Gli utenti possono creare un nuovo account fornendo le proprie informazioni personali, come nome, nome utente, password, e-mail e URL dell'immagine del profilo.

### 2. Visualizzazione degli Eventi
Dopo aver effettuato l'accesso, gli utenti possono esplorare una varietà di eventi disponibili.
- *Homepage*: Gli utenti possono sfogliare gli eventi disponibili, visualizzando dettagli come titolo, descrizione, data, immagine e numero di partecipanti.

### 3. Funzionalità Aggiuntive (in arrivo)
Eventopia si impegna a migliorare l'esperienza dell'utente introducendo nuove funzionalità:
- *Aggiunta di Post*: Gli utenti potranno creare e pubblicare nuovi post relativi agli eventi o ad argomenti correlati.
- *Ricerca di Post*: Gli utenti potranno cercare post specifici utilizzando un nome o un filtro per trovare rapidamente le informazioni desiderate.
- *Visualizzazione delle Informazioni dell'Utente Loggato*: Gli utenti potranno accedere alle proprie informazioni di profilo per visualizzare e gestire i dettagli del proprio account.
- *Approfondimento delle Informazioni sugli Eventi*: Gli utenti potranno visualizzare ulteriori dettagli sugli eventi, come dettagli dell'organizzatore, posizione e informazioni aggiuntive.

## Struttura del Codice
L'applicazione è organizzata in tre principali schermate e classi:
1. *HomePage*: Mostra la lista degli eventi e offre funzionalità per visualizzare le informazioni dell'utente e cercare gli eventi.
2. *LoginPage*: Gestisce la schermata di accesso e verifica le credenziali dell'utente.
3. *RegisterPage*: Gestisce la schermata di registrazione e la creazione di nuovi account utente.

## Dipendenze Esterne
Eventopia fa uso di alcune dipendenze esterne:
- *http*: Utilizzato per effettuare richieste HTTP per interagire con le API del backend.
- *go_router*: Utilizzato per la gestione delle route all'interno dell'applicazione.
- *Ccolors.dart*: File di utilità contenente costanti per i colori utilizzati nell'interfaccia utente.
- *User.dart*: Classe che rappresenta un utente dell'applicazione.
- *EventModel.dart*: Classe che rappresenta un modello di evento.

## Conclusioni
Eventopia è un'applicazione mobile versatile che offre agli utenti un modo intuitivo per accedere e partecipare a eventi. Con funzionalità di registrazione e accesso sicure e un'interfaccia utente intuitiva, Eventopia offre un'esperienza piacevole e senza problemi per esplorare e partecipare agli eventi disponibili. Con l'implementazione delle nuove funzionalità pianificate, l'applicazione diventerà ancora più completa e utile per gli utenti desiderosi di interagire in modo dinamico e informativo con la piattaforma degli eventi.