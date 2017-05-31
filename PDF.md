La presentación de los datos puede cambiar de acuerdo al tipo de generador que se use. Existen generadores para reportes en PDF, Excel, HTML, CSV y JSON.



## Configuración

Toda la configuración disponibles se agrega en la raíz principal del [archivo del reporte](ArchivoConfiguracion).

| Clave           | Descripción                              |
| --------------- | ---------------------------------------- |
| `html.template` | Define el archivo HTML que será usado como plantilla para generar el reporte. |

## Generar reporte

El formato [PDF](PDF) (al igual que el [HTML](HTML)) se basan de un archivo HTML, el cuál es llenado con los datos de nuestra consulta.

Tomando como base una [consulta sql](ConsultaSQL) como la siguiente: 

```sql
"sql": [
    {
        "name": "alumnos",
        "script": "SELECT Id, Nombre, Apellido FROM Alumnos"
    }
]
```

Podemos primero identificar que el identificador de la consulta es `alumnos` y que tenemos los campos `Id`, `Nombre` y `Apellido`.

### Plantilla HTML

Una vez que sabemos el nombre de la consulta, como la lista de campos, vamos a crear un archivo llamado `template.html` el cual asignaremos en la propiedad `html.template`(ejemplo en la parte superior).

Este archivo contendrá lo siguiente:

```html
<h1>
    Lista de alumnos
</h1>
<table>
    <thead>
        <tr>
            <th>Id</th>
            <th>Nombre</th>
            <th>Apellido</th>
        </tr>
    </thead>
    <tbody>
        {{#each alumnos}}
        <tr>
            <td>{{Id}}</td>
            <td>{{Nombre}}</td>
            <td>{{Apellido}}</td>
        </tr>
        {{/each}}
    </tbody>
</table>
```

Lo que podrá notar son las palabras encerradas en dobles llaves, estas corresponden al formato [#Mustache](https://github.com/huchim/mustache-sharp) y usa la función `#each` para ir fila por fila dentro de `alumnos` que hemos definido con anterioridad.

## Hojas de estilos

Puede agregar estilos CSS al documento de dos maneras.

* Bloques CSS dentro de la plantilla.
* Archivos CSS usando la etiqueta `link`

**Nota:** En el caso de los archivos externos, estos deben encontrarse en la misma carpeta que el archivo de reporte, y por el momento no se pueden descargar rutas de servidores web (o FTP?).

## Imágenes

Por el momento no está disponible. Ayuden clonando y agregando más código al repositorio.