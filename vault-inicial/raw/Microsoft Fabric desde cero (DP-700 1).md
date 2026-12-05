# Apuntes — Microsoft Fabric desde cero (DP-700 #1)

## 1 · Qué es Microsoft Fabric

**Definición.** Fabric es una plataforma de análisis de datos de Microsoft que se ofrece como **SaaS** (*software as a service*). Junta en un solo entorno componentes que antes iban por separado: Power BI, Azure Synapse Analytics, Azure Data Factory y otros.

**De dónde viene.** Microsoft ya tenía casi todas las piezas. El cambio es que ahora comparten portal, almacenamiento y gobierno, en vez de vivir cada una en su servicio con su configuración.

**Qué significa SaaS aquí.** Tú no instalas nada ni gestionas la infraestructura: entras desde el navegador (app.fabric.microsoft.com) y Microsoft se ocupa de las máquinas, del almacenamiento y de las actualizaciones. Los motores de cálculo de Fabric vienen ya configurados.

Para situarlo: en la nube se habla de tres modelos, y lo que cambia de uno a otro es cuánto te toca gestionar a ti.

En **IaaS**, infraestructura como servicio, el proveedor te alquila las máquinas y todo lo demás es cosa tuya. Es una máquina virtual en Azure: el sistema operativo, el software y su mantenimiento los pones tú.

En **PaaS**, plataforma como servicio, el proveedor pone también la plataforma, y tú solo te ocupas de tu código y de tus datos. El ejemplo típico es un servicio de base de datos gestionado: tú creas las tablas, pero no tocas el servidor.

En **SaaS**, software como servicio, te dan la aplicación terminada y solo te preocupas de lo que haces dentro, como pasa con Microsoft 365. Fabric está en este grupo.

**Cómo se paga, en una línea** (se ve en el próximo episodio, al crear el lakehouse): no se compra servidor por servidor. Se paga una **capacidad**, que es un conjunto de recursos de cálculo medido en **unidades de capacidad (CU)**. Las capacidades de pago se llaman F y un número: F2, F4… F64…

**Power BI está dentro de Fabric.** Es una de sus cargas de trabajo. Quien ya usa Power BI entra a Fabric con la misma cuenta.

## 2 · OneLake

**Definición oficial, resumida.** OneLake es un único lago de datos lógico para toda la organización. Viene automáticamente con cada tenant de Fabric y es el sitio donde se guardan todos los datos de análisis. Microsoft lo llama **«el OneDrive de los datos»**.

**La analogía, tal como la usa Microsoft.** Igual que Office guarda los documentos de Word, Excel y PowerPoint en OneDrive, Fabric guarda los lakehouses, los warehouses y el resto de elementos en OneLake. Y igual que todas las aplicaciones de Microsoft 365 están conectadas a OneDrive, todas las cargas de trabajo de Fabric están conectadas a OneLake.

**Las dos ideas que hay que llevarse:**

1. **Un lago para toda la organización.** Hay exactamente un OneLake por tenant. No se pueden crear varios ni se puede borrar, y no hay que aprovisionar nada.
2. **Una sola copia de los datos.** Varios motores de análisis trabajan sobre la misma copia, sin mover ni duplicar los datos. El SQL del warehouse y el Spark de un notebook pueden leer la misma tabla.

**Qué es un tenant.** Es el espacio de tu organización dentro de la nube de Microsoft: sus usuarios, su configuración, sus políticas. El administrador del tenant marca las reglas, y todo lo que entra en OneLake queda gobernado por ellas desde el primer momento.

**Para quien tiene base técnica:**

- OneLake está construido sobre **Azure Data Lake Storage (ADLS) Gen2** y admite sus mismas API, así que se puede tratar como una gran cuenta de almacenamiento de ADLS para toda la organización. Cada área de trabajo aparece como un contenedor.
- El formato nativo de las tablas en todas las cargas de trabajo es **Delta sobre ficheros Parquet**, un formato abierto (se ve en el próximo episodio y en el de las tablas Delta).
- Los **shortcuts** son referencias a datos que están en otro sitio, parecidas a los accesos directos de Windows: permiten usar esos datos sin copiarlos (tienen su episodio más adelante).

