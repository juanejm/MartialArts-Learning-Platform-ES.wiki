🥋 MAI — Martial Arts Learning Platform

Bienvenido/a a la documentación técnica de MAI (Martial Arts Learning), una plataforma web orientada al descubrimiento, la investigación y el aprendizaje de las artes marciales mediante herramientas digitales, motores de recomendación, planificación del entrenamiento y recursos educativos.

🥋 1. Introducción:

MAI es un proyecto de desarrollo de software enfocado en las artes marciales. Su propósito es reunir en una única plataforma diferentes herramientas para explorar disciplinas, identificar intereses personales, consultar recursos informativos y organizar experiencias de aprendizaje y entrenamiento.
MAI no se limita a presentar información: también incorpora mecanismos de procesamiento de preferencias, planificación de rutinas y representación práctica de conceptos de programación.

1.1. Concepto central:

El proyecto se estructura alrededor de cuatro dimensiones:
- Conocimiento: exploración de disciplinas, características y recursos relacionados con las artes marciales.
- Personalización: recomendaciones basadas en las preferencias declaradas por el usuario.
- Práctica: organización y planificación del entrenamiento mediante un motor especializado.
- Tecnología: aplicación de estructuras de datos, algoritmos y arquitectura cliente-servidor.

1.2. Filosofía del proyecto:

MAI adopta como principios conceptuales la disciplina, la constancia, el aprendizaje progresivo, la autonomía y la mejora continua.
Estos principios orientan tanto la experiencia de usuario como la organización de los módulos de software.

🎯 2. Objetivos y alcance

2.1. Objetivo general:

Desarrollar una plataforma web educativa que facilite la exploración y el aprendizaje de las artes marciales mediante una interfaz interactiva, sistemas de recomendación y herramientas digitales para la planificación del entrenamiento y la investigación.

2.2. Objetivos específicos:
- Organizar información relacionada con diferentes disciplinas marciales.
- Procesar preferencias del usuario para generar recomendaciones pertinentes.
- Ofrecer herramientas de planificación de entrenamiento adaptadas a parámetros como nivel, duración, frecuencia y equipamiento.
- Facilitar la consulta de recursos externos para profundizar en temas marciales.
- Incorporar autenticación de usuarios mediante un backend y almacenamiento local.
- Aplicar conceptos de programación estructurada, algoritmos y estructuras de datos.
- Mantener una arquitectura modular que facilite el mantenimiento y la ampliación de funcionalidades.

2.3. Alcance funcional:

La plataforma contempla una interfaz de autenticación, una pantalla de inicio, un espacio de aprendizaje, recomendaciones, planificación de entrenamiento, profundización temática e integración de recursos multimedia.
La existencia de una sección visual no implica necesariamente que todas sus funcionalidades estén conectadas a servicios externos o almacenamiento persistente.

🏗️ 3. Arquitectura general:

MAI sigue una arquitectura modular de aplicación web con separación entre frontend, backend y persistencia de datos.
El frontend administra la interfaz y la interacción. 
El backend Python atiende las solicitudes HTTP y las operaciones de autenticación. 
SQLite almacena los datos persistentes de usuarios.
Los motores marciales y de entrenamiento funcionan como módulos JavaScript independientes del servidor, de acuerdo con su implementación actual.

3.1. Diagrama de arquitectura:

flowchart TB
    U["Usuario"]
    subgraph FE["Frontend — Navegador"]
        HTML["index.html"]
        CSS["styles.css"]
        APP["app.js"]
        DATA["martial-arts-data.js"]
        REC["discipline-engine.js"]
        TRAIN["training-engine.js"]
    end

    subgraph BE["Backend — Python"]
        SERVER["server.py"]
        API["API REST"]
    end
    DB[("SQLite<br/>martialarts.db")]
    EXT["Servicios y recursos externos"]
    U --> HTML
    HTML --> CSS
    HTML --> APP
    APP --> DATA
    APP --> REC
    APP --> TRAIN
    APP <-->|"HTTP + JSON"| API
    API --> SERVER
    SERVER --> DB
    APP -.->|"Enlaces y contenido integrado"| EXT

