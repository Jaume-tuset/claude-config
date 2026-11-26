# DataForSEO: clic por clic

Para la versión Completa, como lector de respuestas en vez de SerpApi. Lee las respuestas reales de AI Overview y AI Mode de Google, más los resultados del mapa con el puntaje y la cantidad de reseñas de cada negocio, pagando por uso. Elegir SerpApi o DataForSEO, no los dos.

Revisado en noviembre de 2026:
- Precios y recarga: https://dataforseo.com/pricing . USD 1 de crédito de prueba para cuentas nuevas. La recarga mínima es de USD 50, y el saldo no vence.
- Las AI Overviews vienen con los resultados normales de Google: https://dataforseo.com/pricing/serp/google-organic-serp-api . Modo Live USD 0,002 por búsqueda, más USD 0,002 para cargar una AI Overview que Google arma después de que carga la página (se devuelve cuando no hay ninguna). O sea, hasta USD 0,004 por pregunta.
- AI Mode: https://dataforseo.com/pricing/serp/google-ai-mode-serp-api . Modo Live USD 0,004 por pregunta.
- Los campos que se leen: https://docs.dataforseo.com/v3/serp/google/organic/live/advanced/ y https://docs.dataforseo.com/v3/serp/google/ai_mode/live/advanced/
- Datos de acceso: https://docs.dataforseo.com/v3/auth/

**Cuánto cuesta en la práctica.** 20 preguntas, los dos tipos de respuesta: como mucho USD 0,16. Una revisión de las mismas 20 más adelante: lo mismo de nuevo. El USD 1 de prueba cubre varias corridas.

Para Claude: un paso por mensaje, esperá el "listo".

1. Entrar a https://app.dataforseo.com/register y crear una cuenta gratis. Confirmar el mail.
2. Ir a https://app.dataforseo.com/api-access . Muestra un API login, que es su mail, y un API password. El API password se genera para ellos y no es la contraseña que eligieron. Se muestra durante las primeras 24 horas después del registro; después, un botón **Send by e-mail** lo envía.
3. Corré `setup_state.py keys-file` y pasales el renglón que imprime para abrir el archivo. Ellos sacan el `#` de estos tres renglones, los completan y guardan. No en el chat.

```
DATAFORSEO_LOGIN=the email they signed up with
DATAFORSEO_PASSWORD=the API password from step 2
DATAFORSEO_MAX_USD=2
```

El último renglón es lo máximo que esta computadora puede gastar ahí en un mes calendario. El número lo eligen ellos. Ninguna corrida ni opción lo pasa, y no se compra nada hasta que esté. Claude no lo define.

4. Comprobalo. Esta llamada es gratis y muestra el saldo:

```
<python> <this skill's folder>/scripts/answers.py check --provider dataforseo
```

5. Arrancar con el crédito de prueba. Recargar solo si quieren más, en el mismo panel. Preguntá qué ven ahí; no adivines la pantalla.
