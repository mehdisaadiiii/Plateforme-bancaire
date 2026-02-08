# 🏦 Plateforme bancaire — Scrooge Bank

Application web de plateforme bancaire développée avec **Flask** (Python). Elle permet aux **clients** de gérer leurs comptes (courant et épargne) et aux **employés** de gérer l’ensemble des clients et de leurs opérations.

---

## 📋 Sommaire

- [Fonctionnalités](#-fonctionnalités)
- [Structure du projet](#-structure-du-projet)
- [Prérequis](#-prérequis)
- [Installation](#-installation)
- [Lancement](#-lancement)
- [Utilisation](#-utilisation)
- [Stockage des données](#-stockage-des-données)
- [Sécurité](#-sécurité)
- [Technologies](#-technologies)

---

## ✨ Fonctionnalités

### Côté client
- **Inscription** : création de compte avec email, mot de passe, nom, prénom, nom d’utilisateur et photo de profil (JPG).
- **Connexion** : authentification par email et mot de passe (sessions Flask).
- **Tableau de bord** : consultation des soldes (compte courant et compte épargne).
- **Compte courant** : ajout et retrait d’argent.
- **Compte épargne** : ajout et retrait d’argent.
- **Profil** : modification du prénom et du nom.
- **Historique** : chaque client dispose d’un fichier CSV personnel pour les opérations (nommé selon prénom/nom).

### Côté employé
- **Connexion** : identifiants dédiés (voir section [Utilisation](#-utilisation)).
- **Liste des clients** : affichage de tous les clients enregistrés.
- **Détail client** : consultation des infos et soldes d’un client, avec historique des opérations.
- **Ajout de client** : création d’un nouveau client (formulaire + photo de profil).
- **Suppression de client** : suppression d’un client de la base.
- **Modification des soldes** : depuis la fiche client, ajout ou retrait sur compte courant ou épargne.

---

## 📁 Structure du projet

```
ProjectpythonBank/
├── flaskblog.py          # Application Flask principale (routes, logique métier)
├── forms.py              # Formulaires WTForms (inscription, connexion)
├── customers.csv          # Base des clients (email, mot de passe, soldes, etc.)
├── README.md
├── requirements.txt
├── static/               # CSS, images, favicons, photos de profil
│   ├── main.css
│   ├── logo.jpg
│   └── *.jpg, *.ico, *.png
├── templates/            # Templates Jinja2 (HTML)
│   ├── layout.html       # Structure de base
│   ├── home.html         # Page d’accueil (choix Client / Employé)
│   ├── login.html        # Connexion client
│   ├── login1.html      # Connexion employé
│   ├── registration.html
│   ├── customer.html     # Tableau de bord client
│   ├── employee.html     # Interface employé
│   ├── Aboutcustomer.html
│   ├── add_money.html    # Ajout compte courant
│   ├── add_money1.html   # Ajout compte épargne
│   ├── retray_money.html # Retrait compte courant
│   ├── subs_money.html   # Retrait compte épargne
│   ├── modify_customer.html
│   └── ...
└── *.csv                 # Fichiers d’historique par client (ex: MS-10-13-05.csv)
```

---

## 🔧 Prérequis

- **Python 3.8+**
- **pip** (gestionnaire de paquets Python)

---

## 📦 Installation

1. **Cloner le dépôt** (ou extraire le projet) :

   ```bash
   git clone https://github.com/mehdisaadiiii/Plateforme-bancaire.git
   cd Plateforme-bancaire
   ```

2. **Créer un environnement virtuel** (recommandé) :

   ```bash
   python -m venv venv
   source venv/bin/activate   # Linux / macOS
   # ou : venv\Scripts\activate   # Windows
   ```

3. **Installer les dépendances** :

   ```bash
   pip install -r requirements.txt
   ```

---

## 🚀 Lancement

```bash
python flaskblog.py
```

L’application est accessible à l’adresse : **http://127.0.0.1:5000** (mode debug activé).

---

## 📖 Utilisation

### Page d’accueil
- **Client** : bouton « Customer » → formulaire de connexion client (email + mot de passe).
- **Employé** : bouton « Employee » → formulaire de connexion employé.

### Identifiants employé (par défaut)
- **Nom d’utilisateur** : `employee`
- **Mot de passe** : `A1234`

*(À modifier en production ; voir section [Sécurité](#-sécurité).)*

### Comptes
- **Compte courant** : dépôts et retraits via les pages « Add Money » et « Subtract Money » (compte courant).
- **Compte épargne** : mêmes actions pour le compte épargne (pages dédiées).

---

## 💾 Stockage des données

- **`customers.csv`**  
  Colonnes : `Email`, `Password`, `Username`, `First name`, `Last name`, `Balance in savings`, `Balance in current`.  
  Un enregistrement par client.

- **Fichiers CSV par client**  
  Nom du fichier : `XX-NN-PP-PP.csv` où :
  - `XX` = initiales (Prénom + Nom),
  - `NN` = longueur du prénom + nom (sur 2 chiffres),
  - `PP` = positions des deux premières lettres du prénom dans l’alphabet.  
  Exemple : Mehdi Saadi → `MS-10-13-05.csv`.  
  Contenu : historique des opérations (colonnes liées aux soldes courant/épargne et montants).

- **Photos de profil**  
  Enregistrées dans le dossier `static/` (format JPG autorisé).

---

## 🔒 Sécurité

- **En développement** : clé secrète Flask et mot de passe employé sont en dur dans le code.
- **En production**, il est recommandé de :
  - utiliser des variables d’environnement pour `SECRET_KEY` et les identifiants employé ;
  - ne pas stocker les mots de passe en clair (hachage type bcrypt/argon2) ;
  - renforcer la gestion des sessions et des cookies.

---

## 🛠 Technologies

| Technologie    | Usage                          |
|----------------|--------------------------------|
| **Flask**      | Serveur web, routes, sessions  |
| **Flask-WTF**  | Formulaires et validation      |
| **WTForms**    | Champs et validateurs          |
| **Pandas**     | Lecture/écriture du CSV clients |
| **email-validator** | Validation des emails   |
| **Jinja2**     | Templates HTML (intégrés à Flask) |
| **CSV**        | Persistance clients et historiques |

---

## 📄 Licence

Projet à but pédagogique (EFREI M1 S1 API).

---

## 👤 Auteur

Projet réalisé dans le cadre du cours API — EFREI Paris.

Repository : [https://github.com/mehdisaadiiii/Plateforme-bancaire](https://github.com/mehdisaadiiii/Plateforme-bancaire)
