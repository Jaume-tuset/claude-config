# SerpApi: clic por clic

Recomendado para la versión Básica. Lee las respuestas reales de AI Overview y AI Mode de Google para las preguntas del dueño, con su propia cuenta. Sin esto (y sin DataForSEO), Claude no puede ver esas respuestas: su propia búsqueda web no muestra el recuadro de IA de Google. El dueño entonces buscaría algunas preguntas a mano y pegaría lo que ve.

Revisado en noviembre de 2026:
- Planes: https://serpapi.com/pricing . Gratis: 250 búsquedas por mes, 50 por hora. Starter: USD 25 por mes por 1.000. Developer: USD 75 por mes por 5.000.
- AI Overviews: https://serpapi.com/ai-overview . Aparecen sobre todo en búsquedas en inglés y en un grupo limitado de países. A veces Google necesita un segundo pedido para traer la AI Overview, que cuenta como una segunda búsqueda.
- AI Mode: https://serpapi.com/google-ai-mode-api
- Qué cuenta: https://serpapi.com/faq/general/do-you-charge-for-cached-searches . Solo cuentan las búsquedas exitosas. Las repeticiones en caché de la misma búsqueda dentro de una hora son gratis.
- Chequeo de cuenta: https://serpapi.com/account-api

**Hasta dónde llega el plan gratis.** Cada pregunta usa hasta 3 búsquedas: 1 o 2 para la AI Overview y 1 para AI Mode. Así que 250 por mes alcanzan para unas 80 lecturas de preguntas: una primera corrida de 20 preguntas y algunas revisiones. `answers.py estimate` muestra lo máximo que puede usar una corrida antes de correr nada.

Para Claude: un paso por mensaje, esperá el "listo". Si una pantalla se ve distinta, preguntá qué ven.

1. Entrar a https://serpapi.com/users/sign_up y crear una cuenta gratis. Pueden entrar con Google. Confirmar el mail si lo pide, y verificar el teléfono si lo pide.
2. Una vez adentro, ir a https://serpapi.com/manage-api-key . La página muestra **Your Private API Key**. Dejarla abierta.
3. Corré `setup_state.py keys-file` y pasales el renglón que imprime para abrir el archivo. Ellos sacan el `#` de estos dos renglones, pegan la clave después del primer `=`, y guardan. No en el chat.

```
SERPAPI_KEY=the private API key from step 2
SERPAPI_MAX_SEARCHES=250
```

El segundo renglón es lo máximo que va a usar esta computadora en un mes calendario. 250 coincide con el plan gratis. Si pagan un plan más grande, lo suben ellos mismos.

4. Comprobalo:

```
<python> <this skill's folder>/scripts/answers.py check --provider serpapi
```

Nombra el plan y las búsquedas que quedan. Lee su cuenta, no Google, así que no corre ninguna búsqueda.

Si la clave llega a aparecer en el chat, decile que la reemplace: preguntá qué ve en esa misma página para crear una clave nueva, y si no hay forma ahí, que contacte a SerpApi. Después la clave nueva va en el archivo.
