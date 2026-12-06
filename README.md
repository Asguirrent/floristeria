# La Floristería

Una floristería en una sola página web. Eliges las flores y el color de cada una, el papel, la cinta y el mensaje, y el ramo se arma con animación: crecen los tallos, aparecen las flores una por una, se envuelve, se amarra la cinta y la carta se escribe letra por letra.

Todas las flores están dibujadas con código en `<canvas>`, en estilo de lámina botánica: aguadas de color, venas finas y contorno de tinta. No usa imágenes ni librerías.

## Qué trae

- **15 flores:** girasol, margarita, rosa, peonía, amapola, anémona, ranúnculo, tulipán, lirio, dalia, crisantemo, gerbera, cosmos, clavel y hortensia.
- **4 rellenos:** velo de novia, lavanda, dedalera y delfinio.
- **5 follajes:** eucalipto, helecho, olivo, ruscus y pampa.
- Cinco fondos (lámina, herbario, acuarela, noche con luciérnagas y luz de ventana con sombra de hojas).
- Papel en tres formas (cono, abanico y doble papel) y cinco lazos (moño, moño doble, colas largas, moño plano y cordel), con colores sugeridos y un selector para cualquier color.
- Mensajes listos para elegir, o uno propio.
- Guardar el ramo como imagen PNG y compartirlo con un enlace.

## Cómo verla

Abre `index.html` en el navegador. No necesita instalar nada.

Para publicarla con GitHub Pages: en el repo, ve a **Settings → Pages**, elige la rama `main` y la carpeta `/ (root)`. La página queda en `https://<usuario>.github.io/floristeria/`.

## Cómo se comparte un ramo

El ramo completo (flores, colores, papel, cinta y mensaje) se guarda en la dirección de la página, después de `#r-`. Quien abra ese enlace ve el ramo armándose. No hay servidor ni base de datos.

## Cambiar textos y opciones

Al inicio del `<script>` en `index.html` está el bloque `CONFIG`:

- `nombreTienda` y `titulo`: el nombre de la tienda y la palabra grande de la portada.
- `mensajes`: la lista de mensajes que se pueden elegir. Cada uno es `["Título corto", "Texto de la carta"]`.
- `papeles` y `cintas`: los colores sugeridos.
- `formasPapel`, `lazos` y `fondos`: las formas de envolver, de amarrar y los fondos que aparecen para elegir.
- `ramoGuia`: el ramo que se carga con el botón "Ramo de la guía".
- `ramoPortada`: las flores del ramo de la portada.

Las flores están en `TIPOS` (nombre, significado, tamaño y colores). Cómo se pinta cada una está en `PINTA` (flores) y `RAMA` (rellenos y follaje).

## Créditos

Inspirada en la guía "Florece en código" de Shaps. El código y los dibujos de este repo son propios.
