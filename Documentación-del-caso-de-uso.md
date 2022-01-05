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
> <.....>

### 2. Flujo de eventos
> #### 2.1. Flujo básico
>> ##### 2.1.1. Crear recursos
>> <p align="justify">Este caso de uso inicia cuando el colaborador selecciona la opción ¨Crear nuevo recurso¨</p>

>> ##### 2.1.2. Obtener parámetros del recurso
>> <p align="justify">El sistema despliega la interfaz compuesta de un formulario y los parámetros correspondientes que debe contener el recurso.</p>

>> ##### 2.1.3. Seleccionar tipo de recurso
>> <p align="justify">El colaborador rellena el formulario correspondiente al recurso que desea agregar y adjunta el archivo correspondiente:<br> - Recursos disponibles: Libro, artículo, documentos, videos y audio</p>

>> ##### 2.1.4. Verificar archivo adjunto
>> <p align="justify">El sistema Valida que el archivo sea compatible con las extensiones disponibles:<br>- En caso que el recurso sea un video, las extensiones disponibles son: mp4<br>- En caso que el recurso sea un audio, las extensiones disponibles son: mp3<br>- En caso que el archivo sea un documento, las extensiones disponibles son: pdf, docx, txt, xlsx, xls, ppt</p>

>> ##### 2.1.5. Guardar recurso
>> <p align="justify">El colaborador guarda el recurso y el sistema muestra un mensaje con la confirmación del recurso creado, posteriormente este se encuentra disponible para ser validado por el rol administrador.</p>

> #### 2.2. Flujos alternos <p align="justify"> **2.2.1. Actualizar información del Recurso** </p>
>> ##### 2.2.1.1. Seleccionar Recurso
>> <p align="justify">Este caso de uso inicia cuando el colaborador selecciona la opción de ¨editar recursos¨</p>

>> ##### 2.2.1.2. Obtener información del recurso
>> <p align="justify">El sistema recupera toda la información correspondiente a los recursos disponibles del colaborador registrado.</p>

>> ##### 2.2.1.3. Modificar recurso
>> <p align="justify">El colaborador selecciona el recurso a editar, el sistema automáticamente despliega un formulario similar al inicial con los datos que fueron rellenados por el colaborador en la versión anterior.</p>

>> ##### 2.2.1.4. Guardar cambios
>> <p align="justify">El colaborador una vez finalizada la edición o  actualización del recurso, almacena los cambios, el sistema verifica el recurso y procede a generar un mensaje de éxito sobre la operación.</p>

> **2.2.2. Eliminar Recurso**
>> ##### 2.2.2.1. Seleccionar Recurso
>> <p align="justify">Este caso de uso inicia cuando el colaborador selecciona la opción de ¨eliminar recursos¨</p>

>> ##### 2.2.2.2. Obtener información del recurso
>> <p align="justify">El sistema recupera toda la información correspondiente a los recursos disponibles del colaborador registrado.</p>

>> ##### 2.2.2.3. Eliminar recurso
>> <p align="justify">El colaborador selecciona el recurso a eliminar, el sistema automáticamente despliega un mensaje de advertencia solicitando confirmación para eliminar permanentemente el recurso seleccionado</p>

>> ##### 2.2.2.4. Aceptar cambios
>> <p align="justify">El colaborador una vez acepta la eliminación definitiva del recurso, el sistema por defecto despliega un mensaje de éxito confirmando la operación y el tiempo de ejecución que tomó</p>

### 3. Requerimientos especiales
> <.....>

### 4. Condiciones previas
> <.....>

### 5. Condiciones de salida
> <.....>

### 6. Puntos de extensión
> <.....>

### 7. Puntos de inclusión
> <.....>

### 8. Escenarios clave
> <.....>

> #### 8.1 Escenarios exitosos
>> <.....>

> #### 8.2 Escenarios fallidos
>> <.....>