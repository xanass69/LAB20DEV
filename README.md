# LAB20DEV

Number Book - Application Android de Gestion de Contacts
Description
Number Book est une application Android qui permet de :

Lire les contacts locaux du téléphone

Afficher les contacts dans une interface moderne

Synchroniser les contacts avec une base de données MySQL distante via une API PHP RESTful

L'application utilise Retrofit pour les appels réseau et RecyclerView pour l'affichage fluide des données.

📱 Fonctionnalités
Fonctionnalité	Description
📖 Lecture des contacts système	Accès au ContentResolver Android pour récupérer noms et numéros
🔐 Gestion des permissions	Demande dynamique de permission READ_CONTACTS
☁️ Synchronisation distante	Envoi des contacts vers un serveur backend
🔍 Recherche distante	Recherche de contacts par nom ou numéro dans la base distante
🎨 Interface fluide	RecyclerView pour un affichage performant
🗄️ Structure du Backend (PHP/MySQL)
Le serveur doit être organisé comme suit dans votre dossier htdocs (XAMPP) ou www (WAMP) :

text
numberbook-api/
├── config/
│   └── Database.php           # Connexion PDO à MySQL
├── model/
│   └── Contact.php            # Modèle objet Contact
├── service/
│   └── ContactService.php     # Logique métier (Insert, GetAll, Search)
└── api/
    ├── insertContact.php      # Endpoint d'insertion
    ├── getAllContacts.php     # Endpoint de récupération de tous les contacts
    └── searchContact.php      # Endpoint de recherche
🗄️ Installation de la Base de Données
1. Créer la base de données
sql
CREATE DATABASE IF NOT EXISTS numberbook 
CHARACTER SET utf8mb4 
COLLATE utf8mb4_unicode_ci;

USE numberbook;
2. Créer la table contact
sql
CREATE TABLE contact (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    phone VARCHAR(50) NOT NULL,
    source VARCHAR(50) DEFAULT 'mobile',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
🤖 Configuration Android
Prérequis techniques
Retrofit 2 : Appels API RESTful

Gson : Conversion JSON

RecyclerView : Affichage liste performante

AndroidX : Bibliothèques support

<img width="185" height="148" alt="LAB200" src="https://github.com/user-attachments/assets/e01cf2b8-ff7a-41e4-8a9e-c28a42e809ee" />
