# Oferta universitaria e ingresantes 2025 del Perú: aplicación de IA con datos abiertos de TUNI.pe (Sunedu)

**Curso:** Herramientas para IA · **Maestría en Inteligencia Artificial Aplicada** · **Autor:** Diego Alonso Quimper Villasante · **Fecha:** noviembre de 2026
**Repositorio:** https://github.com/DiegoQuimper/AnalisisdeDatosHistoricosdeUniversidades2025
---

## 1. Introducción

La Ley N.° 30220, Ley Universitaria, publicada en el diario oficial *El Peruano* el 9 de julio de 2014, regula a las universidades del país y crea la Superintendencia Nacional de Educación Superior Universitaria (Sunedu). Dentro de ese marco, la Sunedu mantiene TUNI.pe, una plataforma que reúne y almacena la información del sistema universitario producida en sus procesos. Su propósito es que la ciudadanía acceda a datos útiles para tomar decisiones y que las instituciones publiquen su información de manera oportuna y transparente (Sunedu, 2025).

TUNI.pe pone a disposición, en su sección de base de datos, archivos descargables sobre postulantes, ingresantes, matriculados, egresados, docentes, grados y títulos, y la oferta universitaria (Sunedu, s. f.). Las instituciones reportan la información académica mediante el Sistema de Información Universitaria (SIU) (Sunedu, 2025). Al tratarse de datos abiertos, es posible analizarlos con herramientas de ciencia de datos para entender cómo se distribuyen la oferta y la demanda universitaria.

**Objetivo general:** desarrollar una aplicación de análisis de datos e inteligencia artificial, construida con librerías de software libre y herramientas colaborativas (Jupyter/Google Colab y GitHub), que integre dos fuentes de TUNI.pe correspondientes a 2025: los ingresantes, provenientes de un archivo CSV, y la oferta universitaria, almacenada en una base de datos relacional.

**Objetivos específicos:**
1. Diseñar y poblar una base de datos relacional (SQLite) con la oferta universitaria, normalizada en las entidades institución, programa y local de estudios.
2. Consumir con pandas el dataset de ingresantes (CSV) y la base de datos, e integrarlos en un dataset final.
3. Generar visualizaciones con Matplotlib, Bokeh, Plotly y PyGWalker.
4. Aplicar un modelo de aprendizaje no supervisado (K-Means) para identificar perfiles de instituciones.

## 2. Marco teórico de las tecnologías y librerías usadas

### 2.1 Python en el análisis de datos
Python es un lenguaje de alto nivel y de propósito general que se ha convertido en una de las opciones más empleadas en computación científica, en buena medida gracias a su ecosistema de librerías especializadas (Pedregosa et al., 2011). Todas las herramientas de este trabajo son de código abierto.

### 2.2 Jupyter y Google Colab
Un notebook de Jupyter es un documento que combina texto explicativo, código ejecutable y sus resultados, lo que permite publicar un procedimiento computacional que otras personas pueden leer y reproducir (Kluyver et al., 2016). Google Colab ofrece notebooks de Jupyter alojados en la nube, sin instalación y con recursos de cómputo gratuitos; como su máquina virtual no se conserva entre sesiones, se recomienda que el propio notebook instale las librerías y obtenga los archivos que necesita (Google, s. f.). Por eso los notebooks del proyecto detectan si se ejecutan en Colab y, en ese caso, clonan el repositorio e instalan las dependencias; en local (Jupyter Lab o VS Code) usan directamente la carpeta del proyecto.

### 2.3 pandas
pandas es una librería de estructuras de datos y herramientas estadísticas para trabajar con conjuntos de datos en memoria; surgió en el contexto de las finanzas cuantitativas con la idea de hacer de Python un entorno práctico para la computación estadística (McKinney, 2010). Se distribuye con licencia BSD-3 (The pandas development team, 2020). En el proyecto se usó para leer los archivos, ejecutar consultas SQL (`read_sql_query`), limpiar, unir (`merge`), agrupar (`groupby`) y exportar los datos.

### 2.4 Bases de datos relacionales y SQLite
En una base de datos relacional la información se organiza en tablas vinculadas mediante claves primarias y foráneas. SQLite es una librería que implementa un motor SQL autocontenido, sin servidor, sin configuración y transaccional, cuyo código es de dominio público; una base completa, con tablas, índices, *triggers* y vistas, se guarda en un solo archivo (SQLite, s. f.). Estas características la hacen adecuada para un proyecto reproducible.

