# Apuntes — Lakehouse en Fabric (DP-700 #2)

## 1 · El lakehouse

**Definición oficial.** Un lakehouse de Fabric combina la escalabilidad de un data lake con las capacidades de consulta de un warehouse. Guardas datos estructurados y no estructurados en un solo sitio, los gestionas con Delta Lake y los analizas tanto con Apache Spark como con SQL. Es la definición de la página de Microsoft Learn sobre el lakehouse.

**Explicación.** Un data lake guarda cualquier archivo tal como llega, sin exigir estructura; un warehouse guarda tablas con estructura fija y se consulta con SQL. El lakehouse junta las dos cosas en un mismo elemento: una zona para archivos tal cual y una zona de tablas que se pueden consultar con Spark o con SQL. Todo vive en OneLake, el almacenamiento único del tenant que se vio en el primer episodio.

**Qué se crea con él.** Al crear un lakehouse, Fabric genera automáticamente un SQL analytics endpoint (sección 5). Un dato para quien venga de material antiguo: desde el 5 de septiembre de 2025 ya no se crea automáticamente un modelo semántico predeterminado con el lakehouse; los que existían se separaron de su elemento y pasaron a ser modelos semánticos independientes antes del 30 de noviembre de 2025. Si un curso antiguo dice que con el lakehouse aparece un modelo semántico, hoy ya no es así.

**Cómo se crea.** Desde el área de trabajo: New item → Lakehouse → nombre → Create. Requisitos según Microsoft: un área de trabajo en una capacidad de prueba o de pago, y permisos de Contributor o superiores en esa área. Si no aparece la opción Lakehouse, Microsoft dice que hay que pedir al administrador que asigne una capacidad al área.

**Reglas del nombre del lakehouse.** Empieza por una letra; después solo letras, números y guiones bajos; sin espacios ni símbolos; máximo 123 caracteres.

**Esquemas.** Al crearlo aparece la casilla Lakehouse schemas, marcada por defecto. Los esquemas agrupan las tablas en espacios de nombres lógicos (por ejemplo `ventas.pedidos`) en vez de una lista plana. En el vídeo la dejamos como viene; cómo se ve la tabla dentro del esquema lo lees en pantalla.

## 2 · Files y Tables

**Definición oficial.** Un lakehouse organiza los datos en dos carpetas de primer nivel: **Tables**, para tablas Delta gestionadas, y **Files**, para datos no estructurados o que no están en formato Delta.

**Explicación.** Files es la zona de llegada: un CSV, un JSON, una imagen, tal como los subes. Tables es la zona de tablas: ahí solo hay tablas Delta, con columnas y tipos, que se pueden consultar. Pasar un archivo de Files a Tables es justo lo que hacemos en la práctica.

**Registro automático.** Según Microsoft, cuando colocas un archivo en la carpeta Tables, Fabric lo valida contra los formatos admitidos (hoy solo tablas Delta), extrae los metadatos (nombres de columnas, tipos, compresión, particiones) y registra la tabla para que la puedas consultar enseguida con Spark SQL o T-SQL, sin escribir `CREATE TABLE`.

**Lo que no hay que decir.** Que el SQL analytics endpoint lee los CSV de Files: no los lee (sección 5).

## 3 · Delta y Parquet

**Delta Lake en Fabric.** Microsoft dice que Fabric usa Delta Lake como formato de almacenamiento universal en todas las cargas de trabajo, y que OneLake guarda todos los datos como Delta Parquet por defecto.

**De qué está hecha una tabla Delta.** Según Microsoft, de dos elementos: archivos **Parquet**, un formato por columnas eficiente para análisis, y un **registro de transacciones**, que anota todos los cambios en los datos y permite las garantías ACID. Parquet guarda columna a columna y comprime; el registro de transacciones es lo que convierte un montón de archivos en una tabla con historial.

**V-Order.** Optimización de escritura propia de Fabric que reorganiza los datos para que las consultas vayan más rápido en todos los motores. La carga a tablas desde el lakehouse escribe en Delta con V-Order.