3.2. Ventajas de la arquitectura modular:

Permite modificar la lógica de recomendaciones sin reescribir toda la interfaz.
Facilita el mantenimiento de los datos marciales y de las rutinas.
Separa las operaciones de autenticación de las funcionalidades educativas.
Permite probar módulos de forma individual.
Proporciona una base para futuras ampliaciones.

🛠️ 4. Tecnologías utilizadas

4.1. Frontend:

HTML5: Define la estructura semántica de la aplicación, sus formularios, secciones, elementos de navegación y componentes visuales.
CSS3: Controla la presentación gráfica, la distribución de los elementos, los colores, las animaciones, los estados interactivos y la adaptación a diferentes tamaños de pantalla.
JavaScript — Vanilla JS: Es el lenguaje principal de la lógica del frontend. No requiere un framework como React para las funciones descritas.
Se utiliza para:
- Gestionar eventos y formularios.
- Cambiar entre vistas.
- Procesar las respuestas del cuestionario.
- Integrar los motores de recomendaciones y entrenamiento.
- Renderizar resultados.
- Realizar solicitudes HTTP mediante fetch().
- Coordinar el laboratorio de estructuras de datos.

4.2. Backend:

Python: Ejecuta el servidor definido en server.py. La implementación conocida utiliza ThreadingHTTPServer para atender solicitudes HTTP.
API REST: Permite que el frontend solicite operaciones al servidor mediante rutas HTTP.
JSON: Se utiliza como formato de intercambio de información entre el frontend y el backend.
fetch(): Es la interfaz de JavaScript utilizada para enviar solicitudes HTTP desde el navegador.

4.3. Persistencia:

SQLite: Base de datos relacional almacenada localmente en martialarts.db.
La implementación conocida incluye una tabla users para almacenar información de las cuentas. No debe asumirse que los planes de entrenamiento, las búsquedas o el diario marcial se guardan en SQLite si no existe una implementación específica para ello.

Aquí tienes la información organizada en un texto claro y fluido:

4.4. Herramientas de desarrollo:

Para el desarrollo del proyecto se han utilizado diversas herramientas que facilitan la escritura de código, el control de versiones, la gestión de dependencias y la documentación:

Visual Studio Code: Utilizado para la edición y el mantenimiento del código fuente.
Git: Herramientas de control de versiones para el seguimiento de cambios.
GitHub: Plataforma para el alojamiento del repositorio y la colaboración en equipo.
npm: Gestor de paquetes y ejecutor de scripts definidos en el archivo package.json.
Vite: Servidor de desarrollo y herramienta de compilación para el frontend cuando se emplea ese flujo de trabajo específico.
Mermaid: Herramienta para la representación de diagramas dentro de la documentación.

Nota: El comando de ejecución principal documentado para la configuración actual de MAI es python server.py. Si bien Vite puede utilizarse para el frontend de manera independiente, este no sustituye automáticamente al backend en Python.

📂 5. Estructura del repositorio:

La siguiente estructura representa los principales archivos conocidos del proyecto. Puede variar con las modificaciones del repositorio.

MartialArts-Learning-Platform-ES/
│
├── index.html
├── styles.css
├── app.js
│
├── martial-arts-data.js
├── discipline-engine.js
├── training-engine.js
│
├── server.py
├── martialarts.db
│
├── package.json
├── package-lock.json
├── .gitignore
└── README.md

🖥️ 6. Interfaz y experiencia de usuario

6.1. Autenticación:
La aplicación contempla vistas de inicio de sesión y registro. Estas permiten que el usuario interactúe con las rutas de autenticación del backend.
La validación de credenciales y el almacenamiento persistente de las cuentas corresponden al servidor.

