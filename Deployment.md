Es necesario estar logueado en Heroku `heroku login`
# API Backend

Script: _despliegue.sh_

## Development
Despliegue local de Flask + PostgreSQL y población  
`despliegue.sh development`

## Test
Ejecución de pruebas API y BD (sin poblar para pruebas)  
`despliegue.sh test`

## Production
Ejecución de pruebas API y BD local + despliegue en Heroku + poblar en Heroku    
`despliegue.sh production`

# Front-end Web
## Development
Despliegue local de Angular + Nginx  
`despliegue.sh development`

## Production
Despliegue en Heroku de Angular + Nginx  
`despliegue.sh production`



