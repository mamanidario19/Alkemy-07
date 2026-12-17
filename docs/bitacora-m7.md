# Bitácora M7 · Antes y después

## Issue ([Issue #1](https://github.com/mamanidario19/Alkemy-07/issues/1))

- **Mi borrador:**
  > Título: Arreglar error de stock en pedidos
  > Descripción: Cuando el comprador pide más unidades que el stock, `POST /api/pedidos` tira un 409 diciendo "Stock insuficiente para el producto 1" y no se entiende qué producto es. Hay que cambiarlo para que muestre el nombre y el stock.
- **Prompt de revisión:**
  ```text
  Revisá este issue como si lo tuvieras que resolver vos. Marcá qué falta para poder reproducirlo y qué frases son ambiguas. No lo reescribas: devolveme una lista de preguntas.
  ```
- **Qué le sumé por la IA:**
  - Especifiqué en el título **qué ocurre y dónde** (*«Error 409 al confirmar pedido (`POST /api/pedidos`) muestra el ID interno en lugar del nombre y stock disponible»*).
  - Agregué **pasos exactos para reproducir** con usuario demo, cooperativa, producto y cantidad concreta (`999` vs stock `5`).
  - Separé claramente **Resultado esperado** (incluyendo el formato exacto del mensaje) y **Resultado obtenido**, y sumé **criterios de aceptación verificables** (incluido el caso de stock `0` y la actualización de tests en `api/tests/pedidos.test.ts`).
- **Qué descarté y por qué:**
  - Descarté la sugerencia de la IA de devolver una lista con *todos* los productos sin stock en un mismo error estructurado (`{ error, faltantes: [...] }`) porque implicaba cambiar el contrato `ErrorRespuesta` en `docs/openapi.yaml` y tocar el frontend `PedidoCarrito.tsx`. Elegí mantener un único propósito chico y sin romper el contrato `{ error }`.

## PR ([Pull Request #2](https://github.com/mamanidario19/Alkemy-07/pull/2))

- **Qué tuve que aclarar para que se entienda sin mí:**
  - Indiqué explícitamente el archivo exacto modificado (`api/data/pedidos.datos.ts`), el antes y después del mensaje `409`, y aclaré que **no cambia el código HTTP ni el contrato `{ error }`** en `docs/openapi.yaml`, por lo que `web/` ya muestra automáticamente el texto mejorado sin cambios en el frontend.
  - Sumé los comandos exactos (`cd api && npm ci`, `npm run lint`, `npm test`, `npm run build`) y la palabra clave `Closes #1` para cerrar automáticamente el issue al mergear.

## Mensaje a Rosa

- **Borrador (con jerga técnica y empezando por el cómo):**
  > Hola Rosa, actualizamos el endpoint `POST /api/pedidos` en el backend para que cuando salte un error HTTP `409 Conflict` por falta de stock ya no devuelva el `productoId` de la base JSON sino el string del nombre y la cantidad disponible en el payload `{ error }`. No tenés que configurar nada en tu cuenta y lo vamos a desplegar seguro mañana a la mañana sin falta.
- **Prompt de edición:**
  ```text
  Marcá toda la jerga técnica y frases confusas en este mensaje para una clienta sin perfil técnico, y avisame si agregué promesas o plazos que no corresponden. No agregues promesas ni plazos nuevos.
  ```
- **Versión final (68 palabras):**
  > Hola Rosa, mejoramos el aviso que ven tus compradores cuando intentan pedir más unidades de las que quedan disponibles. A partir de la próxima actualización, si alguien pide de más, la pantalla le va a mostrar el nombre exacto del producto y cuántas unidades quedan en lugar de un número interno confuso. Así pueden corregir su pedido solos sin frenarse ni escribirte para preguntar. No tenés que hacer nada; el cambio se verá reflejado apenas el equipo apruebe e incorpore esta mejora.
- **Jerga y promesas que saqué:**
  - Saqué: `endpoint POST /api/pedidos`, `backend`, `HTTP 409 Conflict`, `productoId`, `base JSON`, `string`, `payload { error }` y `desplegar`.
  - Saqué la promesa de plazo no acordada (*«seguro mañana a la mañana sin falta»*) y la reemplacé por algo honesto (*«apenas el equipo apruebe e incorpore esta mejora»*).
  - Invertí el orden para arrancar directamente por **qué cambia para Rosa y sus compradores**, y dejé explícito que **no tiene que hacer nada**.
