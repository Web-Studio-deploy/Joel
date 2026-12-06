# Joelwebs
- index.html  → sitio público
- admin.html  → editor (publica en GitHub desde el navegador)
- content/data.js → todo el contenido del sitio
- imagenes/   → cada subcarpeta guarda un tipo de imagen por separado:
  - Logo/       logo.png, logo-oscuro.jpg (modo oscuro) y logo-claro.jpg (modo claro)
  - fondos/     fondo_oscuro.jpg y fondo_claro.jpg
  - planes/     iconos e imágenes de los planes
  - modelos/    imágenes de los modelos
  - portafolio/ imágenes de los trabajos
  - skills/     logos de las skills
- videos/    → logo.mp4 (animación de carga, modo oscuro) y logo-claro.mp4 (modo claro), con sus posters

Colores de toda la página: admin → "Colores de toda la página".
Precio "Planes desde ...": se calcula solo con el plan más barato (admin → Planes).

Cloudflare Pages: conecta este repo, sin comando de build, carpeta de salida "/" (o la carpeta donde esté el sitio).

Estilo: admin → "Estilo y contorno giratorio" (Clásico / Neón cristal) y velocidad del contorno LED (3 s por vuelta; 1.5 = rápido, 5 = lento).

Instalar la app: no hay botón ni archivos extra. El manifiesto se crea dentro de index.html y admin.html, y Chrome ofrece "Instalar app" / "Agregar a pantalla de inicio" desde su menú.


Modo claro / oscuro: el sitio sigue el modo del sistema (y se puede fijar a mano desde el menú). Con él cambian solos el logo, la animación de carga y la imagen de fondo (admin → "Nombre, logo y video": logo y fondo de cada modo).
