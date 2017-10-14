
# Documentación de delitos
Bienvenidos al wiki de la documentación para la solución al reto **incidencia delictiva**

|Campo|Tipo|Descripcion|
|---|---|---|
|ID|VARCHAR|Almacena el identificador de cada tipo de delito|
|Nombre|VARCHAR|Nombre del tipo de delito registrado|




Tabla Incidencias
|Campo|Tipo|Descripcion|
|---|---|---|
|ID|VARCHAR|Almacena el identificador cada incidencia reportada|
|Latitud|DOUBLE PRECISION|Guarda la latitud del lugar donde ocurre la incidencia|
|Longitud|DOUBLE PRECISION|Guarda la longitud del lugar donde ocurre la incidencia|
|Foto|BLOB SUB_TYPE 0 SEGMENT SIZE 80|Almacena la fotografia tomada de la incidencia|
|Fechahora|TIMESTAMP|Fecha y hora de la incidencia|
|Persona|SMALLINT| |
|Reporte|SMALLINT| |
