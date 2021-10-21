Caso de Uso
| Caso de uso | Descripción Corta                                                                                     | Prioridad |
|-------------|--------------------------------------------------------------------------------------------------|-----------|
| [CU01](https://github.com/Matew23/BASKET-IMFORMATION/wiki/Casos-de-Uso#cu01)        | Confirmar el ingreso de usuarios                                    | Media     |
| [CU02](https://github.com/Matew23/BASKET-IMFORMATION/wiki/Casos-de-Uso#cu02)        | Mostrar club : nombré, altura, año desde que inicio en NBA , año desde que finalizo en NBA, número de anotaciones, numero de camiseta en la base de datos| Alto     |
| [CU03](https://github.com/Matew23/BASKET-IMFORMATION/wiki/Casos-de-Uso#cu03)        | Añadir jugadores nuevos en la lista jugadores                                                           | Alto      |
| [CU04](https://github.com/Matew23/BASKET-IMFORMATION/wiki/Casos-de-Uso#cu04)        | Editar  jugadores en la lista jugadores                                                                      | Alto      |
| [CU05](https://github.com/Matew23/BASKET-IMFORMATION/wiki/Casos-de-Uso#cu05)        | Deshabilitar jugadores en la lista jugadores                                                             | Alto      |
| [CU06](https://github.com/Matew23/BASKET-IMFORMATION/wiki/Casos-de-Uso#cu06)        | Advertir cuando se desea añadir un jugador y este ya excita con el mensaje "Jugador Existente"                                                | bajo      |
| [CU07](https://github.com/Matew23/BASKET-IMFORMATION/wiki/Casos-de-Uso#cu07)        | Poder hacer cambios de jugadores de un club a otro                                                | Alto      |
| [CU08](https://github.com/Matew23/BASKET-IMFORMATION/wiki/Casos-de-Uso#cu08)        |Registrar el tiempo  que dura en el cada jugador en un club                                                | Alto      |
| [CU09](https://github.com/Matew23/BASKET-IMFORMATION/wiki/Casos-de-Uso#cu09)        |La aplicación debe tener una barra de búsqueda para encontrar el jugador por medio del nombre.                                                | Alto      |	




## Tablas Caso de Uso.
### CU01
| Campo                      | Información                                                     |
|----------------------------|-----------------------------------------------------------------|
| Autor                      | Mateo González                                      |
| Nombre                     | Confirmar Usuarios                                                |
| Datos de entrada           | Nombre, Contraseña                                              |
| Datos de salida            | Pantalla Principal                                              |
| Actor                      | Usuarios                                    |
| Pre Condición              | N/A                                                             |
| Post Condición             | Si es correcta la información ingresara a la pantalla principal |
| Mockup                     | [![image.png](https://i.postimg.cc/mZmvZCf6/image.png)](https://postimg.cc/QVW40BMp) |


### CU02
| Campo            | Información                                                   |
|------------------|---------------------------------------------------------------|
| Autor            | Mateo González                                  |
| Nombre           | Mostrar los jugadores de club                             |
| Datos de entrada | N/A                                                           |
| Datos de salida  | Tabla con nombré, altura, año desde que inicio en NBA , año desde que finalizo en NBA, número de anotaciones, numero de camiseta en la base de datos |    
| Actor            | N/A                                                           |
| Pre Condición    | Que los jugadores estén cargados en la base de datos          |
| Post Condición   | Se mostraran los jugadores de la base de datos |
| Mockup           | [![image.png](https://i.postimg.cc/CxCgp4kB/image.png)](https://postimg.cc/fVbFxmHD)|                                          |

### CU03
| Campo            | Información                                |
|------------------|--------------------------------------------|
| Autor            | Mateo González                 |
| Nombre           | Añadir jugadores nuevos en la lista jugadores          |
| Datos de entrada | nombré, altura, año desde que inicio en NBA , año desde que finalizo en NBA, número de anotaciones, numero de camiseta en la base de datos  |                          
| Datos de salida  | un nuevo jugador en la lista         |
| Actor            | Administrador                              |
| Pre Condición    | Que el elemento no este                    |
| Post Condición   | Se  añade un nuevo jugador  |
| Mockup           | [![image.png](https://i.postimg.cc/k58njtvw/image.png)](https://postimg.cc/f3znyyF0)      |

### CU04
| Campo            | Información                                |
|------------------|--------------------------------------------|
| Autor            | Mateo González                 |
| Nombre           | Editar  jugadores en la lista jugadores        |
| Datos de entrada | nombré, altura, año desde que inicio en NBA , año desde que finalizo en NBA, número de anotaciones, numero de camiseta en la base de datos  |             
| Datos de salida  | Datos modificados        |
| Actor            | Administrador                              |
| Pre Condición    | Que el jugador este en la lista                |
| Post Condición   | Se edito el jugador  |
| Mockup           |  [![image.png](https://i.postimg.cc/C5TxhxPm/image.png)](https://postimg.cc/phCHkRtF)           |

### CU05
| Campo            | Información                                |
|------------------|--------------------------------------------|
| Autor            | Mateo González                 |
| Nombre           | Deshabilitar jugadores en la lista jugadores          |
| Datos de entrada | nombre, altura, edad, año desde que esta en el club , número de anotaciones, numero de camiseta en la base de datos                         
| Datos de salida  |          |
| Actor            | Administrador                              |
| Pre Condición    | Que el jugador este                       |
| Post Condición   | Se creo un nuevo añade un nuevo jugador  |
| Mockup                     |     [![image.png](https://i.postimg.cc/d1204SK5/image.png)](https://postimg.cc/qh707wqK)           |

### CU06
| Campo            | Información                                |
|------------------|--------------------------------------------|
| Autor            | Mateo González                 |
| Nombre           | Advertir cuando se desea añadir un jugador y este ya excita con el mensaje "Jugador Existente"          |
| Datos de entrada | nombré, altura, año desde que inicio en NBA , año desde que finalizo en NBA, número de anotaciones, numero de camiseta en la base de datos|                           
| Datos de salida  | Se añade jugador         |
| Actor            | Administrador                              |
| Pre Condición    | Que el elemento no este                    |
| Post Condición   | Se creo un nuevo añade un nuevo jugador  |
| Mockup                     |   [![image.png](https://i.postimg.cc/DZHt47ND/image.png)](https://postimg.cc/2bdHPNrF)             |

### CU07
| Campo            | Información                                |
|------------------|--------------------------------------------|
| Autor            | Mateo González                 |
| Nombre           | Poder hacer cambios de jugadores de un club a otro        |
| Datos de entrada | nombré, altura, año desde que inicio en NBA , año desde que finalizo en NBA, número de anotaciones, numero de camiseta en la base de datos                           |
| Datos de salida  | jugador cambia de club         |
| Actor            | Administrador                              |
| Pre Condición    | Que el jugador estuviera en un club                                                                                                   
| Post Condición   | Que el jugador llegue a nuevo un club   |
| Mockup                     |                |

### CU08
| Campo            | Información                                |
|------------------|--------------------------------------------|
| Autor            | Mateo González                 |
| Nombre           | Registrar el tiempo  que dura en el cada jugador en un club          |
| Datos de entrada | Tiempo de meses o años duración del club                           |
| Datos de salida  | N/A         |
| Actor            | Administrador                              |
| Pre Condición    | Que el jugador este disponible                    |
| Post Condición   | Se registro el tiempo del jugador  |
| Mockup                     |                |

### CU09
| Campo            | Información                                |
|------------------|--------------------------------------------|
| Autor            | Mateo González                 |
| Nombre           | La aplicación debe tener una barra de búsqueda para encontrar el jugador por medio del nombre.|        
| Datos de entrada | nombre                           |
| Datos de salida  | Busca al jugador          |
| Actor            | Administrador                              |
| Pre Condición    | Que el jugador este en la lista de jugadores|
| Post Condición   | se encuentra el jugador  |
| Mockup                     |                |

## Diagramas de Caso de Uso
![Untitled Diagram drawio (1)](https://user-images.githubusercontent.com/90293549/138192906-8b705852-bf81-44d3-a491-f790903114f2.png)