**Quién lee Delta.** Dentro de Fabric, Microsoft nombra el lakehouse, el warehouse, la base de datos KQL, Power BI en modo Direct Lake, los SQL analytics endpoints, las pipelines y los notebooks. Fuera, Databricks, Azure Synapse, AWS y Apache Spark de código abierto.

**No adelantes.** Versiones, viaje en el tiempo y mantenimiento de tablas tienen su propio episodio, el de las tablas Delta. Hoy basta con «archivos Parquet más un registro de cambios».

## 4 · Meter datos en el lakehouse

**Las vías que lista Microsoft.** Shortcuts (referencias a datos en otro sitio, sin copiarlos), notebooks (código Spark), pipelines (actividad de copia desde orígenes externos), definiciones de trabajos de Spark, Dataflows Gen2 (ingesta visual con poco código) y el propio explorador del lakehouse en el navegador. En este episodio usamos la más directa: subir un archivo desde el explorador y cargarlo como tabla. Cada una de las otras tiene su episodio.

**Subir un archivo.** El tutorial oficial lo hace creando una carpeta dentro de Files y, desde el menú de los tres puntos de esa carpeta, **Upload → Upload files**. Si el nombre del archivo tiene caracteres especiales no admitidos, Microsoft dice que hay que renombrarlo antes de cargarlo. El nuestro, `accidentes_trafico_policia_2025.csv`, no tiene.

**Load to tables.** Sobre el archivo, menú de los tres puntos → **Load to tables → New table**. Admite CSV y Parquet, y el resultado es una tabla Delta con V-Order. Para un CSV, el diálogo pide: nombre de la tabla nueva, esquema de destino, si la primera fila son los nombres de columna (si no, las columnas se llaman `_c0`, `_c1`…) y el separador. Si la tabla ya existe, se elige entre Append (añade filas) y Overwrite (sustituye los datos).

**Reglas que pueden fallar en directo.**

- **Nombre de la tabla:** solo caracteres alfanuméricos y guiones bajos, hasta 256 caracteres; sin guiones ni espacios. Microsoft no dice nada de mayúsculas: no digas que están prohibidas. Por eso en la práctica la llamamos `accidentes_2025`.
- **Separador:** no puede estar vacío, ni pasar de 8 caracteres, ni contener paréntesis, corchetes, llaves, comillas o espacios.
- **Nombres de columna:** se admiten letras, guiones bajos y caracteres UTF, hasta 128 caracteres. Microsoft dice que los caracteres no válidos se sustituyen por guiones bajos y que, si no sale un nombre válido, la carga falla. No dice qué pasa exactamente con un espacio o con la «º» de «Nº EXPEDIENTE»: **mira en pantalla cómo quedan los nombres y di los que veas.**
- **Sin esquema a medida:** desde el lakehouse no se pueden fijar nombres ni tipos de columna. Para eso Microsoft remite a un notebook, que es el episodio siguiente.

## 5 · El SQL analytics endpoint

**Definición oficial.** El SQL analytics endpoint da una superficie de consulta T-SQL de solo lectura sobre las tablas Delta del lakehouse. Cada lakehouse tiene uno, creado automáticamente, y funciona sobre el mismo motor que Fabric Data Warehouse.

**Solo lectura, con matices.** No se pueden insertar, actualizar ni borrar datos desde el endpoint; para modificar datos, Microsoft remite a Spark desde el lakehouse. Sí se pueden lanzar consultas SELECT, y crear vistas, funciones y procedimientos almacenados, que se guardan en el endpoint. También se pueden aplicar permisos SQL granulares (por tabla, columna y fila); esas reglas solo valen cuando se entra por el endpoint, no por Spark.

**Solo tablas Delta de Tables.** El endpoint solo ve tablas Delta que están en la carpeta Tables. Lo que hay en Files no aparece, y Microsoft lo dice claro: Parquet, CSV y otros formatos no se pueden consultar por el endpoint; si no ves tu tabla, conviértela a Delta. Es el porqué de la práctica.

