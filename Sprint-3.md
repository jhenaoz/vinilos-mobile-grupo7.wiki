## Alcance
| Historia de Usuario | Reponsable | Puntos de Historia | 
| ------------------- | ---------- | :----------------: |
| Milestone: Sprint 3 ||
| [HU06](https://github.com/jhenaoz/vinilos-mobile-grupo7/issues/6)  | Alvaro Perez    | 5 |
| [HU08](https://github.com/jhenaoz/vinilos-mobile-grupo7/issues/2)  | Alexander Mora  | 5 |


## Diseño y construcción
### Diagrama clases de lo realizado
![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/8214aa21-41fe-439e-99c2-681accb7d0ef)

### Diagrama de Componentes de lo Realizado

![Diagramas - Documento de visión - Compoonentes (2)](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/3eb2609e-abe2-4d7e-a5a5-f5d303814a43)

## Microoptimizaciones y rendimiento
### Ejecución Lint 

| Antes      | Después    | 
| -----------| -------- | 
|![Captura desde 2023-05-27 11-01-27](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111245075/b6bce4f6-b7f8-4484-b83e-78d930fa4d71)|![Captura desde 2023-05-27 20-02-59](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111245075/4d4a10ad-b620-4044-a008-3434d40a87fb)
|

### Limpiar Recursos 
| Antes   | Después    | 
| --------|----------- |
|![Captura desde 2023-05-27 21-02-30](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111245075/1bff7310-8efc-4fc8-bab1-63c079bbfe7b)|![Captura desde 2023-05-27 21-03-52](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111245075/70b053f8-671e-4a32-b02b-e0e7760b7267)|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/13d1c9db-9a94-4fda-8012-50dfd35369d0)| ![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/ec5ff601-ad15-4b09-9b9f-907efe7f083a)|
|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/68bcba2c-5d5e-4c62-ae0e-79488da69833)| ![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/9e05dce0-f595-41e3-a86d-4726f444ed3c)|
|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/96b3b798-2346-43ba-bc7a-dd039167ef43)|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/6c387e3c-0f84-4bfe-bd9f-d4cef35821b9)|
|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/de800467-242c-4f2e-baad-47c52e7d9afd)|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/7ac7196c-977b-49d0-98bf-d4a04faaff6e)|
|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/3e238bb9-a003-46a4-8ed6-2cb26db5830e)|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/9f268078-6699-4518-9f08-a836a139f961)|



### Modificación ciclo  de procesamiento del servidor
| Antes               | Después    | 
| ------------------- | ---------- | 
|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/97ecf061-1974-45ae-9882-0edcdbfc2956) | ![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/413f8a20-dead-41a2-8d9e-b908fc097060) |

### Comparación rendimiento en release 1 y release 2
<ul>
<li>Step 1 Ejecución de la aplicación y vista home (Se evidencia una demora en el escenario 1 al cargar los componentes)</li>
<li>Step 2 Visualizción home y navegacion albums (Flujo normal en los dos escenarios, la carga de la información es mas rapida en el flujo 2 ya que ha mejorado su performance, consulta la red para visualización de aristas. En la segunda ves el escenario 2 tiene un mejor comportamiento gracias al cache)</li>
<li>Step 3 Navegación Aritstas y visualizacion listado (Flujo normal en los dos escenarios, la carga de la información es mas rapida en el flujo 2 ya que ha mejorado su performance, consulta la red para visualización de aristas. En la segunda ves el escenario 2 tiene un mejor comportamiento gracias al cache de las imagenes.)</li>
<li>Step 4 Navegación Collectors (Flujo normal en los dos escenarios)</li>
<li>Step 5 Carga de detalle de artistas (Aunque no se ve una comparación se evidencia un mejor perfomance la segunda vez que se consulta el detalle de un artista ya visto ya que se guarda en cache por el id del artista)</li>

| Escenario 1 (Release 1)         | Escenario 2 (Release 2)| 
| ------------------- | ---------- | 
|![PruebaSinOptimizaciones-min (1)](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/5fe9980a-21e7-4668-8243-aa300bac044e)|![PruebaConOptimizaciones](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/9c2ec17c-5fb8-4146-abdf-065bc5c93832)|


## Pruebas Perfilamiento de Código para Optimización
### Objetivo: realizar perfilamiento para optimización de la app de vinilos.

|Verificación Inicial| Verificación después de optimizar|
| ------------------- | ---------- | 
|![Captura desde 2023-05-14 14-51-34](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111245075/85db0d98-8d51-499a-bde7-69b9e79ea06b)|![Captura desde 2023-05-14 16-05-42](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111245075/2e7016a3-a209-4b7f-8a2f-b3ddd6c8e8da)|

## Pruebas de accesibilidad con ayuda de aplicación

Reporte de las pruebas de accesibilidad en dispositivo android:

