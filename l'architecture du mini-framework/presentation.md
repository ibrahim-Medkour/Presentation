---
marp: true
theme: default
paginate: true
style: |
 
  section.cover {
    background: linear-gradient(135deg, #123B65, #a9bde9);
    color: white;
    text-align: center;
    justify-content: center;
    padding: 55px;
  }

  section.cover h1 {
    color: white;
    border: none;
    font-size: 48px;
    margin-top: 100px;
    margin-bottom: 15px;
  }

  section.cover h2 {
    color: #FBBF24;
    font-size: 30px;
  }

  section.cover p {
    font-size: 20px;
  }

  
  section.cover .logos {
    position: absolute;
    top: 25px;
    left: 0;
    right: 0;
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 60px;
  }

  section.cover img {
    max-height: 120px;
    max-width: 250px;
    object-fit: contain;
    padding: 0;
    background: transparent;
    border-radius: 0;
  }


  section.cover .info {
    background: rgba(255, 255, 255, 0.12);
    border: 1px solid rgba(255, 255, 255, 0.3);
    border-radius: 12px;
    padding: 15px 25px;
    margin: 25px auto;
    max-width: 650px;
  }

  section.cover .info p {
    margin: 8px;
    color: white;
  }

---

<!-- _class: cover -->

<div class="logos">
  <img src="assets/Logo-ofppt.png" alt="Logo OFPPT" />
  <img src="assets/Logo-solicode.png" alt="Logo SoliCode" />
</div>

# Mini-framework MVC

## Comprendre son fonctionnement

<p style="color:#FBBF24; font-size:22px;">
Structure · Responsabilités · Communication
</p>

<div class="info">

**Présenté par :** Ibrahim Medkour

**Encadré par :** ES-SARRAJ Fouad

</div>




---

# Plan

<div style="background:#DBEAFE; padding:20px; border-radius:12px;">

1. Introduction
2. Structure du framework
3. Rôle des couches
4. Communication entre les couches
5. Exemple pratique
6. Conclusion

</div>

---

# 1. Introduction

## C'est quoi un mini-framework MVC ?

Un mini-framework est une petite structure qui facilite le développement d'une application web.

### MVC permet de :

- Organiser le code
- Séparer les responsabilités
- Faciliter la maintenance

---

# 2. Structure du framework

<div style="background:#DBEAFE; padding:20px; border-radius:12px;">

```text
public/
  index.php

routes/
  web.php

app/
  Controllers/
  Models/
  Services/

views/
  articles/
    index.php
```

</div>

**Chaque dossier possède un rôle précis.**

---

# 3. Les différentes couches

<div style="display:flex; gap:20px;">

<div style="flex:1; background:#DBEAFE; padding:20px; border-radius:12px;">

## Model

Gère les données.

- Lire les données
- Ajouter ou modifier
- Communiquer avec la base de données

</div>

<div style="flex:1; background:#FFEDD5; padding:20px; border-radius:12px;">

## View

Affiche les informations.

- HTML
- Interface
- Présentation des données

</div>

</div>

---

# 4. Les autres couches

<div style="background:#DBEAFE; padding:15px; border-radius:12px;">

### Controller

Reçoit la demande et coordonne le traitement.

</div>

<div style="background:#FFEDD5; padding:15px; border-radius:12px;">

### Service

Contient la logique métier de l'application.

</div>

<div style="background:#D1FAE5; padding:15px; border-radius:12px;">

### Router

Détermine quel Controller doit traiter la demande.

</div>

---

<!-- _class: diagram -->

# 5. Comment les couches communiquent ?

```text
        Utilisateur
             ↓
           Router
             ↓
         Controller
             ↓
           Service
             ↓
           Model
             ↓
       Base de données
```

**La View affiche ensuite les données à l'utilisateur.**

---

# 6. Exemple pratique

## Afficher la liste des articles

<div style="background:#DBEAFE; padding:20px; border-radius:12px;">

1. L'utilisateur ouvre `/articles`.
2. Le Router reconnaît la route.
3. Le Controller appelle le Service.
4. Le Service demande les articles au Model.
5. Le Controller transmet les données à la View.
6. La View affiche les articles.

</div>

---

# 7. Pourquoi cette organisation ?

<div style="display:flex; gap:15px;">

<div style="flex:1; background:#DBEAFE; padding:20px; border-radius:12px;">

### Organisation

Code mieux organisé

</div>

<div style="flex:1; background:#FFEDD5; padding:20px; border-radius:12px;">

### Séparation

Responsabilités séparées

</div>

</div>

<div style="display:flex; gap:15px; margin-top:15px;">

<div style="flex:1; background:#D1FAE5; padding:20px; border-radius:12px;">

### Maintenance

Modifications plus faciles

</div>

<div style="flex:1; background:#EDE9FE; padding:20px; border-radius:12px;">

### Réutilisation

Code réutilisable

</div>

</div>

---

# 8. Conclusion

<div style="background:#DBEAFE; padding:25px; border-radius:12px;">

Le mini-framework MVC permet de séparer les responsabilités de l'application.

### Chaque couche a son rôle.

Ensemble, elles permettent de construire une application web organisée et évolutive.

</div>

