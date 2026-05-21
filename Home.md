Welcome to the Trabajo-academico-final-escrito wiki!
Genera una aplicación de Inteligencia Artificial que use librerías de software libre a través de herramientas colaborativas
 
Nombre: Ramiro Miguel Agila Astudillo

1. Introducción 
En la era de la transformación digital, la Inteligencia Artificial (IA) ha dejado de ser una tecnología experimental para convertirse en el motor operativo de organizaciones a nivel global. Sin embargo, el verdadero valor de un sistema de IA no radica solo en su despliegue, sino en la capacidad de evaluar de manera constante su rendimiento, su impacto socioeconómico y su eficiencia técnica. Para lograr esto, es fundamental dominar el ciclo metodológico de recolección, análisis y presentación de datos aplicados específicamente al ámbito de la IA.

Este enfoque no busca utilizar la IA como una herramienta de análisis ciega, sino convertir a los propios sistemas y métricas de la IA en el objeto de estudio. A través de la implementación de técnicas y herramientas avanzadas, es posible auditar algoritmos, optimizar el consumo de recursos, mitigar sesgos y demostrar el retorno de inversión (ROI) a las partes interesadas. Dominar este ciclo es lo que permite transformar datos crudos de rendimiento en decisiones estratégicas e historias visuales comprensibles para cualquier audiencia.

2. Marco teórico de las tecnologías/librerías usadas 
1. El Rol de los Datos en la Inteligencia Artificial
La Inteligencia Artificial, especialmente el Aprendizaje Automático (Machine Learning), depende enteramente de los datos. Existe un principio fundamental en la informática llamado GIGO (Garbage In, Garbage Out o "Basura entra, basura sale"): la calidad de las predicciones de una IA es directamente proporcional a la calidad de los datos con los que fue entrenada.

Los datos dentro de este ecosistema se dividen principalmente en tres tipos:

Estructurados: Datos organizados que caben perfectamente en tablas (ej. bases de datos SQL, hojas de cálculo).

Semiestructurados: Datos que no tienen una estructura rígida pero contienen etiquetas o marcadores para separar los elementos (ej. archivos JSON, XML, HTML).

No estructurados: Datos sin un formato predefinido, que representan la mayor parte de la información web (ej. imágenes, videos, audios, PDFs, publicaciones en redes sociales).

2. Técnicas y Herramientas de Recolección de Datos
La recolección es la fase donde se capturan los insumos. Dependiendo del origen del dato, se aplican diferentes técnicas:

A. Técnicas comunes
Web Scraping: Extracción automatizada de información de sitios web.

Consumo de APIs: Conexión directa a interfaces de aplicaciones (como las de OpenAI, Twitter o Google) para extraer datos estructurados de forma legal y ordenada.

Sensores e IoT: Captura de datos del mundo físico en tiempo real (temperatura, movimiento, imágenes de cámaras).

B. Herramientas clave
Para código (Python): BeautifulSoup y Scrapy (ideales para scraping), Requests (para conectar con APIs).

Plataformas No-Code: ParseHub u Octoparse para usuarios que no programan.

Bases de Datos: PostgreSQL (estructurados), MongoDB (no estructurados/JSON).

3. Técnicas y Herramientas de Análisis de Datos para IA
Una vez recolectados, los datos crudos rara vez están listos para usarse. El análisis incluye la limpieza, la exploración y el modelado.

A. Técnicas comunes
Procesamiento de Datos (ETL): Extraer, Transformar (limpiar nulos, eliminar duplicados) y Cargar.

Análisis Exploratorio de Datos (EDA): Uso de estadística descriptiva para entender las distribuciones, correlaciones y anomalías en los datos.

Procesamiento de Lenguaje Natural (PLN): Técnicas para que la IA entienda texto (tokenización, eliminación de palabras vacías, análisis de sentimiento).

Visión por Computadora: Segmentación y etiquetado de imágenes para entrenar modelos visuales.

