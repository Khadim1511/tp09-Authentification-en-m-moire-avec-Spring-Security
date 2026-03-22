# tp09-Authentification-en-mémoire-avec-Spring-Security

Ce projet est une démonstration de l'implémentation d'une authentification en mémoire (**In-Memory Authentication**) en utilisant **Spring Boot 3** et **Spring Security 6**.

## 🚀 Fonctionnalités
- Authentification sécurisée via un formulaire.
- Gestion des rôles (`USER`, `ADMIN`).
- Protection des routes selon les privilèges.
- Déconnexion gérée par Spring Security.

## 🛠️ Stack Technique
- **Framework** : Spring Boot 3.3.0
- **Sécurité** : Spring Security 6
- **Template Engine** : Thymeleaf
- **Java** : 17

## 🔑 Identifiants de Test
| Utilisateur | Mot de passe | Rôle |
| :--- | :--- | :--- |
| `admin` | `1234` | `ADMIN` |
| `user` | `1111` | `USER` |

## 📸 Captures d'écran

### Page de Connexion
![Connexion](screenshots/login.png)

### Dashboard Utilisateur (Accessible par USER et ADMIN)
![User Dashboard](screenshots/user-dashboard.png)

### Dashboard Administrateur (Réservé à ADMIN)
![Admin Dashboard](screenshots/admin-dashboard.png)

## ⚙️ Configuration Directe
Le projet utilise une configuration Java pour définir les utilisateurs et les règles de sécurité :
```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/admin/**").hasRole("ADMIN")
            .requestMatchers("/user/**").hasAnyRole("USER", "ADMIN")
            .anyRequest().authenticated()
        )
        // ...
}
```

## 🏃 Comment lancer le projet ?
1. Clonez le repository.
2. Assurez-vous d'avoir Java 17+ installé.
3. Lancez l'application avec Maven :
   ```bash
   mvn spring-boot:run
   ```
4. Accédez à l'URL : `http://localhost:8081/`