6.2. Pantalla de inicio:
La pantalla principal funciona como punto de entrada al entorno de aprendizaje.
Entre sus elementos se encuentra una tarjeta de reflexiones relacionadas con el ejercicio y la salud, con rotación periódica de mensajes, y un acceso a la sección de aprendizaje mediante una interacción de pulsación prolongada.

6.3. Espacio de aprendizaje:
Concentra la navegación hacia las funcionalidades de MAI, como el cuestionario de preferencias, las recomendaciones, la planificación del entrenamiento y la profundización.

6.4. Interacciones de la interfaz:
La lógica de app.js administra eventos de usuario, formularios, botones y cambios entre vistas.
Esta organización evita que toda la lógica funcional tenga que estar contenida en el documento HTML.

6.5. Diseño adaptable:
Los estilos CSS organizan los componentes en cuadrículas y distribuciones que se adaptan a diferentes anchuras de pantalla.
La accesibilidad puede mejorarse progresivamente mediante foco visible, etiquetas semánticas, contraste suficiente y respeto por la preferencia de movimiento reducido del sistema operativo.

🥋 7. Motor de datos marciales:
Archivo principal: martial-arts-data.js.
Este módulo contiene la información utilizada para representar y consultar las disciplinas marciales.
El catálogo funciona como fuente de datos para las vistas y para el motor de recomendaciones.

7.1. Acceso al catálogo:
La aplicación utiliza MAI_DISCIPLINES como colección de disciplinas.
El helper getDisciplineName() contempla distintos nombres de propiedad, como name, nombre, title o label, para obtener una denominación legible.
Esta flexibilidad permite trabajar con registros que utilicen convenciones de nombres diferentes.

7.2. Funciones del catálogo:
Proporcionar datos para las tarjetas y resultados.
Facilitar la consulta de disciplinas.
Servir como entrada al motor de recomendaciones.
Permitir búsquedas y ampliaciones del catálogo en memoria.

7.3. Datos y persistencia:
Los datos marciales que se encuentran en el frontend no se convierten automáticamente en registros de SQLite.
Si el catálogo se modifica en memoria, el cambio puede desaparecer al recargar la página, salvo que exista un mecanismo de persistencia adicional.

🧠 8. Sistema de recomendaciones:
Archivo principal: discipline-engine.js.
El motor de recomendaciones se expone mediante MAIEngine y trabaja con las preguntas y respuestas del cuestionario de preferencias.
La versión descrita utiliza seis preguntas para recopilar información del usuario y procesarla con un sistema de puntuación basado en etiquetas y características de las disciplinas.

8.1. Funcionamiento conceptual:
1. El usuario responde el cuestionario.
2. Las respuestas se convierten en preferencias.
3. El motor compara esas preferencias con las etiquetas de cada disciplina.
4. Se calculan puntuaciones de compatibilidad.
5. Se ordenan las disciplinas según los resultados.
6. La interfaz presenta las recomendaciones.

8.2. Diagrama del algoritmo:

flowchart TD
    A["Inicio del cuestionario"]
    B["Recopilar respuestas"]
    C["Identificar preferencias"]
    D["Obtener catálogo marcial"]
    E["Evaluar etiquetas y características"]
    F["Calcular puntuaciones"]
    G["Ordenar recomendaciones"]
    H["Mostrar resultados"]
    A --> B --> C
    C --> D
    D --> E --> F --> G --> H

8.3. Clasificación de preferencias:

El motor contempla categorías y etiquetas relacionadas con características como:
Golpeo.
Patadas.
Agarre y lucha.
Defensa personal.
Fluidez de movimiento.
Tradición.
Uso de armas.
Esgrima.
Procedencia japonesa, coreana, china, tailandesa o brasileña.
Preferencias generales.
Estas categorías permiten relacionar respuestas del cuestionario con las características declaradas en el catálogo.

8.5. Funciones adicionales:
El módulo contempla operaciones de búsqueda, consulta por nombre y alta de disciplinas en el catálogo en memoria.

8.6. Limitaciones:
La recomendación depende de la calidad del catálogo, de las etiquetas disponibles y de la correspondencia entre las preguntas y las características.
El sistema no debe interpretarse como una evaluación médica, psicológica ni una certificación de idoneidad física.