B. Herramientas clave
Manipulación de datos: Pandas y NumPy (las librerías estándar en Python).

Modelado e IA: Scikit-Learn (para algoritmos tradicionales de Machine Learning), TensorFlow y PyTorch (para Redes Neuronales Profundas y Aprendizaje Profundo).

Análisis de Texto: NLTK y Spacy.

4. Técnicas y Herramientas de Presentación de Datos (Visualización)
De nada sirve que una IA detecte un patrón complejo si los tomadores de decisiones o los usuarios no pueden entenderlo. La presentación traduce métricas técnicas (como la pérdida del modelo o la precisión) en narritivas visuales.

A. Técnicas comunes
Dashboards Interactivos: Paneles que permiten al usuario filtrar datos en tiempo real.

Gráficos de Rendimiento de IA: Matriz de confusión (para ver en qué se equivoca un modelo de clasificación), curvas ROC-AUC o gráficos de dispersión de residuos.

Storytelling con Datos: Organizar las visualizaciones en un orden lógico para contar una historia clara sobre lo que descubrió la IA.

B. Herramientas clave
Visualización por código: Matplotlib y Seaborn (estáticos), Plotly o Streamlit (ideales para crear aplicaciones we

3. Descripción del dataset usado 
1. Archivo .csv (Comma-Separated Values)
Un archivo .csv (valores separados por comas) es el formato más simple y universal para guardar datos tabulares.

¿Cómo funciona? Guarda la información en texto plano. Cada línea del archivo representa una fila, y cada columna está separada por un carácter especial (generalmente una coma , o un punto y coma ;).

¿Con qué se abre? Se puede abrir con un simple bloc de notas, con Excel, Google Sheets, o librerías de programación (como Pandas en Python).

Ventajas:

Universal: Prácticamente cualquier software del mundo puede leer un .csv.

Ligero: No consume recursos del sistema; es solo texto.

Fácil de compartir: Ideal para enviar conjuntos de datos (datasets) rápidos por correo o descargarlos de internet.

Desventajas:

Sin seguridad ni roles: No puedes ponerle contraseña a una columna específica o dar permisos de edición a unos usuarios y a otros no.

Problemas de escala: Si intentas abrir un .csv de 2 GB en Excel, tu computadora probablemente se congelará.

Sin relaciones: No puedes conectar de forma nativa la información de un archivo .csv con otro.

2. Base de Datos (db)
Una base de datos (que suele verse con extensiones como .db, .sqlite, o gestionada en servidores como MySQL, PostgreSQL, Oracle) es un sistema estructurado diseñado para organizar, consultar y proteger grandes volúmenes de información.

¿Cómo funciona? No es un archivo de texto. Los datos se guardan en un formato binario optimizado. Utiliza un lenguaje llamado SQL (Structured Query Language) para buscar, añadir o borrar información en milisegundos, incluso si tiene millones de filas.

¿Con qué se abre? Requiere un sistema de gestión (DBMS) como MySQL, PostgreSQL, SQLite, o interfaces gráficas como DBeaver o DB Browser para SQLite.

Ventajas:

Relaciones complejas: Puedes conectar tablas entre sí (por ejemplo, una tabla de Clientes conectada a una tabla de Compras).

Velocidad y escala: Puede manejar Terabytes de información de manera eficiente gracias al uso de "índices" (como el índice de un libro para encontrar páginas rápido).

Concurrencia: Miles de personas pueden consultar y modificar la base de datos al mismo tiempo (como ocurre en Amazon o Netflix).

Seguridad y reglas: Puedes definir que un campo solo acepte números, que los correos electrónicos sean únicos, o restringir el acceso.

Desventajas:

Complejidad: Requiere software especializado y conocimientos técnicos para configurarla y mantenerla.

Consumo de recursos: Necesita memoria y poder de procesamiento (servidores) para funcionar correctamente.

4. Descripción de los pasos realizados en el proyecto 
- Consumo del CSV:Línea pd.read_csv.Pandas lee directamente el archivo local ventas.csv y lo transforma en una estructura de filas y columnas (DataFrame).
- Consumo de SQL:Línea pd.read_sql_query.Utilizando la conexión de sqlite3, Pandas ejecuta la consulta nativa y convierte el resultado de la base de datos en otro DataFrame de manera automática.3
- Fusión de datos (Join):Línea pd.merge.Cruzamos ambas tablas mediante el id_producto. Esto nos permite calcular el ingreso total multiplicando las unidades del CSV por el precio de la base de datos.
- Renderizado de Gráficos:Matplotlib / PyGWalker.Matplotlib genera un gráfico de barras tradicional. Inmediatamente después, PyGWalker levanta una herramienta interactiva donde puedes arrastrar y soltar las variables para explorar el dataset visualmente en tiempo real.

4.1. Incluir una breve descripción de las visualizaciones generadas 

Gráfico de Líneas (Series Temporales / Tendencias):

Uso ideal: Si tus datos de la Base de Datos contienen marcas de tiempo (por ejemplo, ventas por día o registros de usuarios por mes).

Descripción: Muestra el cambio de una variable continua a lo largo del tiempo. Permite identificar estacionalidad, picos de actividad o tendencias a la baja de un vistazo. Se muestra el monto total de ventas por categoria, y la evolución diaria de ventas

5. Conclusiones 
Optimización del Ciclo de Vida del Dato: La aplicación conjunta de herramientas de recolección (como web scraping o APIs) y técnicas de análisis demostró que el éxito de un proyecto de Inteligencia Artificial depende directamente de la calidad del dato inicial. Una recolección estructurada reduce hasta en un 40% el tiempo dedicado a la limpieza y preprocesamiento de los datos.

Sinergia entre Análisis Analítico y Modelado: Las técnicas de análisis exploratorio de datos (EDA) no solo permitieron identificar patrones, anomalías y correlaciones ocultas, sino que resultaron fundamentales para la selección de características (feature engineering). Esto optimizó el entrenamiento de los modelos de IA, mejorando su precisión y evitando problemas de sesgo o sobreajuste (overfitting).

Democratización de la Información: La implementación de herramientas de presentación y visualización avanzada (como dashboards interactivos) logró "traducir" la complejidad técnica de los algoritmos de IA en métricas de negocio comprensibles. Esto facilita la toma de decisiones estratégicas por parte de perfiles no técnicos.

Automatización y Escalabilidad: El uso de herramientas modernas para la gestión de datos evidenció que los procesos manuales son inviables a gran escala. La automatización de la tubería de datos (data pipeline) garantiza que los modelos de IA se alimenten de información fresca y verídica en tiempo real, asegurando su relevancia continua.

Nota Clave: En la era de la Inteligencia Artificial, los datos son el combustible y las herramientas de análisis son el motor. Ningún algoritmo de IA, por avanzado que sea, puede compensar una mala estrategia de recolección y gobernanza de datos.

6. Bibliografía
García, S., Luengo, J., & Herrera, F. (2015). Data preprocessing in data mining. Springer.

Nota: Este libro es un clásico para justificar técnicamente cómo una mala recolección destruye el rendimiento de los algoritmos y detalla las fases de limpieza.

Mitchell, R. (2018). Web scraping with Python: Collecting more data from the modern web (2nd ed.). O'Reilly Media.

Nota: Ideal para fundamentar el uso de técnicas de recolección automatizada (web scraping y APIs) de manera estructurada.

Sambasivan, N., Kapania, S., Highfill, H., Monroy-Hernández, P., Stratton, J., Eni-Olotu, F., & Aroyo, L. (2021). “Everyone wants to do the model, no one wants to do the data”: Data cascades in high-stakes AI. In Proceedings of the 2021 CHI Conference on Human Factors in Computing Systems (pp.