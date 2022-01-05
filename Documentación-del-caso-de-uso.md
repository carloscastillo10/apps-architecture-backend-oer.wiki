# Caso de uso - Administrar REAS personales
<table>
<theader></theader>
<tbody>
<tr>
<td><b>ID:<b></td>
<td>UC-007</td>
</tr>
<tr>
<td><b>Nombre:<b></td>
<td>Administrar REAS personales</td>
</tr>
<tr>
<td><b>Actor:<b></td>
<td>Colaborador</td>
</tr>
<tr>
<td><b>Autor(es):<b></td>
<td>Carlos Castillo<br>Luis Daniel Erazo</td>
</tr>
</tbody>
</table>

### 1. Breve descripción
> <p align="justify">Este caso de uso permite que un <b><em>colaborador</em></b> pueda crear un nuevo recurso, listar los recursos que ha cargado en la plataforma, actualizar los datos de un recurso o eliminar un recurso, accediendo al apartado de "Ver mis recursos".</p>

### 2. Flujo de eventos
> #### 2.1. Flujo básico
>> ##### 1. Ver recursos
>> <p align="justify">Este caso de uso comienza cuando el <b><em>colaborador</em></b> selecciona la opción de "Ver mis recursos".</p>

>> ##### 2. Listar recursos personales y acciones a realizar
>> <p align="justify">El sistema recupera el listado de recursos que el <b><em>colaborador</em></b></em></b> tiene asociado, y los muestra en un dashboard de recursos donde se detalla el título, el estado, lenguaje. descripción, categoría, el formato de distribución de los archivos adjuntos y las opciones de "Detalles y más", "Editar", "Eliminar".</p>

>> ##### 3. Seleccionar ver detalles del recurso
>> <p align="justify">El <b><em>colaborador</em></b> selecciona la opción de "Detalles y más" de un recurso.</p>

>> ##### 4. Obtener información del recurso y acciones a realizar
>> <p align="justify">El sistema recupera y muestra en un formulario sobre un modal el título, estado, descripción, autores, lenguaje, palabras clave, categoría, licencia, universidad, plataforma, país, fecha de creación, fecha de la última actualización, los archivos adjuntos del recurso y las opciones de  "Editar" y "Eliminar". El caso de uso termina.</p>

> #### 2.2. Flujos alternos
>> ##### 2.1.1. Crear recurso
>> <p align="justify">En el <b>Paso 1 Ver recursos</b> en el Flujo básico, el sistema muestra la opción de "Crear recurso". El <b><em>colaborador</em></b> selecciona la opción de "Crear recurso". El sistema muestra un formulario con los campos que se deben llenar. El <b><em>colaborador</em></b> llena los campos del recurso. El sistema valida que los campos obligatorios: título, categoría, palabras clave, lenguaje, universidad, plataforma y país no se encuentren vacíos. El sistema guarda el recurso. El caso de uso continúa en el <b>Paso 2 Listar recursos personales y acciones a realizar</b> en el Flujo básico.

>> ##### 2.1.2. Actualizar recurso
>> <p align="justify">En el <b>Paso 2 Listar recursos personales y acciones a realizar</b> o en el <b>Paso 4 Obtener información del recurso y acciones a realizar</b> en el Flujo básico, si el <b><em>colaborador</em></b> selecciona la opción de "Editar", el sistema muestra un formulario con los datos del recurso que se encuentran registrados actualmente para que el <b><em>colaborador</em></b> realice la actualización. El <b><em>colaborador</em></b> ingresa los nuevos datos del recurso. El sistema valida que se haya realizado al menos una modificación y que los campos obligatorios: título, categoría, palabras clave, lenguaje, universidad, plataforma y país no se encuentren vacíos y guarda los nuevos datos del recurso. El caso de uso termina.</p>

>> ##### 2.1.3. Eliminar recurso
>> <p align="justify">En el <b>Paso 2 Listar recursos personales y acciones a realizar</b> o en el <b>Paso 4 Obtener información del recurso y acciones a realizar</b> en el Flujo básico, si el <b><em>colaborador</em></b> selecciona la opción de "Eliminar", el sistema presenta un mensaje de advertencia detallando que el recurso se eliminará. El <b><em>colaborador</em></b> acepta el mensaje. El sistema elimina el recurso y actualiza el dashboard de recursos del colaborador. El caso de uso termina.</p>

>> ##### 2.1.4. Error de conexión
>> <p align="justify">Si el sistema pierde conexión, muestra un mensaje de error al colaborador. El <b><em>colaborador</em></b> acepta el mensaje. El caso de uso termina.</p>

>> ##### 2.1.4. Error al obtener información
>> <p align="justify">En el <b>Paso 2 Listar recursos personales y acciones a realizar</b> o en el <b>Paso 4 Obtener información del recurso y acciones a realizar</b> en el Flujo básico, si el sistema no puede recuperar los datos del recurso muestra un mensaje de error al colaborador. El <b><em>colaborador</em></b> acepta el mensaje. El caso de uso termina.</p>

### 3. Requerimientos especiales
> #### 3.1. Rendimiento
> <p align="justify">El sistema debe responder ante cualquier solicitud con el contenido requerido hasta en un tiempo máximo de 500ms.</p>

> #### 3.2. Disponibilidad
> <p align="justify">El sistema debe encontrarse funcionando y disponible 24/7/365.

### 4. Condiciones previas
> #### 3.1. Rendimiento
> <p align="justify">El <b><em>colaborador</em></b> debe haber iniciado sesión con su cuenta UTPL en el sistema.</p>

### 5. Condiciones de salida
> <p align="justify">Al finalizar el caso de uso, el <b><em>colaborador</em></b>debe haber podido visualizar sus recursos, ver información de un recurso en específico o haber podido crear, editar o eliminar un recurso. O la solicitud de listar recursos o crear, editar o eliminar recursos no tuvo éxito y el sistema regresa al menú principal y no realiza ningún cambio en el dashboard de recursos del colaborador.</p>

### 6. Puntos de extensión
> Ninguno

### 7. Escenarios clave
> #### 7.1 Escenarios exitosos
> * **Ver recursos personales del colaborador**: Flujo básico
> * **Ver información del recurso**: Flujo básico
> * **Crear recurso**: Flujo alterno
> * **Actualizar recurso**: Flujo alterno
> * **Eliminar recurso**: Flujo alterno

> #### 7.2 Escenarios fallidos
> * **Error al obtener recursos personales del colaborador**: Flujo básico + Error al obtener información
> * **Error al obtener información del recurso**: Flujo básico + Error al obtener información
> * **Error al crear un recurso**: Flujo alterno + Error de conexión
> * **Error al actualizar recurso**: Flujo alterno + Error de conexión
> * **Error al eliminar recurso**: Flujo alterno + Error de conexión