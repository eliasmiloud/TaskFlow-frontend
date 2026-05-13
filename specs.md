# Specifiche del progetto: Task Flow — Frontend

## Descrizione

L'applicazione frontend è una Single Page Application che consente agli utenti di gestire progetti e task. Ogni utente può registrarsi, accedere, creare progetti e definire task al loro interno con titolo, descrizione, stato (da fare, in corso, completato), priorità e data di scadenza. I task possono essere assegnati a un utente e avere più etichette (bug, feature, documentazione, urgente). L'interfaccia deve permettere di filtrare i task di un progetto per stato, utente assegnatario o etichetta, e di vedere tutti i task assegnati a un determinato utente. Date e priorità devono essere gestite e visualizzate correttamente.

---

## dipendenze

| Categoria | Libreria / Tool 
|-----------|----------------
| Framework | React 
| Routing | React Router 
| HTTP client | Axios 
| Bootstrap | bootstrap

---

## Entità principali (lato frontend)

| Entità | Campi | Relazioni |
|--------|-------|-----------|
| User | id, email, username, createdAt, updatedAt, notes | ManyToMany con Project; OneToMany con Task |
| Project | id, title, description, users, tasks, createdAt, updatedAt, notes | OneToMany con Task; ManyToMany con User |
| Task | id, title, description, status, priority, deadline, labels, createdAt, updatedAt, notes | ManyToOne con User e Project; ManyToMany con Label |
| Label | id, name, createdAt, updatedAt, notes | ManyToMany con Task |

> Il campo `password` non viene mai gestito o salvato lato frontend dopo il login. Si usa esclusivamente il token di autenticazione ricevuto dalla risposta.

---

## Rotte frontend

| Rotta | Componente pagina | Accesso |
|-------|-------------------|---------|
| `/login` | `LoginPage` | pubblico |
| `/register` | `RegisterPage` | pubblico |
| `/` | `DashboardPage` | privato |
| `/projects` | `ProjectsPage` | privato |
| `/projects/:id` | `ProjectDetailPage` | privato |
| `/projects/:id/tasks/:taskId` | `TaskDetailPage` | privato |
| `/users` | `UsersPage` | privato |
| `/users/:id/tasks` | `UserTasksPage` | privato |
| `/labels` | `LabelsPage` | privato |

Le rotte private sono protette da un componente `PrivateRoute` che reindirizza a `/login` se non è presente un token valido in store.

---

## Pagine

### `/login` — LoginPage
Form di accesso con campo email e password. Al submit chiama `POST /api/auth/login`, salva il token JWT nello store e in localStorage, poi reindirizza a `/`. Mostra errore in caso di credenziali errate.

### `/register` — RegisterPage
Form di registrazione con username, email, password e conferma password. Validazione lato client con Zod. Al submit chiama `POST /api/users`, poi reindirizza al login.

### `/` — DashboardPage
Vista principale con board kanban a tre colonne (Da fare / In corso / Completato). In cima mostra card riepilogative (totale task, in corso, completati, scaduti). Sopra la board una barra di filtri permette di filtrare per: stato, utente assegnatario, etichetta, progetto. I filtri si combinano e vengono passati come query string alle chiamate API. La ricerca testuale è locale sui task già caricati.

### `/projects` — ProjectsPage
Griglia di card progetto. Ogni card mostra titolo, descrizione, numero di task e avatar dei membri. Pulsante per creare un nuovo progetto (apre modale con form). Click su una card naviga a `/projects/:id`.

### `/projects/:id` — ProjectDetailPage
Dettaglio di un singolo progetto. Mostra titolo, descrizione, membri del progetto. Sotto, board kanban dei task appartenenti al progetto, con filtri per stato (`?status=`), utente (`?user=`) ed etichetta (`?label=`). Pulsante per aggiungere un nuovo task al progetto. Pulsante per modificare o eliminare il progetto.

Chiamate API usate:
- `GET /api/projects/:id`
- `GET /api/projects/:id/tasks?status=&user=&label=`
- `POST /api/tasks`
- `PUT /api/projects/:id`
- `DELETE /api/projects/:id`

### `/projects/:id/tasks/:taskId` — TaskDetailPage
Dettaglio di un task. Mostra tutti i campi: titolo, descrizione, stato (modificabile inline con select), priorità, scadenza, etichette, utente assegnatario, progetto. Pulsante per modificare il task (apre form in modale) e per eliminarlo. Se la scadenza è passata e lo stato non è "completato" la data viene evidenziata in rosso.

Chiamate API usate:
- `GET /api/tasks/:id`
- `PUT /api/tasks/:id`
- `DELETE /api/tasks/:id`

### `/users` — UsersPage
Lista degli utenti registrati. Ogni riga mostra avatar con iniziali, username, email e numero di task attivi. Pulsante per navigare a `/users/:id/tasks` e vedere i task assegnati a quell'utente.

Chiamate API usate:
- `GET /api/users`

### `/users/:id/tasks` — UserTasksPage
Board kanban dei task assegnati a un utente specifico. Identica alla board principale ma filtrata sull'utente. Header con avatar e nome utente, navigazione breadcrumb per tornare a `/users`.

Chiamate API usate:
- `GET /api/users/:id/tasks`

### `/labels` — LabelsPage
Griglia delle etichette disponibili. Ogni card mostra il nome dell'etichetta, il colore associato, il numero di task che la usano e un'anteprima dei titoli. Click su una card porta alla dashboard con il filtro etichetta preimpostato. Pulsante per creare una nuova etichetta.

Chiamate API usate:
- `GET /api/labels`
- `POST /api/labels`
- `PUT /api/labels/:id`
- `DELETE /api/labels/:id`

---

## Funzionalità richieste

- [ ] Registrazione e login utente con token JWT
- [ ] Protezione delle rotte private con redirect automatico
- [ ] CRUD progetti con modale di creazione/modifica
- [ ] Board kanban con colonne Da fare / In corso / Completato
- [ ] CRUD task con form completo (titolo, descrizione, progetto, assegnatario, stato, priorità, scadenza, etichette multiple)
- [ ] Cambio stato task inline dalla board o dal dettaglio
- [ ] Filtri combinabili per stato, utente, etichetta, progetto
- [ ] Ricerca testuale live sui task
- [ ] Elenco task per utente (`/users/:id/tasks`)
- [ ] Elenco task per etichetta (filtro da LabelsPage)
- [ ] Elenco task per stato (filtro da board)
- [ ] Assegnazione task a utente da form creazione/modifica
- [ ] Evidenziazione visiva task scaduti
- [ ] Gestione etichette multiple per task (toggle nella form)
- [ ] Notifiche toast per conferma operazioni CRUD