[results_Vinilos_2023-05-27-14_20_41.zip](https://github.com/jhenaoz/vinilos-mobile-grupo7/files/11582908/results_Vinilos_2023-05-27-14_20_41.zip)

## Estrategia de pruebas

**Objetivo**: realizar pruebas funcionales de la app de vinilos.
**Hardware:** Google pixel 6
**OS:** Tiramisu (version 33)
**Herramientas de pruebas**: Simulador de android

## Inventario de pruebas
| prueba | funcionalidad a probar | Pasos | Resultado Esperado | Resultado de ejecucion
| ------------------- | ---------- | :----------------: | :----------------: | :----------------:
| 1 | Consulta de album         | acceder al menu de album sin albumes   | Vista vacia sin elementos |  ✅ |
| 2 | Consulta de album         | acceder al menu de album con registros | Vista con imagen y nombre de los albumes scrolleable | ✅ |
| 3 | Consulta de colecionista  | acceder al menu de colecionista con registros |  Vista con informacion de collecionistas | ✅ |
| 4 | Consulta de colecionista  | acceder al menu de colecionista sin registros | Vista vacia sin elementos | ✅ |
| 5 | Consulta de artistas      | acceder al menu de artistas con registros | Vista con imagen y nombre de los artistas scrolleable | ✅ |
| 6 | Consulta de artistas      | acceder al menu de artistas sin registros y con error de red o sin internet | Vista de un toast mencionando error de red | ✅ |
| 7 | Detalle de Coleccionistas| acceder desde coleccionistas para ver el detalle del coleccionista seleccionado| Vista de información del coleccionista | ✅ |
| 8 | Asociar pista a un album| acceder desde un album para asociar una pista| Vista de información de la pista asociada | ✅ |

## Presupuesto de Pruebas
| Recurso | Cantidad | Costo Hora (USD) | Total Horas | Costo Total (USD) 
| ------------------- | ---------- | :----------------: | :----------------: | :----------------:
|Test Senior| 4 | 3.92* | 4     |$62.72|
|           |   |      | Total |$62.72|

* De acuerdo con talent.com un Tester senior gana en promedio $18.132 COP por hora, lo que corresponde a $3.92 USD. Extraído de: [Talent.com.](https://co.talent.com/salary?job=tester+senior)

Recursos Humanos 

Para este presupuesto se cuenta con cuatro ingenieros tester senior (4 horas/persona) con el siguiente perfil: 
Conocimiento de cómo diseñar estrategia de pruebas y plan de pruebas. 
Conocimiento en diseño y ejecución de pruebas manuales 
Conocimiento de diseño y ejecución de pruebas automatizadas utilizando Espresso y Test Lab 
Se asume que cada ingeniero automatizador ya cuenta con equipo de cómputo. 

Recursos Computacionales 

Para este presupuesto cada ingeniero cuenta con un equipo de cómputo propio con las siguientes características: 
Procesador Intel Core i7 1135-67 4.2 GHZ de 10a generación. 
16 GB de RAM 
512 GB de SSD 
Conexión a internet por fibra óptica. 

Nota: el sistema operativo puede variar en cada máquina de acuerdo a las preferencias del tester. 

Para ver más detalles de la renta de los equipos ir al siguiente enlace: [Renta de equipos](https://reacondicionados.linalca.com/renting/?gclid=CjwKCAiAp7GcBhA0EiwA9U0mto3sYABRsxKylawmcb5JTAahClqboqbyKGTudWyHaXBblFancIP_BBoCmAQQAvD_BwE).

## TNT (Técnicas, Niveles y Tipos) de Pruebas
| Nivel | Tipo | Técnica | Objetivo 
| ------------------- | ---------- | :----------------: | :----------------:
| Sistema | Funcional | Manual - Pruebas exploratorias  | Conocer de forma general los módulos de Vinilos app mediante pruebas exploratorias manuales |
| Sistema | Funcional | Automatizada - Pruebas de Interfaz Gráfica con Espresso  | Explorar de forma sistemática Vinilos App haciendo uso de Espresso. |
| Integración | Funcional | Automatizada - Pruebas de Reconocicimiento con Test Lab  | Validar el funcionamiento de todos los módulos con eventos aleatorios inyectados por Test Lab. |


## Implementación Pruebas Automatizadas con Espresso
| Vídeo-Evidencia | Resultado | 
| ------------------- | ---------- | 
|[Grabación pruebas Espresso.webm](https://user-images.githubusercontent.com/111245075/236722063-e3f38786-e9fa-4a44-b91a-c353a696f40d.webm)|![Captura desde 2023-05-07 10-09-06](https://user-images.githubusercontent.com/111245075/236722227-593cfb5c-8eee-487b-8559-552fdfb5c1f6.png)|

### Video de ejecución de prueba automatizada Test Lab

https://uniandes-my.sharepoint.com/:v:/g/personal/aa_perezm12_uniandes_edu_co/Ecs--iokJ3ZAt1ZBn1gbvgMBK28VJi8kuLgYpKTHWBx9Vw?e=1K7COF

### Video de prueba automatizada Test Lab por dispositivo
https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111245075/d1ff8de1-834d-4b37-9dae-730fa944aec2

https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111245075/ed6f6c04-57a6-4e30-a6cc-5854692f3a16

https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111245075/775dd614-96dc-42e6-9beb-468c3af6e821

## Retroespectiva
![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/2055110/5413c204-f6e0-458d-96e9-e2a56bd9a005)