🏋️ 9. Motor de entrenamiento

Archivo principal: training-engine.js.
El motor de entrenamiento se expone mediante MAITrainingEngine. Su objetivo es construir propuestas de entrenamiento a partir de parámetros y reglas predefinidos.
Se trata de un módulo JavaScript independiente que, según la implementación descrita, funciona localmente sin depender de una API para generar los planes.

9.1. Parámetros de planificación:
El motor contempla variables como:
1. Nivel de experiencia.
2. Familia o perfil de entrenamiento.
3. Equipamiento disponible.
4. Riesgo asociado a los ejercicios.
5. Duración de la sesión.
6. Número de días de entrenamiento por semana.
7. Objetivos y variantes del plan.

9.2. Características del plan:
La implementación contempla planes de cuatro semanas, con bloques, objetivos y variantes de entrenamiento.
Los parámetros descritos incluyen sesiones de entre 20 y 90 minutos y una frecuencia de entre dos y cinco días por semana.
Estos rangos representan los límites de planificación documentados para el motor, no una recomendación universal aplicable a cualquier persona.

9.3. Diagrama de funcionamiento:

flowchart TD
    A["Parámetros del usuario"]
    B["Validar valores"]
    C["Seleccionar perfil de entrenamiento"]
    D["Consultar biblioteca de ejercicios"]
    E["Filtrar por nivel y equipamiento"]
    F["Aplicar restricciones y advertencias"]
    G["Construir plan de cuatro semanas"]
    H["Generar variantes"]
    I["Validar el plan resultante"]
    J["Mostrar planificación"]
    A --> B --> C
    C --> D --> E --> F
    F --> G --> H --> I --> J

9.4. Validación y advertencias:
El motor contempla validación de parámetros, filtros, estadísticas y advertencias relacionadas con la planificación.
La función de estas reglas es reducir inconsistencias en los planes generados y mantener los resultados dentro de las condiciones contempladas por el sistema.

9.5. Determinismo:
Las variantes se describen como deterministas: los resultados dependen de los parámetros y reglas utilizados, en lugar de depender necesariamente de una generación aleatoria.

9.6. Limitaciones
Los planes generados son propuestas informativas. No sustituyen la evaluación de un instructor cualificado ni garantizan que los ejercicios sean apropiados para todas las condiciones físicas.
La disponibilidad real de equipamiento, las lesiones, el entorno de práctica y la supervisión deben considerarse fuera de cualquier automatización que no haya sido implementada específicamente.

🔎 10. Módulo de profundización e investigación:
La sección de profundización está orientada a facilitar el acceso a información adicional sobre disciplinas, técnicas, historia y conceptos marciales.
Se apoya en herramientas de búsqueda y enlaces hacia fuentes externas.

10.1. Fuentes contempladas:
YouTube: material audiovisual, demostraciones y tutoriales.
Google: búsqueda general de información.
Wikipedia: consulta introductoria y orientación temática.
Google Scholar: localización de publicaciones académicas.
Internet Archive: consulta de materiales y documentos históricos.
Spotify: contenido musical integrado mediante un reproductor embebido.

10.2. Flujo de consulta

flowchart TD
    A["Usuario abre profundización"]
    B["Introduce un tema"]
    C["app.js procesa la consulta"]
    D["Preparar enlaces o consultas externas"]
    E["Mostrar recursos disponibles"]
    F["Usuario selecciona una fuente"]
    G["Consultar el recurso externo"]
    A --> B --> C --> D --> E --> F --> G

10.3. Alcance de las integraciones:
Es importante diferenciar entre un enlace de búsqueda y una integración mediante API.
Si la aplicación genera una URL de búsqueda de Google, YouTube o Wikipedia, se trata de una consulta externa iniciada por el usuario. No implica que MAI esté consumiendo directamente una API de esas plataformas.
Del mismo modo, el reproductor de Spotify es una integración de contenido embebido y no necesariamente una conexión autenticada con la API de Spotify.

