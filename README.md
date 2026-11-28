# Especificación de diseño

Documentos técnicos que rigen a más de un proyecto de `/home/ldiaz/proyecto/app`. Este directorio es un repositorio git propio: se sigue por su historial y se respalda como se explica abajo.

| Archivo | Función |
|---|---|
| `ESPECIFICACION-TECNICA-BASE.md` | La especificación técnica base (mandamientos M1–M16, módulos, trazabilidad por IDs, grafo de interdependencias del proyecto, ciclo de vida, plantillas). Cada proyecto la adopta declarando su versión. |
| `PLAN-EVALUACION-PROPOSITO.md` | Plan general de evaluación del propósito de un proyecto (reglas PE1–PE12, dimensiones, plantilla del plan e informe); cada proyecto lo instancia en un plan propio. |
| `CHANGELOG.md` | Historial por elemento de estos documentos (política y estado actual; la historia completa está en git). |

## Cómo se adopta

Un proyecto declara en su archivo de instrucciones principal:

```
Base obligatoria: /home/ldiaz/proyecto/app/especificacion/ESPECIFICACION-TECNICA-BASE.md vX.Y · perfil: <nombre> · módulos: <lista> · sha256: <12 hex>
```

Una versión nueva de la especificación no se hereda por arrastre: cada proyecto la adopta cuando migra. Qué versión adopta cada proyecto lo declara él mismo en su línea de adopción (§0 de la especificación), con el `sha256` del texto de esa versión. Las versiones publicadas son los tags anotados `vX.Y` (`git tag -n1 -l 'v*'` muestra el hash de cada una; `git show vX.Y:ESPECIFICACION-TECNICA-BASE.md` recupera su texto). Hay tags de v2.5 en adelante: las versiones anteriores no existen en el historial git.

**Migrar a 2.11 (grafo del proyecto, §4 reglas 16–20).** Quien adopta 2.11 implementa en su proyecto: (1) un grafo propio en su estructura mínima, escrito solo por una herramienta tipada (todo o nada, salida ordenada); (2) el vocabulario cerrado de relaciones, declarado en su `CONFORMIDAD-BASE.md`; (3) la verificación de integridad dentro de su comprobación completa; (4) la consulta de solo lectura, que el agente usa antes de planificar o cambiar y cuyo subgrafo entrega al modelo; (5) el vínculo por uuid y la siembra desde sus documentos; (6) el análisis de impacto citando las aristas entrantes. Lo que ya existía y no se pueda sembrar va a la lista de deuda. La implementación de referencia vive fuera de la especificación: el servidor de conocimiento de `app/viki` ya cumple las reglas 16–20 para los proyectos de su vault (`grafo_registrar`, `grafo_consultar`, `grafo_sembrar`; requisitos `b27aae`, `34c27b`, `0597df`, `29700d`, `f64526` de su documento de requisitos); un proyecto que no use ese vault implementa un equivalente con su propia herramienta. Ningún proyecto la hereda por arrastre: cada uno la adopta al migrar.

## Cómo se cambia

1. Antes de cambiar o mover un documento, buscar quién lo cita (M13), también fuera del repositorio:
   `grep -rIn "especificacion/ESPECIFICACION-TECNICA-BASE\|ESPECIFICACION-TECNICA-BASE.md" /home/ldiaz/proyecto ~/.omp/agent --exclude-dir=.git --exclude-dir=.venv --exclude-dir=node_modules --exclude-dir=sessions --exclude-dir=blobs`
2. Rama propia desde `main` (`git switch main && git switch -c <rama>`), sin upstream `origin/main`; cambio y commit en la rama.
3. Registrar el cambio en `CHANGELOG.md` en el mismo commit (política en su encabezado). Lo valida la prueba de política de historial del proyecto que mantiene estos documentos.
4. Subir la versión en la línea 3 de la especificación y en la tabla de §16 cuando cambia un mandamiento, un módulo, una regla o una plantilla; migrar o avisar a los proyectos que la adoptan.
5. Tras el commit, fijar la versión con un tag anotado que lleve el hash: `git tag -a vX.Y -m "vX.Y sha256:$(git show HEAD:ESPECIFICACION-TECNICA-BASE.md | sha256sum | cut -c1-12)"`. Un tag no se mueve y el texto de una versión publicada no se edita: se sube la versión (§16).

## Respaldo

- **Historial:** git local (`git log`) y remoto `origin` en GitLab: la rama propia sube con `git push -u origin HEAD` y se integra por MR (nunca a `main` directo). Los tags de versión se publican aparte, uno por uno: `git push origin vX.Y` (lo hace el dueño de la credencial).
- **Copia fuera del árbol (M14):** un paquete de git en `~/respaldos/`, que contiene todo el historial en un solo archivo. Se refresca con
  `git bundle create ~/respaldos/especificacion-$(date +%Y%m%d).bundle --all` y se comprueba con `git bundle verify <archivo>`; para restaurar: `git clone <archivo> especificacion`.
- Respaldo hecho el 2026-11-20 (estado inicial): `~/respaldos/especificacion-20261120.bundle`.
- Antes de reemplazar o borrar un documento a mano, copiar a `~/respaldos/` (M14).
