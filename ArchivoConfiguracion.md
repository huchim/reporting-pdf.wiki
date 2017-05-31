Un archivo de reporte no es más que un archivo en formato JSON que contiene toda la información requerida para consulta los datos y generar la presentación del reporte.

El [esquema JSON](https://github.com/huchim/schemas/blob/master/Reports/reports.schema.json) permite especificar cada una de las propiedades del reporte.

## Formato del reporte

El reporte debe tener cierta información como metadatos que permita localizarlo o simplemente guardar información sobre la versión o autor del reporte. 

```json
{
    "$schema": "https://raw.githubusercontent.com/huchim/schemas/master/Reports/reports.schema.json",
    "name": "Alumnos1",
    "label": "Alumnos.",
    "icon": "list",
    "description": "Listado de nombre y apellido de alumnos.",
    "private": false,
    "autorun": false,
    "authors": [ "Carlos Jesús Huchim Ahumada <huchim@live.com.mx>" ],
    "homepage": "https://huchim.com",
    "keywords": [ "ejemplo", "demo" ],
    "version": "1.0.0",
    "sql": [
        {
            "name": "data",
            "file": "SELECT Id, Nombre, Apellido FROM Alumnos"
        }
    ],
    "args": [
        {
            "description": "Identificador del maestro",
            "label": "Maestro",
            "name": "MaestroId",
            "type": "number"
    	}
    ]
}
```

Dentro de todas las claves del archivo, las únicas obligatorias son `$schema`, `name`, `sql` (ver [Consulta SQL](ConsultaSQL)) y `args`.

`$schema`ayuda a Visual Studio a crear el archivo de manera sencilla, `name` sirve para poder buscar por nombre el reporte y `sql` para definir el SQL a usar.

## Opciones específicas

Dependiendo del generador que se use, se pueden agregar opciones que no están definidas en el esquema.

Por ejemplo, el generador de PDF, requiere la opción `html.template` para localizar el archivo que servirá como presentación de los datos.

```json
{
    "$schema": "https://raw.githubusercontent.com/huchim/schemas/master/Reports/reports.schema.json",
    "name": "Alumnos1",
    "html.template": "template.html",
}
```

En [Excel](https://github.com/huchim/reporting-excel) se requiren de las siguientes:

```json
{
    "$schema": "https://raw.githubusercontent.com/huchim/schemas/master/Reports/reports.schema.json",
    "name": "Alumnos1",
    "excel.template": "template.xlsx",
    "excel.throwerror": "data",
    "excel.defaults.protect": true,
    "excel.headings.Apellido": "Apellido paterno del alumno"
}
```

* `throwerror` provoca un error en tiempo de ejecución, en caso de que `data` no haya devuelto filas.
* `defaults.protect` hace que el archivo de Excel quede bloqueado para modificar.
* `excel.headings.Apellido` reemplaza el encabezado `Apellido` por un texto más legible.