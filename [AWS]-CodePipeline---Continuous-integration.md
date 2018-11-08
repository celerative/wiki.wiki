# CodePipeline
## Creación del Pipeline
El primer paso, es crear el CodePipeline, creando un nuevo rol, esto lo vamos a usar más adelante para darle los permisos necesarios, y cómo location de los archivos, elegimos un bucket de S3 (puede ser uno nuevo, o elegir alguno existente)

## Source
Como source, vamos a elegir un repo de GitHub, en un branch, puede ser master, o develop. Como detección de cambios, seleccionamos GitHub webHooks, es la opción recomendada.

## Build
Para el build, elegimos la opcion AWS CodeBuild. Creamos un nuevo proyecto de CodeBuild.

## CodeBuild
Elegimos un nombre para el proyecto de CodeBuild, Seleccionamos una imagen gestionada por AWS:
* SO: Ubuntu
*   Runtime: Node.js
*   Runtime version: 8.11.0
*   Image version: Always use the latest

Creamos un nuevo rol para esta instancia, y seleccionamos insertar build commands y entramos al editor.

## Buildspec
Esto es la especificacion de como va a compilar el codigo.
Ejemplo:
```
version: 0.2

env:
  variables:
     # KEY: “value”
     # OTHER_KEY: “some_value”

phases:
  pre_build:
    commands:
      - npm install
  build:
    commands:
      - npm run build-staging
  post_build:
    commands:
      - aws cloudfront create-invalidation --distribution-id {CDN_ID} --paths "/*"
      - aws s3 cp --recursive --acl public-read ./build s3://{BucketName}/
artifacts:
  files:
    - '**/*'
  base-directory: './build/'
```
**La identacion es importante**


Es importante tener bien la configuracion de las variables de entorno, ademas, vamos a tener que configurar los permisos del Rol, para poder hacer uso de cloudfront, y S3. Para este caso, el S3, solo va a contener al sitio, en el root del bucket, y antes voy a invalidar la CDN, del mismo bucket, para que se actualice CloudFront, con los nuevos archivos que van a subirse a S3

(en este caso, no haria falta la configuracion de los Artifacts de salida, ya que se copian a S3, y se sirven de forma estatica, pero si este codigo lo voy a necesitar ejecutar, los Artifacts de salida en este paso, van a ser los de entrada para un servicio de CodeDeploy).

## Roles
Vamos a necesitar darle permisos al Rol asignado en la etapa de CodeBuild. Para esto vamos a la consola, y seleccionamos el servicio “IAM”, vamos a la sección Roles, y elegimos el rol que asignamos al servicio de CodeBuild.
	En este paso vamos a necesitar 2 permisos (Escritura en el S3, e invalidación de la cache para CloudFront)
	Como son pocos permisos, elegimos inline policy. 
* S3: en el conjunto Write, marcamos la opción PutObject. Resources: All resources.
* CloudFront: en el conjunto Write, marcamos la opción CreateInvalidation

## CloudFront

Creamos una nueva distribución, con origen el bucket de S3 seleccionado como output de la copia en el buildspec. Configurando el Default Root Object el /index.html
