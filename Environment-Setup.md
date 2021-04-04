This page explains what you need to set up the environment to run MaeERP.

- Node.JS 12+ for running the API server; switch with commands like `nvm use v10.18.1`
- Keyclock (you can import the sample realm by using `real-export.json` from the `docs` folder).
- for the mobile application you have [to install NativeScript](https://docs.nativescript.org/angular/start/quick-setup) e.g. `npm install -g nativescript`

# Node.JS
To run the API server, you need to have Node.JS installed. Download a supported version from [https://nodejs.org/en/download/](https://nodejs.org/en/download/) and install it. You should probably use the latest LTS version.

# Keyclock
We use [Keycloak](https://www.keycloak.org/) for authentication.