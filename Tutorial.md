(In progress)

This is an overview of all the steps I went through to integrate Django, Webpack, and Vue. It is recommended that you use a virtualenv to isolate your python binary and dependencies from other projects, but that is outside the scope of this tutorial. This article will cover the bare essentials you need to hook up the frontend and backend.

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

# Installing bundle tracker and django-webpack-loader

## Install and Configure django-webpack-loader

```bash
pip install django-webpack-loader
```

```python
# django_vue/settings.py

STATICFILES_DIRS = (
    
)
```

- Install/config django webpack loader
- Install/config bundle-tracker for webpack
- Run webpack to test

# Installing and configuring Vue

- Install vue
- Install vue-loader, vue-template-compiler
- Configure webpack to compile vue assets
- Create simple vue app in assets/js
- Create simple vue component with text
- Run webpack and test

# Bonus

- python pip requirements
- clean-webpack-plugin config
- live reloading?

# Further Reading

- vue-router link
- vuex link
- [Django REST Framework](http://www.django-rest-framework.org/)
- django-rest-auth link
- token auth tutorial