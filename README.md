# ArtHaus

ArtHaus is a decoupled web application featuring an interactive online marketplace/e-commerce platform. The project is split into a modular architecture combining a responsive web interface, a standalone HTML/CSS template frontend, and a dedicated backend service handling business logic and data persistence.

---

## 🏗️ Project Architecture & Tech Stack

The solution is divided into three primary components:

### 1. ArtHaus Website (`/ArtHaus_Website`)
* **Technology:** ASP.NET Web Forms (`.aspx`), C# (C#)
* **Role:** The dynamic web front-end application. It contains user-facing logic, page routing, and integrates with the backend service layer to display dynamic catalog data and handle user sessions.

### 2. ArtHaus Backend Service (`/ArtHaus Service`)
* **Technology:** Visual Basic .NET (VB.NET), .NET Framework / WCF / Web API
* **Database:** SQL Server LocalDB (managed via Visual Studio Server Explorer)
* **Role:** The data and business logic abstraction layer. This component handles core transactional operations, database connections, and contains documentation regarding payment integration.

### 3. Karma Frontend Template (`/karma-master`)
* **Technology:** HTML5, CSS3, SCSS, JavaScript (JS)
* **Role:** The UI blueprint repository. This contains the pre-designed e-commerce template files (`index.html`, `category.html`, `single-product.html`, `cart.html`, `checkout.html`) used as the structural and aesthetic foundation for the `.aspx` views.

---

## 📂 Repository Structure

```text
ArtHaus/
│
├── ArtHaus_Website/               # ASP.NET C# Web Application
│   ├── ArtHaus_Website.sln        # Visual Studio Solution File
│   ├── ArtHaus_Website/           # Source files (.aspx, .aspx.cs, web.config)
│   └── flo diagram.png            # Application flowchart / architecture diagram
│
├── ArtHaus Service/               # VB.NET Backend Service Layer
│   ├── ArtHaus.sln                # Visual Studio Service Solution File
│   ├── ArtHaus/                   # Source files (.vb)
│   └── ArtHaus Database Design and Payment I... # Documentation for DB and Payments
│
└── karma-master/                  # Static E-commerce HTML/CSS/JS Assets
    ├── css/ & scss/               # Stylesheets
    ├── js/                        # Frontend Scripts
    ├── img/                       # Product and UI images
    └── *.html                     # Core marketplace page layouts
