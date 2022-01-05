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
> #### 2.1 Flujo básico
>> ##### 2.1.1 Crear recursos
>> <p align="justify">Este caso de uso inicia...</p>

>> ##### 2.1.2 Obtener parámetros del recurso
>> <p align="justify">El sistema despliega la interfaz compuesta...</p>


>> **2.1.1. Crear Recursos**<p align="justify">Este caso de uso inicia cuando el colaborador selecciona la opción ¨Crear nuevo recurso¨</p><p align="justify">**2.1.2. Obtener parámetros recurso**<br>El sistema despliega la interfaz compuesta de un formulario y los parámetros correspondientes que debe contener el recurso.</p> <p align="justify">**2.1.3. Seleccionar tipo de recurso**<br>El colaborador rellena el formulario correspondiente al recurso que desea agregar y adjunta el archivo correspondiente:<br>- Recursos disponibles: Libro, artículo, documentos, videos y audios</p> <p align="justify">**2.1.4. Verificar archivo adjunto**<br>El sistema Valida que el archivo sea compatible con las extensiones disponibles:<br>- En caso que el recurso sea un video, las extensiones disponibles son: mp4<br>- En caso que el recurso sea un audio, las extensiones disponibles son: mp3<br>- En caso que el archivo sea un documento, las extensiones disponibles son: pdf, docx, txt, xlsx, xls, ppt</p> <p align="justify">**2.1.5. Guardar recurso**<br>El colaborador guarda el recurso y el sistema muestra un mensaje con la confirmación del recurso creado, posteriormente este se encuentra disponible para ser validado por el rol administrador.</p>

> #### 2.2 Flujos alternos <p>**2.2.1. Actualizar información del Recurso**
>>**2.2.1.1. Seleccionar Recurso**<br>Este caso de uso inicia cuando el colaborador selecciona la opción de ¨editar recursos¨<p>**2.2.1.2. Obtener información del recurso**<br>El sistema recupera toda la información correspondiente a los recursos disponibles del colaborador registrado.<p>**2.2.1.3. Modificar recurso**<br>El colaborador selecciona el recurso a editar, el sistema automáticamente despliega un formulario similar al inicial con los datos que fueron rellenados por el colaborador en la versión anterior.<p>**2.2.1.4. Guardar cambios**<br>El colaborador una vez finalizada la edición o  actualización del recurso, almacena los cambios, el sistema verifica el recurso y procede a generar un mensaje de éxito sobre la operación

> **2.2.2. Eliminar Recurso**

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