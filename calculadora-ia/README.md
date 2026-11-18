# Calculadora IA · Free Fire

Clon autónomo de la calculadora del panel admin de Aliens Tournaments. No depende de Supabase, del login ni del resto del sitio: copia esta carpeta al otro proyecto y abre `index.html`.

## Archivos

| Archivo | Qué es |
| --- | --- |
| `index.html` | Interfaz y estilos (misma apariencia que el panel admin). |
| `app.js` | Lógica de la interfaz: lectura de capturas con Claude, revisión, emparejado y aplicación. |
| `calculator.js` | Motor `FFCalculator.calculate(roster, lobby, rooms)`. Copia idéntica del original. |
| `core.js` | Ayudas mínimas (`placementPoints`, `total`, `sortRows`, `esc`) extraídas de `base/common.js`. |
| `tests/` | Pruebas del motor con las capturas revisadas a mano. |

## Uso

1. Guarda tu API Key de Anthropic (queda en `localStorage` de ese navegador).
2. Escribe el equipo de cada casilla (1–12) y el número de salas.
3. Sube 3 capturas del lobby y 1 o 2 capturas de resultados por sala.
4. Pulsa **Calcular resultados**, revisa puestos, kills y emparejamientos, y pulsa **Aplicar resultados**.

Puntos por puesto del 1.º al 12.º: 12, 9, 8, 7, 6, 5, 4, 3, 2, 1, 0, 0. Cada kill suma 1 punto.

## Diferencias con el original

- El grupo destino ya no viene de Supabase: los equipos por casilla, el número de salas y los puntos se guardan en `localStorage` (`ffcalc_group`).
- "Aplicar resultados" escribe en la **Tabla del grupo** de la misma página en vez de en el torneo.
- La clave se guarda como `ffcalc_ai_key` (antes `prc_ai_key`).

## Integrarla en otro proyecto

```js
// Cargar un grupo propio (12 filas, en orden de casilla)
FFCalculatorApp.setGroup({
  rooms: 2,
  rows: equipos.map((e, i) => ({ id: e.id, team: e.nombre, kills: 0, placement: 0, penalty: 0 })),
});

// Recibir los resultados cuando se aplican
document.addEventListener("ffcalc:applied", (event) => {
  console.log(event.detail); // { rooms, rows: [{ slot, team, kills, placement, penalty, total }], details }
});

FFCalculatorApp.getStandings(); // la misma tabla, en cualquier momento
```

Para usar solo el motor, carga `core.js` y `calculator.js` y llama a `FFCalculator.calculate(roster, lobby, rooms)`.

El modelo se cambia en la constante `MODEL` al inicio de `app.js`.

## Pruebas

```bash
node --test tests/
```

## Nota de seguridad

La API Key se envía desde el navegador directamente a `api.anthropic.com`. Sirve para una herramienta interna; si la página va a ser pública, mueve la llamada a un backend propio.
