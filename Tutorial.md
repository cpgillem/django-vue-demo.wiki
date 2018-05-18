(In progress)

This is an overview of all the steps I went through to integrate Django, Webpack, and Vue. It is recommended that you use a virtualenv to isolate your python binary and dependencies from other projects, but that is outside the scope of this tutorial. This article will cover the bare essentials you need to hook up the frontend and backend.

# Prerequisites

- Python 3.6.5
- Pip (10.0.1 on my machine at time of writing)
- node.js and npm (node is 10.1.0 on my machine at time of writing)
- Knowledge of Python and JavaScript

# Setting up the Backend

Here, we will create a minimal Django app that consists of a single page. It will be accessed via `http://localhost:8000/`. Assuming you want to create a single page app, this will be the only page you need from Django.

## Install Django

```bash
pip install Django
```

## Create a Project and App

```bash
django-admin startproject django_vue
cd django_vue
python manage.py startapp demo
```

## Configure the URL's

```python
# django_vue/urls.py

from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('demo.urls')),
]
```

## Create a Template and View

```html
<!--demo/templates/index.html-->

<!DOCTYPE html>
<html lang="en">
    <head>
        <title>Vue Demo</title>
    </head>
    <body>
        Hello, Django
    </body>
</html>
```

```python
# demo/views.py

from django.shortcuts import render

def index(request):
    return render(request, 'index.html')
```

```python
# demo/urls.py

from . import views

urlpatterns = [
    path(r'', views.index, name='index'),
]
```

## Run the Dev Server and Test

```bash
python manage.py runserver
```

`http://localhost:8000/`

# Initializing NPM and Installing Webpack

## Initialize and Configure NPM

```bash
npm init
```

```json
private: true
```

## Create Your Frontend Directory Structure

```
[root directory]
+- assets
   +- js
   +- bundles
```

```gitignore
assets/bundles
```

### Create a Test Script

```javascript
// assets/js/index.js

console.log('Packed!');
```

## Install Webpack and Webpack CLI

```bash
npm install --save-dev webpack webpack-cli
```

## Configure Webpack

```javascript
var path = require('path');
var webpack = require('webpack');

module.exports = {
    context: __dirname,
    entry: './assets/js/index',
    mode: 'none',
    output: {
        path: path.resolve('./assets/bundles'),
        filename: '[name]-[hash].js',
    },
}
```

```bash
npx webpack
```

# Connecting Django and Webpack

## Install and Configure django-webpack-loader

```bash
pip install django-webpack-loader
```

```python
# django_vue/settings.py

STATICFILES_DIRS = (
    os.path.join(BASE_DIR, 'assets'),
)

STATIC_ROOT = os.path.join(BASE_DIR, 'static')
STATIC_URL = '/static/'

WEBPACK_LOADER = {
    'DEFAULT': {
        'BUNDLE_DIR_NAME': 'bundles/',
    }
}
```

## Install and Configure webpack-bundle-tracker

```bash
npm install --save-dev webpack-bundle-tracker
```

```javascript
// webpack.config.js

...
var BundleTracker = require('webpack-bundle-tracker')

module.exports = {
    ...
    plugins: [
        new BundleTracker({
            filename: './webpack-stats.json'
        }),
    ]
}
```

### Revisiting settings.py

`'webpack_loader'`

```python
# django_vue/settings.py

WEBPACK_LOADER = {
    'DEFAULT': {
        'BUNDLE_DIR_NAME': 'bundles/',
        'STATS_FILE': os.path.join(BASE_DIR, 'webpack-stats.json'),
    }
}
```

## Add the Bundled Javascript to Your Template

```html
<!--demo/templates/index.html-->

{% load render_bundle from webpack_loader %}

<!DOCTYPE html>
<html lang="en">
    <head>
        <title>Demo</title>
    </head>
    <body>
        {% render_bundle 'main' %}
    </body>
</html>
```

```bash
npx webpack
```

# Installing Vue

## Install vue, vue-loader, and vue-template-compiler

```bash
npm install --save vue
npm install --save-dev vue-loader vue-template-compiler
```

## Configure Webpack Once Again

```javascript
// webpack.config.js

...
var VueLoaderPlugin = require('vue-loader/lib/plugin')

module.exports = {
	...
	plugins: [
		...
		new VueLoaderPlugin(),
	],
	module: {
		rules: [
			{ test: /\.vue$/, loader: 'vue-loader' },
		]
	}
}
```

## Create Your Vue App

### Give Vue a Place to Mount Itself

```html
<!--demo/templates/index.html-->

{% load render_bundle from webpack_loader %}

<!DOCTYPE html>
<html lang="en">
    <head>
        <title>Demo</title>
    </head>
    <body>
        <div id="app"></div>
        {% render_bundle 'main' %}
    </body>
</html>
```

### Make a Component

```html
// assets/js/App.vue

<template>
	<p>Hello, Vue, Webpack, and Django!</p>
</template>
```

### Rework Your index.js File

```javascript
// assets/index.js

import Vue from 'vue';
import App from './App.vue';

new Vue({
	render: h => h(App),
}).$mount('#app');
```

## Run Webpack and Test

```bash
npx webpack
```

# Bonus

(Coming Soon)

- python pip requirements
- clean-webpack-plugin config
- live reloading?

# Further Reading

The project uses a few more technologies besides those listed in this tutorial. See their documentation for more information, and refer to my source code for an extra example.

- vue-router link
- vuex link
- [Django REST Framework](http://www.django-rest-framework.org/)
- django-rest-auth link
- token auth tutorial