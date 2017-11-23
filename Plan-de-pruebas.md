# Plan de pruebas


Para este proyecto se contemplarán dos tipos de pruebas: pruebas unitarias para la verificación de las funcionalidades del sistema y una prueba de perfomance web para comprobar si se producen cuellos de botella con cierta concurrencia de usuarios.

Para la etapa actual, se decidió testear los requerimientos BKLGI003 y BKLGI005.
Descripción de las pruebas unitarias:  
 1. BKLGI003:  
      * CP_BKLGI003_01: 
>Validar que las estadísticas mostradas sobre el partido politico sean relacionadas al partido politico del usuario >registrado  
>Resultado esperado: 1 
      * CP_BKLGI003_02:  
>Validar que las estadísticas mostradas no tengan valores negativos 
>Resultado esperado: Cualquiera mayor o igual a 0  
 2. BKLGI005: 
      * CP_BKLGI003_01:  
>Validar que al gestionar el listado Distritos se muestre el histórico de todos los distritos creados  
>Resultado esperado: 4 Distritos listados  
      * CP_BKLGI003_02:  
>Validar que al gestionar el listado Partidos Politicos se muestre el histórico de todos los Partidos Politicos creados  
>Resultado esperado: 2 Partidos Politicos listados  
      * CP_BKLGI003_03:  
>Validar que al gestionar el listado Candidatos se muestre el histórico de todos los Candidatos creados  
>Resultado esperado: 2 Candidatos listados  

Descripción de la prueba de perfomance web:
>Parámetros:  
Warm-up: 5 segundos  
Duracion del test: 10 minutos
Escenario: DiaElecciones
Carga por pasos   
Usuarios iniciales: 10  
Duracion del paso: 10 segundos   
Usuarios por paso: 20  
Usuarios totales: 1000  








         
 

