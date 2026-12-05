# Apuntes — PySpark nivel 1

## 1 · Spark y PySpark

**Definición.** Apache Spark es un motor para procesar grandes volúmenes de datos repartiendo el trabajo entre varios procesadores o varias máquinas. PySpark es su interfaz de Python: escribes Python y Spark ejecuta.

**Requisitos de la versión actual.** Según la documentación oficial, Spark 4.3 funciona con Java 17, 21 o 25 (la 25, a partir de la 25.0.3), y con Python 3.11 o posterior. En Colab no tienes que preocuparte; en local, sí (el notebook lo dice en la tabla de entorno).

**Por qué no pandas.** La documentación de pandas dice que pandas ofrece estructuras de datos para análisis en memoria, y que eso hace que analizar datos más grandes que la memoria sea complicado; incluso datos que ocupan una parte grande de la memoria se vuelven difíciles de manejar, porque algunas operaciones hacen copias intermedias. **No digas un número de filas** a partir del cual pandas «se rompe»: depende de la memoria y de las columnas.

## 2 · Driver, executors, tareas y particiones

Definiciones del glosario oficial de Spark (página de panorámica del clúster):

- **Aplicación:** el programa del usuario construido sobre Spark. Está formado por un *driver* y unos *executors* en el clúster.
- **Driver:** el proceso que ejecuta la función principal de la aplicación y crea el SparkContext.
- **Executor:** un proceso lanzado para una aplicación en un nodo de trabajo, que ejecuta tareas y guarda datos en memoria o en disco entre ellas. Cada aplicación tiene sus propios executors.
- **Tarea (task):** una unidad de trabajo que se envía a un executor.
- **Job:** un cálculo en paralelo formado por varias tareas, que se lanza en respuesta a una *action* de Spark. Lo verás en los registros del driver.
- **Stage:** cada job se divide en grupos de tareas más pequeños, que dependen unos de otros.
- **Gestor del clúster:** un servicio externo que consigue recursos en el clúster (el gestor propio de Spark, YARN o Kubernetes).

**Cómo se coordinan.** El SparkContext se conecta a un gestor del clúster, que reparte recursos; Spark consigue executors en los nodos; les envía el código de la aplicación; y, al final, les envía las tareas.

**Particiones.** Una partición es un trozo del conjunto de datos. Spark ejecuta una tarea por cada partición. La guía oficial dice que normalmente conviene tener entre 2 y 4 particiones por cada CPU del clúster, y que Spark intenta fijar el número automáticamente. (La guía usa también la palabra *slices* como sinónimo, por compatibilidad.) Esto no se dice en el vídeo: llega cuando veamos el shuffle.

**El modo local.** Al crear la sesión en Colab sin indicar dónde se ejecuta, `spark.sparkContext.master` devuelve `local[*]`. La documentación oficial define `local[*]` como ejecutar Spark en local con tantos hilos de trabajo como núcleos lógicos tenga la máquina. Es lo que se ve en pantalla en el vídeo; si en tu caso sale otra cosa, di lo que salga.

**La cocina.** Es una comparación tuya para explicar el reparto del trabajo. Lo que es literal: el driver coordina, los executors ejecutan tareas, hay una tarea por partición. Lo que no hay que llevar más lejos: los executors no «eligen» qué hacer.

## 3 · La SparkSession

**Definición oficial (docstring de PySpark).** Es el punto de entrada para programar Spark con la API de Dataset y DataFrame. Con una SparkSession se pueden crear DataFrames, registrarlos como tablas, ejecutar SQL sobre ellas, guardar tablas en caché y leer archivos Parquet.

**getOrCreate().** Devuelve una SparkSession que ya existe o, si no hay ninguna, crea una nueva con las opciones del builder. Primero comprueba si hay una sesión global por defecto válida y, si la hay, la devuelve. Por eso ejecutar la celda varias veces no crea varias sesiones, y por eso no rompe nada en entornos donde `spark` ya existe (Databricks, Fabric).

