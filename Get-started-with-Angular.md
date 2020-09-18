
## **B. Install Angluar CLI via `npm` :**
   
    **i. For the latest version:**

       `$ npm install -g @angular/cli` or 

       `npm install @angular/cli@latest`

    **ii. For the particular version**

        `npm install -g @angular/cli@wished.version.here`

        `npm -g install @angular/cli@8.*` -> For ^8.0.0

        `npm install -g @angular/cli@8.3.19`

Note: No longer angular-cli but angular/cli now.

Note: By default, the CLI use the local Angular-CLI rather than the globally installed one, so you can still use the latest version elsewhere.

`npm install @angular/{common,compiler,compiler-cli,core,forms,http,platform-browser,platform-browser-dynamic,platform-server,router,animations}@latest`


**-> How to uninstall Angular:**

    `npm uninstall -g @angular/cli`

    `npm cache clean` or `npm cache verify`

-> How to update Angular:

     Uninstall and re-install with the version you want to install


## Create Angular application Inside MEAN: 

    i. `ng new Angular` or 
    
    ii. `ng new Angular --skip-tests true`
    

## Execute Angular application:

    `cd Angular`

    i. In Development Env:
        MEAN/Angular>`ng serve` OR `ng serve --host 127.0.0.1 --port 4200`

             `ng serve -o` [execute the application in your default browser]

             code . [code<space>dot  <- To open the code in the visual studio]
            
             `ng serve --ssl true` <- for https://localhost:4200

    ii. In Production Env:       
  
       Step 1: Generate `dist`

             `ng build --prod --env=prod` -> points to environment.prod.ts 

             `ng build --prod` -> points to environment.ts 

             `ng build --prod --base-href /sub-dir/` -> in base href in scr/index.html will be /sub-dir

      Step 2: Serve(execute) Angular from it's build (i.e dist directory):

            [Also how to execute Angular on your machine ip and localhost simultaneously?]

           `npm i -g http-server --save`

           `http-server ./dist/wrklendkrt`

       Step 3: Now in the browser `http://127.0.0.1:8080`
            

### Create Component in your Angular application

MEAN/Angular>`ng g c user`

             `ng g c user/listUser --spec false --flat true`

[src/app/user/list-user.component.html|.ts|.css and src/app/app.module.ts is updated]

MEAN/Angular>`ng g c user/createUser --spec false --flat true` 

[src/app/user/create-user.component.html|.ts|.css and src/app/app.module.ts is updated]


MEAN/Angular/src/app/user>`ng g c sign-up` [for child-component sign-up]

MEAN/Angular/src/app/user>`ng g c forget-password` [for child-component forget password]



### How to create a service in Angular

step1: Create the service

create "service" folder inside Angular/src/app and then Inside MEAN/Angular/src/app/service>`ng g s user` to create generate new service, `user.service.ts`

step2: Register the service

create the model class inside Angular/src/app/service>`ng g class user --type=model`

1. <router-outlet></router-outlet> inside MEAN/Angular/src/app/app.component.html

2. <router-outlet></router-outlet> inside MEAN/Angular/src/app/user/user.component.html

3. 

