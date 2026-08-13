# 🏥 HealthDotNet

**HealthDotNet** is a Java-based **Hospital Management System** built using **JSP, Servlets, JDBC, Maven, and MySQL**. The project provides role-based management for **patients, doctors, receptionists, and administrators**, along with appointment scheduling, prescriptions, reports, and payment tracking.

---

## 📌 Features

### 👨‍⚕️ Patient

* Register and login
* Book appointments
* View appointment status
* Access medical reports and prescriptions

### 🩺 Doctor

* Login securely
* View assigned appointments
* Add diagnosis and prescription notes
* Generate patient reports

### 🧾 Receptionist

* Manage appointment scheduling
* Assign doctors based on specialty
* Track waiting appointments

### 🔐 Admin

* Manage users and roles
* Monitor activity logs
* Oversee appointments and payments

### 💳 Additional Features

* Medicine management
* Prescription tracking
* Payment records
* Activity logging for auditing

---

## 🛠️ Tech Stack

| Technology         | Purpose                         |
| ------------------ | ------------------------------- |
| **Java**           | Core application logic          |
| **JSP & Servlets** | Web layer                       |
| **JDBC**           | Database connectivity           |
| **MySQL**          | Relational database             |
| **Maven**          | Build and dependency management |
| **Apache Tomcat**  | Application server              |

---

## 📂 Project Structure

```text
healthdotnet/
├── pom.xml
├── healthdotnetdb.sql
└── src/
    └── main/
        ├── java/
        └── webapp/
            └── index.jsp
```

---

## 🚀 Setup Instructions

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/healthdotnet.git
cd healthdotnet
```

---

### 2️⃣ Create the Database

Open MySQL and execute:

```sql
SOURCE healthdotnetdb.sql;
```

This will:

* Create the database `healthdotnetdb`
* Create all required tables
* Insert sample data

---

### 3️⃣ Configure Database Connection

Create a JDBC utility class (for example `DBConnection.java`) and update the credentials:

```java
String url = "jdbc:mysql://localhost:3306/healthdotnetdb";
String user = "root";
String password = "your_password";
```

---

### 4️⃣ Build the Project

```bash
mvn clean package
```

The generated WAR file will be available in:

```text
target/healthdotnet.war
```

---

### 5️⃣ Deploy to Tomcat

Copy the WAR file to Tomcat:

```text
<TOMCAT_HOME>/webapps/
```

Start Tomcat and open:

```text
http://localhost:8080/healthdotnet
```

---

## ▶️ Run Using Maven (Optional)

The project includes the **Tomcat Maven Plugin**.

Run directly with:

```bash
mvn tomcat7:run
```

Application URL:

```text
http://localhost:8080/healthdotnet
```

---

## 🔑 Sample Login Accounts

| Role         | Username        | Password  |
| ------------ | --------------- | --------- |
| Admin        | `admin1`        | `pass123` |
| Doctor       | `doctor1`       | `pass123` |
| Doctor       | `doctor2`       | `pass123` |
| Patient      | `patient1`      | `pass123` |
| Receptionist | `receptionist1` | `pass123` |

> ⚠️ These credentials are for **development/testing only**.

---

Happy Learning!
