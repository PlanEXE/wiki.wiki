# Jenkins

## Configurar Github hook
* Instalar git en la maquina de Jenkins.
* Configurar un nuevo Job
   1. Crear un nuevo Job del tipo Free. style Project
   2. En **Source Code Management* elegir **Git**
   3. En **Repository URL** va la url del repo (la que aparece en el browser)
   4. Seguridad, para la seguridad vamos a utilizar el metodo **Secret Text**
      1. En **Credentials** Agregar una nueva
      2. En **Kind** elegimos **Secret Text**
      3. Ponemos el secret que configuramos en el repo de github
      4. Le ponemos un ID para identificarlo en el futuro 
   5. En **Branches to build** Seleccionar el branch
   6. En **Build Triggers** elegir **GitHub hook trigger for GITScm polling**
* Configurar repo de Github
   1. Crear un Personal token en Settings -> Personal Access Token -> Fine Grained Tokens
       1. Selecciono como **Resource owner** la organización **PlanEXE**
       2. Le doy acceso a los repos, con permiso para todo **IMPORTANTE: El token Vence, como maximo un año**
   1. En los settings del proyecto, agregar un nuevo webhook.
   2. En **Payload URL** poner la <jenkins_base_url>/github-webhook/
   3. Seguridad, en nuestro caso vamos a usar **Secret text** así que en secret, ponemos un texto que luego vamos a usar en jenkins 
 