# 💄 Cosmétique E-commerce

Un site d’**e-commerce en ligne** dédié à la vente de **produits cosmétiques**, développé avec **Spring Boot (backend)** et **ReactJS (frontend)**.

Le projet propose une plateforme moderne et élégante, avec deux interfaces :

* **Une interface administrateur** pour gérer les produits, les promotions et les commandes.
* **Une interface client** pour naviguer, commander et payer les produits cosmétiques.

---

## 🚀 Cloner le projet

```bash
git clone https://github.com/ToslinRazafy/Cosm-tique-E-commerce.git
cd Cosm-tique-E-commerce
```

---

## ⚙️ Configuration du Backend (Spring Boot)

1. Ouvre un terminal dans le dossier `backend/`

   ```bash
   cd backend
   ```

2. Configure la base de données **PostgreSQL** dans le fichier `application.properties` :

   ```properties
   # Base de données PostgreSQL
   spring.datasource.url=jdbc:postgresql://localhost:5432/gestionvente
   spring.datasource.driver-class-name=org.postgresql.Driver
   spring.datasource.username=votre_username
   spring.datasource.password=votre_mot_de_passe
   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true
   spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect

   # Email
   spring.mail.host=smtp.gmail.com
   spring.mail.port=587
   spring.mail.username=votre_email
   spring.mail.password=votre_code_application
   spring.mail.properties.mail.smtp.auth=true
   spring.mail.properties.mail.smtp.starttls.enable=true

   # Stripe
   # Serveur
   server.port=8080

   # Répertoire pour stocker les images
   spring.servlet.multipart.enabled=true
   spring.servlet.multipart.max-file-size=10MB
   spring.servlet.multipart.max-request-size=10MB
   upload-dir=/uploads/

   logging.level.org.springframework.mail=DEBUG
   logging.level.jakarta.mail=DEBUG
   ```

3. Assure-toi que ta base de données PostgreSQL est créée :

   ```sql
   CREATE DATABASE gestionvente;
   ```

4. Lance le serveur backend :

   ```bash
   mvn spring-boot:run
   ```

   Le backend démarre sur :
   👉 **[http://localhost:8080](http://localhost:8080)**

---

## 💻 Lancer le Frontend (React + Vite)

1. Ouvre un nouveau terminal dans le dossier `frontend/` :

   ```bash
   cd frontend
   ```

2. Installe les dépendances :

   ```bash
   npm install
   ```

3. Lance le projet :

   ```bash
   npm run dev
   ```

   Le frontend démarre sur :
   👉 **[http://localhost:5173](http://localhost:5173)**

---

## 🧾 Technologies utilisées

* **Frontend :** ReactJS + Vite + Axios + Tailwind CSS
* **Backend :** Spring Boot + Spring Data JPA + Spring Security + JWT
* **Base de données :** PostgreSQL
* **Email :** SMTP Gmail

---

## 🤝 Auteur

👤 **Toslin Razafitsotra**
📧 [](mailto:razafitosy@gmail.com)
🌐 [GitHub – ToslinRazafy](https://github.com/ToslinRazafy)