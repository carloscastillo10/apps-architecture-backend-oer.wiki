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
> | <p align="justify">ID</p> | <p align="justify">Descripción</p>         |
> |-------------------------- | ------------------------------------------ |
> | <p>RF-001</p>             | <p align="justify">El sistema debe permitir cargar recurso educativo abierto.</p> |
> | <p>RF-002</p>             | <p align="justify">El sistema debe permitir que solo se puedan subir archivos de audio, documentos descargables, imágenes, texto/html y video.</p> |
> | <p>RF-003</p>             | <p align="justify">El sistema debe colocar en estado "no publicado" al momento de cargar un nuevo recurso.</p> |
> | <p>RF-004</p>             | <p align="justify">El sistema debe permitir editar o eliminar un recurso cargado.</p> |
> | <p>RF-005</p>             | <p align="justify">El sistema debe permitir visualizar los recursos directamente en la plataforma.</p> |
> | <p>RF-006</p>             | <p align="justify">El sistema debe permitir visualizar los recursos por categorías y los mejores calificados.</p> |
> | <p>RF-007</p>             | <p align="justify">El sistema debe permitir calificar un recurso a través de estrellas.</p> |
> | <p>RF-008</p>             | <p align="justify">El sistema debe permitir a cualquier usuario compartir un recurso en redes sociales.</p> |
> | <p>RF-009</p>             | <p align="justify">El sistema debe permitir a cualquier usuario descargar un recurso.</p> |
> | <p>RF-010</p>             | <p align="justify">El sistema debe validar que solo el personal UTPL pueda cargar, administrar, calificar y comentar un recurso.</p> |
> | <p>RF-011</p>             | <p align="justify">El sistema debe permitir buscar recursos a través de tags, keywords, autor, propietario o fecha de publicación.</p> |
> | <p>RF-012</p>             | <p align="justify">El sistema debe genar recomendaciones sobre recursos en base a la búsqueda de un usuario.</p> |
> | <p>RF-013</p>             | <p align="justify">El sistema debe permitir que un administrador pueda dar de alta o de baja a un recurso.</p> |
> | <p>RF-014</p>             | <p align="justify">El sistema debe permitir a un administrador visualizar estadísticas sobre la interacción de todos los usuarios con los recursos .</p> |
> | <p>RF-015</p>             | <p align="justify">El sistema debe notificar al propietario cuando su recurso haya sido calificado, comentado, dado de alta o de baja.</p> |

---
### Requerimientos no funcionales
> | <p align="justify">ID</p> | <p align="justify">Descripción</p>         |
> |-------------------------- | ------------------------------------------ |
> | <p>RNF-001<p>             | <p align="justify">El sistema debe estar disponible los 365 días del año, las 24 horas del día.</p> |
> | <p>RNF-002<p>             | <p align="justify">El sistema debe funcionar sólo a través de exploradores de internet. Los exploradores compatibles para esta aplicación son: Google Chrome versión, Firefox, Internet Explorer 11 o superior, Safari y cualquier otro navegador que soporte HTML5. Debe ser responsiva.</p> |
> | <p>RNF-003<p>             | <p align="justify">El sistema debe contener un diseño manejable y la documentación detallada de todos los cambios harán sencillo el mantenimiento de la aplicación.</p> |
> | <p>RNF-004<p>             | <p align="justify">El sistema debe ser ejecutado de manera transparente en diferentes plataformas en caso fuera necesaria la migración de sistema operativo, base de datos o tecnología de equipos.</p> |
> | <p>RNF-005<p>             | <p align="justify">El sistema debe mantener su buen funcionamiento y rendimiento tras los cambios o crecimiento que pueda aplicársele a lo largo de su ciclo de vida.</p> |
> | <p>RNF-006<p>             | <p align="justify">El sistema debe realizar pruebas de carga bajo demanda esperada y también en condiciones de sobrecarga (picos en la demanda).</p> |
> | <p>RNF-007<p>             | <p align="justify">El sistema debe contar con autonomía para el manejo de errores cuando se enfrenta a la sobrecarga</p> |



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
> | <p align="justify">ID</p> | <p align="justify">Nombre</p>   | <p align="justify">Actor</p> | <p align="justify">ID RF</p>         |
> |-------------------------- | ------------------------------- | ---------------------------- | ------------------------------------ |
> | UC-001                    | Visualizar REAS                 | Internauta                   | RF-005<br>RF-006                     |
> | UC-002                    | Buscar REAS                     | Internauta                   | RF-011                               |
> | UC-003                    | Obtener REAS de interés         | Internauta                   | RF-012                               |
> | UC-004                    | Descargar REA                   | Internauta                   | RF-009                               |
> | UC-005                    | Compartir REA                   | Internauta                   | RF-008                               |
> | UC-006                    | Valorar REA                     | Internauta                   | RF-007                               |
> | UC-007                    | Administrar REAS personales     | Colaborador                  | RF-001<br>RF-002<br>RF-003<br>RF-004 |
> | UC-008                    | Administrar REAS                | Administrador                | RF-013<br>RF-014                     |
> | UC-009                    | Validar autentificación         | ADFS UTPL                    | RF-010                               |
> | UC-010                    | Enviar notificaciones de alerta | Sistema de notificaciones    | RF-015                               |

---
### Diagrama de casos de uso
> <p align="center"><img src="https://user-images.githubusercontent.com/38107722/147713715-b6337f53-a07d-45f7-98da-56ade6b6758b.png" alt="Diagrama de casos de uso" /></p>

---
### Atributos de calidad y su relación con los requerimientos no funcionales
> | <p align="justify">ID</p> | <p align="justify">Atributo de calidad</p> | <p align="justify">Descripción</p>         | <p align="justify">ID RNF</p> |
> |-------------------------- | ------------------------------------------ | ------------------------------------------ | --------------------------------------------- |
> | <p>AC-001</p>             | <p align="justify">Disponibilidad</p>      | <p align="justify">El sistema debe encontrarse funcional y trabajar durante 365d/24h</p> | <p>RNF-001</p> |
> | <p>AC-002</p>             | <p align="justify">Compatibilidad</p>      | <p align="justify">El sistema debe permitir intercambiar información o garantizar su ejecución en un mismo entorno hardware/software</p> | <p>RNF-002</p> |
> | <p>AC-003</p>             | <p align="justify">Mantenibilidad</p>      | <p align="justify">El sistema debe presentar la capacidad de ser modificado eficientemente, ante errores y/o necesidades evolutivas</p> | <p>RNF-003</p> |
> | <p>AC-004</p>             | <p align="justify">Portabilidad</p>        | <p align="justify">El sistema debe contener atributos que le permitan ser instalados, reemplazados o eliminados (manuales,guías,ejecutables)</p> | <p>RNF-004</p> |
> | <p>AC-005</p>             | <p align="justify">Escalabilidad</p>       | <p align="justify">El sistema debe funcionar de manera adecuada cuando se presenten cambios en la demanda o carga del mismo</p> | <p>RNF-005</p> |
> | <p>AC-006</p>             | <p align="justify">Eficiencia desempeño</p>| <p align="justify">El sistema debe desempeñarse de manera adecuada en determinadas condiciones y bajo una cantidad de recursos utilizados</p> | <p>RNF-006 / RNF-007</p> |