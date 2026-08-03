# Lutong Pinoy — Filipino Cookbook Client Application

---

## 1. Application Title

**Lutong Pinoy** — A Filipino Cookbook API Client Application

---

## 2. Application Description

**Lutong Pinoy** is a web-based client application that consumes the
Filipino Cookbook REST API developed by Botones. It allows users to browse,
filter, and search Filipino dishes through a clean, interactive interface —
without ever connecting directly to the database.

### Purpose
To demonstrate how a client application can consume a secured REST API,
process JSON responses, and present the data through appropriate UI elements
rather than displaying raw JSON.

### API Used
Filipino Cookbook API by Paolo Botones
→ https://github.com/borklaz3r/filipino-cookbook-api-botones.git

### Major Features
- **Hero landing section** with a short introduction to the app
- **Recipe card grid** displaying dish image, name, and category tag,
  populated automatically via `GET /foods`
- **Category filter pills** built dynamically from the categories present
  in the loaded dish data (All, Main Dish, Soup, Vegetable Dish, Noodle
  Dish, Appetizer, Grilled Dish, Dessert)
- **Live search** that filters the already-loaded dish grid by name in
  real time as the user types
- **Recipe detail modal** — opened by clicking any dish card, showing the
  dish image, category/origin badges, full ingredient list, and cooking
  instructions
- **Dish counter** showing how many dishes match the current filter/search
- **Error handling** — if the API is unreachable or returns an
  error, a clear message is shown instead of a blank page or raw JSON

### Intended Users
Students and developers who want to explore Filipino cuisine data through a
REST API, and instructors evaluating a client application that consumes a
classmate's API.

---

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and semantic markup |
| CSS3 | Styling, responsive layout, dark theme |
| Vanilla JavaScript (Fetch API) | API calls, DOM rendering, filtering/search |
| XAMPP (Apache) | Local web server to serve the client files |
| Git / GitHub | Version control and repository hosting |

No external JavaScript frameworks or libraries are used. The client is
pure HTML, CSS, and JavaScript.

---

## 4. Installation Instructions

### Prerequisites
- [XAMPP](https://www.apachefriends.org/) with Apache and MySQL running
- Botones' Filipino Cookbook API already installed and working at:
  `http://localhost/filipino-cookbook-api-botones/public/api`

### Steps

1. **Download or clone this repository**
   ```bash
   git clone https://github.com/notEpicsans/filipino-cookbook-api-botones.git
   ```
   Or download it as ZIP file

2. **Place the project in your XAMPP web root**
   ```
   C:\xampp\htdocs\filipino-cookbook-api-botones\
   ```

3. **Configure the API base URL and token**
   - Open `index.html`
   - Find this section near the top of the `<script>` block:
     ```js
     const API_BASE  = 'http://localhost/filipino-cookbook-api-botones/public/api';
     const API_TOKEN = 'dmmmsu-cookbook-token-2026';
     ```
   - Update `API_BASE` if the API's folder name or path differs on your
     machine. Update `API_TOKEN` to match the value the API expects.

4. **Start XAMPP**
   - Open the XAMPP Control Panel and start **Apache** and **MySQL**.
   - Also make sure Botones' API is set up and running (see his repository
     for his own installation steps).

5. **Open the client application**
   ```
   http://localhost/filipino-cookbook-client-pangan/
   ```

---

## 5. API Endpoints Used

All requests include an `Authorization: Bearer <token>` header.
Base URL: `http://localhost/filipino-cookbook-api-botones/public/api`

| Method | Endpoint | Description | Used In |
|---|---|---|---|
| `GET` | `/foods` | Returns all dishes with category, origin, and ingredients | Recipe grid, category filters, search |

Only this one endpoint is used. Category filtering and search are both
performed client-side in JavaScript after the food list is fetched once,
rather than relying on a separate API call per filter or search action —
since a dedicated search endpoint is an optional enhancement (Part 1) and
isn't guaranteed to exist on every classmate's API.

### Example: GET /foods
```
GET http://localhost/filipino-cookbook-api-botones/public/api/foods
Authorization: Bearer dmmmsu-cookbook-token-2026
```
Response:
```json
[
  {
    "food_id": 1,
    "food_name": "Adobo",
    "category_name": "Main Dish",
    "origin_name": "Nationwide",
    "instructions": "Saute garlic, then brown the pork...",
    "ingredients": ["Bay Leaf", "Black Peppercorn", "Garlic", "Pork", "Soy Sauce", "Vinegar"]
  }
]
```

