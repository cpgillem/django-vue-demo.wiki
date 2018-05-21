(In progress)

This is an overview of all the steps I went through to integrate Django, Webpack, and Vue. It is recommended that you use a virtualenv to isolate your python binary and dependencies from other projects, but that is outside the scope of this tutorial. This article will cover the bare essentials you need to hook up the frontend and backend.

## Notes

- All code snippets contain the filename at the top. This is a relative path to the root directory of the project.
- Code snippets may contain ellipses (...). These indicate omitted code, which should be left alone.

# Prerequisites

- Python 3.6.5
- Pip (10.0.1 on my machine at time of writing)
- node.js and npm (node is 10.1.0 on my machine at time of writing)
- Some knowledge of Python and JavaScript
- General knowledge of the Django framework

# Setting up the Backend

Here, we will create a minimal Django app that consists of a single page. It will be accessed via `http://localhost:8000/`. Assuming you want to create a single page app, this will be the only page you need from Django.

## Install Django

```bash
pip install Django
```

## Create a Project and App

Run the following commands to start your project and create an app within it.

```bash
django-admin startproject django_vue
cd django_vue
python manage.py startapp demo
```

You will need to add your app to Django's `settings.py` file. Find the `INSTALLED_APPS` array and add `'demo.apps.DemoConfig',`.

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

Finally, add a URL pattern to direct traffic from the root path to your new view. Make sure this is done in your app's URL module (`demo/urls.py`). You may need to create this file.

```python
# demo/urls.py

from django.urls import path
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
[root directory]a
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

For now, create a new file called `webpack.config.js` in the root of your project:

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

Run webpack using the `npx` command to create your first bundle. You can find it in `assets/bundles` when webpack is finished.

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

We won't tell Django where to find the bundle just yet, since I want to introduce the webpack plugin that this depends on. For now, just add some basic settings:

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

The problem with creating bundles this way is that each file will have a different hash. This is definitely handy for when you do not want your users' browsers to cache an old version of the frontend script. However, this is tricky when trying to include it in your Django template.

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

Go to the `INSTALLED_APPS` setting and add `'webpack_loader'` to the array. Now, revisit the `WEBPACK_LOADER` entry and add another setting, `STATS_FILE`. It should look like this:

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

Now that the webpack loader plugin is installed and configured, Django will know where to find your bundled JavaScript. Add a line at the top to load the plugin, and a line in the body to render the bundle:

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

Now you can run webpack again and test out your app.

```bash
npx webpack
python manage.py collectstatic
```

The `collectstatic` command will copy all of your assets, including your scripts, to a single directory and serve it at the URL you defined in settings. In this case, these assets will be accessed via `/static/`. Open your browser and turn on the developer tools. When you refresh the page, you should see the output of your `index.js` in the console.

# Installing Vue

## Install vue, vue-loader, and vue-template-compiler

To start out, install `vue` to your dependencies, and add `vue-loader` and `vue-template-compiler` to your dev dependencies.

```bash
npm install --save vue
npm install --save-dev vue-loader vue-template-compiler
```

## Configure Webpack Once Again

Just like we added the bundle tracker plugin to webpack, we need to add the vue loader plugin. Import it at the top of the file, and add an instance to the plugins array, just like before. In addition, webpack will need to know what files to run this plugin on. This is where the `rules` array comes in. Add the module object to the end of your config as shown below.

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

The test is a regular expression that directs webpack to all files ending in ".vue". Webpack will run vue-loader on all of these files. Note that vue-template-compiler was installed separately. This is because vue-loader needed it to actually compile Vue files into plain JavaScript.

## Create Your Vue App

Now it's time to create a simple JavaScript app. All it will do is show some text in the browser, but this time it will make use of a Vue component in order to demonstrate webpack's new ability to compile everything for you.

### Give Vue a Place to Mount Itself

Our Vue app will mount on a div with ID "app". Add this tag to your template body.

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

It's finally time to create a Vue component. Sadly, it won't have any functionality, but you can add as much as you want later. For now, add a template tag with a simple message. This will go in your `js` directory, next to `index.js`.

```html
// assets/js/App.vue

<template>
	<p>Hello, Vue, Webpack, and Django!</p>
</template>
```

### Rework Your index.js File

Since `index.js` is the starting point of the app, you'll need to create the Vue app here. Your whole `index.js` should look like this:

```javascript
// assets/index.js

import Vue from 'vue';
import App from './App.vue';

new Vue({
	render: h => h(App),
}).$mount('#app');
```

Basically, this means that Vue and your App component will be imported, an instance of a Vue app will be generated, its top-level component is your App component, and it will be mounted on the #app div.

## Run Webpack and Test

Now, you can run webpack one more time and see your Vue app work in the browser.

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

- [`vue-router`](https://router.vuejs.org/en/)
- [Vuex](https://vuex.vuejs.org/en/intro.html)
- [Django REST Framework](http://www.django-rest-framework.org/)
- [`django-rest-auth`](https://github.com/Tivix/django-rest-auth)