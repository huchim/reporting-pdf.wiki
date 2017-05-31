# [Reporting](https://huchim.com/)



[nuget]: https://www.nuget.org/packages/Jaguar.Reporting.Pdf

Esta herramienta esta diseñada para ayudar a generar reportes, intentando en lo posible que tanto los datos y la presentación del reporte se puedan ajustar dinámicamente sin necesidad de volver a compilar la aplicación, además de minimizar las depedencias con otros componentes.

**Nota:** Aún se encuentra en versión alpha, algunos cambios pueden ocurrir.

Puede crear documentos en PDF en base a plantillas HTML. Dichas plantillas son documentos HTML que se llenan con el resultado de una consulta SQL.



## Instalar

```bash	
PM > Install-Package Jaguar.Reporting.Pdf -Pre
```



## ¿Cómo usar?

* [Crear un archivo de reporte](ArchivoConfiguracion).
* [Generar una consulta a la base de datos.](ConsultaSQL)
* Crear una plantilla.
  * [HTML](Plantillas/HTML)
  * [Excel](Excel)
  * [PDF](PDF)
* [Ejecutar reporte](Ejecutar)



## ¿Qué no hace? (por el momento)

Por el momento no...

* No descarga hojas de estilo de servidores remotos.
* No descarga ni ejecuta Javascript.
* No incluye imagenes.

Se irán agregando pronto...

## Conclusión

Existen otros formatos de reporte disponible como [HTML](https://github.com/huchim/reporting-html), [Excel](https://github.com/huchim/reporting-excel), [Csv](https://github.com/huchim/reporting-csv), Json o cualquier otro formato que implemente [IGeneratorEngine](https://github.com/huchim/reporting/blob/master/src/IGeneratorEngine.cs).

Cualquier ayuda es bienvenida. :haha: