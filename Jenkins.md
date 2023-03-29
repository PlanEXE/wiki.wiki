# Jenkins

## Configurar Githun hook
* Configurar un nuevo Job
   1. Crear un nuevo Job del tipo Free. style Project
   2. En *Source Code Management* elegir *Git*
   3. En *Repository URL* va la url del repo (la que aparece en el browser)
   4. En *Branches to build* Seleccionar el branch
   5. En *Build Triggers* elegir *GitHub hook trigger for GITScm polling*
   6. Seguridad ???? Mmmmm no se si es esto
       1. En *Build Environment* usamos *Use secret text(s) or file(s)*
       2. Agregamos un nuevo binding del tipo Secret Text
       3. Agregamos el texto que pusimos en el secret de github
* Configurar repo de Github
   1. En los settings del proyecto, agregar un nuevo webhook.
   2. En *Payload URL* poner la <jenkins_base_url>/github-webhook/
   3. Seguridad, en nuestro caso vamos a usar *Secret text* así que en secret, ponemos un texto que luego vamos a usar en jenkins 
 