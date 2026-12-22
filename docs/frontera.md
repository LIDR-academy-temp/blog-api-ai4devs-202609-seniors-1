# Frontera de reglas: blog-api y blog-ai

1. Al abrir claude en blog-api con blog-ai añadido, el agente dijo tener cargado: el CLAUDE.md de la carpeta padre (~/blog) y el de blog-api; el CLAUDE.md de blog-ai no se cargó solo (lo leyó con cat al editar un archivo suyo).

2. MARCADORES-blog-api.txt registró una edición de un archivo de blog-ai (esquemas.py); MARCADORES-blog-ai.txt no existe: el hook de blog-ai no gobernó la sesión.
