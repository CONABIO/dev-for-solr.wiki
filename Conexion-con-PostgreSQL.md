# Introducción

Importar datos de PostgreSQL a Solr es bastante sencillo y podemos usar el controlador de importación de datos para que lo haga por nosotros.

PostgreSQL es compatible con JDBC, por lo que configurar el controlador de importación de datos solo requiere lo siguiente:

1. Defina un nuevo controlador de solicitudes en el archivo solrconfig.xml.
2. Definir fuente de datos
3. Definir esquema
4. Coloque los controladores JDBC en Solr.


## Configurar el controlador de importación de datos para PostgreSQL

Estos son los pasos para configurar el controlador de importación de datos para PostgreSQL:

Actualizar solrconfig.xml para crear el controlador de solicitudes de "importación de datos" y permita que Solr lea archivos JAR personalizados publicados en la carpeta contrib/dataimporthandler/lib.

`$ cd /opt/solr/solr-8.11.2/server/solr/sipecam/conf` donde sipecam es el nombre del core en este caso.

### Agregar las siguientes etiquetas debajo de la etiqueta <config> para que Solr recoja los JAR personalizados


```
 <!--
     <lib path="../a-jar-that-does-not-exist.jar" />
  -->

##############################################################################################################################
#
#  Definir el controlador de solicitudes de importación de datos, el nombre data-config.xml es determinado por nosotros
#
##############################################################################################################################

            <lib dir=”${solr.install.dir:../../../..}/contrib/dataimporthandler/lib” regex=”.*\.jar” />
            <lib dir=”${solr.install.dir:../../../..}/dist/” regex=”solr-dataimporthandler-.*\.jar” />

            <requestHandler name="/dataimport"
            class="org.apache.solr.handler.dataimport.DataImportHandler">
            <lst name="defaults">
            <str name="config">data-config.xml</str>
            </lst>
            </requestHandler>
```

## 2. Crear el archivo data-config.xml

 En la misma carpeta que solrconfig.xml, este archivo contendrá la cadena de conexión, la consulta para obtener datos y los detalles sobre los campos entrantes.


```
<dataConfig>
  <dataSource type="JdbcDataSource" name="imdb-title-rating" driver="org.postgresql.Driver" url="jdbc:postgresql://localhost:5432/snmb_development" user="alfresco" password="alfresco" />
  
 <document name="conglomerado_muestra">
  <entity name="conglomerado" query="SELECT * FROM conglomerado_muestra;">
  <field column="nombre" name="nombre" />
  <field column="fecha_visita" name="fecha_visita" />
  <field column="tipo" name="tipo" />
  <field column="estado" name="estado" />
  <field column="municipio" name="municipio" />
  <field column="institucion" name="institucion" />
  <field column="monitoreo_tipo" name="monitoreo_tipo" />
  </entity>
 </document>
</dataConfig> 

```

## 3. Editar el archivo de esquema administrado

Si no existe, crear el archivo schema.xml. Los campos entrantes definidos en el Paso 2 deben ser reconocibles por Solr. 

Cada campo entrante debe asignarse al tipo de datos reconocible de Solr, para que pueda analizar los datos.

Al editar el archivo de esquema administrado, agregar los campos definidos anteriormente:

```
    <field name="nombre" type="string" indexed="true" stored="true" />
    <field name="fecha_visita" type="date" indexed="true" stored="true" />
    <field name="tipo" type="string" indexed="true" stored="true" />
    <field name="estado" type="string" indexed="true" stored="true" />
    <field name="municipio" type="string" indexed="true" stored="true" />
    <field name="institucion" type="string" indexed="true" stored="true" />
    <field name="monitoreo_tipo" type="string" indexed="true" stored="true" />
```



## 4. Descargar y copiar el archivo jar del controlador jdbc para postgres en la carpeta "contrib/dataimporthandler/lib"

    https://jdbc.postgresql.org/download.html

## 5. El último paso es importar la data

Por ejemplo, usando la interfaz web, seleccionando el core/dataimport/dataimport:

 ``` http://44.234.42.238:8989/solr/#/omar_testing/dataimport/dataimport  ```
 
<img width="1274" alt="Screen Shot 2022-07-13 at 17 40 32" src="https://user-images.githubusercontent.com/4795507/178849152-4c335e12-27b9-448d-a160-5127b0264a47.png">

