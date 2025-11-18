Voici un **README.md propre, structuré et prêt pour GitHub**, basé sur tout ce que tu as installé.
Tu peux le copier-coller directement dans ton repo.

---

# 📘 Installation de SQL Server 2022 & SQL Server Management Studio (SSMS)

Ce document décrit **toutes les étapes complètes et propres** pour installer :

* **SQL Server 2022 (Express ou Developer Edition)**
* **SQL Server Management Studio (SSMS)**
* **Tester la connexion et exécuter ses premières requêtes**

Ce guide sert de référence personnelle pour mes projets et mes études.

---

## 🗂️ **1. Télécharger SQL Server 2022**

1. Aller sur le site officiel Microsoft

2. Télécharger **SQL Server 2022 Express** ou **Developer Edition**

3. Lancer l’installeur :

   * `SQL2022-SSEI-Expr.exe` (Express)
   * ou `SQL2022-SSEI-Dev.exe` (Developer)

4. Choisir le mode : **Custom (Personnalisé)**

---

## 🧭 **2. SQL Server Installation Center**

Dans l’interface d'installation :

* Aller dans **Installation**
* Choisir :
  **New SQL Server standalone installation**

---

## 📄 **3. License Terms**

* Cocher **I accept the license terms**
* Next

---

## ☁️ **4. Azure Extension (Ignorer)**

L’installation affiche une étape pour Azure Arc.

➡️ **Ignorer / Skip**
➡️ Cliquer sur **Next**

---

## 🧱 **5. Feature Selection**

Cocher uniquement :

* **Database Engine Services**
* (Optionnel) **SQL Server Browser**

➡️ Laisser toutes les autres options par défaut
➡️ Next

---

## 🏷️ **6. Instance Configuration**

Deux choix possibles :

### ✔️ Option 1 : Default Instance (Recommandé)

* Server Name = `localhost`

### ✔️ Option 2 : Named Instance

* Exemple : `SQLEXPRESS`
* Server Name = `localhost\SQLEXPRESS`

➡️ Choisir l’option de ton choix
➡️ Next

---

## ⚙️ **7. Server Configuration**

Laisser les comptes suggérés :

| Service                    | Startup Type |
| -------------------------- | ------------ |
| SQL Server Database Engine | Automatic    |
| SQL Server Browser         | Disabled     |

➡️ Ne rien changer
➡️ Next

---

## 🔐 **8. Database Engine Configuration**

Étape la plus importante.

### 1️⃣ Mode d’authentification

Sélectionner :
✔️ **Mixed Mode (SQL Server + Windows Authentication)**

### 2️⃣ Mot de passe du compte `sa`

Définir un mot de passe fort (ex : `Admin@123`)

### 3️⃣ Administrateurs SQL Server

Cliquer sur :
✔️ **Add Current User**

➡️ Next

---

## 🚀 **9. Installation**

* Vérifier que toutes les étapes sont en vert
* Cliquer : **Install**
* Attendre la fin
* CLIQUER : **Close**

🎉 SQL Server est maintenant installé !

---

# 🖥️ **10. Installation de SSMS**

1. Télécharger SSMS depuis la page officielle
2. Lancer : `SSMS-Setup.exe`
3. Cliquer : **Install**
4. Ouvrir SSMS après l'installation

---

# 🔌 **11. Tester la connexion à SQL Server**

Dans SSMS → **Connect** :

| Paramètre      | Valeur                                |
| -------------- | ------------------------------------- |
| Server type    | Database Engine                       |
| Server name    | `localhost` ou `localhost\SQLEXPRESS` |
| Authentication | SQL Server Authentication             |
| Login          | `sa`                                  |
| Password       | Ton mot de passe défini               |

➡️ Cliquer **Connect**

Si tu es connecté → ✔️ **SQL Server fonctionne parfaitement**

---

# ✏️ **12. Tester une première requête**

Dans SSMS → **New Query**
Exécuter :

```sql
CREATE DATABASE TestDB;
GO

SELECT name 
FROM sys.databases;
GO
```

---

# 🎯 Résultat attendu

* Installation de SQL Server réussie
* Installation de SSMS réussie
* Connexion testée
* Première base de données créée

---

# 📌 Auteur

Ousmane Keira
Projet personnel — Installation SQL Server