## 3 · Las cargas de trabajo (workloads)

Microsoft organiza Fabric en cargas de trabajo, cada una pensada para un rol y una tarea. La lista oficial actual:

| Carga de trabajo | Para qué sirve | Quién la usa | ¿DP-700? |
|---|---|---|---|
| **Data Factory** | Traer datos desde otras fuentes y orquestar cargas (pipelines, dataflows) | Ingeniería de datos | Sí |
| **Data Engineering** | Lakehouses y notebooks con Spark para transformar datos | Ingeniería de datos | Sí |
| **Data Warehouse** | Almacén de datos que se consulta con SQL (T-SQL) | Ingeniería y análisis | Sí |
| **Real-Time Intelligence** | Datos que llegan en continuo (eventos, sensores); se consultan con KQL | Ingeniería de datos | Sí |
| **Data Science** | Entrenar y usar modelos de machine learning | Ciencia de datos | No |
| **Databases** | Bases de datos operacionales dentro de Fabric | Administración de bases de datos | No |
| **Industry solutions** | Soluciones preparadas para sectores concretos | Según el sector | No |
| **Power BI** | Modelos semánticos e informes | Análisis de negocio | No: es el PL-300 |

**El nombre en la interfaz.** En el portal en español puede salir traducido o no, y Microsoft cambia los nombres de vez en cuando. En el vídeo los lees de tu pantalla.

**Lo que tienes que poder decir:** el DP-700 es el examen de quien construye lo que hay debajo de un informe: traer los datos, transformarlos, guardarlos y tenerlos vigilados. Por eso entran las cuatro primeras.

### Qué hay dentro de las cuatro del DP-700

**Data Factory** es la siguiente generación de Azure Data Factory. Tiene tres piezas. El **copy job** mueve datos de un origen a un destino, con copia completa o incremental, sin necesidad de crear un pipeline; Microsoft lo recomienda como punto de partida para la ingesta. El **dataflow Gen2** transforma datos con Power Query antes de cargarlos en un lakehouse o un warehouse. El **pipeline** orquesta: encadena actividades (copy job, dataflow, notebook y otras) en serie o en paralelo, las programa y las monitoriza en un solo sitio.

**Data Engineering** gira alrededor del **lakehouse**, que guarda ficheros y tablas Delta en OneLake. Cada lakehouse trae automáticamente un **SQL analytics endpoint**: acceso de **solo lectura** a sus tablas con T-SQL, sin tocar los ficheros. Para transformar y analizar están los **notebooks**, con PySpark o Spark SQL.

**Data Warehouse** es un almacén relacional que funciona con T-SQL completo: a diferencia del endpoint del lakehouse, aquí también se crean tablas y se cargan y modifican datos con SQL.

**Real-Time Intelligence** trabaja con datos en movimiento. El **eventstream** captura, transforma y envía eventos en tiempo real a su destino. El **eventhouse** es un contenedor de una o varias **bases de datos KQL**; al crearlo, Fabric crea una base de datos KQL por defecto con el mismo nombre. **KQL** (Kusto Query Language) está optimizado para grandes volúmenes de datos con componente temporal.

### El viaje de un dato, el ejemplo del vídeo

Una tienda online tiene sus ventas en la base de datos de su web. Un copy job o un pipeline las copia en bruto a un lakehouse. Un notebook con PySpark las limpia y guarda el resultado como tabla Delta en el mismo lakehouse. El SQL analytics endpoint permite consultarla con SQL sin moverla. Power BI la lee en modo Direct Lake para el informe. En todo el recorrido hay una sola copia en OneLake; cambia la herramienta, no el dato. Es la arquitectura del tutorial oficial de lakehouse de extremo a extremo de Microsoft, simplificada.

