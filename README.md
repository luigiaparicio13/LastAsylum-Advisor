# Last Asylum Advisor

Guía web interactiva F2P y de alianza para Last Asylum.

## Uso local

Abre `index.html` en un navegador moderno. La guía guarda tus datos en el almacenamiento local de ese navegador. Exporta un JSON para conservar o mover una copia de tus datos.

## Héroes y escuadrones

En **Héroes y escuadrones** empiezas con todos los héroes bloqueados: desbloquéalos manualmente en el inventario antes de añadirlos a uno de los cuatro equipos de cinco plazas. Registra poder, nivel, estrellas, equipo y habilidades. La vista distingue **Formación actual** de **Formación recomendada**, muestra equilibrio de roles y el bonus 4+1 conocido de facción (+15% a vida, ataque y defensa). Las prioridades se pueden reordenar y se guardan junto con el resto de datos locales. En Admin, **Editar imagen** permite asignar una URL HTTPS para cada retrato.

Las recomendaciones de sustitución protegen el Escuadrón 1: la rareza no cuenta como motivo de cambio. Un candidato de los escuadrones secundarios debe igualar o superar al miembro principal de referencia en estrellas o poder registrado; además se muestran el encaje de posición y el efecto sobre la sinergia de facción. Las sustituciones requieren pulsar el botón y se recomienda probarlas primero en Campaña/Exploración o en combates sin riesgo de tropas. Los escuadrones secundarios se consideran equipos de recolección y rallies/refuerzos.

## Publicar con GitHub Pages

1. En GitHub, abre **Settings → Pages**.
2. En **Build and deployment**, selecciona **Deploy from a branch**.
3. Selecciona la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
4. Cuando termine la publicación, GitHub mostrará la URL del sitio en esa misma sección.

La aplicación es estática y no requiere compilación. El PIN de Admin es solo una barrera local del navegador; no sustituye autenticación de servidor.
