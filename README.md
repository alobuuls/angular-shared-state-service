<h1 align="center">📡 Angular Shared State Service</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Angular-12-DD0031?logo=angular&logoColor=white" alt="Angular" />
  <img src="https://img.shields.io/badge/TypeScript-4.x-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/RxJS-BehaviorSubject-B7178C" alt="RxJS" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen" alt="Completed" />
</p>

<p align="center">
  <a href="https://github.com/alobuuls/angular-shared-state-service" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repository-181717?logo=github&logoColor=white" alt="Repository" /></a>
  <a href="https://github.com/alobuuls/angular-shared-state-service/stargazers" target="_blank"><img src="https://img.shields.io/github/stars/alobuuls/angular-shared-state-service?style=social" alt="GitHub Stars" /></a>
  <a href="https://github.com/alobuuls/angular-shared-state-service/commits/main" target="_blank"><img src="https://img.shields.io/github/last-commit/alobuuls/angular-shared-state-service" alt="Last Commit" /></a>
</p>

---

## 📑 Table of Contents

* [📡 Angular Shared State Service](#-angular-shared-state-service)

  * [🌐 Live Demo](#-live-demo)
  * [📖 Description](#-description)
  * [⚙️ System Requirements](#️-system-requirements)
  * [🚀 Project Installation](#-project-installation)
  * [▶️ Run the Project](#️-run-the-project)
  * [🧠 Project Architecture](#-project-architecture)
  * [✨ Features](#-features)
  * [🛠 Technologies Used](#-technologies-used)
  * [📁 Project Structure](#-project-structure)
  * [🔥 Best Practices Implemented](#-best-practices-implemented)
  * [🎯 Project Goal](#-project-goal)
  * [📄 License](#-license)

---

## 🌐 Live Demo

🔗 https://alobuuls.github.io/angular-shared-state-service/

---

## 📖 Description

> [!NOTE]
> Angular 12 application that demonstrates shared state management using RxJS BehaviorSubject and a centralized service architecture.

The project simulates a lightweight global store that allows components and pages to communicate without relying on external state management libraries such as NgRx, while following Angular best practices and reactive programming principles.

---

## ⚙️ System Requirements

Before running the project, make sure you have installed:

* 📦 **Node.js:** `v12.14.x – v14.x` *(recommended: v14.21.3 LTS)*
* 📦 **npm:** `v6+`
* 🅰️ **Angular CLI:** `v12.x`

---

## 🔍 Verify Installed Versions

Run the following commands in your terminal:

```bash
node -v
npm -v
ng version
```

---

## 🚀 Project Installation

### 1️⃣ Clone the repository

```bash
git clone git@github.com:alobuuls/angular-shared-state-service.git

cd angular-shared-state-service
```

### 2️⃣ Install dependencies

```bash
npm install
```

---

## ▶️ Run the Project

Start the development server:

```bash
ng serve
```

Then open:

```text
http://localhost:4200
```

---

## 🧠 Project Architecture

The application follows a centralized state management architecture based on RxJS observables.

### 📦 State Service

Responsible for:

* Global state management
* BehaviorSubject implementation
* Data emission
* State synchronization
* Observable subscriptions

### 📦 Page 1

Responsible for:

* Emitting data to the shared state
* Updating global information
* User interaction handling

### 📦 Page 2

Responsible for:

* Reading shared state
* Listening for state updates
* Reactive data rendering

### 📦 Page 3

Responsible for:

* Reading shared state
* Updating shared state
* Bidirectional state interaction

### 📦 Interfaces

Responsible for:

* Data contracts
* Type safety
* State structure definition

---

## ✨ Features

* 📡 Shared state management
* 🔄 BehaviorSubject implementation
* ⚡ Reactive programming with RxJS
* 🧠 Lightweight state store pattern
* 📦 Centralized data flow
* 🔔 Real-time state updates
* 🧩 Decoupled component communication
* 🚀 Observable-based architecture
* 🎯 Strong typing with TypeScript
* 🌐 Angular Forms integration

---

## 🛠 Technologies Used

| Technology      | Purpose              |
| --------------- | -------------------- |
| Angular 12      | Framework            |
| TypeScript      | Application Logic    |
| RxJS            | Reactive Programming |
| BehaviorSubject | Shared State         |
| Angular Forms   | Form Handling        |
| Angular Router  | Navigation           |
| HTML5           | Structure            |
| CSS3            | Styling              |

---

## 📁 Project Structure

```text
angular-shared-state-service/

├── src/
│
├── app/
│   │
│   ├── pages/
│   │   ├── page1/
│   │   ├── page2/
│   │   └── page3/
│   │
│   ├── services/
│   │   └── state.service.ts
│   │
│   ├── interfaces/
│   │   └── obs.interface.ts
│   │
│   ├── app.routes.ts
│   └── app.module.ts
│
├── environments/
│   ├── environment.ts
│   └── environment.prod.ts
│
├── angular.json
├── package.json
├── tsconfig.json
└── README.md
```

---

## 🔥 Best Practices Implemented

* Reactive programming with RxJS
* Shared state management pattern
* Separation of concerns
* Service abstraction
* Strong typing with TypeScript interfaces
* Decoupled component communication
* Observable-based architecture
* Dependency injection
* Scalable project organization
* Reusable state management approach

---

## 🎯 Project Goal

Practice and strengthen Angular state management concepts through the implementation of a centralized shared state service:

* RxJS Fundamentals
* BehaviorSubject
* Shared State Management
* Observable Pattern
* Angular Services
* Dependency Injection
* Component Communication
* Reactive Programming
* TypeScript Interfaces
* Front-End Architecture

---

## 📄 License

This project is intended for educational and portfolio purposes.

Created by **Alondra Francisco**.
