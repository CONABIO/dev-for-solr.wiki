Ya sabemos como instalar solr, pero vamos a hacer una guia practica que nos permita realizar algunas consultas de manera rapida:

# Instalar y Configurar Solr en modo cloud con 2 nodos y cargar una colección de ejemplo

[Descarga de binarios](https://www.apache.org/dyn/closer.lua/solr/solr/9.0.0/solr-9.0.0.tgz?action=download)

Instalación y Configuración:

1 `tar zxf solr-8.11.2.tgz`

2 ` cd solr-8.11.2`

3 `bin/solr -e cloud`

Aceptar los puertos por default que sugiere hasta recibir este mensaje:

```
INFO  - 2017-07-27 12:28:02.835; org.apache.solr.client.solrj.impl.ZkClientClusterStateProvider; 
Cluster at localhost:9983 ready
```

Una vez que el setup este completo, vamos a recibir este mensaje:

```
Now let's create a new collection for indexing documents in your 2-node cluster.
Please provide a name for your new collection: [gettingstarted]
```

Aquí vamos a indicar que la colección use este nombre:
4 `techproducts`

En las siguientes dos preguntas vamos con el default:

`How many shards would you like to split techproducts into? [2]`

5 enter

`How many replicas per shard would you like to create? [2]`

6 enter

Ahora vamos a recibír esta pregunta:

```
Please choose a configuration for the techproducts collection, available options are:
_default or sample_techproducts_configs [_default]
```
Nuestra respuesta es: 

7 `sample_techproducts_configs`

Al terminar recibiremos el mensaje final:

```
......

Enabling auto soft-commits with maxTime 3 secs using the Config API

POSTing request to Config API: http://localhost:8983/solr/techproducts/config
{"set-property":{"updateHandler.autoSoftCommit.maxTime":"3000"}}
Successfully set-property updateHandler.autoSoftCommit.maxTime to 3000

SolrCloud example running, please visit: http://localhost:8983/solr
```
**Perfecto!** ya tenemos solr corriendo y listo para recibir datos.


***

### Indexación de la data Techproducts


Solr incluye la herramienta `bin/post` para facilitar la indexación de varios tipos de documentos. Usaremos esta herramienta para los ejemplos de indexación a continuación.

Linux/Mac

8
```
solr-8.11.0:$ bin/post -c techproducts example/exampledocs/*
```

Windows
8
```
C:\solr-8.11.0> java -jar -Dc=techproducts -Dauto example\exampledocs\post.jar example\exampledocs\*
```

Recibiremos una salida como esta:

```
...
POSTing file monitor2.xml (application/xml) to [base]
POSTing file more_books.jsonl (application/json) to [base]/json/docs
POSTing file mp500.xml (application/xml) to [base]
POSTing file post.jar (application/octet-stream) to [base]/extract
POSTing file sample.html (text/html) to [base]/extract
POSTing file sd500.xml (application/xml) to [base]
POSTing file solr-word.pdf (application/pdf) to [base]/extract
POSTing file solr.xml (application/xml) to [base]
POSTing file test_utf8.sh (application/octet-stream) to [base]/extract
POSTing file utf8-example.xml (application/xml) to [base]
POSTing file vidcard.xml (application/xml) to [base]
21 files indexed.
COMMITting Solr index changes to http://localhost:8983/solr/techproducts/update...
Time spent: 0:00:00.822

```
### Ahora estamos listos para aprender a hacer búsquedas

# Búsquedas básicas

Solr se puede consultar a través de clientes REST, curl, wget, Chrome POSTMAN, etc., así como a través de clientes nativos disponibles para muchos lenguajes de programación.

La interfaz de usuario de Solr Admin incluye una interfaz de creación de consultas a través de la pestaña Consulta para la colección de productos tecnológicos (en http://localhost:8983/solr/#/techproducts/query). Si hace clic en el botón Ejecutar consulta sin cambiar nada en el formulario, obtendrá 10 documentos en formato JSON:

![](https://solr.apache.org/guide/8_11/images/solr-tutorial/tutorial-query-screen.png)

La URL enviada por la interfaz de usuario de administración a Solr se muestra en gris claro cerca de la parte superior derecha de la captura de pantalla anterior. Si hace clic en él, su navegador le mostrará la respuesta sin procesar.

Para usar curl, proporcione la misma URL que se muestra en su navegador entre comillas en la línea de comando:

```
curl "http://localhost:8983/solr/techproducts/select?indent=on&q=*:*"
```

Lo que sucede aquí es que estamos usando el parámetro de consulta de Solr (q) con una sintaxis especial que solicita todos los documentos en el índice (*:*). Sin embargo, no se nos devuelven todos los documentos debido a que el valor predeterminado para un parámetro llamado filas, que puede ver en el formulario, es 10. Puede cambiar el parámetro en la interfaz de usuario o en los valores predeterminados si lo desea.

Solr tiene opciones de búsqueda muy poderosas, y este tutorial no podrá cubrirlas todas. Pero podemos cubrir algunos de los tipos de consultas más comunes.