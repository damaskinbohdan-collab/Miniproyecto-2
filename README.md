Galería de Videojuegos de Nintendo Switch

Este proyecto es una página web estática creada con HTML5 y CSS3. Consiste en una galería visual de doce videojuegos de Nintendo Switch donde se pueden consultar sus portadas, fichas técnicas individuales, el proceso de creación de la web y las fuentes de referencia utilizadas.

Contenido del proyecto

Página principal (index.html): Muestra una galería con 12 videojuegos organizados en dos filas mediante Flexbox. Cada tarjeta incluye la portada del juego y el diseño de su cartucho superpuesto utilizando posicionamiento absoluto y z-index.

Fichas individuales (detalls/imagen1.html - imagen12.html): Al hacer clic en una portada se abre su página correspondiente en una nueva pestaña. Cada ficha contiene una imagen de mayor tamaño, una breve descripción y tablas con datos como el desarrollador, género, fecha de lanzamiento, plataformas, idiomas, número de jugadores y duración aproximada.

¿Cómo se ha hecho? (como-se-ha-hecho.html): Explica las herramientas empleadas, el proceso de desarrollo del trabajo, las decisiones visuales inspiradas en los colores de Nintendo y la organización del código.

Referencias (referencias.html): Recopila todos los enlaces de las imágenes de las portadas, los cartuchos y las páginas web de donde se ha sacado la información.

Estilos (styles.css): Archivo CSS externo que define todo el diseño visual, la estructura con Flexbox y los colores de todas las páginas del sitio.

Tecnologías utilizadas

HTML5: Para la estructura semántica y el contenido de las páginas.

CSS3: Para el diseño visual, posicionamiento de elementos y maquetación con Flexbox.

Visual Studio Code: Editor utilizado para escribir y organizar el código.

Estructura de archivos

├── index.html               # Página principal con la galería
├── como-se-ha-hecho.html    # Explicación del proceso de trabajo
├── referencias.html         # Enlaces de imágenes y fuentes
├── styles.css               # Hoja de estilos principal
├── README.md                # Información del proyecto
├── detalls/                 # Páginas individuales de cada juego (imagen1.html - imagen12.html)
└── img/
    └── thumbnails/          # Imágenes de portadas, cartuchos e icono de la pestaña
