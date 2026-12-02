# PRD — Planificador semanal de contenidos

<!-- Qué vas a construir y para quién. Frases cortas alcanzan. Lo que todavía no sepas, dejalo vacío. -->

## Problema
Cada lunes hay que planificar el contenido de redes y blog de una marca. Hoy eso se hace a mano: revisar por separado qué se busca en Google y qué pasó en las noticias de la semana, y recién después decidir qué publicar. Les pasa a las 2 personas del equipo, todas las semanas y por cada marca.

## Quién la usa
Un equipo de 2 personas que gestiona contenido para clientes (marcas). La usan los lunes, al empezar la semana, para planificar.

## Qué tiene que lograr
Que con un tema y un país salga una propuesta de calendario de publicaciones para la semana, basada en lo más buscado en Google y en las noticias de esos días. Funciona si la planificación del lunes lleva bastante menos tiempo y el equipo usa la propuesta como punto de partida.

## Cómo se usa
1. La persona entra con su usuario y contraseña.
2. Elige un cliente (o lo crea) y completa tema y país.
3. La herramienta cruza lo más buscado con las noticias de la semana.
4. Muestra una propuesta de calendario de lunes a domingo para redes y blog.
5. La persona la revisa y la guarda.

## Qué queda afuera
- Publicar automáticamente en redes o en el blog.
- Medir resultados de las publicaciones.
- Más de 2 usuarios.
- Otros idiomas distintos del español (a confirmar).

## Decisiones
<!-- Se completa en el camino: con qué se construye, qué se descartó y por qué. -->
- Es un MVP para probar rápido, con stack sencillo y de bajo costo.
- Hace falta login y una base de datos para guardar la información de los clientes.
- (2026-12-02) Login y base de datos con Supabase, plan gratis para empezar. Pro es USD 25 por mes si hace falta. Se descartó armarlos por separado porque Supabase trae las dos cosas juntas.
- (2026-12-02) Búsquedas de Google: postularse a la API alpha de Google Trends y, mientras tanto, probar un servicio de terceros (SerpApi o DataForSEO). Pendiente verificar precios.
- (2026-12-02) Noticias: Currents, porque permite uso comercial en el plan gratis (con atribución y enlace a la nota). Se descartaron GNews, NewsData.io y NewsAPI por restringir el uso comercial o de producción en el plan gratis.
- (2026-12-02) Cruce y armado del calendario: una API de modelo de lenguaje (puede ser la de Claude), que se paga por uso.
- (2026-12-02) Alojamiento de la web: sin decidir. Hay que confirmar que el plan elegido permita uso comercial.

## Preguntas abiertas
- ¿Qué formato tiene el calendario? (por ejemplo, cuadro de lunes a domingo con día, canal, formato y título)
- ¿Qué canales cubre: Instagram, LinkedIn, TikTok, blog?
- ¿Qué datos de cada cliente se guardan? (nombre de la marca, rubro, tono de voz, país, calendarios anteriores)
- ¿Se guardan y se pueden volver a ver los calendarios pasados, o alcanza con generar uno nuevo cada lunes?
- ¿Cuántas marcas o clientes manejan hoy y en cuántos países?
- ¿Alcanza con español o también hacen falta otros idiomas?
- La API de Google Trends devuelve el interés de búsqueda de términos que le indicamos, no una lista de «lo más buscado». ¿De dónde salen los términos de partida? (por ejemplo, del rubro del cliente o de sugerencias de búsqueda)
- ¿Cada cuánto exportamos los datos de clientes como respaldo? El plan gratis de Supabase no incluye backups y pausa los proyectos tras 1 semana sin uso.
