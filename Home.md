# Introducción
En este documento explica la visión general, las características técnicas y los objetivos de la herramienta que se está desarrollando. Se creo en modo Wiki para que de ser aceptado el proyecto, este documento sirva como referencia inicial de la  documentación de la herramienta.

# Objetivos
- Crear y configurar una herramienta de extracción, transformación y carga de datos abiertos obtenidos de portales del gobierno de México y la mayoría del sector de hidrocarburos.
- Crear módulos de análisis en los datos abiertos que ayuden a identificar las áreas de riesgo más susceptibles a la corrupción en el sector.
- Una plataforma que permita visualizar la información procesada y a su vez la creación de indicadores claves de posibles irregularidades o malas prácticas.
- Un sitio público que muestre datos para consulta a la ciudadanía.
- Sistema de Alertas en base a reglas de negocios de posibles irregularidades o malas prácticas.
- Una API para el consumo de datos procesados por la herramienta.

# URL de Prototipos
* Airflow ETL: http://ec2-54-152-79-203.compute-1.amazonaws.com:8080/
* Metabase: http://ec2-54-152-79-203.compute-1.amazonaws.com:3000/
    - usuario: `info@retoethos.org`
    - contraseña: `RetoEthos1`
* Ejemplo de reporte Metabase: http://ec2-54-152-79-203.compute-1.amazonaws.com:3000/public/dashboard/2f255a0c-867e-4857-9ddd-6b7bbfc75c27
* Sitio público: http://ec2-54-152-79-203.compute-1.amazonaws.com/public/

