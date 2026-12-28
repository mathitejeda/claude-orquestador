# 001: No integrar un grafo de código (por ahora)

- **Fecha:** 2026-12-27
- **Estado:** pospuesto
- **Evaluado:** [CodeGraph](https://github.com/colbymchenry/codegraph) 1.6.7

## Decisión

El plugin sigue explorando con grep y lectura de archivos. En nuestra prueba, el grafo respondió bien las preguntas sobre relaciones entre símbolos, pero no mejoró los aciertos del `explorer` y en total costó un poco más.

## Contexto

La idea era que los agentes consultaran un índice del código en lugar de redescubrirlo en cada corrida.

| Enfoque | Responde bien | Contras |
|---|---|---|
| Base vectorial | "¿dónde se maneja algo parecido a X?" | No sabe quién llama a quién; hay que mantener el índice al día |
| Grafo de código | "¿quién llama a X?, ¿qué rompo si lo cambio?" | Hay que indexar; el análisis estático no ve todo |
| LSP | Definiciones y referencias precisas | Un servidor por lenguaje |

Probamos un grafo porque las preguntas de una orquestación (qué se rompe, qué tareas se pisan) son sobre relaciones. CodeGraph es local, usa SQLite y se puede consultar por CLI. Eso importa porque `explorer` y `reviewer` tienen una lista cerrada de herramientas que incluye Bash, pero no servidores MCP.

No probamos una base vectorial ni LSP.

## Prueba

- **Repo:** [Caddy](https://github.com/caddyserver/caddy), commit `5d7ae8c`: 437 archivos Go, unas 143.000 líneas.
- **Agentes:** 10 `explorer` con Claude Haiku 5.5; 5 preguntas, cada una con y sin grafo, una corrida por caso.
- **Con grafo:** el prompt indicaba consultar primero el CLI y seguir con grep si no alcanzaba.
- **Referencia:** `gopls` 0.25.0 para las relaciones (P1 a P3) y lectura manual del código para P4 y P5.

| Pregunta | grep | grafo |
|---|---|---|
| P1. ¿Quién llama a `ParseNetworkAddress`? | 15/15 | 15/15 |
| P2. ¿Qué tipos implementan `MiddlewareHandler`? | 24/24 | 24/24 |
| P3. ¿Quién llama a `NetworkAddress.Listen`? | 5/5 | 5/5 |
| P4. ¿Cómo llega un `POST /load` a la configuración nueva? | correcta | correcta |
| P5. ¿Cuándo no se comprime una respuesta? | correcta | un error (SSE) |

Tokens, contando cada mensaje una sola vez:

| Pregunta | Modo | Escritura de caché | Lectura de caché | Salida |
|---|---|---:|---:|---:|
| P1 | grep | 13.573 | 29.101 | 4.081 |
| P1 | grafo | 14.348 | 27.685 | 4.791 |
| P2 | grep | 20.434 | 71.724 | 8.093 |
| P2 | grafo | 17.354 | 44.124 | 4.834 |
| P3 | grep | 12.936 | 25.956 | 3.201 |
| P3 | grafo | 11.908 | 14.718 | 2.697 |
| P4 | grep | 20.541 | 79.080 | 4.214 |
| P4 | grafo | 23.906 | 130.805 | 7.535 |
| P5 | grep | 26.788 | 81.708 | 4.418 |
| P5 | grafo | 24.703 | 124.927 | 6.415 |

Costo relativo estimado del grafo, con pesos 1,25 (escritura de caché), 0,1 (lectura de caché) y 5 (salida) respecto de un token de entrada:

- Relaciones (P1 a P3): **~16% menos**
- Flujo y concepto (P4 y P5): **~32% más**
- Total: **~5% más**

## Qué vimos

- **Las relaciones son su fuerte.** El CLI coincidió con `gopls` en P1, P2 y P3.
- **Indexar no fue un problema.** Tardó unos 3 segundos y el índice ocupó 38 MB.
- **En preguntas abiertas se paga doble.** El agente consultó el índice una vez y después siguió con grep.
- **`affected` fue demasiado amplio.** Al cambiar `encode.go` marcó 190 de los 206 archivos de test.
- **Por CLI, el índice no se actualiza solo.** Hay que correr `codegraph sync`; si no, puede faltar un llamador nuevo sin aviso.

## Límites

- Una corrida por caso y un solo repo: diferencias chicas pueden ser ruido.
- Caddy tiene nombres claros, lo que favorece a grep.
- No medimos si `impact` mejora los planes ni si `callers` mejora la revisión final.
- El error de P5 puede ser del modelo y no del grafo.

## Cuándo volver a evaluarlo

- Si las métricas muestran que explorar es una parte importante del costo.
- Si aparecen seguido errores por llamadores olvidados o tareas paralelas que dependían entre sí.
- Si se usa el plugin en repos bastante más grandes o con nombres ambiguos.

En ese caso, conviene empezar por `callers`, `implementations` e `impact`, repetir cada caso varias veces y medir también la planificación y la revisión.
