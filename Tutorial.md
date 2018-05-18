(In progress)

This is an overview of all the steps I went through to integrate Django, Webpack, and Vue. It is recommended that you use a virtualenv to isolate your python binary and dependencies from other projects, but that is outside the scope of this tutorial. The REST functionality in the app is also omitted since it is out of scope. See [Django REST Framework's](http://www.django-rest-framework.org/) site for more information.

# Installing Django and Creating Simple App

- Install django
- Settings
- Dump the requirements
- Template that says hello
- View and urls

# Initializing NPM and Frontend

- npm init
- private setting
- create directory assets/js

# Installing and configuring webpack

- Install webpack, webpack-cli
- Webpack config explanation
- Test js file in assets/js

# Installing bundle tracker and django-webpack-loader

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

- clean-webpack-plugin config
- live reloading?

# Further Reading

- vue-router link
- vuex link
- django-rest-auth link
- token auth tutorial