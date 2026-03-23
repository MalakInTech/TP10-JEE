# Spring Security Demo – Formulaire de Connexion Personnalisé

Ce projet est une application **Spring Boot** permettant de mettre en place une **authentification en mémoire** avec un formulaire de connexion entièrement personnalisé.  
L'application gère les redirections selon les rôles, affiche des messages d'erreur clairs et propose des pages stylisées avec **Thymeleaf**.

Le projet utilise plusieurs technologies du framework Spring :

- **Spring Web** pour créer les endpoints
- **Spring Security 6** pour l'authentification et le contrôle d'accès
- **Thymeleaf** pour le rendu des vues HTML côté serveur

---

# 📌 Objectif du TP

À travers ce projet, j'ai appris à :

- Décrire le **flux complet d'authentification** dans Spring Security
- Configurer un **formulaire de login personnalisé**
- Gérer les **redirections** après succès ou échec de connexion
- Comprendre le rôle de chaque composant (`HttpSecurity`, `UserDetailsService`, `SecurityFilterChain`)
- Implémenter une **page de logout** propre et sécurisée

---

# 🛠️ Technologies utilisées

- Java 17
- Spring Boot 3.x
- Spring Web
- Spring Security 6
- Thymeleaf
- Maven

---

## 1️⃣ Création du projet Spring Boot

Création du projet avec **Spring Initializr** en sélectionnant les dépendances nécessaires :

- Spring Web
- Spring Security
- Thymeleaf
- Spring Boot DevTools

Structure du projet :


---

## 2️⃣ Flux d'authentification Spring Security

Avant de coder, voici le cheminement d'une requête :

1. L'utilisateur accède à une ressource protégée (`/user/dashboard`)
2. Spring Security intercepte la requête via la `SecurityFilterChain`
3. L'utilisateur non authentifié est redirigé vers `/login`
4. Le formulaire envoie une requête `POST` vers `/authenticate`
5. Spring Security compare les identifiants avec le `UserDetailsService`
6. **Succès** → redirection vers `/home` — **Échec** → retour sur `/login?error=true`

---

## 3️⃣ Configuration de la sécurité – SecurityConfig

---

## 4️⃣ Contrôleur – AuthController

---

## 5️⃣ Page de connexion personnalisée – login.html

Formulaire envoyé en `POST` vers `/authenticate` avec gestion des messages d'erreur et de déconnexion via Thymeleaf

---

## 6️⃣ Pages de redirection

### home.html
Page d'accueil après connexion réussie avec liens vers les espaces USER et ADMIN.

### user-dashboard.html
Accessible aux rôles `USER` et `ADMIN`. Affiche un badge de rôle et un bouton de déconnexion.

### admin-dashboard.html
Réservée exclusivement au rôle `ADMIN`. Affiche un badge de rôle et un bouton de déconnexion.

> Le bouton de déconnexion utilise un formulaire `POST` obligatoire avec Spring Security 6 :
> ```html
> <form th:action="@{/logout}" method="post">
>     <button type="submit">Se déconnecter</button>
> </form>
> ```

---

## 7️⃣ Lancement de l'application

Depuis l'IDE :
```
Run SpringSecurityDemoApplication
```

L'application écoute sur :
```
http://localhost:8080
```

---

## 9️⃣ Captures d'écran

### 1️⃣ Page de connexion – compte `user`


---

### 2️⃣ Page de connexion – compte `admin`


---

### 3️⃣ Page d'accueil après connexion réussie


---

### 4️⃣ Espace utilisateur `/user/dashboard`


---

### 5️⃣ Espace administrateur `/admin/dashboard`


---

### 6️⃣ Accès refusé à `/admin/dashboard` depuis le compte `user`


---

### 7️⃣ Déconnexion réussie


---

# 👩‍💻 Auteur

- Nom : Malak El Mallouky
- Filière : SIR
