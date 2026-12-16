# Contributing to kora-oss 🎉

Welcome to the **kora-oss** community! Whether you are making your very first open-source contribution or are a seasoned developer, we are thrilled to have you here.

## 📜 Code of Conduct

We are committed to providing a welcoming and inclusive environment for everyone. By participating in this project, you agree to abide by our [Code of Conduct](./CODE_OF_CONDUCT.md).

## 🛠️ Prerequisites

* **Node.js:** Version `20.0.0` or higher (`node -v`)
* **Docker:** Installed and running (required to spin up the local PostgreSQL database)
* **Git:** Installed for version control

## 🚀 Step-by-Step Contribution Flow

1. **Fork the Repository** on GitHub.
2. **Clone Your Fork:**
   ```bash
   git clone https://github.com<your-username>/kora-pay.git
   cd kora-pay
   ```
3. **Set Up the Environment:**
   ```bash
   npm install
   docker compose up -d
   ```
4. **Create a New Branch:**
   ```bash
   git checkout -b feat/your-feature-name
   # OR
   git checkout -b fix/your-bug-fix
   ```
5. **Run Tests:**
   ```bash
   npm test
   ```
6. **Commit & Push:** Use Conventional Commits and open a Pull Request against `main`.

## 📝 Conventional Commits

* `feat:` — A new feature
* `fix:` — A bug fix
* `docs:` — Documentation changes
* `test:` — Adding or updating tests
