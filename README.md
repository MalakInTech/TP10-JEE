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

<img width="643" height="613" alt="structure" src="https://github.com/user-attachments/assets/67732b7c-5477-416e-9a98-df4255f45343" />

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

<img width="1575" height="806" alt="LoginUser" src="https://github.com/user-attachments/assets/04504978-4f2f-4520-b02e-73e82938f71a" />

---

### 2️⃣ Page de connexion – compte `admin`

<img width="1597" height="855" alt="Login" src="https://github.com/user-attachments/assets/7d0690a3-4389-42ae-a5d2-50eb922d927a" />

---

### 3️⃣ Page d'accueil après connexion réussie

<img width="1592" height="812" alt="HomeAdmin" src="https://github.com/user-attachments/assets/17d611d5-0a6b-4bfe-acff-43c8c1241607" />

---

### 4️⃣ Espace utilisateur `/user/dashboard`

<img width="1588" height="793" alt="userDash2" src="https://github.com/user-attachments/assets/7c0c4ca8-bcee-440f-ad1e-bc4e0488219c" />

---

### 5️⃣ Espace administrateur `/admin/dashboard`

<img width="1597" height="786" alt="adminDash2" src="https://github.com/user-attachments/assets/974e96af-78ce-4c53-8171-230f905b63af" />

---

### 6️⃣ Accès refusé à `/admin/dashboard` depuis le compte `user`

<img width="746" height="292" alt="accesUserAdmin" src="https://github.com/user-attachments/assets/c6fbeec7-86fb-46c3-8e1a-5426db319cd5" />

---

### 7️⃣ Déconnexion réussie

<img width="1581" height="893" alt="logout=true" src="https://github.com/user-attachments/assets/feda91f7-1feb-4b75-9686-641f8faa25fa" />

---

# 👩‍💻 Auteur

- Nom : Malak El Mallouky
- Filière : SIR
