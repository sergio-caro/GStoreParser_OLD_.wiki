=============================================
###  INSTRUCCIONES PARA EJECUCION
=============================================

1. De la web de Google, guardar la página con la lista de resultados ([play.google.com/store](https://play.google.com/store/search?q=terminos_de_busqueda&c=apps)). “**Guardar como…**” (para que las urls del fichero estén bien, y no sean parciales, elegir la opción “**Página web, completa**”).

2. Abrir el fichero “_GStoreParser.jar_”

3. Pulsar el botón “**Generar Links**”: Seleccionar el html descargado en el Paso 1.

4. En el log de la aplicación se muestra el resultado de la operación. Este proceso habrá generado 3 ficheros:
	- _summary.txt_ (breve resumen con el nº de apps, las que no tienen rating y las apps de pago)
	- _csv_details.txt_. Fichero CSV (separador por punto y coma) para importar en Excel con 5 columnas: identificador (para relacionar con los resultados del análisis individual), nombre, rating, precio y url.
	- **_app_list.html_**. Este será el fichero a utilizar en el siguiente paso.

5. Seleccionar el fichero generado en el paso anterior con el botón “**Browse File**” (NOTA: si se han generado los enlaces, es decir, se ha realizado el paso 3, la aplicación automáticamente la habrá seleccionado, por lo que no hay que buscarlo)

6. Pulsar el botón “**Inicializar Componentes**”. Verificará el fichero y lo carga en memoria y se prepara para lanzar las consultas.

7. Pulsar “**Start**”: Se inicializarán las peticiones. En el log se puede ver el proceso de peticiones. Las peticiones continuarán hasta que no haya más apps que analizar o se haya pulsado el botón “Detener Ejecución”.
	- —> Si una app diera problemas (no exista, no se pueda conectar o cualquier otro problema), se reintenta la petición en 4 ocasiones, y si continúa sin recabar datos, se pasa a la siguiente app. Para analizarla posteriormente se tendrá que volver a ejecutar el programa (ver paso 10).
	- —> Por no hacer peticiones muy seguidas, se hace un sleep de un par de segundos entre peticiones.

8. Se puede usar el botón “**Start/Stop**” para pausar temporalmente la ejecución.

9. **NO CERRAR LA APPLICACIÓN DESDE LA X**, porque no está implementado la serialización de los resultados. Utilizar, en su caso el botón “**Detener Ejecución**”. En el log se mostrará cuando ha finalizado la serialización y ya se podrá cerrar.

10. **Resultados**: Se habrán generado 2 ficheros
	- _partial_[fecha]_app_list.html_ Fichero de enlaces con las apps restantes por analizar (ver paso 11)
	- _details_folder/partial_[date]_apps_details.txt_. Fichero CSV con los resultados individuales de las aplicaciones (la primera fila del fichero tiene el nombre de las columnas)

11. Los ficheros parciales son por si se detiene la ejecución y se desea ejecutar el programa en otro momento, el html es para seleccionado en el (iniciar directamente en el paso 5) y el txt es para juntar los resultados posteriormente.