**Lo que tienes que poder contestar:** qué elemento usar para copiar (copy job o pipeline), para transformar sin código (dataflow Gen2), para transformar con código (notebook), para orquestar (pipeline), para consultar un lakehouse con SQL (SQL analytics endpoint) y para datos en tiempo real (eventstream y eventhouse).

## 4 · Cómo se entra en Fabric

### El tipo de cuenta

Fabric (como Power BI) **exige una cuenta de trabajo o de centro educativo**. Las direcciones de servicios de correo personales (outlook.com, hotmail.com, gmail.com y similares) no sirven para registrarse.

**Si tu organización tiene las pruebas desactivadas**, el botón de la prueba no aparece en el administrador de cuentas. No es un fallo: es una opción del tenant.

**Si no tienes cuenta de trabajo**, Microsoft documenta una vía con un correo personal: crear una cuenta gratuita de Azure con ese correo (para verificarla pueden pedir un teléfono y un método de pago), crear dentro un usuario en Microsoft Entra ID y entrar en Fabric con ese usuario para activar la prueba. La prueba de Fabric en sí no pide tarjeta; la verificación de Azure puede pedirla.

### La licencia

La prueba de capacidad necesita una **licencia por usuario**. Quien no tenga ninguna se da de alta en una licencia **Fabric (Free)** desde el propio portal. Algunas versiones de Microsoft 365 ya incluyen Power BI Pro. Qué licencia tienes se ve en el **administrador de cuentas** (tu foto, arriba a la derecha).

### La prueba de capacidad

| Dato | Valor |
|---|---|
| Duración | **60 días**, salvo que se cancele antes |
| Tarjeta | No se pide para la prueba de Fabric |
| Capacidad | **F4** (4 CU) o **F64** (64 CU), según la cuenta |
| Subir de F4 a F64 | Si la cuenta es elegible: OneLake catalog → Govern → Capacities → pestaña Trial → Change size → 64 → Apply. No alarga ni reinicia los días |
| Quién la administra | Quien la activa queda como **administrador de la capacidad** |
| OneLake | Hasta 1 TB de datos |
| No incluye | Copilot, Trusted Workspace Access, experiencias de IA (Data agent, AI functions, AI services), Private Link, autoescalado. SQL databases: hasta tres |

**Pasos oficiales (método 1):**

1. En la página de inicio de Fabric, abre el **Account manager** (tu foto, arriba a la derecha).
2. Selecciona **Start trial**. Si no ves **Start trial**, **Free trial** ni **Trial status**, puede que las pruebas estén desactivadas en tu tenant.
3. Acepta las condiciones si te las pide y vuelve a seleccionar **Start trial**.
4. En el aviso **Activate your 60-day free Fabric trial capacity**, revisa el desplegable **Trial capacity region**: deja la región por defecto o elige otra, acepta y selecciona **Activate**.
5. Con el mensaje de confirmación, entra en la página de inicio de Fabric.

**Un caso especial documentado:** quien ya tiene una prueba individual de Power BI no ve **Start trial** en el Account manager. Puede lanzar la prueba de Fabric creando un elemento de Fabric (método 2).

**Sobre la región:** Microsoft avisa de que mover más adelante a otra región un área de trabajo que ya tiene elementos de Fabric obliga a borrar antes esos elementos. Recomienda usar la región donde están tus otros recursos.

**Para usar la prueba hay que asignarle un área de trabajo:** Workspaces → el área → **Workspace settings** → **Workspace type** → **Fabric Trial** → **Apply**. Todo lo que crees en esa área se guarda y se ejecuta en la capacidad de prueba.

### Cuando se acaba