**Cómo se abre.** Desde el área de trabajo, con el elemento SQL analytics endpoint, que tiene el mismo nombre que el lakehouse; o desde el explorador del lakehouse, con el desplegable de la parte superior derecha de la cinta. Para escribir una consulta, el botón **New SQL query** de la cinta y luego **Run**.

**Sincronización.** Microsoft dice que los cambios en las tablas Delta se detectan solos y que hay opciones para refrescar los metadatos a mano. No da un tiempo de espera concreto: si la tabla recién creada tarda en aparecer, espera o refresca, y no digas un número de segundos.

**Para quien tiene base.** Las tablas Delta externas creadas con código Spark no aparecen en el endpoint; Microsoft propone un shortcut en Tables. Y un área de trabajo admite hasta 150 elementos entre warehouses y SQL analytics endpoints.

## 6 · Dónde vive el lakehouse: tenant, capacidad, área de trabajo y licencias

En el vídeo esto se cuenta mientras se crea el lakehouse, sin parar la práctica. Aquí está entero para los comentarios.

**Tenant.** Fabric funciona dentro de un tenant de Microsoft Entra, asociado a un dominio principal. Es la organización vista desde Microsoft. Cada tenant de Fabric tiene una sola instancia de OneLake, que no se puede borrar ni duplicar.

**Capacidad.** Definición oficial: una capacidad de Fabric reside en un tenant, es un conjunto de recursos distinto para Fabric, y su tamaño determina la potencia de cálculo disponible. La potencia se mide en unidades de capacidad (CU) y los tamaños se llaman SKU F: F2 tiene 2 CU, F4 tiene 4, F8 tiene 8, y así doblando (F64 tiene 64). Las capacidades F se compran en Azure, que factura por segundo con un mínimo de un minuto y sin compromiso; también hay reserva anual. El precio depende de la región: **no lo digas en el vídeo**, remite a la página oficial. Una capacidad se puede pausar para ahorrar; mientras está en pausa, el contenido puede dejar de estar disponible.

**La prueba.** Microsoft la configura como F4 (4 CU) o F64 (64 CU); con 4 puedes ser elegible para subirla a 64, pero la elegibilidad varía. Dura 60 días y quien la activa es su administrador. En la prueba no funcionan Copilot ni experiencias de IA como el agente de datos. Al terminar, el contenido se queda 7 días en OneLake: si en ese plazo asignas el área a una capacidad de pago, lo recuperas.

**Área de trabajo.** Definición oficial: un sitio para colaborar con compañeros, donde se crean colecciones de elementos como lakehouses, warehouses e informes. Las áreas viven dentro de una capacidad: lo que haces dentro consume de ella. La opción que la conecta con la capacidad se llama tipo de área de trabajo; antes se llamaba «license mode» y Microsoft dice que el cambio es solo de nombre. Mi área de trabajo y las áreas Pro y PPU viven por defecto en una capacidad compartida del tenant. Un área admite como máximo 1.000 elementos, y tiene cuatro roles: Admin, Member, Contributor y Viewer (para crear un lakehouse hace falta Contributor o superior).

**Los elementos, en dos grupos.** Elementos de Power BI (informes, modelos semánticos, paneles, informes paginados…) y elementos de Fabric que no son de Power BI (lakehouses, warehouses, notebooks, pipelines, eventhouses…). El lakehouse está en el segundo grupo, y eso importa para las licencias.

**Licencias por usuario.**

- **Fabric Free:** se asigna sola la primera vez que entras en el portal, si el tenant tiene Fabric activado. Permite crear elementos de Fabric que no son de Power BI, en áreas de una capacidad F o de prueba (la tabla de la misma página marca también las áreas de una capacidad Power BI Premium). Es la licencia con la que se crea el lakehouse del vídeo.
- **Power BI Pro:** permite compartir contenido de Power BI. Toda organización que quiera usar Power BI en Fabric necesita al menos un usuario con Pro o con PPU.
- **Premium por usuario (PPU):** la mayoría de las funciones de Premium sin comprar capacidad. En palabras de Microsoft, PPU no aprovisiona una capacidad de Fabric: con PPU sola no se crea un lakehouse.