**appName.** Le pone nombre a la aplicación. Sirve para reconocerla; no cambia los resultados. Si la sesión ya existe (Databricks, Fabric o la celda ejecutada dos veces), `getOrCreate` devuelve esa y el nombre no cambia.

## 4 · Leer datos

**Parquet.** La documentación de Spark lo describe como un formato por columnas soportado por muchos otros sistemas. Spark lee y escribe Parquet conservando automáticamente el esquema de los datos originales. Un detalle para quien tiene base: al leer Parquet, Spark convierte todas las columnas en *nullable* por compatibilidad. Por eso `nullable = true` en todas las columnas no significa que haya nulls.

**CSV.** Las dos opciones del notebook, según la documentación oficial: `header` (por defecto `false`) usa la primera línea como nombres de columnas; `inferSchema` (por defecto `false`) deduce el esquema a partir de los datos, y para eso necesita una pasada extra sobre el archivo. En archivos grandes, esa pasada se nota: es uno de los motivos para definir el esquema a mano, que es el tema del próximo episodio.

## 5 · Mirar un DataFrame

Comportamiento según los docstrings de PySpark:

- **`show(n=20, truncate=True, vertical=False)`**: imprime las primeras n filas. Con `truncate=True` corta los textos de más de 20 caracteres; con un número mayor que 1, corta a esa longitud y alinea a la derecha; con `False`, no corta. Con `vertical=True`, imprime una línea por valor (útil con muchas columnas).
- **`printSchema()`**: imprime el esquema en forma de árbol. Desde Spark 3.5 acepta un nivel para esquemas anidados.
- **`count()`**: devuelve el número de filas.
- **`describe(*cols)`**: estadísticas básicas para columnas numéricas y de texto: count (valores no nulos), mean, stddev, min y max. Sin columnas, calcula para todas las numéricas y de texto. La documentación avisa de que está pensada para análisis exploratorio, sin garantía de que el formato del resultado se mantenga entre versiones; para más estadísticas está `summary`.
- **`distinct()`**: devuelve un DataFrame nuevo con las filas distintas.
- **`limit(n)`**: devuelve un DataFrame con como mucho n filas (todas, si hay menos).

**`columns` y `dtypes`** son atributos que devuelven listas de Python, no acciones de Spark.

## 6 · Lazy evaluation

**Definición oficial (guía de programación de Spark).** Todas las transformaciones de Spark son perezosas: no calculan su resultado enseguida, sino que recuerdan las transformaciones aplicadas a un conjunto de datos base. Solo se calculan cuando una acción necesita devolver un resultado al driver. Según la guía, este diseño permite que Spark funcione de forma más eficiente.

**En el notebook.** En el guion las llamas transformaciones y acciones; el notebook usa los nombres en inglés, transformations y actions, que son los de la documentación. `select`, `distinct` y `limit` son transformaciones: devuelven un DataFrame nuevo al instante. `show` y `count` son acciones. Un *job* (sección 2) se lanza en respuesta a una acción, y por eso el tiempo se va ahí.

**Lo que no hay que decir.** Que las transformaciones «no hacen nada»: construyen el plan. Y que `printSchema` lee todos los datos: en el vídeo se ve que es inmediato, porque el esquema de Parquet ya está en el archivo.

## 7 · El dataset: NYC Yellow Taxi, enero de 2024

**Quién lo publica.** La NYC Taxi & Limousine Commission (TLC), en su página de registros de viajes. El archivo de viajes está en Parquet; la tabla de zonas, en CSV.

**Columnas que salen en el vídeo**, según el diccionario oficial (versión del 18/03/2025):

