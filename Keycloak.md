# How to setup keycloak realms and roles.

## Create a new realm
- Login to keycloak admin console 
- click on **Master** on top left corner
- select **add realm**
- create a realm by name '**divoc**'

## To support custom login screen ( with mobile number & OTP based login)
- Goto **keycloak-mobile-number-login-spi** dir 
- Generate the jar `mvn clean install`
- copy the jar to **<KEYCLOAK_HOME>/providers/**
- copy **themes/*** to **<KEYCLOAK_HOME>/themes/** 

## Create sys admin client
- Select the **divoc** realm on the top left corner
- Goto clients and click on create
- create client by id **sys-admin-portal**
- add valid root, redirect, web origin URLs
- for login theme, select sys-admin
- click on save and goto roles in the same section and click on add role
- create a role by name **system-admin** and enable composite roles
- select **realm-management** in client roles and add **manage-users** (this role is added, to allow the sysadmin to create users)
- create a sysadmin user, goto **users**
- click on add user
- give a username and click on save
- goto attributes and add key: "mobile_number" value: "XXXXXXXXXX" (to allow sysadmin to login with this number)
- goto role mappings, select **sys-admin-portal** in client roles
- add **system-admin** role to user

## Create a facility operator client
- Select the **divoc** realm on the top left corner
- Goto clients and click on create
- create client by id **facility-operator-app**
- add valid root, redirect, web origin URLs
- for login theme, select facility-operator
- click on save and goto roles in the same section and click on add role
- create a role by name **facility-operator**

## Create a facility admin client
- Select the **divoc** realm on the top left corner
- Goto clients and click on create
- create client by id **facility-admin-portal**
- add valid root, redirect, web origin URLs
- for login theme, select facility-admin
- click on save and goto roles in the same section and click on add role
- create a role by name **facility-admin**

## API to create facility admin
The below API is used to create facility admin
`curl --location --request POST '<keycloak_host>/admin/realms/divoc/users' \
--header 'Authorization: Bearer <sys-admin-token>' \
--header 'Content-Type: application/json' \
--data-raw '{
    "username": "xxxx",
    "enabled": "true",
    "attributes": {
        "mobile_number": "xxxxxxxxx"
    }
}'`
