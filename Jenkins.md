# Jenkins

## Instalar Plugins
* Instalar el plugin NodeJS
   1. Ir a **[Global Tool Configuration](http://ec2-54-91-16-120.compute-1.amazonaws.com:8080/manage/configureTools/) > NodeJs** y agregar una nueva configuracion, dejar todo por defecto, solo hay que ponerle un nombre.
* Instalar el plugin [Pipeline NPM Integration](https://plugins.jenkins.io/pipeline-npm)
* Hay que agregar en **Managed Files** el contenido del archivo .npmrc, para usar como **npmrcConfig**

## Configurar Github hook
* Instalar git en la maquina de Jenkins.

### Configurar Repo de Github y webhook
* Crear un Personal token en Settings -> Personal Access Token -> Fine Grained Tokens
   1. Selecciono como **Resource owner** la organización **PlanEXE**
   2. Le doy acceso a los repos, con permiso para todo **IMPORTANTE: El token Vence, como maximo un año**
   3. El token es para la Organización, pero está en la cuenta del usuario, o sea que cada usuario tiene su propio token.
* En los settings del proyecto, agregar un nuevo webhook.
   1. En **Payload URL** poner la <jenkins_base_url>/github-webhook/
   2. No ponemos Secret Text porque vamos a usar un Personal Access Token
### Configurar Jenkins
* Crear una nueva credencial del tipo **Username with password**
   1. Como username pongo el user de la Organización **PlanEXE**
   2. Como password pongo el token creado en github
   3. El ID es el nombre de la variable que va a usar Jenkins
* Crear un nuevo Job del tipo Free. style Project
   1. En **Source Code Management** elegir **Git**
      1. En **Repository URL** va la url del repo (la que aparece en el browser)
      2. En Credentials eligo el token que generamos 
   2. En **Branches to build** Seleccionar el branch
   3. En **Build Triggers** elegir **GitHub hook trigger for GITScm polling**
   4. En **Build Steps** le mando el script a ejecutar

## Buildear con npm
 
