# Projet Django - Gestion des Employés (CRUD)

Ce projet est un **exercice d'apprentissage Django** qui consiste à développer une application permettant de gérer des employés à travers un système **CRUD** (Create, Read, Update, Delete).  

---

## 🚀 Fonctionnalités

- **Ajouter** un employé (nom, prénom, email, poste, salaire, etc.)  
- **Lister** tous les employés enregistrés  
- **Modifier** les informations d’un employé existant  
- **Supprimer** un employé  
- Interface simple et intuitive avec Django et ses templates  

---

## 🛠️ Technologies utilisées

- **Python 3.15.5**  
- **Django 5.2.5**
- **SQLite** (base de données par défaut de Django)  
- **HTML / CSS** (templates pour l’interface utilisateur)  

---

## STRUCTURE DU PROJET 

CRUD-DJANGO/
│
├── employe/
│   ├── __pycache__/
│   ├── migrations/
│   ├── templates/employe/
│   │   ├── base.html
│   │   ├── confirmer_suppression.html
│   │   ├── formulaire.html
│   │   ├── list.html
│   │
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
│
├── employe_projet/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── env/
├── db.sqlite3
├── manage.py
└── README.md






