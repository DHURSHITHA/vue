# 🌐 Front-End (Vue.js) & Back-End (Express.js) – Beginner Friendly Guide



## 🎨 UNIT I – Front-End Development Using Vue.js

### 🔹 What is Vue.js?

Vue.js is a **JavaScript framework** used to build **interactive and reactive user interfaces**.

Key points:

* Works with HTML, CSS, and JavaScript
* Component-based (reusable UI parts)
* Reactive data binding (auto UI updates)
* Uses **directives** (v-if, v-for, v-bind, etc.)

Example idea:
Bind data once → Vue updates the UI automatically when data changes.

---

### 🔹 Setting Up a Vue Page

Steps:

1. Create a normal HTML file
2. Add `<div id="app">`
3. Include Vue CDN
4. Create and mount Vue app

Interpolation:

* Use `{{ }}` to display data inside HTML

---

### 🔹 Vue Directives (Core Concept)

| Directive     | Purpose                          |
| ------------- | -------------------------------- |
| v-bind / :    | Bind HTML attributes dynamically |
| v-if / v-else | Conditional rendering            |
| v-show        | Show/Hide using CSS              |
| v-for         | Loop through arrays/objects      |
| v-on / @      | Handle events                    |
| v-model       | Two-way data binding (forms)     |

---

### 🔹 Vue Events

* Events are user actions (click, submit, keypress)
* Handled using `v-on` or `@`

Event Modifiers:

* `.once` → runs once
* `.prevent` → prevents default behavior
* `.stop` → stops event bubbling

Custom Events:

* Used for child → parent communication

---

### 🔹 Vue Methods

* Functions inside Vue instance
* Triggered by events
* Can update data and UI

Use cases:

* Button clicks
* Calculations
* Handling user input

---

### 🔹 Computed Properties

* Derived values based on data
* Auto-updated when dependencies change
* Used like normal variables in template

**Methods vs Computed**

| Feature   | Methods | Computed     |
| --------- | ------- | ------------ |
| Trigger   | Manual  | Automatic    |
| Arguments | Yes     | No           |
| Best for  | Actions | Derived data |

---

### 🔹 CSS Bindings

* Dynamic inline styles using `v-bind:style`
* Conditional classes using `v-bind:class`
* Useful for highlighting, themes, animations

---

### 🔹 Watchers

* Observe data changes
* Perform validation or side effects
* Useful when logic must run on data change

---

## 🖥️ Back-End Development Using Express.js

### 🔹 What is Node.js & Express.js?

* **Node.js**: Runs JavaScript on the server
* **Express.js**: Framework that simplifies server development

Why Express?

* Easy routing
* Middleware support
* API creation

---

### 🔹 What is npm?

* Node Package Manager
* Used to install libraries and tools

Commands:

* `npm init -y` → create project
* `npm install express` → install Express

---

### 🔹 Creating an Express Application

Steps:

1. Initialize project
2. Install Express
3. Create `index.js`
4. Define routes
5. Start server using `app.listen()`

---

### 🔹 Routing in Express.js

Routing decides what happens for each URL.

HTTP Methods:

* GET → Fetch data
* POST → Send data
* PUT → Update data
* DELETE → Remove data

---

### 🔹 Route Parameters

* Used for dynamic URLs

Example idea:
`/user/:id` → `id` changes dynamically

Difference:

* Route param → part of URL path
* Query param → after `?`

---

### 🔹 Express Router (Modular Routing)

* Used when app grows large
* Keeps routes clean and organized
* Supports nested routes

---

## 🎯 Quick Revision Tips

* Vue = UI + Reactivity

* Directives = control HTML behavior

* Methods = user actions

* Computed = auto-calculated data

* Watchers = react to data change

* Node = server runtime

* Express = backend framework

* Routing = URL handling

* Router = route