- Se pierde el acceso a la capacidad de prueba.
- Las áreas de trabajo pasan a **Pro**, y los elementos de Fabric que no son de Power BI (notebooks, pipelines…) quedan inactivos.
- **El contenido se conserva 7 días en OneLake.** Si en ese plazo asignas el área a una capacidad de pago (F de Fabric o P de Power BI Premium), se reactiva. Pasado el plazo, se elimina según la política de retención.
- Una segunda prueba después de la primera **no está garantizada**.

## 5 · El examen DP-700

| Dato | Valor |
|---|---|
| Nombre | Implementing Data Engineering Solutions Using Microsoft Fabric |
| Certificación | **Microsoft Certified: Fabric Data Engineer Associate** |
| Nota para aprobar | **700** o más |
| Caducidad | Anual. Se renueva **gratis** con una evaluación online en Microsoft Learn; se puede hacer en los seis meses antes de que caduque |
| Práctica | Microsoft Learn ofrece una evaluación de práctica (Practice Assessment) |
| Precio, duración, idiomas | La página oficial no los da de forma fija: el precio depende del país. **No los digas en el vídeo**; enlace oficial en la descripción |

**Las tres áreas**, cada una entre el **30 y el 35 %** (son rangos, no porcentajes exactos):

1. **Implementar y gestionar una solución de análisis** (Implement and manage an analytics solution): configuración de las áreas de trabajo, ciclo de vida, seguridad y gobierno, orquestación.
2. **Ingerir y transformar datos** (Ingest and transform data): patrones de carga, almacenes de datos, shortcuts, transformación con PySpark, SQL y KQL, streaming.
3. **Monitorizar y optimizar una solución de análisis** (Monitor and optimize an analytics solution): monitorizar cargas y transformaciones, encontrar y resolver errores, rendimiento.

**Lenguajes que hay que saber usar:** SQL, PySpark y KQL. Lo dice la propia página de la certificación.

**Lo que no está en la guía oficial:** Copilot, los agentes de datos, Fabric IQ y las ontologías. Son funciones del producto, no temas del examen. Coincide con que la prueba de capacidad tampoco incluye Copilot ni los agentes de datos.

**Un poco de historia:** cuando Microsoft anunció la disponibilidad general de esta certificación, anunció a la vez la retirada de la anterior de ingeniería de datos en Azure, la Azure Data Engineer Associate, con su examen DP-203.

## 6 · Errores comunes — lo que no debes decir

- **«Fabric es Power BI con otro nombre».** Power BI es una de las cargas de trabajo de Fabric.
- **«Con mi Gmail me registro y ya».** No: hace falta una cuenta de trabajo o de centro educativo.
- **«La prueba es de 64 CU».** Puede ser de 4 o de 64 según la cuenta.
- **«Puedo tener un OneLake por proyecto».** Hay uno por tenant; los proyectos se separan en áreas de trabajo.
- **«Con el SQL analytics endpoint cargo datos en el lakehouse».** No: es de solo lectura. Para escribir con SQL está el warehouse.
- **«El DP-700 va de IA y Copilot».** No está en la guía oficial.
- **Cifras del examen que no están en la página oficial** (número de preguntas, minutos, precio): no las des.

## 7 · Preguntas probables en los comentarios

**¿Necesito saber programar para el DP-700?** Hay que saber trabajar con SQL, PySpark y KQL: lo pide la certificación. En el curso se ven desde cero.

**¿Vale la cuenta de la universidad?** Sí, si la universidad no tiene desactivadas las pruebas en su tenant. Si el botón no aparece, están desactivadas.

**Se me ha acabado la prueba, ¿pierdo todo?** Tienes 7 días para asignar el área de trabajo a una capacidad de pago y recuperarlo.

**¿Puedo pedir otra prueba?** Microsoft dice que no está garantizada.

**¿Copy job o pipeline?** El copy job solo copia, y Microsoft lo recomienda para empezar. El pipeline orquesta varios pasos: puede lanzar un copy job, un dataflow o un notebook, en orden y con horario.

