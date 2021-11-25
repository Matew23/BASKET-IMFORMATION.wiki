Caso de Uso
| Caso de uso | Descripción Corta                                                                                     | Prioridad |
|-------------|--------------------------------------------------------------------------------------------------|-----------|
| [CU01](https://github.com/Matew23/BASKET-IMFORMATION/wiki/Casos-de-Uso#cu01)        | Confirmar el ingreso de usuarios                                    | Media     |
| [CU02](https://github.com/Matew23/BASKET-IMFORMATION/wiki/Casos-de-Uso#cu09)        |La aplicación debe tener una opción de registro de los usuarios.                                                | Alto      |	
| [CU03](https://github.com/Matew23/BASKET-IMFORMATION/wiki/Casos-de-Uso#cu02)        | Mostrar datos de  nombré, altura, año desde que inicio en NBA , año desde que finalizo en NBA, número de anotaciones, numero de camiseta, club, estado del jugador en la base de datos| Alto     |
| [CU04](https://github.com/Matew23/BASKET-IMFORMATION/wiki/Casos-de-Uso#cu03)        | Añadir jugadores nuevos en la lista jugadores                                                           | Alto      |
| [CU05](https://github.com/Matew23/BASKET-IMFORMATION/wiki/Casos-de-Uso#cu04)        | Editar  jugadores en la lista jugadores                                                                      | Alto      |
| [CU06](https://github.com/Matew23/BASKET-IMFORMATION/wiki/Casos-de-Uso#cu05)        | Eliminar jugadores en la lista jugadores                                                             | Alto      |





## Tablas Caso de Uso.
### CU01
| Campo                      | Información                                                     |
|----------------------------|-----------------------------------------------------------------|
| Autor                      | Mateo González                                      |
| Nombre                     | Confirmar Usuarios                                                |
| Datos de entrada           | Usuario, Contraseña                                              |
| Datos de salida            | Pantalla Principal                                              |
| Actor                      | Usuarios                                    |
| Pre Condición              | N/A                                                             |
| Post Condición             | Si es correcta la información ingresara a la pantalla principal |
| Mockup                     | [![image.png](https://i.postimg.cc/mZmvZCf6/image.png)](https://postimg.cc/QVW40BMp) |

### CU02
| Campo            | Información                                                   |
|------------------|---------------------------------------------------------------|
| Autor            | Mateo González                                  |
| Nombre           | Registros de los Usuarios                          |
| Datos de entrada | Datos como Nombre Completo, Usuario, Contraseña y su confirmación de los usuarios.|                                                      
| Datos de salida  | N/A |    
| Actor            | Usuarios                                                           |
| Pre Condición    | Que los usuario no se encuentren registrados          |
| Post Condición   | Se guarda en una base de datos|
| Mockup           | [![image.png](https://i.postimg.cc/VNPrLcqx/image.png)](https://postimg.cc/k2wXfzhs)| 

### CU03
| Campo            | Información                                                   |
|------------------|---------------------------------------------------------------|
| Autor            | Mateo González                                  |
| Nombre           | Mostrar los jugadores                            |
| Datos de entrada | N/A                                                           |
| Datos de salida  |  |    
| Actor            | Usuario                                                          |
| Pre Condición    | Que los jugadores estén cargados en la base de datos          |
| Post Condición   | Se mostraran los jugadores de la base de datos |
| Mockup           | [![image.png](https://i.postimg.cc/Xq8VcTmz/image.png)](https://postimg.cc/0KzR9H8Y)|                                          |

### CU04
| Campo            | Información                                |
|------------------|--------------------------------------------|
| Autor            | Mateo González                 |
| Nombre           | Añadir jugadores nuevos en la lista jugadores          |
| Datos de entrada | nombré, altura, año desde que inicio en NBA , año desde que finalizo en NBA, número de anotaciones, numero de camiseta, club, estado del jugador  |                          
| Datos de salida  | un nuevo jugador en la lista         |
| Actor            |usuario                             |
| Pre Condición    | Que el elemento no este                    |
| Post Condición   | Se  añade un nuevo jugador  |
| Mockup           |[![image.png](https://i.postimg.cc/yxJPFHDV/image.png)](https://postimg.cc/7Jk0kj1c)     |

### CU05
| Campo            | Información                                |
|------------------|--------------------------------------------|
| Autor            | Mateo González                 |
| Nombre           | Editar  jugadores en la lista jugadores        |
| Datos de entrada | nombré, altura, año desde que inicio en NBA , año desde que finalizo en NBA, número de anotaciones, numero de camiseta, club, estado del jugador en la base de datos  |             
| Datos de salida  | Datos modificados        |
| Actor            | Usuario                             |
| Pre Condición    | Que el jugador este en la lista                |
| Post Condición   | Se edito el jugador  |
| Mockup           |  [![image.png](https://i.postimg.cc/prXd7WfH/image.png)](https://postimg.cc/HcRH8CvZ)         |

### CU06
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
| Mockup                     |   [![image.png](https://i.postimg.cc/HLy6VbQw/image.png)](https://postimg.cc/7Cq3RGth)             |

### CU08
| Campo            | Información                                |
|------------------|--------------------------------------------|
| Autor            | Mateo González                 |
| Nombre           | La aplicación debe tener una barra de búsqueda para encontrar el jugador por medio del nombre.|        
| Datos de entrada | nombre                           |
| Datos de salida  | Busca al jugador          |
| Actor            | Administrador                              |
| Pre Condición    | Que el jugador este en la lista de jugadores|
| Post Condición   | se encuentra el jugador  |
| Mockup                     |  [![image.png](https://i.postimg.cc/qqRnCd9P/image.png)](https://postimg.cc/qhPg9WBw)              |

## Diagramas de Caso de Uso
[![image.png](https://i.postimg.cc/tJM5xPsY/image.png)](https://postimg.cc/LgjLdJBp)
