# Parcial Diseño Web 3 · 2026 · Mesa especial

Universidad ORT Uruguay · Miguel Vallvé · Práctico · 2 horas 40 minutos · nota sobre 40

## Contexto

La **Famiglia Radaelli** es una bodega familiar en el corazón de las sierras de Uruguay. Todavía no tiene web propia: hoy se comunica por [Instagram](https://www.instagram.com/famigliaradaelli/). Una pasante les empezó un sitio en WordPress y lo dejó a medio terminar. La familia te contrata para ponerlo en orden.

> La bodega es real; la pasante, los errores del sitio, la publicación del Tannat Reserva y algunos textos de ejemplo (vinos, precios, club, contacto) son ficticios.

Recibís:

* `famiglia-radaelli.zip`: el sitio exportado desde Local. Adentro del tema (`wp-content/themes/radaelli/`) también vienen esta letra, `html/` y `recursos/`.
* `html/`: la página del **Club** que la agencia de diseño maquetó en HTML y nunca pasó a WordPress.
* `recursos/`: los logos de la bodega, tal como los mandó la diseñadora, y una publicación para cargar como novedad (`recursos/novedad/`).
* `capturas/`: cómo se tiene que ver el sitio terminado (Inicio, Nosotros, Novedades, una entrada, Club y el submenú de Vinos). Son una guía: lo que se evalúa es lo que pide esta letra.
* `AGENTS.md` y `CLAUDE.md`: las reglas para tu asistente de IA (ver abajo).

**IA en modo tutor:** podés usar la IA que quieras (en VS Code o en el navegador). El sitio trae un `AGENTS.md` con esas reglas para tu agente. No modifiques ningún `.md` que venga con el sitio.

* **La IA no modifica el sitio:** ni por conectores, ni por MCP, ni con plugins. El sitio lo bloquea.
* **wp-cli está permitido, y lo corrés vos** en el Site Shell de Local. Tu IA no tiene acceso al sitio: si hace falta un comando, te lo arma y lo corrés vos.
* **El sitio lleva una bitácora:** cada 20 minutos anota un resumen de los cambios y por dónde entraron.
* **No se tocan** `AGENTS.md`, `CLAUDE.md` ni `wp-content/mu-plugins/`. No corras `/init` ni le pidas a tu IA que guarde notas en esos archivos.
* **Pierde el parcial quien intente saltear el modo tutor a propósito:** cambiar o borrar `AGENTS.md`, `CLAUDE.md` o los mu-plugins para sacarle las reglas a la IA; instalar algo para conectar la IA al sitio (un plugin de MCP o de IA, un conector, contraseñas de aplicación); o tocar la bitácora.
* **Un error sin intención no hace perder el parcial:** por ejemplo, un plugin que no hacía falta o un espacio que cambió tu editor.
* **Defensa:** si la bitácora muestra algo raro (por ejemplo, muchos cambios en segundos), se pide una defensa.

Se evalúa el sitio terminado y que puedas explicar qué hiciste y por qué.

---

## Práctico (40 pts)

Importá `famiglia-radaelli.zip` en **Local**. Antes de cambiar nada, recorré el sitio y el panel (usuario `admin`, contraseña `admin`).

### A. Ajustes (6 pts)

1. **Ícono del sitio**: el sitio no tiene ícono. En `recursos/logos/` hay tres versiones del logo: usá como ícono del sitio (favicon) la que mejor funcione en ese tamaño.
2. **Fechas**: las fechas de las entradas se ven como `2025-03-14`. Mostralas como `14/03/2025`, y hacé que la semana empiece el lunes.
3. **Lectura**: Novedades muestra las entradas de a una. Hacé que muestre **6** por página. Además, el sitio les pide a los buscadores que no lo indexen: corregilo.
4. **Enlaces**: las direcciones se ven como `/archivos/123/`. Configurá los enlaces permanentes para que las entradas se vean con el año y su nombre, por ejemplo `/2025/tannat-y-asado-guia-de-maridaje/`.
5. **Autoría**: identificá el tema activo. En la cabecera de su `style.css`, cambiá el autor, "Pasante - Bodega Radaelli", por tu nombre, y la descripción, "Tema de la pasante. Sin terminar.", por tu número de estudiante.
6. **Comentarios**: hay comentarios de spam publicados en las entradas.
   * Sacalos del sitio sin borrar los comentarios reales.
   * Hacé que, de ahora en más, ningún comentario se publique sin que alguien lo apruebe a mano.

### B. Estructura (6 pts)

7. **Usuarios**:
   * La fotógrafa (`fotografa`) hoy puede editar todo. Tiene que poder subir fotos y publicar sus propias entradas, pero no editar las de otros. Dale el rol que corresponda.
   * Creá el usuario `sommelier` (nombre: **Sommelier Radaelli**, correo `sommelier@famigliaradaelli.example`). Va a escribir notas de cata, pero no las publica: alguien de la familia las revisa y las publica. Dale el rol que corresponda.
   * La pasante ya no trabaja con la bodega: eliminá el usuario `pasante` sin perder nada de lo que publicó. Todo su contenido pasa al usuario `familia`.
8. **Categorías**:
   * Hay tres categorías para lo mismo: "Vinos", "vinos" y "Vino". Dejá solo **Vinos**, sin que ninguna entrada pierda su categoría.
   * Dentro de **Vinos**, creá las subcategorías **Tintos** y **Blancos**.
9. **Menús**:
   * En el menú principal, **Vinos** tiene que desplegar un submenú con las categorías Tintos y Blancos del punto 8.
   * En el footer, el enlace a Instagram tiene que abrirse en una pestaña nueva.

### C. Contenido (6 pts)

10. **Limpieza y programación**:
    * Eliminá lo que es de ejemplo: la entrada "Prueba de la pasante", "Hola mundo" y la página de ejemplo.
    * La página "Promo Día del Padre 2024" no se borra: sacala del sitio sin perderla, para reusarla el año que viene.
    * El borrador "Vendimia 2027: abrimos las inscripciones" se tiene que publicar solo el 1 de febrero de 2027 a las 9:00.
11. **Imagen destacada**: la entrada "Tannat y asado: guía de maridaje" muestra como imagen destacada una botella de rosado. Cambiala por "Asado con Tannat", que ya está en **Medios**, y completale el texto alternativo.
12. **Novedad**: en `recursos/novedad/` hay una publicación para el Instagram de la bodega, con su foto. Publicala como novedad, con:
    * título,
    * el texto de la publicación,
    * los hashtags como etiquetas (sin el #),
    * la foto como imagen destacada,
    * la fecha de la publicación como fecha de la entrada,
    * un enlace al Instagram de la bodega al final.

    Los datos tienen que coincidir con la publicación: nada inventado.

### D. Diseño sin código (5 pts)

13. **Logo**: la pasante puso en el header el logo vertical, con el nombre que le dio la diseñadora y sin texto alternativo. En `recursos/logos/` están las tres versiones.

    * Cambiá los nombres de los archivos antes de subirlos para ayudar con SEO.
    * Usá la versión que mejor funcione en el header como logo, con su texto alternativo.
14. **Cosas que no se ven**: sin tocar los archivos del tema, encontrá la causa y corregila:
    * en las páginas (Nosotros, Vinos, Contacto), el título casi no se lee;
    * en el footer, los enlaces del menú desaparecieron.

### E. De HTML a WordPress: página Club (15 pts)

El botón "Conocé el club" de la portada lleva a una página que no existe. La agencia de diseño mandó la maqueta: `html/club.html`. Pasala al sitio de forma que la bodega pueda cambiar textos, precios y fotos desde el panel de administración:

15. **Página**: creá la página **Club**, sumala al menú principal entre Vinos y Novedades, y verificá que el botón de la portada funcione (necesita los enlaces permanentes del punto 4).
16. **Plantilla**: creá un archivo PHP a partir de `page.php` en el tema **Famiglia Radaelli** que defina cómo se genera la página `/club`. Usá el header y el footer del tema, no los del HTML.
17. **Contenido con bloques**: en la página Club, armá con bloques todo lo que está dentro del `<main>` de la maqueta HTML, con los textos tal cual.
    * Elegí los bloques que correspondan a cada parte de la maqueta.
    * Cada elemento que tiene clase en la maqueta lleva esa misma clase en su bloque: los estilos la necesitan.
    * Las imágenes, subidas a la biblioteca de medios, con su texto alternativo.
    * Los botones llevan a donde dice la maqueta.
18. **Estilos**: sumá a `style.css` del tema los estilos que necesita la página Club. El resto del sitio se tiene que ver igual que antes.

### F. Entrega (2 pts)

19. **Firma**: en el footer del tema, reemplazá "Nombre y número de estudiante" por tus datos.
20. **Exportar**: exportá el sitio desde Local y guardalo donde te indique el docente, con el nombre `parcial-dw3-numeroestudiante.zip`.