🧩 11. Laboratorio de estructuras de datos:
El laboratorio marcial introduce conceptos fundamentales de estructuras de datos mediante ejemplos relacionados con el aprendizaje y la práctica de las artes marciales.
El laboratorio tiene una finalidad educativa. Las estructuras de esta sección no deben confundirse con la base de datos SQLite ni con el mecanismo de recomendación.

11.1. Lista enlazada — Diario de práctica

Nombre conceptual: MAIPracticeLinkedList.
Una lista enlazada está formada por nodos que contienen un valor y una referencia al siguiente nodo.
En el laboratorio, cada nodo representa una entrada del diario de práctica. La implementación utiliza referencias head y tail para identificar el comienzo y el final de la lista.

Representación:
flowchart LR
    H["head"] --> A["Entrada 1"]
    A --> B["Entrada 2"]
    B --> C["Entrada 3"]
    C --> N["null"]
    T["tail"] -.-> C

Operaciones principales:
append(value): agrega una entrada al final.
toArray(): recorre los nodos y produce un arreglo.
clear(): reinicia la lista.

La interfaz presenta las entradas en orden inverso al recorrer el arreglo obtenido, de manera que las incorporaciones más recientes aparecen primero.

Complejidad: Con referencias al inicio y al final, añadir un nodo al final tiene complejidad temporal (O(1)). Recorrer toda la lista para construir un arreglo requiere (O(n)).

Persistencia: la lista mostrada es una estructura en memoria. No debe considerarse un diario permanente entre recargas salvo que se añada almacenamiento explícito.

11.2. Pila — Técnicas pendientes de repaso:

Nombre conceptual: maiResearchStack.
Una pila sigue el principio LIFO (Last In, First Out): el último elemento agregado es el primero en retirarse.
En el laboratorio se utiliza un arreglo JavaScript con operaciones push() y pop().

Representación:
flowchart TB
    A["Técnica C — cima"]
    B["Técnica B"]
    C["Técnica A — fondo"]

    A --> B --> C

Operaciones:
push(): añade una técnica a la cima.
pop(): retira la técnica de la cima.
Renderizado: muestra las técnicas pendientes de repaso.

Complejidad: La inserción y la extracción en el extremo final de un arreglo tienen un coste amortizado (O(1)) en condiciones habituales.

11.3. Cola — Turnos de entrenamiento:

Nombre conceptual: MAIPracticeQueue.
Una cola sigue el principio FIFO (First In, First Out): el primer elemento que entra es el primero que sale.
El laboratorio utiliza una clase MAIPracticeQueue, cuyo almacenamiento interno es un arreglo.

Representación:
flowchart LR
    A["Primero en salir"] --> B["Técnica A"]
    B --> C["Técnica B"]
    C --> D["Técnica C"]
    D --> E["Último en entrar"]

Operaciones:
enqueue(value): añade una técnica al final.
dequeue(): retira el primer elemento.
length: devuelve el número de elementos.

Consideración de rendimiento: La implementación descrita utiliza shift() para retirar el primer elemento del arreglo. Esta operación puede requerir desplazar los elementos restantes, por lo que no debe asumirse que todas las operaciones de la cola sean (O(1)).

11.4. Árbol — Ruta de aprendizaje:
Nombre conceptual: maiLearningTree.
Un árbol es una estructura jerárquica compuesta por nodos y relaciones padre-hijo.
El laboratorio representa categorías de aprendizaje y disciplinas mediante un objeto con nodos que contienen name, description y children.

Representación:
flowchart TD
    ROOT["Artes marciales"]
    ROOT --> G["Golpeo"]
    ROOT --> L["Agarres y proyecciones"]
    ROOT --> W["Armas tradicionales"]
    G --> B["Boxeo"]
    G --> T["Taekwondo"]
    L --> J["Judo"]
    L --> BJJ["Jiu-jitsu brasileño"]
    W --> K["Kendo"]

