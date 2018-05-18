(In progress)

This is an overview of all the steps I went through to integrate Django, Webpack, and Vue. It is recommended that you use a virtualenv to isolate your python binary and dependencies from other projects, but that is outside the scope of this tutorial. This article will cover the bare essentials you need to hook up the frontend and backend.

## Notes

- All code snippets contain the filename at the top. This is a relative path to the root directory of the project.
- Code snippets may contain ellipses (...). These indicate omitted code, which should be left alone.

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

## Configure the URLs

Add a pattern that directs traffic to the root url (`/`) to your app's URLs.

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

Django will include any templates in your app's `templates` directory. Create an `index.html` there, which should look like this:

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

You will need a way to display this webpage. Create a view function in `views.py`.

```python
# demo/views.py

from django.shortcuts import render

def index(request):
    return render(request, 'index.html')
```

Finally, add a URL pattern to direct traffic from the root path to your new view. Make sure this is done in your app's URL module (`demo/urls.py`).

```python
# demo/urls.py

from . import views

urlpatterns = [
    path(r'', views.index, name='index'),
]
```

## Run the Dev Server and Test

Run Django's dev server and navigate to `http://localhost:8000/` in your browser to make sure everything worked.

```bash
python manage.py runserver
```

# Initializing NPM and Installing Webpack

We will be using Node Package Manager to manage our frontend's dependencies.

## Initialize and Configure NPM

Initialize NPM. This will create a `package.json` file in the root directory of the project. This will store basic information about the project as well as all of its dependencies.

```bash
npm init
```

After answering the questions, open up `package.json` and add an extra setting:

```json
private: true
```

This is to make sure your package won't be accidentally published in the future.

## Create Your Frontend Directory Structure

Create an `assets` directory in your project's root, as well as subdirectories for javascript code and bundled javascript files. In reality, you can put this wherever you want and structure it in any way, but we will stick to this for the tutorial. How you can accomplish alternate configurations will be clear later on.

```
[root directory]
+- assets
   +- js
   +- bundles
```

### Create a Test Script

Make a file called `index.js` in the `js` directory you just created. Put some code in it for testing purposes:

```javascript
// assets/js/index.js

console.log('Packed!');
```

This will be the "entry point" of the app. Webpack will start here when mapping out your dependencies.

## Install Webpack and Webpack CLI

Install webpack and its command-line interface. Note the use of `--save-dev`. NPM will store this dependency in a separate part of the `package.json` file, since this is only needed on development machines where the app will be built.

```bash
npm install --save-dev webpack webpack-cli
```

## Configure Webpack

Webpack config files are normally pretty daunting, but they contain a lot of important settings. I predict that you will learn quickly what each part part of this file is for, since webpack can perform an exciting number of functions. For more information, look at the [documentation](https://webpack.js.org/concepts/configuration/).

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

The important things to note here are the paths. Make sure the `entry` setting points to your `index.js` file, but without the file extension. The output path is the directory you made for bundles earlier. These things can be reconfigured if you want to change the structure of the project.

Run webpack using the `npx` command to create your first bundle.

```bash
npx webpack
```

The [npx](https://medium.com/@maybekatz/introducing-npx-an-npm-package-runner-55f7d4bd282b) command was added in order to streamline running locally installed packages on the command line.

# Connecting Django and Webpack

Now that you can create bundled javascript code, you will need a way for Django to know where to find it. Here, we will install two packages that work in conjunction in order to keep track of where everything is.

## Install and Configure django-webpack-loader

[django-webpack-loader](https://github.com/owais/django-webpack-loader) is a tool that Django can use to determine where your bundles are among its static assets. Install it through pip:

```bash
pip install django-webpack-loader
```

You will need to add some configuration to your project's `settings.py` file. The most important settings here are `STATICFILES_DIRS` and `WEBPACK_LOADER`. The webpack loader will need to know where to find the bundled javascript files. When Django gathers your static assets, it will include everything in the `assets` directory, including your `bundles` folder. Django will then make a request to `/static/bundles/bundle-[hash].js` when it needs the script.

```python
# django_vue/settings.py

...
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
...
```

## Install and Configure webpack-bundle-tracker

The problem with creating bundles this way is that each file will have a different hash. This is definitely handy for when you do not want your users' browsers to cache an old version of the frontend. However, this is tricky when trying to include it in your Django template.

This is why we will be adding a [plugin](https://github.com/owais/webpack-bundle-tracker) to webpack in order to save the filename of the bundle each time it is created.

```bash
npm install --save-dev webpack-bundle-tracker
```

Add a new setting to the webpack config called `plugins`. This is an array that contains all of the plugins webpack should use. Make sure to require the new package at the top of the file.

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

Now that we have installed the bundle tracker plugin, we can add the filename to `settings.py`. Django will now look for the correct filename of your bundle every time it changes.

`'webpack_loader'`

```python
# django_vue/settings.py

...
WEBPACK_LOADER = {
    'DEFAULT': {
        'BUNDLE_DIR_NAME': 'bundles/',
        'STATS_FILE': os.path.join(BASE_DIR, 'webpack-stats.json'),
    }
}
...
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