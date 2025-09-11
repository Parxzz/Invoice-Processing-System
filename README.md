📄 Invoice Processing System

An end-to-end Invoice Management Application built with Spring Boot (Backend), React.js (Frontend), and MySQL (Database).
This system allows users to upload, view, and manage invoices with a simple and modern UI.

🚀 Features

✅ Add new invoices with vendor, product, amount, and date.

✅ View all invoices in a responsive table.

✅ Mark invoices as done or delete them.

✅ Backend powered by Spring Boot + MySQL for persistent storage.

✅ Frontend built with React + Material UI (MUI).

✅ REST API integration using Axios.

✅ Clean and responsive design for smooth workflow.

🛠️ Tech Stack
Frontend

⚛️ React.js (Vite / CRA)

🎨 Material UI (MUI)

🔄 Axios for API calls

Backend

☕ Spring Boot 3

🗄️ MySQL (via Spring Data JPA / Hibernate)

🌐 REST API

⚡ Maven

⚙️ Installation
1. Clone the Repository
git clone https://github.com/<your-username>/invoice-processing-system.git
cd invoice-processing-system

2. Setup MySQL Database

Open MySQL and create a new database:

CREATE DATABASE invoice_db;


Update your application.properties (inside server/src/main/resources/):

spring.datasource.url=jdbc:mysql://localhost:3306/invoice_db
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

3. Backend Setup (Spring Boot)
cd server
./mvnw spring-boot:run


Runs on http://localhost:8080

4. Frontend Setup (React)
cd client
npm install
npm start


Runs on http://localhost:3000

📡 API Endpoints
Method	Endpoint	Description
GET	/invoice	Get all invoices
POST	/invoice	Add a new invoice
DELETE	/invoice/{id}	Delete an invoice
🖼️ Screenshots
Invoice Dashboard (React + MUI Table)

(Add your screenshot here)

Add Invoice Form

(Add your screenshot here)

🗄️ Database Schema (MySQL)

Your invoice table will look like this:

CREATE TABLE invoice (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    vendor VARCHAR(100) NOT NULL,
    product VARCHAR(100) NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    date DATE NOT NULL,
    status VARCHAR(50) DEFAULT 'Pending'
);

👨‍💻 Author

Paras Soni
🔗 LinkedIn
 | 🔗 GitHub

⚡ Feel free to fork, star, and contribute to improve this project!
