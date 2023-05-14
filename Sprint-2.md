## Alcance
| Historia de Usuario | Reponsable | Puntos de Historia | 
| ------------------- | ---------- | :----------------: |
| Milestone: Sprint 2 ||
| [HU02](https://github.com/jhenaoz/vinilos-mobile-grupo7/issues/12) | Juan Henao      | 5 |
| [HU04](https://github.com/jhenaoz/vinilos-mobile-grupo7/issues/10) | Andres Cardenas | 5 |
| [HU07](https://github.com/jhenaoz/vinilos-mobile-grupo7/issues/1)  | Alexander Mora  | 8 |


## Diseño y construcción
### Diagrama clases de lo realizado



### Diagrama de Componentes de lo Realizado



## Microoptimizaciones y rendimiento
### Ejecución Lint 

| Antes               | Después    | 
| ------------------- | ---------- | 
|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/d0784e65-2bd3-41d0-a7fd-9cd09f1f4bee) | ![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/33d4ba61-a50c-4287-9f3e-7c2e8f97b77d) |

### Limpiar Recursos 
| Antes               | Después    | 
| ------------------- | ---------- | 
|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/13d1c9db-9a94-4fda-8012-50dfd35369d0)| ![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/ec5ff601-ad15-4b09-9b9f-907efe7f083a)|
|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/68bcba2c-5d5e-4c62-ae0e-79488da69833)| ![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/9e05dce0-f595-41e3-a86d-4726f444ed3c)|
|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/96b3b798-2346-43ba-bc7a-dd039167ef43)|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/6c387e3c-0f84-4bfe-bd9f-d4cef35821b9)|
|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/de800467-242c-4f2e-baad-47c52e7d9afd)|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/7ac7196c-977b-49d0-98bf-d4a04faaff6e)|
|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/3e238bb9-a003-46a4-8ed6-2cb26db5830e)|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/9f268078-6699-4518-9f08-a836a139f961)|

### Modificación ciclo  de procesamiento del servidor
| Antes               | Después    | 
| ------------------- | ---------- | 
|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/97ecf061-1974-45ae-9882-0edcdbfc2956) | ![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/413f8a20-dead-41a2-8d9e-b908fc097060) |

### Comparación rendimiento en release 1 y release 2
Escenario 1 = Release 1 
Escenario 2 = Release 2
Step 1 Ejecución de la aplicación y vista home (Se evidencia una demora en el escenario 1 al cargar los componentes)
Step 2 Visualizción home y navegacion albums (Flujo normal en los dos escenarios ya que consulta la red para visualización de aristas la segunda ves el escenario 2 tiene un mejor comportamiento gracias a la ayuda del cache)
Step 3 Navegación Aritstas y visualizacion listado (Flujo normal en los dos escenarios sin embargo al cargar nuevamente ya las imagenes quedan en cache en el escenario 2 lo que se evidencia una flujo en memoria mas aceptable y un nivel de CPU con menos porcentaje de carga)
Step 4 Navegación Collectors (Flujo normal en los dos escenarios)
| Antes               | Después    | 
| ------------------- | ---------- | 
|![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/97ecf061-1974-45ae-9882-0edcdbfc2956) | ![image](https://github.com/jhenaoz/vinilos-mobile-grupo7/assets/111259182/413f8a20-dead-41a2-8d9e-b908fc097060) |

## Estrategia de pruebas



### Inventario de pruebas



## Video prueba compilación y ejecución

## Implementación Pruebas Automatizadas con Espresso

### Video de ejecución de prueba automatizada


### Reporte de prueba automatizada


## Retroespectiva