---

## 6. Screenshots

Screenshots are located in the `ScreenshotsOfUI/` folder at the project root.

Test Client #1
![Test](ScreenshotsOfUI/TestUI1.png)

Test Client #2
![Test](ScreenshotsOfUI/TestUI2.png)

Test Client #3
![Test](ScreenshotsOfUI/TestUI3.png)

Test Client #4
![Test](ScreenshotsOfUI/TestUI4.png)

Test Client #5
![Test](ScreenshotsOfUI/TestUI5.png)

Test Client #6
![Test](ScreenshotsOfUI/TestUI6.png)



Testing the API selected utilizing Thunderclient

Test API #1
![Test](ScreenshotsOfUI/TestAPI1.png)

Test API #2
![Test](ScreenshotsOfUI/TestAPI2.png)

Test API #3
![Test](ScreenshotsOfUI/TestAPI3.png)

Test API #4
![Test](ScreenshotsOfUI/TestAPI4.png)

Test API #5
![Test](ScreenshotsOfUI/TestAPI5.png)

Test API #6
![Test](ScreenshotsOfUI/TestAPI6.png)

## 7. API Source and Acknowledgment

This client application was built to consume the API developed by:

**Botones**
[Paste his GitHub username / course-section here]

- **API Repository:** [Paste Botones' repository link here]
- **API Type:** Secured REST API (Bearer token authentication)
- **Built with:** PHP, Slim Framework 4, MySQL, PDO, Composer

> This client does **not** connect directly to the database. All data is
> retrieved exclusively through the HTTP endpoint listed above. No database
> credentials are used or stored in this client.

---

## 8. Security Notes

- The API token (`dmmmsu-cookbook-token-2026`) is stored directly in
  `index.html`'s script block. For a production deployment, this would be
  moved to a server-side proxy or environment variable instead of being
  exposed in client-side JavaScript.
- This client has no `config.php` or database credentials of its own —
  it never connects to any database directly, only to the API over HTTP.

---

## 9. Project Structure

```
filipino-cookbook-client-pangan/
├── index.html         # Main HTML, CSS-linked, and all JavaScript logic
├── food.css              # All styling (dark theme, cards, modal, filters)
├── img/                     # Local food photos used by the dish cards/modal
├── ScreenshotsOfUI/            # Screenshots of the running client
└── README.md
```

---

## 10. Developer Information (Client Application)

- **Client Developer:** Joshua Janary Pangan
- **Course and Section:** Bachelor of Science in Information Technology - 4A
- **GitHub Username:** notEpicsans
- **Repository Link:** https://github.com/notEpicsans/filipino-cookbook-client-pangan.git
- **Date Completed:** August 1, 2026
- **API Consumed From:** Paolo Botones
- **Repository Link:** https://github.com/borklaz3r/filipino-cookbook-api-botones.git

---

## Part 4 — Selected API Record

| Field | Value |
|---|---|
| Name of API developer | Paolo Botones |
| GitHub username | Borklaz3r |
| Repository name | filipino-cookbook-api-botones |
| Repository link | https://github.com/borklaz3r/filipino-cookbook-api-botones.git |
| Base URL | `http://localhost/filipino-cookbook-api-botones/public/api` |
| Authentication method | Bearer token (`Authorization: dmmmsu-cookbook-token-2026`) |
| Available endpoints | `GET /foods`, `GET /foods/{id}`, `GET /categories`, `GET /origins`, `GET /ingredients` |
| Selected endpoints used | `GET /foods` |
| Problems encountered during installation/testing | His `config.php`/`config.example.php` set database credentials using PHP `define()` constants, but `getDbConnection()` in `public/index.php` reads credentials from `$_ENV` instead, so the constants were never actually used and the connection failed with an access-denied error. Fixed locally by creating a `.env` file (matching the `.env`-parsing logic already present elsewhere in his `index.php`) with the same credentials, which correctly populates `$_ENV`. Reported to the developer for a permanent fix on his end. |
