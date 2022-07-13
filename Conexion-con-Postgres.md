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


### Agregar las siguientes etiquetas debajo de la etiqueta <config> para que Solr recoja los JAR personalizados
`
            <lib dir=”${solr.install.dir:../../../..}/contrib/dataimporthandler/lib” regex=”.*\.jar” />
            <lib dir=”${solr.install.dir:../../../..}/dist/” regex=”solr-dataimporthandler-.*\.jar” />
`

###            Definir el controlador de solicitudes de importación de datos

`
            <!– Un controlador de solicitudes para el controlador de importación de datos –>
            <requestHandler name=”/importación de datos”
            class=”org.apache.solr.handler.dataimport.DataImportHandler”>
            <lst nombre=”predeterminados”>
            <str name=”config”>data-config.xml</str>
            </lst>
            </requestManejador>
`
       ## 2. Crear el archivo data-config.xml en la misma carpeta que solrconfig.xml, este archivo contendrá la cadena de conexión, la consulta para obtener datos y los detalles sobre los campos entrantes.
`
            <configuración de datos>
           <dataSource type=”JdbcDataSource” name=”imdb-title-rating” driver=”org.postgresql.Driver” url=”jdbc:postgresql://127.0.0.1:5432/imdb” user=”postgrestest” password=” prueba” />
           <nombre del documento=”título_calificación”>
           <entity name=”rating” query=”SELECT * FROM title_ratings;”>
           <campo columna=”tconst” nombre=”tconst” />
           <field column=”promedio” name=”promedioClasificación” />
           <columna de campo=”numvotes” name=”numvotes” />
           </entidad>
           </documento>
           </dataConfig>
`

    ## 3. Edite el archivo de esquema administrado o, si no existe, cree el archivo schema.xml. Los campos entrantes definidos en el Paso 2 deben ser reconocibles por Solr. Cada campo entrante debe asignarse al tipo de datos reconocible de Solr, para que pueda analizar los datos.

          Al editar el archivo de esquema administrado, agregue los campos definidos anteriormente:

`
         <nombre de campo=”tconst” tipo=”cadena” indexado=”verdadero” almacenado=”verdadero” />
         <nombre del campo=”Clasificación promedio” tipo=”tinte” indexado=”verdadero” almacenado=”verdadero” />
         <field name=”numVotes” type=”int” indexed=”true” almacenado=”true” />
         <nombre de campo=”id” tipo=”cadena” indexado=”verdadero” almacenado=”verdadero” multivalor=”falso” />
`

  ## 4. Descargue y copie el archivo jar del controlador jdbc para postgres en la carpeta "contrib/dataimporthandler/lib"

    https://jdbc.postgresql.org/download.html