### 2.5 Matplotlib
Matplotlib es un paquete de gráficos 2D para Python, creado por John D. Hunter, pensado para el desarrollo de aplicaciones, el trabajo interactivo y la generación de imágenes con calidad de publicación (Hunter, 2007). Se usó para los gráficos estáticos V1 a V4.

### 2.6 Bokeh
Bokeh es una librería de visualización interactiva para navegadores web modernos, con licencia BSD de 3 cláusulas, que permite construir gráficos versátiles con interactividad de alto rendimiento (Bokeh, s. f.; Bokeh Development Team, 2018). Se usó para el mapa de locales y para las barras apiladas con información emergente (V5 y V6).

### 2.7 Plotly (librería en tendencia)
plotly.py es una librería de gráficos interactivos para Python que se ejecuta en el navegador y se publica con licencia MIT; sus gráficos pueden verse en notebooks, como archivos HTML independientes o dentro de aplicaciones Dash (Plotly, s. f.; Plotly Technologies Inc., 2015). Una comparativa de 2026 la presenta como una opción versátil para gráficos web interactivos, desde líneas simples hasta visualizaciones 3D (Stan, 2026). Se usó para el *treemap* (V7) y para visualizar los grupos del modelo de IA (V8).

### 2.8 PyGWalker
PyGWalker (*Python binding of Graphic Walker*) integra los notebooks de Jupyter con Graphic Walker, una alternativa de código abierto a Tableau, y convierte un DataFrame de pandas en una interfaz para explorar datos arrastrando y soltando variables; también funciona en Google Colab (Kanaries, s. f.). Se usó para la exploración libre del dataset final (V9).

### 2.9 scikit-learn, K-Means y coeficiente de silueta
scikit-learn es un módulo de Python con algoritmos de aprendizaje automático supervisado y no supervisado para problemas de escala media, que prioriza la facilidad de uso, el rendimiento y una interfaz consistente; se distribuye con licencia BSD simplificada (Pedregosa et al., 2011). K-Means divide las observaciones en *k* grupos buscando minimizar la inercia, es decir, la suma de distancias al cuadrado entre cada observación y el centro de su grupo; como puede quedar atrapado en mínimos locales, conviene ejecutarlo varias veces con distintas inicializaciones (scikit-learn developers, s. f.). Para elegir *k* se usó el coeficiente de silueta, propuesto por Rousseeuw (1987), que compara qué tan cerca está cada observación de su propio grupo frente a los demás.

### 2.10 GitHub como plataforma colaborativa
GitHub aloja repositorios Git y ofrece en cada repositorio una wiki para documentación extensa, con soporte de Markdown y diagramas; en cuentas gratuitas la wiki está disponible para repositorios públicos (GitHub, s. f.-b). GitHub bloquea archivos de más de 100 MiB y, desde el navegador, admite archivos de hasta 25 MiB (GitHub, s. f.-a); por esa razón el dataset de ingresantes se conserva comprimido (21,8 MB) y no como CSV (189 MB).

## 3. Descripción de los datasets usados