# Esquema general
![Esquema general](https://github.com/erikriver/mixtli-etc/raw/master/docs/images/esquema-general.png "Esquema general")

## Fuente de datos
La herramienta es capaz de realizar ”web scraping” que es una técnica utilizada para extraer información de sitios web que tengan sus datos al público, de una forma automática y periódica capaz de interpretar los formatos más comunes de intercambio de información que comúnmente usan esos portales en México, tales como archivos CSV, XLS, PDF y tablas en HTML.

Dicha fuente de datos se puede clasificar en tres elementos:

**Portales de datos abiertos:** La mayoría de las fuentes listadas en el documento de la convocatoria pueden extraerse información y esta posteriormente limpiarla y cargarla en una base de datos.

**Archivos no públicos:** La herramienta tiene un módulo para subir archivos de forma manual, este es necesario debido a que existen algunos casos donde la extracción se requiere mayor interacción humana para obtenerla, por ejemplo el portal de http://www.plataformadetransparencia.org.mx/ envía información a través de correo electrónico, para este caso el archivo que se recibe por correo se puede subir en este módulo, también es muy util cuando se descarguen hojas de cálculo pero estas están con una estructura no tan fácil de interpretar para un robot o los archivos son muy diferentes entre ellos y no tienen un patrón único para interpretarlo, es entos casos es necesario de la interacción humana para limpiar el archivo y subirlo manualmente.

**Otra fuentes en la nube:** En la investigación que se hizo, se encontró que existe portales como http://www.transparenciapresupuestaria.gob.mx/ y https://datos.gob.mx/ estos cuentan con una API que facilita la extracción sin tener que realizar una transformación de datos y cargarlos directamente en nuestra base de datos o incluso hacer análisis directo.

## Plataforma tecnológica

![Tecnologías](https://github.com/erikriver/mixtli-etc/raw/master/docs/images/tecnologias.png "Tecnologías")



Esta propuesta se basa en la integración de tecnologías opensource existentes con licencias que permiten la distribución sin poner en riesgo la libertad del proyecto, la decisión de implementar estas herramientas se basan en ocuparnos en programar solo lo algoritmos para el análisis y no gastar más tiempo en desarrollar una herramienta desde cero.

### Herramienta ETL

Se propone Apache Airflow, es una herramienta de ETL que permite crear tareas con un lenguaje de programación muy simple y de alto nivel, así mismo planifica y supervisa los flujos de trabajo de las tareas. Airflow usa flujos de trabajo basados en “gráficos acíclicos dirigidos” (DAG) de tareas, este último es una metodología de procesos de información.

La ventaja de Airflow es que está respaldado por la fundación Apache y cuenta con una comunidad muy activa, está creada con el lenguaje de programación Python lo que lo hace muy simple de extender si se requiere.

Esta herramienta está diseñada para Big Data lo que permite que sea una arquitectura robusta y escalable.

![Airflow](https://github.com/erikriver/mixtli-etc/raw/master/docs/images/airflow-dags1.png "Airflow")

### Base de almacenamiento

Se usan dos motores de almacenamiento de datos principales, el primero es PostgreSQL es un sistema de gestión de bases de datos relacional orientado a objetos y libre, se escoge este motor por la libertad de uso, documentación existente la comunidad que lo sostiene es muy amplia y sigue creciendo, este motor se usa en este proyecto para el almacenamiento de información de todas las extracciones de información de los portales.

El otro motor de almacenamiento es ElasticSearch que este se distingue por proveer un motor de búsqueda de texto completo el cual facilita en gran manera relacionar datos en base a búsqueda de cadenas de una fuente de datos a otra, otra característica es que es muy veloz las consultas que se realizan con este software.

### Herramienta de Análisis

Existen muchas herramientas aptas para este proyecto pero se buscaron aquellas que se apeguen a los lineamientos expuestos en el reto y que a su vez faciliten enfocarse más en solucionar el problema en lugar de desarrollar algo a bajo nivel, a continuación se explican:

**Python:** aunque es un lenguaje de programación este fue inicialmente creado para análisis matemático y a través de los años gracias a su facilidad de uso, multiplataforma, una sintaxis limpia y mucha apertura en su arquitectura ha hecho que sea un lenguaje líder en la industria de análisis de datos, los scripts creados con este lenguaje se integran muy bien en la herramienta de ETL (Airflow) permitiendo que los workflows sean sencillos de entender y extender cuando sea necesario.
https://www.python.org/ 

**Pandas:** es una biblioteca de software escrita en Python para manipulación y análisis de datos, la ventaja de esta librería es que ofrece estructuras de datos y operaciones para manipular tablas numéricas y series temporales, lo que nos permite meter algoritmos de análisis en las mismas tablas y permitiendo aplicar reglas y parámetros.
http://pandas.pydata.org/ 

**Metabase:** Se trata de una potente plataforma de análisis opensource, cae en la clasificación de herramienta de Business Intelligence pero mas de uso general, se caracteriza por su facilidad de uso, no se necesitan muchos conocimientos tecnológicos para interactuar con la información, adicional ofrece funcionalidades de reportes vía correo electrónico periódicos así como un sistema de alerta configurable.

Esta herramienta se conectó a la base de datos de PostgreSQL y a través de esta se visualiza toda la información generada por el ETL, lo que permite manipular y hacer cruces de información permitiendo ir más allá del análisis incluido en la herramienta de ETL.
https://www.metabase.com 

## Consumo de datos al público

**Portal público de indicadores:** Aunque con las herramientas propuestas anteriormente permite la concentración y análisis de datos, uno de los requisitos es que dichos análisis sean expuestos al público por lo que se propone un sitio de contenido dinámico para publicar los reportes e indicadores específicos 

**API:** La integración con Metabase nos permite tener una API muy simple de usar con los datos que se han extraído de los portales, esta API permite descargar los datos en CSV, XLS y JSON.

## Alertas
El sistema de Alertas es todo un tema ya que dependiendo de lo que se deseé monitorear es la complejidad de la regla de negocios que se debe configurar, se proponen tres niveles de alertamiento:
 
**ETL Sensor**
Airflow cuenta con unas tareas denominadas `Task Sensor` estas se pueden usar para monitorear la entrada de datos, es decir:
a) cuando se detecta nuevos datos y es necesario intervención humana para revisión.
b) cuando no coincide la estructura de datos, esto puede suceder cuando una fuente de datos de extracción automática cambia el orden de sus columnas, elimina columnas o desaparece información que si existía en una extracción anterior.

**Alertas ETL**
En cada workflow, existe una tarea de análisis que se puede programar una regla de negocios de acuerdo a la necesidad a monitorear, estas reglas se deben crear en conjunto con Ethos o un experto en el tema, estas alertas son fijas y configurable a nivel código por lo que su creación debe estar fundamentada bajo previo análisis de que es un proceso que requiere recurrencia y poco mantenimiento o intervención humana.

Un ejemplo de este tipo de Alerta es cuando se use el motor de búsqueda de Elasticsearch para encontrar relaciones de nombres de funcionarios públicos o nombres de empresas en diferentes fuentes, en este caso no se garantiza un resultado preciso pero se pueden crear alertas cuando se detecte alguna coincidencia entre nombres y se debe requerir validación de un experto en el tema.

**Alertas Metabase**
Estas alertas son de mas alto nivel y se crean sobre la información ya procesada existente en la base de datos y a demanda del usuario final, Metabase ofrece una capa de alertamiento en base a consultas y parametrizar a demanda, estas al ser de mas alto nivel dicha herramienta facilita la creación de estas alertas y con una buena capacitación no es necesaria la intervención de un técnico o programador para crearla, para mayor referencia en la documentación de Metabase:[Alertas](https://www.metabase.com/docs/latest/users-guide/15-alerts.html)

Este tipo de alertas se pueden crear cuando se requieran comparar presupuestos en rangos de fechas dinámicos y se desconoce mucho de la estructura de la información.

# Casos de Uso

A continuación se explican algunos casos de usos creados en este prototipo
## 00_configurar_sistema
| Concepto | Detalle |
| --- | --- |
| Descripción | Aunque no es una tarea crítica de análisis, esta se encarga de ejecutarse la primera vez para configurar la plataforma, contiene las conexiones a las bases de datos, las configuraciones de algunos valores constantes, incluso sirve como tarea de restauración en caso de que falle la algo de la plataforma y se tenga que restaurar |
| Rol | Administrador de Plataforma |
| Flujo | <ul><li> Conexiones a PostgreSQL </li><li> Creación de base de datos de las extracciones y análisis</li><li>Crear tabla con el listado y definición de todas las base de datos usadas, las urls y su estructura</li><li> Configuración de conexión a Metabase </li><li> Conexión a ElasticSerach</li><li> Creación de variables del entorno de Airflow</li></ul>|

## 02_pemex_proveedores_contratos
| Concepto | Detalle |
| --- | --- |
|Descripción|Esta tarea extrae y carga en la base de datos información del sitio **Sistema de información pública de proveedores y contratistas** contiene dos datasets uno el listado de proveedores y el otro el de contratos, en ambos la información se comparte en formato Microsoft Excel|
|Rol|Analista de Plataforma|
|Flujo|<ul><li>Cargar contenido de https://pemexpass.pemex.com/sippc/</li><li>Emular click en pestaña "Lista de Proveedores" (`li.rtsLI:nth-child(2)`)</li><li>Emular click en botón de descarga `input[id=gridListaProveedores_ctl00_ctl02_ctl00_ExportToExcelButton]`</li><li>Esperar respuesta de archivo y guardarlo en carpeta `downloads`</li><li>Renombrar columnas de archivo</li><li>Cargar archivo en tabla `02_pemex_proveedores_contratos_proveedores`</li>li>Emular click en pestaña "Lista de Contratos" (`li.rtsLI:nth-child(3)`)</li><li>Emular click en botón de descarga `input[id=gridListaContratos_ctl00_ctl02_ctl00_ExportToExcelButton]`</li><li>Esperar respuesta de archivo y guardarlo en carpeta `downloads`</li><li>Renombrar columnas de archivo</li><li>Cargar archivo en tabla `02_pemex_proveedores_contratos_contratos`</li></ul>|
|Captura de pantalla|![02_pemex_proveedores_contratos](https://github.com/erikriver/mixtli-etc/raw/master/docs/images/02_pemex_proveedores_contratos-dag2.png "02_pemex_proveedores_contratos")|

## 03_siem_informacion_empresarial
| Concepto | Detalle |
| --- | --- |
|Descripción|Esta tarea es extrae toda la información del portal **Sistema de Información Empresarial Mexicano** con el objetivo de tener una base indexada y que permita la busqueda de patrones para vinculación y validación de empresas listadas en otros datasets|
|Rol|Analista de Plataforma|
|Flujo|En este caso se hizo una instrospección al sitio web y para poder automatizar la descarga de las empresas en formato Microsoft Excel, se descubrió que inyectando el `id` de `Actividades` a esta url https://www.siem.gob.mx/siem/portal/consultas/guarda.asp?language=0&captcha=1&var=0consulta=1&sector=0&Actividades=11&registrosTotales=0 descarga todos los datos categorizados a dicha actividad. <ul><li>Cargar portal</li><li>Crear tarea por actividad</li><li>Cada tarea es independiente de descargar el archivo de la actividad que le corresponde</li><li>Se renombran columnas y se carga a la base de datos</li><li>En paralelo se indexan datos mas relevantes de empresas en el motor de *ElasticSeach*</li></ul>|
|Captura de pantalla|![03_siem_informacion_empresarial](https://github.com/erikriver/mixtli-etc/raw/master/docs/images/03_siem_informacion_empresaria-dag1.png "03_siem_informacion_empresarial")|
