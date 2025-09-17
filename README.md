# 🕰️ ePointage : Système de pointage intelligent

ePointage est une application web de gestion de l'assiduité et de l'emploi du temps conçue pour les ministères et les services publics. Elle permet aux employés d'enregistrer leurs heures de travail et aux responsables de générer des rapports agrégés.

Cette application est construite sur un backend **Spring Boot** et utilise une architecture web monolithique traditionnelle, avec une interface utilisateur rendue côté serveur.

---

## **🚀 Fonctionnalités Clés**

- **Pointage sécurisé :** Enregistrement des heures d'arrivée et de départ via une interface web simple.
- **Tableaux de bord :** Visualisation agrégée des données de pointage pour les responsables.
- **Génération de rapports :** Création de rapports personnalisés pour l'exportation.
- **Interface Web Responsive :** L'interface utilisateur s'adapte à différentes tailles d'écran (mobile, tablette, bureau).

---

## **🛠️ Technologies Utilisées**

| Composant   | Technologie         | Description                                                    |
| :---------- | :------------------ | :------------------------------------------------------------- |
| **Backend** | **Spring Boot**     | Framework Java pour le développement web.                      |
|             | **Spring MVC**      | Framework pour la création d'applications web traditionnelles. |
|             | **Spring Security** | Gestion de l'authentification et de l'autorisation en interne. |
|             | **JTE**             | Moteur de templating pour l'interface web.                     |
|             | **PostgreSQL**      | Base de données relationnelle pour la persistance des données. |

---

## **⚙️ Prérequis**

- **Java JDK** (version 21 ou supérieure)
- **Gradle** (la version du projet est recommandée)
- **PostgreSQL** (avec une base de données nommée `e_pointage`)

---

## **📦 Installation et Lancement**

### **1. Cloner le projet**

```bash
git clone https://github.com/dchaibou/e-pointage.git
cd e-pointage
```

### **2. Configurer le fichier `.env`**

Créez un fichier nommé **`.env`** à la racine de votre projet. Ce fichier contiendra les variables d'environnement sensibles pour votre base de données.

```bash
# Variables de connexion à la base de données
DB_USERNAME=votre_utilisateur
DB_PASSWORD=votre_mot_de_passe
```

### **3. Configurer et lancer l'application**

L'application charge les variables du fichier `.env` au démarrage.

```bash
# Pour lancer l'application en mode développement
./gradlew bootRun

# Ou pour lancer en mode de production
./gradlew bootJar
java -jar build/libs/ePointage-backend.jar
```

L'application sera accessible dans votre navigateur à l'adresse `http://localhost:8080`.

---

## **🔒 Authentification**

L'authentification est gérée en interne par **Spring Security**. Par défaut, vous pouvez configurer des utilisateurs en mémoire ou utiliser votre base de données pour la gestion des comptes.

---

## **🏗️ Structure du Projet**

```
.
├── .env                      # Fichier des variables d'environnement
├── src/main/java/...         # Code source Java
├── src/main/resources/       # Fichiers de configuration
│   └── jte/                  # Templates JTE
└── build.gradle              # Fichier de build Gradle
```