Recorrido: La función renderMAITreeNode() procesa cada nodo y llama recursivamente a la misma función para representar sus hijos.
Este patrón es un ejemplo de recursividad: una función resuelve un problema recorriendo subestructuras del mismo tipo.

Complejidad: El recorrido completo de un árbol con (n) nodos requiere (O(n)) tiempo, suponiendo que cada nodo se procese una vez.

Limitación: El árbol descrito es una jerarquía de ejemplo definida en el código. No constituye automáticamente un mapa exhaustivo de todas las artes marciales ni una clasificación histórica validada.

11.5. Grafo — Conexiones entre disciplinas:
Nombre conceptual: maiDisciplineGraph.
Un grafo está compuesto por vértices y aristas. En el laboratorio, los vértices representan disciplinas y las aristas representan conexiones temáticas entre ellas.
La implementación utiliza una lista de adyacencia: un objeto donde cada disciplina se asocia con un arreglo de disciplinas conectadas.

Representación:

flowchart LR
    BOX["Boxeo"]
    KB["Kickboxing"]
    MT["Muay Thai"]
    MMA["MMA"]
    JUDO["Judo"]
    BJJ["Jiu-jitsu brasileño"]
    TKD["Taekwondo"]
    KAR["Karate"]
    KENDO["Kendo"]
    AIK["Aikido"]
    BOX --- KB
    KB --- MT
    KB --- MMA
    MT --- MMA
    BOX --- MMA
    JUDO --- BJJ
    JUDO --- MMA
    BJJ --- MMA
    TKD --- KAR
    TKD --- KB
    KAR --- KB
    KENDO --- AIK

Operación principal: El usuario selecciona una disciplina y la interfaz consulta las conexiones declaradas para mostrar las disciplinas relacionadas directamente.

Complejidad: Consultar la lista de adyacencia de un vértice (v) tiene un coste proporcional a su grado, (O(\deg(v))), sin contar el tiempo de renderizado de la interfaz.

Limitaciones: Las conexiones son definidas manualmente en el código. No representan necesariamente relaciones históricas, técnicas, pedagógicas o de origen verificadas.

🔐 12. Backend y API REST

Archivo principal: server.py.
El backend recibe solicitudes del frontend, procesa las operaciones correspondientes y devuelve respuestas HTTP.
La implementación conocida utiliza Python con ThreadingHTTPServer y atiende localmente en 127.0.0.1:8000.

12.1. Rutas principales:

El sistema expone las siguientes rutas y métodos HTTP principales para la gestión de usuarios y sesiones:
POST /api/register: Permite registrar una nueva cuenta de usuario.
POST /api/login: Utilizado para autenticar al usuario en el sistema.
POST /api/logout: Encargado de cerrar la sesión activa.
GET /api/me: Permite consultar la información del usuario asociado a la sesión actual.

12.2. Comunicación con el servidor:

El frontend utiliza fetch() para realizar solicitudes HTTP. JSON permite representar los datos intercambiados.
Un flujo de autenticación típico puede representarse así:

sequenceDiagram
    actor U as Usuario
    participant F as Frontend
    participant S as server.py
    participant DB as SQLite
    U->>F: Introduce credenciales
    F->>S: POST /api/login
    S->>DB: Consultar cuenta
    DB-->>S: Datos de usuario
    S->>S: Verificar contraseña
    S-->>F: Respuesta JSON y sesión
    F-->>U: Actualizar interfaz

12.3. Modelo de comunicación:

La API separa las responsabilidades del cliente y el servidor:
1. El cliente recoge los datos y muestra los resultados.
2. El servidor valida las solicitudes y ejecuta las operaciones.
3. La base de datos conserva los datos persistentes.
4. Las respuestas HTTP permiten que el cliente conozca el resultado de la operación.

🗄️ 13. Base de datos y autenticación

13.1. SQLite:

La base de datos local se denomina martialarts.db.
La estructura conocida incluye una tabla users destinada a las cuentas de usuario.
SQLite permite conservar los datos en un archivo local sin requerir un servidor de base de datos independiente.

