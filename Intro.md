### CREAZIONI TABELLE:
## TABELLA USERS
- *TABELLA USERS*
CREATE TABLE users (
    id INT AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    PRIMARY KEY (id),
    UNIQUE KEY uk_users_email (email)
) ENGINE = InnoDB;


- *QUERY PER POPOLARE CAMPI IN TABELLA USERS*
INSERT INTO users (name, email, status)
VALUES
('Luca', 'luca@email.com', 'active'),
('Marco', 'marco@email.com', 'active'),
('Andrea', 'andrea@email.com', 'active'),
('Giulia', 'giulia@email.com', 'inactive'),
('Francesca', 'francesca@email.com', 'active');


- *QUERY PER RECUPERARE/LEGGERE I DATI*
SELECT id, name, email, status
FROM users;


- *RECUPERO DI DATI CON STATUS ATTIVO QUINDI CON FILTRO STAUS*
SELECT id, name, email
FROM users
WHERE status = 'active';


- *RECUPERO SOLO DI STATI PRESENTI NELLA TABELLA USERS*
SELECT DISTINCT status
FROM users;


- *RECUPERO SOLO DI VALORI DEI RISPETTIVI CAMPI SELEZIONATI*
SELECT id, name, email
FROM users
WHERE name IN ('Luca', 'Marco');


# ---------------------------------------------------------------------------------------------- #
## TABELLA COMMENTS
- *TABELLA COMMENTS*
CREATE TABLE comments (
    id INT AUTO_INCREMENT,
    user_id INT NOT NULL,
    body TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    PRIMARY KEY (id),

    CONSTRAINT fk_comments_users
        FOREIGN KEY (user_id)
        REFERENCES users(id)
        ON DELETE CASCADE,

    INDEX idx_comments_user_created (user_id, created_at)
) ENGINE = InnoDB;


1. FOREIGN KEY: garantisce che ogni commento appartenga a un utente esistente.
2. ON DELETE CASCADE: se un utente viene eliminato, vengono eliminati anche i suoi commenti.
3. INDEX idx_comments_user_created: indice composto utile per ricerche dei commenti per utente e data.


- *QUERY PER POPOLARE CAMPI IN TABELLA COMMENTS*
INSERT INTO comments (user_id, body)
VALUES
(1, 'Primo commento di Luca'),
(1, 'Secondo commento di Luca'),
(2, 'Commento di Marco'),
(2, 'Altro commento di Marco'),
(3, 'Commento di Andrea'),
(3, 'Secondo commento di Andrea'),
(4, 'Commento di Giulia'),
(5, 'Commento di Francesca'),
(5, 'Altro commento di Francesca'),
(5, 'Terzo commento di Francesca');


- *COMANDO PER VISUALIZZARE LE TABELLE*
SHOW TABLES;


- *QUERY PER RECUPERARE/LEGGERE I DATI*
SELECT user_id, body
FROM comments


# ---------------------------------------------------------------------------------------------- #
## CORRELAZIONI FRA TABELLE: 
Tabella     |  Funzione  |     Relazione
------------|------------|--------------------
users	    | Utenti	 | Tabella principale
comments    | Commenti	 | users
posts	    | Articoli	 | users
post_likes  | Like	     | users + posts


In un database relazionale, le tabelle sono collegate tra loro attraverso relazioni che permettono di organizzare i dati, evitare duplicazioni e mantenere la coerenza delle informazioni.

Il collegamento avviene principalmente tramite due elementi:
- Primary Key (PK): identifica in modo univoco ogni record di una tabella.
- Foreign Key (FK): collega una tabella a un'altra, facendo riferimento alla sua chiave primaria.
Le principali tipologie di relazione sono:
1. One-to-One (1:1): un record di una tabella è associato a un solo record di un'altra.
2. One-to-Many (1:N): un record di una tabella può essere associato a più record di un'altra.
3. Many-to-Many (N:M): più record di una tabella possono essere associati a più record di un'altra, generalmente attraverso una tabella intermedia.
Esempio pratico – Database community_db:
- users → comments: un utente può pubblicare più commenti.
- users → posts: un utente può creare più articoli.
- posts → post_likes: un articolo può ricevere più Like.
- users → post_likes: un utente può mettere Like a più articoli.
Le relazioni consentono quindi di interrogare più tabelle contemporaneamente attraverso operazioni SQL come JOIN, ottenendo informazioni complete e strutturate.


# ---------------------------------------------------------------------------------------------- #
## TABELLA COMANDI:
Comando   |	 Funzione
----------|-------------
SELECT	  | Recupera dati
FROM	  | Specifica la tabella
WHERE	  | Filtra i record
ORDER BY  |	Ordina i risultati
LIMIT	  | Limita i risultati
DISTINCT  |	Elimina duplicati dal risultato
LIKE	  | Cerca tramite pattern
IN	      | Verifica appartenenza a un insieme
AND	      | Combina condizioni


- *DB CREDENZIALI*
"server": "localhost",
"port": 3306,
"database": "community_db",
"username": "root"
"password": Casamaina.98