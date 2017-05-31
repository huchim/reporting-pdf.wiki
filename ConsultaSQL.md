Para establecer el origen de datos de un reporte, es necesario elaborar una consulta SQL. Sin embargo, esta consulta SQL no se almacena en el código de la aplicación, si no en cambio, se almacena en un archivo externo donde se especifica lo siguiente:

* Consulta SQL base
* Lista de argumentos que requiere la consulta base.
* Fragmentos que se agregarán dinámicamente en la consulta base (opcional)

## Consulta SQL

La consulta SQL se encuentra limitada sólo por el gestor de base de datos que use (RDBMS), sin embargo la consulta debe devolver un conjunto de datos.

Trabajemos en una consulta SQL como la siguiente, en este punto aún no estamos ejecutando la consulta.

```sql	
SELECT Id, Nombre, Apellido FROM Alumnos
```

 Esa consulta se ejecutará posteriormente en la base de datos, tanto `Id`, `Nombre` y `Apellido` son los campos que luego pueden ser usados en la capa de presentación para diseñar el reporte.

Dicha consulta debe definirse de la siguiente manera:

```json
"sql" : [
	{
		"name": "alumnos",
		"script": "SELECT Id, Nombre, Apellido FROM Alumnos"
	}
]
```

### Multiples consultas SQL

Es posible que su reporte requiera más de una consulta (origen de datos), para ello se debe agregar a la colección `sql` de la siguiente manera:

```json
"sql": [
    {
      "name": "alumnos",
      "script": "SELECT Id, Nombre, Apellido FROM Alumnos"
    },
    {
      "name": "colegio",
      "script": "SELECT Nombre, Direccion FROM Colegio WHERE ColegioId = 1"
    }
]
```

Cada consulta ahora tiene un identificador único (`alumnos` y `colegio`) para luego poder usarlos en las plantillas SQL.

## Argumentos

Los argumentos son útiles para cuando se desea filtrar los resultados o insertar valores a la consulta base SQL, sin precuparse mucho por la seguirdad (Inyección SQL).

En el siguiente ejemplo modificamos un poco la consulta para agregarle una claúsula WHERE.

```sql	
SELECT Id, Nombre, Apellido FROM Alumnos WHERE MaestroId = @maestroId
```

De esa forma, la consulta al ejecutarse debe incluír el parámetro `@maestroId` y ese puede tener cualquier valor.

Para que el generador de reportes pueda incluirla en la consulta final que se ejecutará sobra la base de datos, se debe definir la información de la variable de la siguiente manera.

```json
{
	"description": "Identificador del maestro",
	"label": "Maestro",
	"name": "MaestroId",
	"type": "number"
}
```