**La regla de F64.** En una F64 o mayor, los usuarios con licencia Free y rol de lector pueden ver contenido de Power BI. Lo mismo vale en una capacidad Premium P y en la prueba de Fabric, que para ver contenido se comporta como una F64. En capacidades F más pequeñas, cada usuario que ve contenido de Power BI necesita Pro, PPU o una prueba individual.

**La prueba de Fabric no cambia las reglas de Power BI.** Microsoft dice que se complementa con una prueba individual de Power BI si no tienes PPU. Si en la cuenta de la serie puedes crear informes mientras dura, será por esa prueba individual y no por la licencia Free: compruébalo en tu cuenta antes de decirlo.

## 7 · El dato de la serie: accidentes de tráfico de Madrid

**Qué es.** Accidentes de tráfico en la ciudad de Madrid registrados por la Policía Municipal, publicados por el Ayuntamiento en datos.madrid.es con licencia Creative Commons Atribución 4.0: se puede usar citando la fuente. Hay un archivo por año; usamos el CSV de 2025 (`accidentes_trafico_policia_2025.csv`). Los datos son provisionales hasta seis meses después del año vencido.

**La trampa.** Según la documentación de la estructura (desde 2019), cada registro es una persona implicada en un accidente, y los registros con el mismo número de expediente son el mismo accidente. Por eso contar filas da personas y contar expedientes distintos da accidentes. Es la consulta SQL de la práctica.

**Las columnas.** La documentación de 2019 nombra, entre otras, Nº EXPEDIENTE, FECHA (dd/mm/aaaa), HORA, CALLE, DISTRITO, TIPO ACCIDENTE, TIPO VEHÍCULO, TIPO PERSONA, TRAMO EDAD, SEXO y LESIVIDAD. El archivo de 2025 puede tener otros nombres o columnas añadidas, y la carga a tablas cambia los caracteres no válidos por guiones bajos: **di solo los nombres que veas en pantalla, y no digas un número de columnas que no hayas contado.**

**El separador y la codificación.** Ninguna página oficial los indica. Mira la primera línea del archivo con el Bloc de notas antes de cargarlo. Si en la tabla los acentos salen rotos, es la codificación del archivo: la carga a tablas no deja elegirla, y un notebook sí lo permite (episodio siguiente). No improvises otra causa.

## 8 · Qué tiene que ver con el examen

**Las tres áreas del DP-700**, cada una entre el 30 y el 35 %: implementar y gestionar una solución de análisis; ingerir y transformar datos; supervisar y optimizar una solución de análisis. Se aprueba con 700 puntos o más.

**Lo que toca este episodio.** En la guía aparecen, por ejemplo, «Choose an appropriate data store» (elegir el almacén de datos adecuado: hoy vemos el primero, el lakehouse), «Optimize a lakehouse table» (llega con las tablas Delta) y «Create and manage shortcuts to data» (tiene su episodio). Ninguna línea de la guía dice «Load to tables»: es la herramienta del explorador que usamos para empezar, no una habilidad que se examine con ese nombre.

**Lo que no hay que decir.** Que tal cosa «cae siempre». La guía dice qué se mide, no qué preguntas salen.

## Errores comunes

- **Pensar que el endpoint SQL lee todo el lakehouse.** Solo ve tablas Delta de Tables; los CSV de Files no.
- **Intentar un DELETE o un UPDATE desde el endpoint.** Es de solo lectura para los datos; se modifica con Spark.
- **Decir que al crear un lakehouse se crea un modelo semántico.** Desde el 5/9/2025 ya no.
- **Poner espacios o guiones en el nombre de la tabla.** La carga a tablas solo acepta caracteres alfanuméricos y guiones bajos.
- **Contar filas y llamarlo accidentes.** Cada fila es una persona.
- **Pensar que la licencia Free no sirve.** Con Free se crea el lakehouse en una capacidad F o de prueba.
- **Dar un precio de capacidad.** Cambia por región: página oficial.

## Preguntas probables en los comentarios

