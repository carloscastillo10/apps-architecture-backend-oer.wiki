<h1 align="center">REPOSITORIO DE RECURSOS EDUCATIVOS ABIERTOS DE LA UTPL</h1>

### Problemática
> <p align="justify">En la actualidad los Recursos Educativos Abiertos manejados por docentes y estudiantes en la Universidad Técnica Particular de Loja toman un rumbo incierto tras la finalización de actividades académicas de ciclo, esto se debe a la discontinuidad que una asignatura pueda tomar, así como, el cambio de docentes que impartan estas, todo este cúmulo de escenarios generan la pérdida de la continuidad de aprendizaje que estos recursos habían generado a estudiantes que sí pudieron contar con ellos, finalizando en una desintegración de la información.</p>
> <p align="center"><img src="https://user-images.githubusercontent.com/38107722/147707292-62490037-57b8-48a8-b160-0096975802c9.jpg" alt="Problemática" height="400"/> </p>

---
### Descripción del proyecto
> <p align="justify">Para evitar la desintegración de estos recursos, que son de alto valor intelectual para la comunidad educativa y científica, la Universidad Técnica Particular de Loja busca una solución que le permita gestionar la continuidad y permanencia en red de estos recursos que han sido elaborados por nuestra comunidad de estudiantes y docentes, además, con alta escalabilidad a terceras personas que cuenten con la necesidad tanto de acceder, como de publicar contenido, que contando con las licencias respectivas, pueda encontrarse disponible para el acceso al público en general.</p>

---
### Visionamiento del proyecto
> <p align="justify">Para el personal docente y estudiantes de la Universidad Técnica Particular de Loja, que tienen la necesidad de contar con un repositorio de alojamiento de recursos educativos abiertos de manera eficiente y automatizada. Nuestra solución es una aplicación web que permitirá por un lado subir y administrar recursos educativos abiertos, acceder a cualquier recurso que se encuentre publicado, visualizar y recibir recomendaciones de recursos que puedan ser de interés para los usuarios a partir de las búsquedas que han realizado.
> <p align="justify">Al no contar con un sistema que realice estos procesos, nuestro producto permitirá gestionar por parte de un administrador los recursos educativos abiertos que han sido cargados en la aplicación. Cualquier persona podrá visualizar aquellos recursos que han causado mayor impacto; buscar recursos por categorías, tags y palabras clave, además de poder comentar y compartir los recursos educativos abiertos que sean de su interés.</p>

---
### Diagrama de contexto
> <p align="center"><img src="https://user-images.githubusercontent.com/38107722/147711516-4f2b7638-795c-4613-85eb-9fa6b77b617a.png" alt="Diagrama de contexto" /></p>

---
### Requerimientos funcionales
> | <p align="justify">ID      </p> | <p align="justify">Descripción</p>         |
> |------------------------------- | ------------------------------------------ |
> | RF-001                         | <p align="justify">El sistema debe permitir cargar recurso educativo abierto.</p> |
> | RF-002                         | <p align="justify">El sistema debe permitir que solo se puedan subir archivos de audio, documentos descargables, imágenes, texto/html y video.</p> |
> | RF-003                         | <p align="justify">El sistema debe colocar en estado "no publicado" al momento de cargar un nuevo recurso.</p> |
> | RF-004                         | <p align="justify">El sistema debe permitir editar o eliminar un recurso cargado.</p> |
> | RF-005                         | <p align="justify">El sistema debe permitir visualizar los recursos directamente en la plataforma.</p> |
> | RF-006                         | <p align="justify">El sistema debe permitir visualizar los recursos por categorías y los mejores calificados.</p> |
> | RF-007                         | <p align="justify">El sistema debe permitir calificar un recurso a través de estrellas.</p> |
> | RF-008                         | <p align="justify">El sistema debe permitir a cualquier usuario compartir un recurso en redes sociales.</p> |
> | RF-009                         | <p align="justify">El sistema debe permitir a cualquier usuario descargar un recurso.</p> |
> | RF-010                         | <p align="justify">El sistema debe validar que solo el personal UTPL pueda cargar, administrar, calificar y comentar un recurso.</p> |
> | RF-011                        | <p align="justify">El sistema debe permitir buscar recursos a través de tags, keywords, autor, propietario o fecha de publicación.</p> |
> | RF-012                        | <p align="justify">El sistema debe genar recomendaciones sobre recursos en base a la búsqueda de un usuario.</p> |
> | RF-013                        | <p align="justify">El sistema debe permitir que un administrador pueda dar de alta o de baja a un recurso.</p> |
> | RF-014                        | <p align="justify">El sistema debe permitir a un administrador visualizar estadísticas sobre la interacción de todos los usuarios con los recursos .</p> |
> | RF-015                        | <p align="justify">El sistema debe notificar al propietario cuando su recurso haya sido calificado, comentado, dado de alta o de baja.</p> |

