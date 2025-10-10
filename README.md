# 📚 Exercice ELAN Formation — *"Manip DOM"*

## 📝 À propos  
Ce projet est un **exercice de pratique en JavaScript**, visant à manipuler le **DOM** et à explorer les **interactions dynamiques** entre HTML, CSS et JS.  

L’objectif est de créer un petit **jeu de clic** :  
L’utilisateur doit cliquer sur les cases numérotées dans l’ordre croissant.  
- ✅ En cas de réussite, les cases s’illuminent pour signaler la victoire.  
- ❌ En cas d’erreur, le jeu se réinitialise automatiquement.  
- ℹ️ Si l’utilisateur reclique sur une case déjà validée, un message visuel lui indique qu’elle est déjà sélectionnée.  

Ce projet illustre la **logique conditionnelle**, la **gestion des événements** et la **manipulation dynamique du DOM**.

---

## 🧠 Notions abordées  

### ⚙️ Manipulation du DOM  
- Création et **clonage d’éléments HTML** (`createElement`, `cloneNode`)  
- **Insertion dynamique** d’éléments dans le DOM (`appendChild`)  
- Sélection d’éléments avec `querySelector` et `querySelectorAll`  

### 🧩 Logique et interactions utilisateur  
- Ajout d’**événements** via `addEventListener("click", ...)`  
- Gestion des **conditions logiques** (`if / else if / else`)  
- Utilisation de **fonctions** pour organiser le code (`shuffleChildren`, `showReaction`)  

### 🎲 Fonctions JavaScript  
- **shuffleChildren(parent)** : mélange les éléments enfants d’un conteneur pour créer un ordre aléatoire  
- **showReaction(type, clickedBox)** : applique une classe CSS temporaire pour afficher un retour visuel (`success`, `error`, `notice`)  

### ⏳ Gestion du temps  
- Utilisation de `setTimeout()` pour **retirer des classes après un délai**, créant des effets d’animation temporaires.  

---

## 🎯 Objectifs pédagogiques  

### Partie **JavaScript**  
- Comprendre la **manipulation du DOM** à travers la création et la modification d’éléments.  
- Gérer les **événements utilisateurs** (clics, réactions visuelles).  
- Approfondir la **logique conditionnelle** et les boucles.  
- Appliquer des **fonctions personnalisées** pour structurer le code.  
- Utiliser des **méthodes de tableau** et des notions de **randomisation** (`Math.random`, `Math.floor`).  

### Partie **Générale**  
- Consolider les connaissances en **HTML, CSS et JS** dans un mini-projet ludique.  
- Développer l’autonomie via la recherche sur :  
  - 📖 [W3C Schools](https://www.w3schools.com/)  
  - 🦊 [MDN Web Docs](https://developer.mozilla.org/)  
  - 💡 [Stack Overflow](https://stackoverflow.com/)  

---
