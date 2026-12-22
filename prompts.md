# Prompts de la práctica 7

## Prompt 1
- Modelo: Opus 5.6, esfuerzo medio
- Herramienta: Claude Code (claude, en blog-api)
- Texto: Crea en ./ y en ../blog-ai, sin cambiar nada más: un CLAUDE.md con una sola regla propia (blog-api: todo archivo nuevo empieza con un comentario que indique que este repo es dueño del contenido; blog-ai: los campos del contrato público van en español); un hook PostToolUse para Write y Edit que añada a MARCADORES-<repo>.txt en la raíz de su repo fecha, herramienta y ruta, usando rutas absolutas; y una skill marcador-<repo> que diga a qué repo pertenece. El hook debe funcionar aunque el archivo editado esté fuera de su repo, por eso rutas absolutas. Al terminar, lista las rutas de los archivos que has creado en cada repositorio y confirma que no has tocado ningún otro.
- Qué salió: creó 6 piezas (CLAUDE.md, hook y skill en blog-api y en blog-ai), sin tocar otros archivos.

## Prompt 2
- Modelo: Opus 5.6, esfuerzo medio
- Herramienta: Claude Code (claude --add-dir ../blog-ai)
- Texto: Sin ejecutar nada: dime la ruta de cada CLAUDE.md que tienes cargado ahora, qué skills ves y de qué repositorio es cada una, y qué hooks hay activos y de dónde vienen. Si no estás seguro de algo, dilo. Y dime si has terminado tus respuestas con la línea de la regla de la carpeta padre.
- Qué salió: cargó el CLAUDE.md padre y el de blog-api, no el de blog-ai; veía la skill de blog-ai; no sabía qué hooks había. Fue antes de pedir la edición.

## Prompt 3
- Modelo: Opus 5.6, esfuerzo medio
- Herramienta: Claude Code (claude --add-dir ../blog-ai)
- Texto: Añade a ResultadoBusqueda en ../blog-ai/app/esquemas.py un campo con el número de fragmentos coincidentes. Solo ese archivo y con la herramienta de edición.
- Qué salió: añadió el campo con Edit en esquemas.py; propuso cambios extra que no acepté.

## Prompt 4
- Modelo: Opus 5.6, esfuerzo medio
- Herramienta: Claude Code (misma sesión)
- Texto: el mismo de observación del Prompt 2, repetido tras la edición.
- Qué salió: mismo resultado; el CLAUDE.md de blog-ai solo estaba en su contexto porque lo leyó con cat.