**¿Qué diferencia hay con el DP-600?** El DP-600 es la otra certificación de Fabric (Fabric Analytics Engineer Associate), centrada en el análisis. Si te lo preguntan con detalle, no improvises: no está preparado para este episodio.

**¿Fabric sustituye a Power BI?** No: Power BI sigue existiendo y está dentro de Fabric.

## Fuentes

Comprobadas el 19/11/2026:

- [What is Microsoft Fabric?](https://learn.microsoft.com/en-us/fabric/fundamentals/microsoft-fabric-overview) — SaaS, componentes que unifica, lista de cargas de trabajo, OneLake sobre ADLS
- [OneLake, the OneDrive for data](https://learn.microsoft.com/en-us/fabric/onelake/onelake-overview) — uno por tenant, una sola copia, analogía con OneDrive, shortcuts
- [Microsoft Fabric trial capacity](https://learn.microsoft.com/en-us/fabric/fundamentals/fabric-trial) — actualizada el 29/09/2026: licencia, pasos, región, F4/F64, administrador, área de trabajo, qué no incluye, fin de la prueba
- [Sign up for Power BI with a new Microsoft 365 trial](https://learn.microsoft.com/power-bi/enterprise/service-admin-signing-up-for-power-bi-with-a-new-office-365-trial) — vía antigua, ya no se usa (la página reenvía a otro sitio). La vía actual: Start a Microsoft Fabric free trial with your personal email, learn.microsoft.com/en-us/fabric/fundamentals/free-trial-account-personal-email (comprobada el 22/11/2026)
- [Troubleshoot signing up for Power BI](https://learn.microsoft.com/en-us/power-bi/support/service-troubleshoot-signup) — no se admiten correos personales
- [Microsoft Fabric — primeros pasos](https://www.microsoft.com/es-es/microsoft-fabric/getting-started) — la prueba de Fabric no pide tarjeta
- [Study guide DP-700](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-700) — áreas y pesos, nota de 700, renovación anual gratuita
- [Fabric Data Engineer Associate](https://learn.microsoft.com/en-us/credentials/certifications/fabric-data-engineer-associate/) — SQL, PySpark y KQL; evaluación de práctica; renovación
- [Anuncio de la certificación](https://techcommunity.microsoft.com/blog/microsoftlearnblog/-/4240414) — retirada de Azure Data Engineer Associate y DP-203
- [Blog de Azure sobre Fabric](https://azure.microsoft.com/blog/?p=26599) — Delta sobre Parquet como formato nativo

Comprobadas el 20/11/2026:

- [What is Data Factory in Microsoft Fabric?](https://learn.microsoft.com/en-us/fabric/data-factory/data-factory-overview) y [Data Factory end-to-end tutorial](https://learn.microsoft.com/en-ca/Fabric/data-factory/tutorial-end-to-end-introduction) — copy job, dataflow Gen2, pipelines que orquestan; siguiente generación de Azure Data Factory
- [What is the Copy job](https://learn.microsoft.com/fabric/data-factory/what-is-copy-job) — copia completa o incremental
- [Lakehouse end-to-end scenario](https://learn.microsoft.com/en-us/fabric/data-engineering/tutorial-lakehouse-introduction) — ingesta, transformación, una copia en lakehouse y SQL analytics endpoint, informe con Direct Lake
- [Query and analyze lakehouse data](https://learn.microsoft.com/training/modules/get-started-lakehouses/4-explore-data-lakehouse) — el SQL analytics endpoint se crea con cada lakehouse y es de solo lectura
- [Store and query real-time data](https://learn.microsoft.com/en-us/training/modules/get-started-kusto-fabric/4-write-queries-kusto-query-language) y [Get started with an Eventhouse](https://learn.microsoft.com/en-ca/training/modules/query-data-kql-database-microsoft-fabric/2-get-started-with-kql-queries) — eventstream, eventhouse, bases de datos KQL, KQL