### 3.1 Fuente y delimitación temporal
Ambos datasets se descargaron de la sección de base de datos de TUNI.pe (https://tuni.pe/datos) el 27 de noviembre de 2026. Según la nota de esa página, los datos corresponden a las instituciones que reportaron correctamente su información al SIU hasta el 5 de febrero de 2026, y la oferta universitaria está actualizada al 6 de febrero de 2026 (Sunedu, s. f.). La oferta universitaria figura en la página con el periodo "Sin periodo".

Como la oferta es una fotografía a una fecha de corte y no contiene periodos académicos, **el análisis se limitó a los ingresantes de 2025**, el año más reciente disponible. Así ambas fuentes describen el mismo momento del sistema y se evita cruzar ingresantes de años anteriores con programas que ya no se ofrecen o que todavía no existían.

**Limitación:** solo se incluyen las instituciones que reportaron su información al SIU dentro del plazo de corte (Sunedu, s. f.).

### 3.2 Dataset 1 — Ingresantes 2025 (origen: archivo CSV)
- **Archivo:** `data/raw/ingresante_2025.csv.zip` (contiene `ingresante_2025.csv`, 189 MB, separado por `|`, codificación Latin-1).
- **Registros:** 609 872 ingresantes, todos del año 2025.
- **Unidad de análisis:** persona admitida en una institución, un programa y un año académico determinados (Sunedu, 2025). Una misma persona puede aparecer más de una vez si ingresó a varios programas.

| Variable usada | Descripción |
|---|---|
| `codigo_inei` | Código INEI de la institución (parte de la clave de cruce con la base de datos) |
| `nombre_entidad`, `tipo_entidad` | Nombre y tipo de institución |
| `tipo_gestion` | Público o privado |
| `proceso_estandarizado` | Año académico de ingreso |
| `guid_persona` | Identificador anonimizado de la persona |
| `sexo`, `edad` | Sexo y edad del ingresante |
| `nivel_academico` | Carrera Profesional, Maestría, Segunda Especialidad o Doctorado |
| `codigo_siu_programa` | Código SIU del programa (parte de la clave de cruce) |
| `nombre_programa` | Nombre del programa |
| `nombre_grupo_1` | Campo amplio de estudio según el Clasificador Nacional de Programas 2022 (INEI, 2022) |
| `departamento_filial` | Departamento del local de estudios |

El archivo también contiene variables sobre discapacidad, nacionalidad y lugar de nacimiento; no se usaron porque no forman parte de los objetivos del trabajo.

### 3.3 Dataset 2 — Oferta universitaria (origen: base de datos SQLite)
- **Archivo fuente:** `data/raw/oferta_universitaria.csv.zip` (contiene `institucional.csv`, 12 758 filas y 27 columnas), cargado en `db/tuni.db`.
- **Scripts:** `sql/01_schema.sql` (creación), `sql/02_inserts.sql` (inserción) y `sql/03_consultas.sql` (consultas).

**Problema de calidad encontrado:** el CSV oficial usa la coma como separador de campos y, a la vez, como separador decimal (por ejemplo, `5,00` años o `-77,0844` de longitud), sin comillas; además, algunos nombres y direcciones contienen comas. Por eso las filas tienen entre 27 y 42 campos y `pandas.read_csv` no puede leerlo correctamente. Se resolvió con una expresión regular (`leer_oferta()` en `tuni_utils.py`) anclada en los campos de formato conocido (códigos, nivel académico, SI/NO, coordenadas y ubigeo). Se reconocieron las 12 758 filas, sin ninguna rechazada.

**Modelo de datos.** El archivo plano repite los datos de la institución en cada fila de programa y local. Para eliminar esa redundancia se normalizó en este modelo. El código SIU del programa se repite entre instituciones (el mismo código aparece hasta en 135 instituciones), así que la clave del programa combina institución y código.

```mermaid
erDiagram
    INSTITUCION ||--o{ PROGRAMA : ofrece
    INSTITUCION ||--o{ LOCAL_ESTUDIO : tiene
    PROGRAMA ||--o{ PROGRAMA_LOCAL : "se dicta en"
    LOCAL_ESTUDIO ||--o{ PROGRAMA_LOCAL : alberga
    INSTITUCION {
        text codigo_inei PK
        text nombre
        text tipo_entidad
        text tipo_gestion
        text tipo_autorizacion
        text tipo_constitucion
        text fecha_creacion
        int duracion_licenciamiento
    }
    PROGRAMA {
        text id_programa PK
        text codigo_inei FK
        text codigo_programa
        text nombre
        text nivel_academico
        text nombre_grupo_1
        text nombre_grupo_3
        real duracion
    }
    LOCAL_ESTUDIO {
        text id_local PK
        text codigo_inei FK
        text departamento
        text provincia
        text distrito
        real latitud
        real longitud
    }
    PROGRAMA_LOCAL {
        text id_programa FK
        text id_local FK
        text modalidad_estudio
        text tipo_autorizacion
    }
```

| Tabla | Registros |
|---|---|
| institucion | 149 |
| programa | 7 806 |
| local_estudio | 509 |
| programa_local | 12 757 |

De las 149 instituciones, 101 son universidades (52 privadas y 49 públicas), 42 escuelas superiores, 4 institutos y 2 escuelas de posgrado; 103 figuran como licenciadas y 46 como creadas por ley. Además de las tablas se crearon dos vistas (`v_resumen_institucion` y `v_oferta_completa`), cinco índices y restricciones `CHECK`, por ejemplo, coordenadas dentro del territorio peruano.

### 3.4 Dataset final
`data/final/dataset_final.csv` (9 539 filas, 1,8 MB) agrupa los 609 872 ingresantes 2025 por institución, programa, campo amplio, departamento y sexo, con el número de ingresantes y la edad promedio. Incorpora variables de la base de datos: duración del programa, número de programas y de locales de la institución, y si el programa existe en la oferta. Se verificó que la suma de ingresantes del dataset final es igual al número de registros limpios. Adicionalmente, `data/final/perfil_instituciones_clusters.csv` guarda el resultado del modelo K-Means.

## 4. Descripción de los pasos realizados

1. **Obtención de datos:** descarga desde TUNI.pe de los archivos *2025 – Ingresante* y *Sin periodo – Oferta universitaria*.
2. **Utilidades (`tuni_utils.py`):** funciones de lectura (`leer_ingresantes`, `leer_oferta`, que también abren archivos .zip) y la clase `RepositorioTUNI`, con los métodos de acceso a cada entidad: `listar_instituciones`, `resumen_instituciones`, `programas_de_institucion`, `buscar_programas` y `locales_por_departamento`, además de `ejecutar_script`, `consulta`, `contar_registros` y `verificar_integridad`.
3. **Creación de la base de datos (`01_schema.sql`):** cuatro tablas con claves primarias, claves foráneas con borrado en cascada, restricciones `UNIQUE` y `CHECK`, índices y dos vistas.
4. **Limpieza e inserción (`02_inserts.sql`, notebook 01):** se convirtieron los decimales con coma a número, las fechas de `dd/mm/aaaa` a `aaaa-mm-dd` (con texto, porque hay fechas anteriores a 1677, como 1551) y `SI/NO` a 1/0, y se eliminaron duplicados. El archivo plano se separó en las cuatro entidades y el notebook generó automáticamente 21 221 sentencias `INSERT`, que se ejecutan dentro de una transacción. La validación confirmó que los conteos coinciden y que no hay errores de integridad referencial (`PRAGMA foreign_key_check`).
5. **Consultas (`03_consultas.sql`, notebook 02):** diez consultas con agrupaciones, ranking de instituciones, JOINs entre entidades y una consulta parametrizada por departamento, ejecutadas desde pandas con `read_sql_query`.
6. **Procesamiento del CSV de ingresantes:** se leyeron 16 de sus 32 columnas, se filtró el año 2025, se convirtió la edad a número (61 edades fuera del rango de 14 a 80 años quedaron vacías) y se verificó que no hubiera filas duplicadas.
7. **Integración:** unión del CSV con la base de datos mediante la clave compuesta `codigo_inei` + `codigo_siu_programa`. El 99,71 % de los ingresantes 2025 se vinculó con un programa de la oferta y el 100 % con su institución. Los pocos casos sin vínculo corresponden a programas con ingresantes en 2025 que no figuran en la oferta descargada (por ejemplo, Contabilidad, Gestión Tributaria y Aduanera en la Universidad Peruana Unión y Medicina en la Universidad Tecnológica del Perú). La integración también **mejoró la calidad de los datos**: el 23,5 % de los ingresantes no tenía campo amplio en el CSV y el 99,6 % de ellos (142 704 registros) se completó con el campo amplio del programa en la base de datos.
8. **Modelo de IA (K-Means):** se construyó un perfil de 129 instituciones con cinco variables (ingresantes, programas, % de mujeres, % de ingresantes de posgrado y edad promedio), se aplicó logaritmo a las dos primeras, se estandarizaron y se eligió *k* = 3, el valor con mayor coeficiente de silueta (0,393; para *k* entre 2 y 7 los valores fueron 0,350, 0,393, 0,326, 0,309, 0,278 y 0,270).
9. **Visualización y publicación:** nueve visualizaciones con cuatro librerías; las interactivas se guardaron como HTML en `figuras/` y todos los archivos se publicaron en GitHub.

**Estructura del repositorio:** `data/raw` (datasets iniciales) · `data/final` (dataset final) · `sql` (scripts) · `db` (base SQLite) · `notebooks` · `figuras` · `tuni_utils.py`.

### 4.1 Descripción de las visualizaciones

| # | Librería | Tipo | Qué muestra |
|---|---|---|---|
| V1 | Matplotlib | Barras horizontales | Ingresantes 2025 por campo amplio. Ciencias Administrativas y Derecho concentra 178 726 (29,3 %), seguida de Ingeniería, Industria y Construcción (17,3 %) y Salud y bienestar (15,7 %) |
| V2 | Matplotlib | Barras horizontales | Las 15 instituciones con más ingresantes, coloreadas por gestión. Lidera la Universidad Tecnológica del Perú (113 766); la única pública del top 15 es la Universidad Nacional Mayor de San Marcos (11 930) |
| V3 | Matplotlib | Barras apiladas al 100 % | % de mujeres y hombres por campo amplio; la línea punteada marca la paridad. Salud y bienestar tiene 73,3 % de mujeres y Tecnología de la Información y la Comunicación, 14,5 % |
| V4 | Matplotlib | Histograma | Edad de ingreso a pregrado según gestión. La mediana es 18 años en las públicas y 19 en las privadas, que además reciben más ingresantes adultos |
| V5 | Bokeh | Mapa interactivo | Los 505 locales con coordenadas; el tamaño indica el número de programas y el color, la gestión |
| V6 | Bokeh | Barras apiladas interactivas | Ingresantes por departamento y gestión. Lima concentra el 48,8 % |
| V7 | Plotly | Treemap | Jerarquía gestión → campo amplio → institución según número de ingresantes |
| V8 | Plotly | Dispersión (IA) | Instituciones según su oferta (BD) e ingresantes (CSV), coloreadas por el grupo asignado por K-Means, en escala logarítmica |
| V9 | PyGWalker | Explorador interactivo | Interfaz de arrastrar y soltar sobre el resumen del dataset final (ejemplo: ingresantes por campo amplio y gestión) |

![V1](https://raw.githubusercontent.com/USUARIO/tuni-ia-proyecto/main/figuras/v1_campos_amplios.png)
![V2](https://raw.githubusercontent.com/USUARIO/tuni-ia-proyecto/main/figuras/v2_top_instituciones_2025.png)
![V3](https://raw.githubusercontent.com/USUARIO/tuni-ia-proyecto/main/figuras/v3_sexo_por_campo.png)
![V4](https://raw.githubusercontent.com/USUARIO/tuni-ia-proyecto/main/figuras/v4_edad_ingreso.png)
![V5](https://raw.githubusercontent.com/USUARIO/tuni-ia-proyecto/main/figuras/v5_mapa_locales.png)
![V6](https://raw.githubusercontent.com/USUARIO/tuni-ia-proyecto/main/figuras/v6_departamentos.png)
![V7](https://raw.githubusercontent.com/USUARIO/tuni-ia-proyecto/main/figuras/v7_treemap.png)
![V8](https://raw.githubusercontent.com/USUARIO/tuni-ia-proyecto/main/figuras/v8_clusters_kmeans.png)
![V9](https://raw.githubusercontent.com/USUARIO/tuni-ia-proyecto/main/figuras/v9_pygwalker.png)

Las versiones interactivas (HTML) están en la carpeta `figuras/` del repositorio.

## 5. Conclusiones

1. La oferta universitaria se organizó en una base de datos relacional de cuatro tablas (149 instituciones, 7 806 programas, 509 locales y 12 757 relaciones programa-local). Esto eliminó la redundancia del archivo plano y aseguró la integridad mediante claves foráneas y restricciones; la validación no encontró errores. Antes fue necesario reconstruir el CSV oficial, que mezcla la coma como separador de campos y como separador decimal.
2. Limitar el análisis a 2025 permitió comparar las dos fuentes, ya que la oferta no tiene periodos. Con la clave compuesta institución + programa, el 99,71 % de los 609 872 ingresantes se vinculó con la oferta. Además, la base de datos completó el campo amplio que faltaba en el 23,5 % de los registros del CSV, lo que muestra el valor de integrar fuentes.
3. En 2025 la demanda se concentró en Ciencias Administrativas y Derecho (29,3 % de los ingresantes). Las instituciones privadas reunieron el 83,0 % de los ingresantes, la Universidad Tecnológica del Perú fue la que más registró (113 766) y Lima concentró el 48,8 %. El 81,2 % ingresó a una carrera profesional (pregrado).
4. En conjunto ingresaron más mujeres (52,3 %), pero la composición varía mucho entre campos: Salud y bienestar tuvo 73,3 % de mujeres y Tecnología de la Información y la Comunicación solo 14,5 %.
5. El modelo K-Means identificó tres perfiles de instituciones (silueta 0,393):
   - **Grupo 1, posgrado especializado (9 instituciones):** el 77,5 % de sus ingresantes es de posgrado y la edad promedio es de 38 años; incluye la Escuela de Posgrado Newman y el Centro de Altos Estudios Nacionales.
   - **Grupo 2, instituciones grandes con oferta amplia (71):** en promedio 8 314 ingresantes, 100 programas, 5,5 locales y mayoría de mujeres (52,9 %); aquí están la Universidad Tecnológica del Perú, la Universidad César Vallejo y la Universidad Privada del Norte.
   - **Grupo 3, instituciones pequeñas de pregrado (49):** el 93,9 % son públicas, con unos 268 ingresantes y 8 programas en promedio, casi sin posgrado y con 21,6 años de edad promedio; por ejemplo, las universidades nacionales de Moquegua y Micaela Bastidas de Apurímac.

   Esto muestra que el aprendizaje no supervisado puede segmentar el sistema universitario a partir de datos abiertos.
6. Cada librería cumplió un papel distinto:
   - Matplotlib produjo los gráficos estáticos del informe.
   - Bokeh y Plotly permitieron la exploración interactiva, el mapa y la visualización del modelo.
   - PyGWalker facilitó el análisis exploratorio sin escribir código.

   El uso de notebooks y GitHub hizo que el trabajo fuera reproducible y colaborativo.

## 6. Bibliografía

Bokeh. (s. f.). *Bokeh* [Repositorio de software]. GitHub. https://github.com/bokeh/bokeh

Bokeh Development Team. (2018). *Bokeh: Python library for interactive visualization*. https://bokeh.pydata.org/en/latest/

GitHub. (s. f.-a). *About large files on GitHub*. GitHub Docs. https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github

GitHub. (s. f.-b). *About wikis*. GitHub Docs. https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis

Google. (s. f.). *Colaboratory: Frequently asked questions*. https://research.google.com/colaboratory/faq.html

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

Instituto Nacional de Estadística e Informática. (2022). *Clasificador Nacional de Programas e Instituciones de Educación Superior Universitaria, Pedagógica, Tecnológica y Técnico Productiva 2022*. https://cdn.www.gob.pe/uploads/document/file/6049172/5355494-clasificador-nacional-de-programas-e-instituciones-de-educacion-superior-y-tecnico-productiva-2022.pdf

Kanaries. (s. f.). *PyGWalker* [Repositorio de software]. GitHub. https://github.com/Kanaries/pygwalker

Kluyver, T., Ragan-Kelley, B., Pérez, F., Granger, B., Bussonnier, M., Frederic, J., Kelley, K., Hamrick, J., Grout, J., Corlay, S., Ivanov, P., Avila, D., Abdalla, S., Willing, C., & Jupyter Development Team. (2016). Jupyter Notebooks – a publishing format for reproducible computational workflows. En F. Loizides & B. Schmidt (Eds.), *Positioning and power in academic publishing: Players, agents and agendas* (pp. 87–90). IOS Press. https://doi.org/10.3233/978-1-61499-649-1-87

Ley N.° 30220, Ley Universitaria. (2014, 9 de julio). Diario Oficial *El Peruano*.

McKinney, W. (2010). Data structures for statistical computing in Python. En S. van der Walt & J. Millman (Eds.), *Proceedings of the 9th Python in Science Conference* (pp. 56–61). https://doi.org/10.25080/Majora-92bf1922-00a

Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V., Vanderplas, J., Passos, A., Cournapeau, D., Brucher, M., Perrot, M., & Duchesnay, É. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*(85), 2825–2830. http://jmlr.org/papers/v12/pedregosa11a.html

Plotly. (s. f.). *plotly.py* [Repositorio de software]. GitHub. https://github.com/plotly/plotly.py

Plotly Technologies Inc. (2015). *Collaborative data science*. https://plot.ly

Rousseeuw, P. J. (1987). Silhouettes: A graphical aid to the interpretation and validation of cluster analysis. *Journal of Computational and Applied Mathematics, 20*, 53–65. https://doi.org/10.1016/0377-0427(87)90125-7

scikit-learn developers. (s. f.). *sklearn.cluster.KMeans*. https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html

SQLite. (s. f.). *About SQLite*. https://sqlite.org/about.html

Stan, A. (2026, 19 de junio). *10 most popular Python data visualization libraries in 2026*. Index.dev. https://www.index.dev/blog/python-data-visualization-library

Superintendencia Nacional de Educación Superior Universitaria. (2025). *Ficha técnica TUNI.pe*. https://portalapi.tuni.pe/api/file/ver-pdf?nombre=ficha-tuni-2025

Superintendencia Nacional de Educación Superior Universitaria. (s. f.). *Base de datos* [Conjunto de datos]. TUNI.pe. Recuperado el 27 de noviembre de 2026, de https://tuni.pe/datos

The pandas development team. (2020). *pandas-dev/pandas: Pandas* [Software]. Zenodo. https://doi.org/10.5281/zenodo.3509134