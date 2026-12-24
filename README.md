# Cyber_security
Noticias de ciberseguridad en español e inglés, con el tema y el tipo de fuente indicados.

**Web:** https://yowahesp.github.io/Cyber_security/

## Cómo funciona
- Todo está en `index.html`, sin dependencias ni compilación.
- Las noticias llegan a través del Worker propio `noticias-proxy` (Cloudflare), que guarda las claves de GNews y NewsAPI. **En este repositorio no debe haber ninguna clave.**
- Solo se descarga el idioma que se está viendo. Cada fuente se guarda 30 minutos en el navegador; si una deja de responder, se muestran sus últimas noticias guardadas (máximo 7 días) y se avisa en «Fuentes activas».
- Con la página abierta busca novedades cada 30 minutos y avisa con un botón; no mueve ni borra lo que se está leyendo.

## Filtro temático
Compara palabras completas y sin tildes. Cada término inequívoco (`fuerte`) suma 4 puntos en el titular y 2 en el resumen; cada término ambiguo (`debil`), 2 y 1. La prensa necesita al menos un término inequívoco, 4 puntos y que el titular trate del tema; se descartan ofertas, guías de compra, ficción y bolsa (`RUIDO`). En los medios especializados se quitan pódcast, seminarios y publicidad (`RELLENO`).

Los temas se definen en `TEMAS`. «Explotación activa» (`EXPLOTADA`) solo aparece cuando el propio texto dice que el fallo ya se está aprovechando.

Al cambiar el filtro hay que subir el número de `CACHE_PRE`.

## Añadir o quitar una fuente
Se edita la constante `FUENTES`. El dominio tiene que estar en la lista `ALLOWED_FEED_HOSTS` del Worker.

| Campo | Significado |
|---|---|
| `min` | Puntuación temática mínima (0 = se acepta todo) |
| `titular` | El titular tiene que mencionar el tema |
| `dias` | Antigüedad máxima (30 si no se indica) |
| `max` | Tope de noticias de esa fuente (12 si no se indica) |
