
# 🛍️ Shoporia

##  Description
**Shoporia** is an ecommerce store built with the **MERN stack** that integrates third-party APIs.  
The application supports three main flows:

1. **Buyers** – Browse categories, products, and brands.  
2. **Sellers/Merchants** – Manage their own brand components.  
3. **Admins** – Manage and control the entire store.  

---

##  Features
- **Node.js** for the backend runtime.  
- **Express** middleware for handling requests and routes.  
- **Mongoose** schemas to model application data.  
- **React** for UI components.  
- **Redux** to manage application state.  
- **Redux Thunk** for asynchronous actions.  

---

##  Docker Guide
To run this project locally using Docker Compose:

1. Clone the repository:  
   ```bash
   git clone https://github.com/suletete/Shoporia


2. Edit the `docker-compose.yml` file and update the values for:

    * `MONGO_URI`
    * `JWT_SECRET`

3. Build and start Docker Compose:

   ```bash
   docker-compose build
   docker-compose up
   ```

---

##  Database Seed

* The seed command creates an **admin user** in the database.
* Email and password are passed as arguments:

  ```bash
  npm run seed:db [email@example.com] [password]
  ```
* See `server/utils/seed.js` for details.

---

## ⚙ Installation

From the project root, run:

```bash
npm install
```

This installs dependencies for both `client` and `server`.

Or manually:

```bash
git clone https://github.com/suletete/Shoporia
cd project
npm install
```

---

##  ENV Setup

Create `.env` files for both **client** and **server**.

Examples:

* `client/.env.example`
* `server/.env.example`

---

##  Start Development

```bash
npm run dev
```

---

##  Languages & Tools

* [Node.js](https://nodejs.org/en/)
* [Express](https://expressjs.com/)
* [Mongoose](https://mongoosejs.com/)
* [React](https://reactjs.org/)
* [Redux](https://redux.js.org/)
* [Webpack](https://webpack.js.org/)

---

##  Code Formatter Setup

1. Add a `.vscode` directory.
2. Inside it, create a `settings.json` file.
3. Install **Prettier – Code Formatter** in VSCode.
4. Add the following:

```json
{
  "editor.formatOnSave": true,
  "prettier.singleQuote": true,
  "prettier.arrowParens": "avoid",
  "prettier.jsxSingleQuote": true,
  "prettier.trailingComma": "none",
  "javascript.preferences.quoteStyle": "single"
}
```

---

#  **All development was done by Suleiman Abdulkadir**

---

##  Project Team - Shoporia

Below are the team members and their respective roles:

| Name                          | Registration Number | Role                                  |
| ----------------------------- | ------------------- | ------------------------------------- |
| Suleiman Abdulkadir           | CST/20/SWE/00482    | Project Manager / Fullstack Developer |
| Ahmad Muhammad Yusuf          | CST/20/SWE/00484    | Project Sponsor                       |
| Usman Dayyabu Usman           | CST/21/SWE/00652    | UI/UX Designer                        |
| Suleiman Mukhtar              | CST/20/SWE/00509    | Frontend Developer                    |
| Tukur Umar Garba              | CST/20/SWE/00494    | Frontend Developer                    |
| Abdullahi Assanoosy Zakariyya | CST/21/SWE/00654    | Backend Developer                     |
| Almustapha Amiru              | CST/21/SWE/00664    | Backend Developer                     |
| Yazid Yahaya                  | CST/21/SWE/00682    | QA Tester                             |
| Samaila Aliyu                 | CST/22/SWE/00922    | QA Tester                             |
| Muhammad Sani                 | CST/22/SWE/00930    | Business Analyst                      |
| Ismail Tasiu                  | CST/22/SWE/00932    | DevOps Engineer                       |
| Maryam Muhammad Bello         | CST/20/SWE/00502    | Database Administrator                |

---


