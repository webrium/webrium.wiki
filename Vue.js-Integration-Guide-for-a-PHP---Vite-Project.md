This document explains how to install and use Vue.js inside a PHP (Webrium) project that already uses Vite. It covers:

- installing Vue and the Vite Vue plugin
- updating `vite.config.js`
- using Vue directly inside PHP/HTML pages with inline templates
- using Vue Single File Components (`.vue` files)
- recommended project structure

---

## 1) Installation

Install Vue:

```bash
npm install vue
```

Install the official Vite Vue plugin:

```bash
npm install -D @vitejs/plugin-vue
```

If you already use Vite for Tailwind CSS and hot reload, you can keep those packages as they are.

---

## 2) Vite Configuration

To support Vue Single File Components (`.vue` files), add `@vitejs/plugin-vue` to your Vite config.

Example `vite.config.js`:

```js
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';
import tailwindcss from '@tailwindcss/vite';
import liveReload from 'vite-plugin-live-reload';

export default defineConfig(({ command }) => ({
    plugins: [
        vue(),
        tailwindcss(),
        liveReload(['./app/Views/**/*.php']),
    ],
    root: '.',
    publicDir: false,
    base: command === 'build' ? '/build/' : '/',
    build: {
        outDir: 'public/build',
        emptyOutDir: true,
        manifest: true,
        rollupOptions: {
            input: 'resources/js/app.js',
        },
    },
    server: {
        cors: true,
        strictPort: true,
        port: 5173,
    },
}));
```

### Why `@vitejs/plugin-vue` is needed

This plugin enables support for:

- `.vue` Single File Components
- Vue template compilation
- Vue HMR for component files

Without this plugin, Vite can still bundle JavaScript, but `.vue` files will not work correctly.

---

## 3) Project Structure

A simple structure could look like this:

```txt
resources/
├── js/
│   ├── app.js
│   ├── pages/
│   │   ├── home.js
│   │   ├── dashboard.js
│   │   └── profile.js
│   └── components/
│       └── Example.vue
├── css/
│   └── app.css
app/
└── Views/
    └── home.php
```

---

## 4) Using Vue Directly Inside PHP / HTML Pages

This approach is useful when you want to use Vue in a traditional server-rendered page without creating `.vue` files.

### Example HTML / PHP View

```html
<div id="app">
    <h1>{{ message }}</h1>

    <button @click="count++">
        Count: {{ count }}
    </button>
</div>
```

### Example JavaScript File

Use the runtime compiler build so Vue can compile inline templates from HTML:

```js
import { createApp } from 'vue/dist/vue.esm-bundler.js';

createApp({
    data() {
        return {
            message: 'Vue Works!',
            count: 0,
        };
    },
}).mount('#app');
```

### Important Note

If you write Vue templates directly inside HTML or PHP files, use:

```js
import { createApp } from 'vue/dist/vue.esm-bundler.js';
```

This build includes the template compiler and supports inline templates.

If you use only `.vue` files, the standard import is usually enough:

```js
import { createApp } from 'vue';
```

---

## 5) Loading Page-Specific JavaScript Files

A clean way to manage page scripts is to keep one JavaScript file per page.

### Example

```txt
resources/js/pages/home.js
resources/js/pages/dashboard.js
resources/js/pages/profile.js
```

### Example PHP layout

```html
<body data-page="home">
```

### Example `resources/js/app.js`

```js
const page = document.body.dataset.page;

if (page === 'home') {
    import('./pages/home.js');
}

if (page === 'dashboard') {
    import('./pages/dashboard.js');
}

if (page === 'profile') {
    import('./pages/profile.js');
}
```

This approach keeps each page lightweight and only loads the JavaScript that is actually needed.

---

## 6) Using Vue Single File Components (`.vue` files)

If you want a more structured Vue workflow, you can use `.vue` components.

### Example component: `resources/js/components/Hello.vue`

```vue
<template>
  <div class="hello-box">
    <h1>{{ message }}</h1>
    <button @click="count++">Count: {{ count }}</button>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const message = 'Hello from a Vue component';
const count = ref(0);
</script>
```

### Example `resources/js/app.js`

```js
import { createApp } from 'vue';
import Hello from './components/Hello.vue';

createApp(Hello).mount('#app');
```

### Example HTML / PHP View

```html
<div id="app"></div>
```

### When to use `.vue` files

Use `.vue` files when:

- your UI is getting larger
- you want reusable components
- you want cleaner separation of template, logic, and styling
- you expect the project to grow over time

---

## 7) Inline Templates vs `.vue` Components

### Inline templates inside PHP / HTML

Best for:

- small interactive sections
- simple pages
- progressive enhancement
- fast integration with server-rendered views

Example:

```html
<div id="app">
    <h1>{{ message }}</h1>
</div>
```

```js
import { createApp } from 'vue/dist/vue.esm-bundler.js';

createApp({
    data() {
        return {
            message: 'Hello',
        };
    },
}).mount('#app');
```

### `.vue` Single File Components

Best for:

- medium and large interfaces
- reusable UI parts
- cleaner architecture
- component-based development

Example:

```js
import { createApp } from 'vue';
import App from './App.vue';

createApp(App).mount('#app');
```

---

## 8) Recommended Approach

For a PHP framework, the best practical setup is usually a hybrid one:

- use PHP for routing and server-rendered views
- use Vue inline templates for small interactive parts
- use `.vue` files for larger, reusable UI blocks

This gives you a clean progressive-enhancement workflow without forcing the whole application into a full SPA.

A good rule is:

- **Inline Vue** for simple page-level interactions
- **`.vue` components** for reusable or complex UI

---

## 9) Build and Development Commands

Typical Vite commands:

```bash
npm run dev
npm run build
```

### Development mode

- Vite serves assets from the dev server
- Hot module replacement works automatically
- PHP views can be refreshed using your live reload setup

### Production mode

- Vite builds assets into `public/build`
- The manifest file is used to resolve built asset paths
- Your PHP framework should load the built files from the manifest or the build directory

---

## 10) Example Usage Summary

### Inline template example

```html
<div id="app">
    <h1>{{ message }}</h1>
    <button @click="count++">Count: {{ count }}</button>
</div>
```

```js
import { createApp } from 'vue/dist/vue.esm-bundler.js';

createApp({
    data() {
        return {
            message: 'Vue Works!',
            count: 0,
        };
    },
}).mount('#app');
```

### `.vue` component example

```vue
<template>
  <h1>{{ message }}</h1>
</template>

<script setup>
const message = 'Hello from App.vue';
</script>
```

```js
import { createApp } from 'vue';
import App from './App.vue';

createApp(App).mount('#app');
```

---

## 11) Final Notes

- If you want to use Vue inside raw PHP/HTML templates, use `vue/dist/vue.esm-bundler.js`.
- If you want to use `.vue` files, install and enable `@vitejs/plugin-vue`.
- Both approaches can coexist in the same project.
- For a custom PHP framework, keeping page scripts separated is
