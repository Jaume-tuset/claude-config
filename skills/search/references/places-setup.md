# Clave de Google Places: clic por clic

Para la versión Completa. Da la cantidad de reseñas, el puntaje y hasta 5 reseñas recientes del dueño y de cada competidor que nombra la IA de Google, directo de Google. Sin esto, el dueño lee sus propios números en su perfil, y los números de los competidores salen de los resultados del mapa que devuelve el lector de respuestas (DataForSEO los incluye; SerpApi casi siempre).

Revisado en noviembre de 2026:
- Conseguir una clave: https://developers.google.com/maps/documentation/places/web-service/get-api-key . Necesita un proyecto de Google Cloud con la facturación activada, lo que significa una tarjeta cargada.
- Precio: https://developers.google.com/maps/billing-and-pricing/pricing . Una consulta con reseñas se factura como Text Search Enterprise + Atmosphere: las primeras 1.000 por mes son gratis, después USD 40 cada 1.000.
- Campos: https://developers.google.com/maps/documentation/places/web-service/data-fields . Vuelven como mucho 5 reseñas por lugar, elegidas por relevancia.

**Cuánto cuesta en la práctica.** Una consulta por negocio: el dueño más hasta 11 competidores son 12 consultas por corrida. El renglón `PLACES_MAX_CALLS=900` del archivo de claves frena a esta computadora en 900 por mes, debajo de las 1.000 gratis de Google, así que un descuido no cuesta nada. Solo el dueño lo sube.

Para Claude: un paso por mensaje, esperá el "listo". Si una pantalla se ve distinta, preguntá qué ven.

1. Entrar a https://console.cloud.google.com e iniciar sesión. Si es la primera vez, Google les pide aceptar los términos. Crear un proyecto: clic en el selector de proyectos de arriba, **New project**, cualquier nombre, **Create**, y después elegirlo.
2. Activar la facturación: ir a https://console.cloud.google.com/billing , vincular una cuenta de facturación a este proyecto, o crear una con **Manage billing accounts**. Decilo con claridad: esto pide una tarjeta, y el renglón del paso 5 mantiene el uso dentro de lo gratis.
3. Activar la API: ir a https://console.cloud.google.com/apis/library/places.googleapis.com y hacer clic en **Enable**. Se llama **Places API (New)**.
4. Crear la clave: abrir **Google Maps Platform**, después **Keys & Credentials**, clic en **Create credentials**, después **API key**. En **Select API restrictions**, elegir solo **Places API (New)**. Clic en **Create**, y dejar la clave en pantalla.
5. Corré `setup_state.py keys-file` y pasales el renglón que imprime para abrir el archivo. Ellos sacan el `#` de estos dos renglones, completan la clave, y guardan. No en el chat.

```
GOOGLE_PLACES_KEY=the key from step 4
PLACES_MAX_CALLS=900
```

6. Opcional y prudente: poner una alerta de presupuesto en Google Cloud Billing, en **Budgets and alerts**, de USD 1. Google les manda un mail si alguna vez se cobra algo.
7. Comprobalo. Esta consulta pide solo IDs de lugares, que Google no cobra:

```
<python> <this skill's folder>/scripts/places.py check
```

Si la clave aparece en el chat, decile que la borre en **Keys & Credentials** y cree una nueva.