---
### Requerimientos no funcionales
> | <p align="justify">ID    </p> | <p align="justify">Descripción</p>         |
> |------------------------------ | ------------------------------------------ |
> | RNF-001                       | <p align="justify">El sistema debe ...</p> |
> | RNF-002                       | <p align="justify">El sistema debe ...</p> |
> | RNF-003                       | <p align="justify">El sistema debe ...</p> |
> | RNF-004                       | <p align="justify">El sistema debe ...</p> |
> | RNF-005                       | <p align="justify">El sistema debe ...</p> |

---
### Tabla de actores
> | <p align="justify">Actor</p>        | <p align="justify">Atributos y responsabilidades</p> | <p align="justify">Título/Denominación</p> |
> |------------------------------------ | ----------------------------------------------------- | ----------------------------------------- |
> | Internauta                          | <p align="justify">Persona que navegará y consumirá los recursos.</p>                                 | Internauta |
> | Docente / Estudiante                | <p align="justify">Personal de la UTPL encargada de subir los recursos a la plataforma.</p>           | Colaborador |
> | Administrador                       | <p align="justify">Persona encargada de gestionar todos los recursos y opciones de la plataforma.</p> | Administrador |
> | Sistema de autentificación de la UTPL | <p align="justify">Sistema externo encargado de la autenticación de los usuarios de tipo colaborador o administrador.</p> | ADFS UTPL |
> | Sistema de notificaciones | <p align="justify">Sistema externo encargado de notificar cuando un recurso ha sido valorado y cuando un recurso ha sido dado de alta o de baja por parte del administrador.</p> | Sistema de notificaciones |

---
### Tabla de casos de uso y su relación con los requerimientos funcionales
> | <p align="justify">ID</p> | <p align="justify">Nombre</p>                          | <p align="justify">Actor</p> | <p align="justify">ID RF</p>     |
> |-------------------------- | ------------------------------------------------------ | ---------------------------- | -------------------------------- |
> | UC-001                    | <p align="justify">Visualizar REAS</p>                 | Internauta                   | RF-005<br>RF-006                   |
> | UC-002                    | <p align="justify">Buscar REAS</p>                     | Internauta                   | RF-011                            |
> | UC-003                    | <p align="justify">Obtener REAS de interés</p>         | Internauta                   | RF-012                            |
> | UC-004                    | <p align="justify">Descargar REA</p>                   | Internauta                   | RF-009                            |
> | UC-005                    | <p align="justify">Compartir REA</p>                   | Internauta                   | RF-008                            |
> | UC-006                    | <p align="justify">Valorar REA</p>                     | Internauta                   | RF-007                            |
> | UC-007                    | <p align="justify">Administrar REAS personales</p>     | Colaborador                  | RF-001<br>RF-002<br>RF-003<br>RF-004 |
> | UC-008                    | <p align="justify">Administrar REAS</p>                | Administrador                | RF-013<br>RF-014                   |
> | UC-009                    | <p align="justify">Validar autentificación</p>         | ADFS UTPL                    | RF-010                            |
> | UC-010                    | <p align="justify">Enviar notificaciones de alerta</p> | Sistema de notificaciones    | RF-015                            |

---
### Diagrama de casos de uso
> <p align="center"><img src="https://user-images.githubusercontent.com/38107722/147713715-b6337f53-a07d-45f7-98da-56ade6b6758b.png" alt="Diagrama de casos de uso" /></p>

---
### Atributos de calidad y su relación con los requerimientos no funcionales
> | <p align="justify">ID    </p> | <p align="justify">Atributo de calidad</p> | <p align="justify">Descripción</p>         | <p align="justify">ID RNF</p> |
> |------------------------------ | ------------------------------------------ | ------------------------------------------ | ----------------------------------------- |
> | AC-001                        | <p align="justify"></p>                    | <p align="justify">El sistema debe ...</p> | RNF-000 |
> | AC-002                        | <p align="justify"></p>                    | <p align="justify">El sistema debe ...</p> | RNF-000 |
> | AC-003                        | <p align="justify"></p>                    | <p align="justify">El sistema debe ...</p> | RNF-000 |
> | AC-004                        | <p align="justify"></p>                    | <p align="justify">El sistema debe ...</p> | RNF-000 |
> | AC-005                        | <p align="justify"></p>                    | <p align="justify">El sistema debe ...</p> | RNF-000 |