- `tpep_pickup_datetime` / `tpep_dropoff_datetime`: fecha y hora en que se activó y se apagó el taxímetro.
- `passenger_count`: número de pasajeros en el vehículo.
- `trip_distance`: distancia recorrida en **millas**, según el taxímetro.
- `PULocationID` / `DOLocationID`: zona TLC donde se activó / se apagó el taxímetro.
- `payment_type`: 0 = Flex Fare, 1 = tarjeta, 2 = efectivo, 3 = sin cargo, 4 = disputa, 5 = desconocido, 6 = viaje anulado.
- `fare_amount`: tarifa por tiempo y distancia calculada por el taxímetro.
- `tip_amount`: propina; se rellena automáticamente solo con las propinas con tarjeta, **las de efectivo no están**.
- `total_amount`: total cobrado al pasajero, sin las propinas en efectivo.
- `congestion_surcharge`, `airport_fee` (el diccionario la escribe en minúscula; en el archivo de 2024 puede aparecer como `Airport_fee`: di la que veas en el `printSchema`), `extra`, `mta_tax`, `tolls_amount`, `improvement_surcharge`: suplementos, tasas y peajes.

**Los datos sucios.** En el vídeo los lees del `describe` y no los explicas: «los apuntamos y los limpiamos más adelante». No inventes la causa de una tarifa negativa ni de una distancia enorme: el diccionario no la da.

**El número de filas.** Lo lees del `count()`. El título del vídeo dice «3 millones de filas»: si el número es un poco menor, el guion dice «casi tres millones».

## Errores comunes

- **Llamar «acción» a todo lo que tarda.** Lo que tarda es la acción y el trabajo que dispara.
- **Pensar que `limit` devuelve filas a Python.** Devuelve un DataFrame; hace falta una acción (`show`, `count`) para ver algo.
- **Confundir `distinct()` sobre todo el DataFrame con valores únicos de una columna.** Para una columna: `select("col").distinct()`.
- **Dar la distancia en kilómetros.** Está en millas.
- **Decir que el total incluye todas las propinas.** No incluye las de efectivo.

## Preguntas probables en los comentarios

- **«¿Por qué Colab y no Databricks o Fabric?»** Porque es gratis, no pide instalar nada y el código es el mismo. Fabric tiene su propia serie en el canal.
- **«Me sale un error de Java en local.»** Spark 4.3 necesita Java 17, 21 o 25 (la 25, desde la 25.0.3). Comprueba con `java -version`.
- **«¿Cuántas particiones tiene mi DataFrame?»** Se ve con `df.rdd.getNumPartitions()` (no funciona en Databricks serverless), pero eso llega más adelante: dilo así, sin explicar el número que salga.
- **«¿Por qué payment_type tiene un 0?»** Según el diccionario oficial, 0 es «Flex Fare trip».
- **«¿Y si quiero otro mes?»** Cambia `TRIP_FILE` en la celda de preparación (la URL se construye con ese nombre): la TLC publica un archivo por mes. Comprueba el nombre exacto en su página.

## Fuentes (consultadas el 21/11/2026)

- [Apache Spark — Overview](https://spark.apache.org/docs/latest/) (versión 4.3.0; Java y Python soportados)
- [Apache Spark — Cluster Mode Overview](https://spark.apache.org/docs/latest/cluster-overview.html) (glosario)
- [Apache Spark — RDD Programming Guide](https://spark.apache.org/docs/latest/rdd-programming-guide.html) (lazy evaluation, particiones)
- [Apache Spark — Submitting Applications](https://spark.apache.org/docs/latest/submitting-applications.html) (`local[*]`)
- [Apache Spark — Parquet Files](https://spark.apache.org/docs/latest/sql-data-sources-parquet.html)
- [Apache Spark — CSV Files](https://spark.apache.org/docs/latest/sql-data-sources-csv.html) (opciones `header` e `inferSchema`)
- [PySpark API — pyspark.sql](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/index.html) (SparkSession, `getOrCreate`, `show`, `printSchema`, `count`, `describe`, `distinct`, `limit`; docstrings de pyspark 4.3.0)
- [pandas — Scaling to large datasets](https://pandas.pydata.org/docs/user_guide/scale.html)
- [NYC TLC — Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)
- [NYC TLC — Data Dictionary, Yellow Taxi Trip Records](https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_yellow.pdf) (18/03/2025)
