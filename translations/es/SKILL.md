---
name: supervisar-codex
description: Dirige a Codex CLI (OpenAI) como ejecutor del trabajo pesado de programación mientras Claude actúa como supervisor que planifica, redacta prompts autónomos, revisa cada entrega, ejecuta pruebas, comprueba visualmente, hace los commits y decide el siguiente paso. Úsala cuando el usuario pida "supervisa a Codex", "dale los prompts a Codex", "que Codex lo haga y tú revisa", "dirige a Codex de forma autónoma", o quiera repartir un proyecto largo entre Claude (control de calidad) y Codex/ChatGPT (implementación), aunque no diga la palabra "skill" ni mencione codex exec.
---

# Supervisar a Codex

Reparto de papeles: **Codex implementa, Claude supervisa.** Claude no escribe el grueso del código. Convierte lo que quiere el usuario en tareas autónomas y bien delimitadas, se las entrega a Codex por la línea de comandos, revisa con sus propios ojos lo que vuelve y solo entonces lo da por bueno. El valor de Claude está en la revisión independiente: Codex informa de sus resultados, pero ese informe no es una prueba.

## 1. Preparar el terreno

1. **Localiza el CLI de Codex.** Prueba `codex --version`. En Windows, si está instalado como app de la Tienda, el binario suele estar en `C:\Program Files\WindowsApps\OpenAI.Codex_*\app\resources\codex.exe` (búscalo con `Get-Process codex | Select Path` o listando esa carpeta). Comprueba `codex exec --help`.
2. **¿Hay otra sesión de Codex trabajando en la carpeta?** Mira las fechas de modificación recientes y los procesos. Si alguien edita ahora, no lances otra ejecución ni edites tú: dos escritores sobre los mismos archivos se pisan.
3. **Control de versiones antes de nada.** Si no hay git, créalo tú con un `.gitignore` que excluya artefactos pesados y secretos (claves, JSON de OAuth, imágenes de disco, `dist/`, `.venv/`) y haz un commit inicial. El sandbox `workspace-write` de Codex deja `.git` en solo lectura, así que **los commits los hace el supervisor** después de revisar cada entrega. Eso además convierte cada commit en un sello de "revisado".
4. **Dependencias que necesitan red** (pip, npm): el sandbox de Codex suele no tener red. Instálalas tú en un entorno del proyecto (por ejemplo `.venv`) y dile a Codex que lo use.
5. Guarda prompts e informes fuera del repositorio, en tu carpeta temporal: `codex/p1.txt`, `codex/r1.md`, `codex/log1.txt`.

## 2. Redactar cada prompt

Un prompt por tarea coherente, de 20 a 60 minutos de trabajo de Codex. Plantilla:

```text
Trabajas de forma autónoma en <PROYECTO> (<ruta>). Un supervisor revisará tu trabajo al terminar,
así que no hagas preguntas: toma decisiones reversibles y documéntalas. Sigue AGENTS.md.
NO ejecutes comandos git que escriban: el supervisor hará los commits. Usa <entorno/intérprete>.

Tarea N · <título>
<contexto: qué existe ya, qué falló, evidencia concreta (mensajes de error, medidas, capturas)>
1. <requisito verificable>
2. ...
Restricciones: <seguridad, solo lectura, no borrar X sin listarlo antes, sin dependencias nuevas...>
Pruebas: <qué pruebas añadir y qué casos; ejecuta la suite completa con <comando>>

Mensaje final: resumen en español, archivos creados/modificados, resultado exacto de las pruebas y pendientes.
```

Claves que marcan la diferencia:
- **Requisitos comprobables**, no deseos: "la columna Estado se ve completa a 900 px sin scroll horizontal" en vez de "mejora la tabla".
- **Incluye la evidencia** cuando corriges algo: el error literal, la ruta, el dispositivo, lo que viste. Codex no estuvo en la conversación.
- **Pide un modo demostración** (`?demo=1` con datos simulados) para cualquier interfaz: así el supervisor puede revisarla en un navegador sin hardware.
- **Pide autotests ejecutables** (`app --autotest`, construir y abrir el ejecutable) además de pruebas unitarias.
- **Lo destructivo, siempre listado y no ejecutado**: "propón qué borrar en docs/LIMPIEZA.md; no borres nada".
- Acumula las observaciones de tu revisión como un apartado "Correcciones de la revisión" en el siguiente prompt.