13.2. Verificación de contraseñas
La implementación conocida utiliza PBKDF2 con HMAC-SHA256 para derivar un valor de verificación de la contraseña, junto con una sal.
Este procedimiento evita que el sistema necesite almacenar directamente la contraseña en texto plano.

De manera conceptual:

flowchart TD
    A["Contraseña recibida"]
    B["Sal y parámetros de derivación"]
    C["PBKDF2-HMAC-SHA256"]
    D["Valor derivado"]
    E["Comparación con el valor almacenado"]

    A --> C
    B --> C
    C --> D
    D --> E

13.3. Sesiones Bearer:
La implementación descrita utiliza tokens Bearer para identificar sesiones y mantiene estas sesiones en memoria.
Esto implica que las sesiones pueden dejar de existir al reiniciar el proceso del servidor. No debe confundirse este mecanismo con una sesión persistente en base de datos ni con JWT, salvo que el código se modifique para utilizar esos mecanismos.

13.4. Persistencia frente a estado temporal:
Es importante distinguir tres categorías:
Persistente: información guardada en SQLite.
Estado del servidor: información temporal mantenida en memoria, como las sesiones descritas.
Estado del navegador: datos que existen en los objetos JavaScript de la página y que pueden perderse al recargarla.

🔗 14. Integraciones externas

MAI contempla el uso de recursos y servicios externos para complementar la experiencia educativa.

14.1. Spotify Embed:
Permite integrar contenido musical mediante un reproductor embebido.
La integración depende de la disponibilidad del contenido y de las condiciones del servicio externo.

14.2. YouTube:
Se utiliza como fuente de contenido audiovisual y tutoriales relacionados con disciplinas y técnicas marciales.
Una consulta mediante URL no equivale a una integración con la API de YouTube Data.

14.3. Google:
Puede utilizarse para localizar información general relacionada con el tema consultado.

14.4. Wikipedia:
Permite acceder a artículos de referencia introductoria.

14.5. Google Scholar:
Facilita la búsqueda de publicaciones académicas y literatura científica relacionada con las artes marciales, el entrenamiento, la historia y otras materias de interés.

14.6. Internet Archive:
Puede utilizarse para consultar materiales históricos, libros y documentos disponibles en el archivo digital.

14.7. Límites de las integraciones:
Los enlaces y recursos externos dependen de terceros. Su disponibilidad, contenido y condiciones de uso pueden cambiar sin que MAI controle esos cambios.

📊 15. Flujo general del usuario:

flowchart TD
    START(["Inicio"])
    AUTH{"¿Necesita autenticarse?"}
    LOGIN["Inicio de sesión"]
    REGISTER["Registro"]
    HOME["Pantalla principal"]
    LEARN["Espacio de aprendizaje"]
    QUIZ["Cuestionario de preferencias"]
    RECOMMEND["Recomendaciones"]
    TRAIN["Planificación del entrenamiento"]
    RESEARCH["Profundización"]
    END(["Fin de la interacción"])
    START --> AUTH
    AUTH -->|Sí| LOGIN
    AUTH -->|Crear cuenta| REGISTER
    REGISTER --> LOGIN
    LOGIN --> HOME
    AUTH -->|Acceso disponible| HOME
    HOME --> LEARN
    LEARN --> QUIZ
    QUIZ --> RECOMMEND
    LEARN --> TRAIN
    LEARN --> RESEARCH
    RECOMMEND --> END
    TRAIN --> END
    RESEARCH --> END

15.1. Relación entre módulos:

flowchart LR
    APP["app.js"]
    DATA["Catálogo marcial"]
    REC["Motor de recomendaciones"]
    TRAIN["Motor de entrenamiento"]
    LAB["Laboratorio de estructuras"]
    API["API de autenticación"]
    DB[("SQLite")]
    APP --> DATA
    APP --> REC
    DATA --> REC
    APP --> TRAIN
    APP --> LAB
    APP <-->|"HTTP"| API
    API --> DB

