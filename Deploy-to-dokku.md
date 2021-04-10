### Prerequisites

on the Dokku host install the postgres plugin plugin installation requires root, hence the user change
`sudo dokku plugin:install https://github.com/dokku/dokku-postgres.git`

Create erpjs app

`dokku apps:create erpjs-api`

`dokku postgres:create erpjs`

`dokku postgres:link erpjs erpjs-api`

Create Keycloak app

`dokku apps:create keycloak`

`dokku postgres:create keycloakdatabase`

`dokku postgres:link keycloakdatabase keycloak`

Set the admin user name and password

`dokku config:set keycloak KEYCLOAK_USER=admin KEYCLOAK_PASSWORD=admin`

Set port forwarding for nginx SSL ??? NO
`dokku config:set keycloak PROXY_ADDRESS_FORWARDING=true`

Deploy Keycloak app

`git clone https://github.com/davidpodhola/keycloak-dokku.git`

`git remote add dokku dokku@dokku.me:keycloak`

`git push dokku master:master`

Add let's encrypt, make sure you have the correct IP address for the deployment

After HTTPS is working, make sure to change the Frontend URL for all the realms in Keycloak to something 
like https://keycloak.app.naseukoly.cz/auth/.

### setup API

Set the Keycloak URL (without the trailing slash!), real and the Technical user for the first migrations

`dokku config:set erpjs-api TECHNICAL_USER_EMAIL=test@company.com KEYCLOAK_BASE_URL=https://dokku.me:49153/auth KEYCLOAK_REALM=erpjs`

Add SSL

`dokku certs:generate erpjs-api erpjs-api.dokku.me`



(if you need to remove the pg database)

`dokku postgres:unlink erpjs erpjs-api`

`dokku postgres:destroy erpjs`

### Build and deploy API
`yarn build api`

`cd dist`

`yarn`

`cd ..`

`yarn rimraf dist\node_modules`

`cd dist`

`git init`

`git remote add dokku dokku@dokku.me:erpjs-api`

`git add .`

`git commit -am "make it better"`

`git push dokku master:master --force`

### Build and deploy Web Admin

`dokku apps:create erpjs`