- **«¿Lakehouse o warehouse?»** Hoy solo el lakehouse; el warehouse tiene su episodio, y elegir entre los dos también. No adelantes la comparación.
- **«No me aparece la opción Lakehouse.»** Microsoft: el área tiene que estar en una capacidad de prueba o de pago, y hace falta rol Contributor o superior. Si no, el administrador tiene que asignar la capacidad.
- **«Mi tabla no sale en el endpoint SQL.»** ¿Está en Tables y es Delta? Si acaba de crearse, espera o refresca los metadatos; Microsoft no da un tiempo exacto.
- **«Los acentos salen rotos.»** Codificación del archivo; la carga a tablas no la deja elegir. Se arregla con un notebook (episodio siguiente).
- **«¿Por qué no me crea el modelo semántico?»** Porque desde septiembre de 2025 no se crea automáticamente; se crea a mano desde la cinta del lakehouse.
- **«¿Puedo hacer esto con una cuenta de Gmail?»** Remite a la práctica del primer episodio. No improvises.
- **«¿Cuánto cuesta una capacidad?»** Página oficial de precios de Azure.

## Fuentes (consultadas el 21/11/2026)

- [Microsoft Learn — What is a lakehouse in Microsoft Fabric?](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview) (actualizada 02/09/2026)
- [Microsoft Learn — Create a lakehouse](https://learn.microsoft.com/en-us/fabric/data-engineering/create-lakehouse) (actualizada 22/07/2026)
- [Microsoft Learn — Load to Delta Lake tables](https://learn.microsoft.com/en-us/fabric/data-engineering/load-to-tables) (actualizada 04/08/2026)
- [Microsoft Learn — Load a CSV into a lakehouse as a Delta table](https://learn.microsoft.com/en-us/fabric/data-engineering/get-started-csv-upload) (actualizada 04/08/2026)
- [Microsoft Learn — SQL analytics endpoint of a lakehouse](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-sql-analytics-endpoint) (actualizada 07/10/2026)
- [Microsoft Learn — SQL query editor](https://learn.microsoft.com/en-us/fabric/data-warehouse/sql-query-editor) (actualizada 09/09/2026)
- [Microsoft Learn — Delta Lake in Fabric](https://learn.microsoft.com/en-us/fabric/fundamentals/delta-lake-overview) (actualizada 05/06/2026)
- [Microsoft Learn — Microsoft Fabric licenses](https://learn.microsoft.com/en-us/fabric/enterprise/licenses)
- [Microsoft Learn — Fabric trial capacity](https://learn.microsoft.com/en-us/fabric/fundamentals/fabric-trial)
- [Microsoft Learn — Workspaces](https://learn.microsoft.com/en-us/fabric/fundamentals/workspaces)
- [Microsoft Learn — OneLake overview](https://learn.microsoft.com/en-us/fabric/onelake/onelake-overview)
- [Microsoft Learn — Pause and resume your capacity](https://learn.microsoft.com/en-us/fabric/enterprise/pause-resume)
- [Microsoft Learn — Guía de estudio del DP-700](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-700) (actualizada 05/11/2026)
- [Microsoft Learn — Curso DP-700T00](https://learn.microsoft.com/en-us/training/courses/dp-700t00) y [ruta Implement a Lakehouse with Microsoft Fabric](https://learn.microsoft.com/en-us/training/paths/implement-lakehouse-microsoft-fabric/) (orden de la serie)
- [Apache Spark — CSV Files](https://spark.apache.org/docs/latest/sql-data-sources-csv.html) (opción `encoding`, para el episodio de notebooks)
- [datos.gob.es — Accidentes de tráfico de la ciudad de Madrid](https://datos.gob.es/es/catalogo/l01280796-accidentes-de-trafico-de-la-ciudad-de-madrid) (licencia CC BY 4.0, CSV de 2025)
- [Ayuntamiento de Madrid — Estructura del conjunto de datos desde 2019](https://datos.madrid.es/FWProjects/egob/Catalogo/Seguridad/Ficheros/Estructura_DS_Accidentes_trafico_desde_2019.pdf)
- [Azure — Precios de Microsoft Fabric](https://azure.microsoft.com/pricing/details/microsoft-fabric/) (para la descripción)