## 3. Lanzar

```powershell
$c = "<ruta a codex.exe>"; $d = "<carpeta de prompts>"
Get-Content -Raw -Encoding utf8 "$d\p3.txt" |
  & $c exec -C <ruta-proyecto> -s workspace-write --color never -o "$d\r3.md" - *> "$d\log3.txt"
```

Ejecútalo **en segundo plano** y espera la notificación; no hagas sondeos constantes. Una sola ejecución de Codex a la vez por carpeta. No uses `--dangerously-bypass-approvals-and-sandbox` ni `danger-full-access`: si el sandbox bloquea algo legítimo (git, red), hazlo tú. Si la primera ejecución informa de que "no pudo ejecutar comandos", lanza una prueba mínima (`codex exec ... "ejecuta python --version y dime la salida"`) para separar un fallo del sandbox de un fallo de la tarea.

Mientras Codex trabaja, redacta el siguiente prompt y avisa al usuario en una o dos frases de en qué va.

## 4. Revisar cada entrega (la parte importante)

Nunca des por buena una tarea solo por el informe. En este orden:

1. **Lee el informe** (`r3.md`) y `git status --short` / `git diff --stat`: ¿tocó lo que debía y nada más?
2. **Revisa el código de riesgo** con `git diff` en las partes delicadas: seguridad (construcción de comandos, rutas, credenciales en registros), manejo de errores, operaciones destructivas.
3. **Comprueba las afirmaciones de forma independiente** cuando puedas: si dice "XXH3 propio idéntico a la biblioteca", compáralo tú contra la referencia; si dice "5,7× más rápido", mira cómo lo midió.
4. **Ejecuta tú la suite completa.** El entorno de Codex y el del usuario difieren (permisos, GPU, rutas).
5. **Comprueba en el entorno real**: abre la app o el ejecutable con el usuario real (`--autotest`). Lo que pasa en el sandbox no garantiza que pase fuera, y al revés: Codex pudo necesitar parches solo de laboratorio que no deben llegar al producto.
6. **Revisión visual** de las interfaces en el navegador (modo demostración) a varios tamaños y en tema claro y oscuro, recorriendo el flujo completo. Busca jerarquía pobre, estados vacíos de texto suelto, columnas cortadas, scroll horizontal o inconsistencias entre vistas.
7. Si todo está bien: **commit** con un mensaje que diga qué se hizo. Si no: un prompt corto de correcciones antes de avanzar.

## 5. Pruebas físicas del usuario

Las pruebas simuladas no sustituyen el hardware real. Lo que se aprendió al hacerlo:
- Cuando el usuario prueba y algo falla, **diagnostica tú directamente**: reproduce con un script mínimo que use el propio código del proyecto, lee los errores reales y separa "fallo del programa" de "fallo del entorno".
- **Procesos sobrantes** de las ejecuciones de Codex (servidores adb, emuladores, servidores de desarrollo) pueden bloquear recursos al usuario. Búscalos y ciérralos.
- Un **arreglo urgente de pocas líneas** que bloquea al usuario puedes hacerlo tú, con su prueba y su commit; después díselo a Codex en el siguiente prompt para que busque fallos parecidos. El trabajo grande sigue yendo a Codex.
- Las pruebas que daban por buena una suposición falsa también se corrigen: un test verde puede estar afirmando el error.

## 6. Comunicación con el usuario

- Habla en el idioma y el nivel del usuario; explica en lenguaje llano qué se hizo, qué se comprobó y qué no.
- Tras cada etapa: qué hizo Codex, qué verificaste tú (y cómo), qué queda y qué viene después.
- Separa siempre **implementado**, **simulado** y **verificado en el mundo real**.
- Pregunta solo decisiones que de verdad son del usuario (alcance, gasto, algo irreversible). Lo rutinario y reversible decídelo y documéntalo.
- Si el usuario se va y pide cerrar algo al terminar (por ejemplo apagar el equipo), avisa antes de lo que eso interrumpirá.