15.2. Flujo del cuestionario:

stateDiagram-v2
    [*] --> Inicio
    Inicio --> Respondiendo
    Respondiendo --> Validando
    Validando --> Respondiendo: Faltan respuestas
    Validando --> Calculando: Respuestas válidas
    Calculando --> Ordenando
    Ordenando --> Resultados
    Resultados --> [*]

15.3. Flujo del plan de entrenamiento:

stateDiagram-v2
    [*] --> Configuracion
    Configuracion --> Validacion
    Validacion --> Configuracion: Parámetros inválidos
    Validacion --> Seleccion: Parámetros válidos
    Seleccion --> Construccion
    Construccion --> Revision
    Revision --> Construccion: Ajustar plan
    Revision --> Resultado: Plan validado
    Resultado --> [*]

15.4. Flujo de autenticación:

flowchart TD
    A["Solicitud de autenticación"]
    B["Validar estructura de la solicitud"]
    C{"¿Solicitud válida?"}
    D["Consultar cuenta en SQLite"]
    E{"¿Credenciales válidas?"}
    F["Crear sesión"]
    G["Devolver respuesta satisfactoria"]
    H["Devolver error"]
    I["Actualizar interfaz"]
    A --> B --> C
    C -->|No| H
    C -->|Sí| D --> E
    E -->|No| H
    E -->|Sí| F --> G --> I

15.5. Flujo de investigación

flowchart LR
    U["Usuario"]
    Q["Tema de investigación"]
    APP["Módulo de profundización"]
    LINKS["Consultas y enlaces"]
    EXT["Fuentes externas"]
    RESULT["Información consultada"]
    U --> Q --> APP --> LINKS --> EXT --> RESULT

15.6. Diagrama de datos y almacenamiento:
flowchart TB
    subgraph BROWSER["Navegador"]
        STATE["Estado de interfaz"]
        ENGINES["Motores JavaScript"]
        LABDATA["Estructuras del laboratorio"]
    end
    subgraph SERVER["Servidor Python"]
        ROUTES["Rutas HTTP"]
        SESSIONS["Sesiones en memoria"]
    end
    DATABASE[("SQLite<br/>martialarts.db")]
    STATE --> ENGINES
    STATE --> LABDATA
    STATE <-->|"HTTP / JSON"| ROUTES
    ROUTES --> SESSIONS
    ROUTES --> DATABASE

15.7. Grafo de dependencias del frontend:

flowchart TD
    HTML["index.html"]
    STYLE["styles.css"]
    APP["app.js"]
    CATALOG["martial-arts-data.js"]
    DISC["discipline-engine.js"]
    TRAIN["training-engine.js"]
    HTML --> STYLE
    HTML --> APP
    HTML --> CATALOG
    HTML --> DISC
    HTML --> TRAIN
    APP --> CATALOG
    APP --> DISC
    APP --> TRAIN

🔒 16. Seguridad y limitaciones:

16.1. Protección de credenciales:
Las contraseñas no deben almacenarse directamente en texto plano. La implementación descrita utiliza PBKDF2-HMAC-SHA256 y una sal para su verificación.

16.2. Tokens de sesión:
Las sesiones Bearer en memoria son temporales y pueden perderse cuando se reinicia el servidor.

16.3. Base de datos local:
La base de datos SQLite debe mantenerse fuera del control de versiones cuando contenga información real de usuarios.
El archivo .gitignore excluira los datos privados y otros archivos locales que no deban publicarse.

16.4. Servicios externos:
Los recursos de terceros pueden tener sus propias condiciones, restricciones, mecanismos de seguimiento y políticas de privacidad.

👤 17. Autoría:

Juan Esteban JM
Estudiante UAO & Desarrollador

GitHub: [@juanejm](https://github.com/juanejm)

Repositorio oficial: [MartialArts-Learning-Platform-ES](https://github.com/juanejm/MartialArts-Learning-Platform-ES)