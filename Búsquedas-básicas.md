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

## Buscar por un simple término

Obtener todos los documentos con el criterio: **foundation**

```
curl "http://localhost:8983/solr/techproducts/select?q=foundation"
```

Restringir los campos en la respuesta, usar el parámetro fl, el cual puede tomar vaolres separados por comas de los nombres de los campos

```
curl "http://localhost:8983/solr/techproducts/select?q=foundation&fl=id"


```

## 