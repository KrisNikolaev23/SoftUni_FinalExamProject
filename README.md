
# 🏎️ F1 Unofficial  
A complete Formula 1 statistics and management platform built with **Spring Boot**, **Java 17**, **Thymeleaf**, **MySQL**, and **Live Racing APIs**.

---

## 🌟 Features

### 👤 User System
- Registration & Login (Spring Security)
- Role-based access (`ROLE_USER`, `ROLE_ADMIN`)
- Admin dashboard with control over all data

### 🛠 Admin Capabilities
- Manage Drivers  
- Manage Teams  
- Manage Tracks  
- Manage Races, Sessions & Results  
- Automatic update of driver & constructor standings  

### 🏁 Racing Data
- Race Weekend Sessions: FP1, FP2, FP3, Qualifying, Sprint, Race  
- FIA-compliant points calculation system  
- Real-time standings updates  

### 🌐 API Integration
Supports external live data providers such as:
- **OpenF1 API**
- **Ergast Developer API**

All API processing is handled inside the `f1_stats_service` module.

---

## 📂 Project Structure

```
F1unofficial/
│
├── model/                 # Entities
├── repository/            # JPA repositories
├── service/               # Business logic
├── service/standings/     # Standings calculation services
├── web/controller/        # MVC controllers
├── web/controller/admin/  # Admin panel controllers
│
├── templates/             # Thymeleaf HTML pages
│   ├── admin/
│   ├── drivers/
│   ├── teams/
│   ├── tracks/
│   └── auth/
│
├── static/
│   ├── css/
│   ├── images/
│   └── js/
│
└── f1_stats_service/      # External API integration module
```

---

## ⚙️ Installation & Setup

1️⃣ **Clone the project**  
```
git clone https://github.com/YOUR_USERNAME/F1unofficial.git
```

2️⃣ **Configure MySQL**  
Update `src/main/resources/application.properties`:

```
spring.datasource.url=jdbc:mysql://localhost:3306/f1_unofficial
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD
spring.jpa.hibernate.ddl-auto=update
```

3️⃣ **Add API Keys** in `f1_stats_service` module:

```
hyprace.api.key=YOUR_KEY
hyprace.api.host=hyprace-api.p.rapidapi.com
hyprace.api.base-url=https://hyprace-api.p.rapidapi.com/v2
```

4️⃣ **Run Application**
```
mvn spring-boot:run
```

---

## 🧮 Standings System

Driver and constructor standings update automatically when:
- Race results are submitted  
- Sessions are completed  
- Fastest laps award extra points  

The full standings logic is implemented in:
```
/service/standings/DriverStandingsService.java  
/service/standings/ConstructorStandingsService.java
```

---

## 🔧 API Module (f1_stats_service)

Handles:
- Fetching live race data  
- Mapping API responses to internal DTOs  
- Updating local database from API data  

---

## 📜 License
MIT License © 2025 — Kristian Nikolaev

---

## ✨ Author
Created with passion for Formula 1 and Java development.

