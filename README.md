<div align="center">
  <img src="docs/screenshots/00_shadow_system_cover_v2.png" alt="ShadowSystem Portfolio Cover" width="100%" />

  <br />
  <br />

  <h1>ShadowSystem</h1>
  <p>
    <b>Public case study for a custom Angular business administration dashboard.</b><br />
    Built end-to-end by Abdullah Elalfy.
  </p>

</div>

<br />

## 🔒 Source Code Privacy Notice

This repository is a public case study for ShadowSystem.  
The original source code is private because the project was built for a real company workflow and contains business-specific implementation details.  
Temporary private access to the original source code may be discussed for serious hiring or technical review purposes.

---

## 📖 Table of Contents
- [🏢 Project Overview](#-project-overview)
- [👤 My Role](#-my-role)
- [💻 Tech Stack](#-tech-stack)
- [✨ Key Features](#-key-features)
- [🏗 Architecture Overview](#-architecture-overview)
- [📸 Screenshots Gallery](#-screenshots-gallery)
- [🔍 Technical Focus](#-technical-focus)
- [🛡 Privacy & Security](#-privacy--security)
- [📁 Source Code Review](#-source-code-review)
- [📄 License & Maintainer](#-license--maintainer)

---

## 🏢 Project Overview

ShadowSystem is a custom internal business administration dashboard designed to support internal daily operations such as clients, contracts, accounting workflows, and reporting. It was built for a real company workflow, providing a centralized platform for managing clients, contracts, and financial accounting.

Unlike public software applications, ShadowSystem focuses strictly on internal operations and efficiency. It is entirely custom-built for specific business requirements and is not a SaaS product or a commercial software product for sale. This is not an open-source community project.

---

## 👤 My Role

Developed end-to-end by Abdullah Elalfy. My core responsibilities included:
- Frontend architecture
- Angular implementation
- UI/UX structure
- Role-based access flow
- Dashboard and business workflow implementation
- Documentation and GitHub presentation

---

## 💻 Tech Stack

- **Angular 17:** Utilizing Standalone Components for modular, lightweight rendering.
- **TypeScript:** For robust type-safe domain modeling and scalable business logic.
- **Tailwind CSS:** Implementing a clean, responsive, and maintainable utility-first design system.
- **RxJS:** Managing asynchronous data streams and reactive state.
- **Architecture:** Feature-based architecture with strict separation of domains.
- **Security:** Role-Based Access Control integrated across routing and interface behavior.

---

## ✨ Key Features

- **Authentication flow:** Secure login with token management and session persistence.
- **Role-Based Access Control:** Granular permission system dictating access to specific features and views.
- **Users and roles management:** Interface for administrators to oversee user accounts and assign security roles.
- **Clients management:** A robust system to track client details and profiles.
- **Contracts management:** Tools to oversee active contracts and payment workflows.
- **Accounting periods workflow:** Managing financial periods and business transaction tracking.
- **Internal financial operations:** Handling manual incomes, miscellaneous expenses, and operational costs.
- **Reports and operational insights:** Dashboards and summaries offering a high-level view of business health.
- **Responsive dashboard layout:** Adapts cleanly to different screen sizes for accessibility across devices.

---

## 🏗 Architecture Overview

The system is conceptually divided into several distinct layers to ensure scalability and separation of concerns:
- **core layer:** Manages application-wide singletons, global configuration, and interceptors.
- **features layer:** Houses the distinct business domains (e.g., authentication, clients, contracts, accounting), keeping logic isolated and cohesive.
- **shared layer:** Contains reusable UI elements, structural components, and common utilities used across features.
- **layout layer:** Defines the structural skeleton, including navigation and global loading states.
- **data-access pattern:** Separates API interaction and Data Transfer Objects (DTOs) from UI-focused domain models.
- **guards and interceptors concept:** Protects routes via role validation and injects authentication headers into requests seamlessly.
- **domain separation:** Enforces strict boundaries between features to prevent circular dependencies and tangled logic.

> For more conceptual details, refer to the [Architecture Overview](docs/ARCHITECTURE.md).

---

## 📸 Screenshots Gallery

*The dashboard leverages a clean, premium interface designed for extended administrative sessions.*

| Dashboard Overview | Contracts Management |
|:---:|:---:|
| <img src="docs/screenshots/01_dashboard_portfolio_v2.png" width="100%" alt="Dashboard Overview" /> <br> *High-level overview of the internal system.* | <img src="docs/screenshots/02_contracts_portfolio_v2.png" width="100%" alt="Contracts Management" /> <br> *Tracking active contracts and payment statuses.* |

| Roles & Permissions | Login Screen |
|:---:|:---:|
| <img src="docs/screenshots/03_roles_permissions_portfolio_v2.png" width="100%" alt="Roles & Permissions" /> <br> *Granular access control and role management.* | <img src="docs/screenshots/04_login_portfolio_v2.png" width="100%" alt="Login Screen" /> <br> *Secure authentication gateway for the dashboard.* |

> See the full [Screenshots Gallery](docs/SCREENSHOTS.md).

---

## 🔍 Technical Focus

This case study highlights several key technical achievements:
- Clean feature-based architecture ensuring business logic remains organized.
- Scalable dashboard structure providing a responsive foundation.
- Maintainable business domain separation preventing tight coupling.
- UI consistency applying a unified design language using Tailwind CSS.
- Real workflow handling translating complex business rules into digital interfaces.
- Permission-driven interface dynamically rendering UI based on access level.

---

## 🛡 Privacy & Security

As this repository acts as a public showcase:
- Screenshots use demo/safe data.
- Source code is private to protect proprietary business logic.
- No real API URLs or client data are included.
- This repository is safe for public viewing.

---

## 📁 Source Code Review

Source code is not included in this public repository.  
For serious hiring or technical review purposes, temporary private repository access can be discussed upon request.

---

## 📄 License & Maintainer

All Rights Reserved.
Maintained by **Abdullah Elalfy** and shared publicly for portfolio and case-study usage only.
No copying, redistribution, or commercial usage is permitted without explicit permission. See [LICENSE](LICENSE).
