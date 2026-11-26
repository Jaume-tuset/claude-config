# Conexión al Perfil de Negocio: clic por clic

Para la versión Completa. Le permite a Claude leer el Perfil de Negocio de Google entero, con los números y las fechas de las reseñas, y aplicar un cambio aprobado en la descripción, el link de la web o los horarios. Sin esto, el dueño responde una lista corta a partir de su perfil (`business-profile-by-hand.md`) y pega a mano cada cambio aprobado. No se pierde nada más que velocidad.

**La trampa, dicha con claridad antes de empezar:** Google solo deja que un proyecto use estas APIs después de aprobar un pedido de acceso, y pide que el perfil esté verificado y activo hace 60 días o más. La aprobación puede tardar días y puede ser rechazada. Así que empezá el pedido ahora, seguí hoy con la lista a mano, y sumá la conexión cuando Google diga que sí.

Revisado en noviembre de 2026:
- Pedido de acceso: https://developers.google.com/my-business/content/prereqs . Formulario: https://support.google.com/business/contact/api_default , elegir **Application for Basic API Access**. En Google Cloud, el cupo de la API muestra 0 por minuto hasta que se aprueba, y 300 por minuto una vez aprobado.
- Cambiar un campo: https://developers.google.com/my-business/reference/businessinformation/rest/v1/locations/patch
- Reseñas: https://developers.google.com/my-business/content/review-data
- Inicio de sesión de escritorio: https://developers.google.com/identity/protocols/oauth2/native-app

Para Claude: un paso por mensaje, esperá el "listo". Si una pantalla se ve distinta, preguntá qué ven.

1. Entrar a https://console.cloud.google.com con la cuenta de Google que administra el perfil. Usar el mismo proyecto que la clave de Places si crearon uno, o crear uno nuevo: el selector de proyectos de arriba, **New project**, **Create**, y después elegirlo.
2. Pedir el acceso. Abrir https://support.google.com/business/contact/api_default , elegir **Application for Basic API Access**, y completarlo con este proyecto y su negocio. Lo envían ellos mismos. Google les manda un mail cuando decide.
3. Activar las APIs. En la barra de búsqueda de arriba, buscar y dar **Enable** a cada una: **My Business Account Management API** y **My Business Business Information API**. Después de la aprobación, activar también **Google My Business API**, que lee las reseñas. Si alguna todavía no aparece, es normal antes de la aprobación.
4. Abrir **Google Auth Platform** (escribirlo en la barra de búsqueda). En **Branding**, ponerle un nombre a la app y su mail. En **Audience**, elegir **External** y agregar su propia dirección de Google como usuario de prueba.
5. En **Clients**, clic en **Create client**, elegir **Desktop app**, cualquier nombre, y clic en **Create**. Un recuadro muestra un client ID y un client secret. Dejarlo abierto.
6. Corré `setup_state.py keys-file` y pasales el renglón que imprime para abrir el archivo. Ellos sacan el `#` de estos dos renglones, los completan y guardan. No en el chat.

```
GOOGLE_CLIENT_ID=the client ID
GOOGLE_CLIENT_SECRET=the client secret
```

7. En **Audience**, clic en **Publish app**. Leeles primero la trampa de abajo.
8. Iniciar sesión: `<python> <this skill's folder>/scripts/gbp.py auth` . Una ventana del navegador les pide iniciar sesión y permitir administrar el Perfil de Negocio. Iniciar sesión no cambia nada.
9. Comprobalo: `<python> <this skill's folder>/scripts/gbp.py check` . Antes de la aprobación dice que Google todavía no aprobó el proyecto: marcá la herramienta `later` con una nota, y usá la lista hoy. Después de la aprobación lista sus perfiles con el `--location` y el `--account` a usar.

## La trampa de los 7 días

Mientras el estado de la app sea **Testing**, Google corta el inicio de sesión 7 días después de que lo dan. Hacer clic en **Publish app** en **Audience** lo evita. Google puede avisar entonces, cuando inician sesión, que no verificó esta app. Ese aviso es sobre su propia app, que solo usan ellos, así que pueden seguir por **Advanced**. Si alguna vez no los deja pasar, la lista a mano siempre funciona.

## Qué cambia por acá

Solo tres campos, y solo después de que el dueño apruebe el texto nuevo exacto con su propio código: la descripción (hasta 750 caracteres), el link de la web y los horarios de atención. Google revisa algunas ediciones antes de mostrarlas. Las categorías, los servicios, las fotos, el nombre y la dirección siempre se hacen a mano con los clics que da Claude, porque un cambio equivocado ahí puede dejar el perfil en revisión.
