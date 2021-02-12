# Introducción

## Arquitectura

### Componentes

**nodejs** como frontal web html y de servicios REST

**shell scripts**, **python**, **perl** y **R** programas de backend

**sqlite3** base de datos de apoyo

### Despliegue en clouds (aws, azure, google, ...)

1. Sobre **VM**.
 + Mayor control de la instalación (+)
 + Modificación de SW en caliente (+)
 + Mantenibilidad (-)

2. **Serverless** como docker.
+ Mantenibilidad (+)
+ Multiplataforma (+)
+ Precio (?)
+ Posibilidad de modificar SW en caliente (?)

3. Sobre VM ejecutando docker.
+ Multiplataforma (+)
+ Mantenibilidad (-)
Se necesita instalar el servidor de dockers en la VM. Esto complica la arquitectura. Además en proyectos previos el uso de **podman** nos creó problemas de estabilidad. Hay que tener en cuenta que el uso de nodejs nos permite paquetizar fácilmente el frontal de la aplicación. Basta incluir junto al js y las compilaciones de módulos nativos el ejecutable **node*. Con esto se puede distribuir en un simple tar.

### Gateways

1. Proxy web.
+ Control de acceso proporcionado por la plataforma
+ SSL

2. API GW
+ Control de acceso proporcionado por la plataforma
+ SSL

### Dominios

1. Proporcionados por la plataforma

+ Precio (?)
+ Unificación de administración (+)

2. Proporcionados por terceros