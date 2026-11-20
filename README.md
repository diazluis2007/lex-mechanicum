# Especificación de diseño

Documentos técnicos que rigen a más de un proyecto de `/home/ldiaz/proyecto/app`. Este directorio es un repositorio git propio: se sigue por su historial y se respalda como se explica abajo.

| Archivo | Función |
|---|---|
| `ESPECIFICACION-TECNICA-BASE.md` | La especificación técnica base (mandamientos M1–M16, módulos, trazabilidad por IDs, ciclo de vida, plantillas). Cada proyecto la adopta declarando su versión. |
| `PLAN-EVALUACION-PROPOSITO.md` | Handoff de la evaluación del propósito de c-aprende (tarea cerrada; conserva la regla de trazabilidad para planes derivados). |
| `CHANGELOG.md` | Historial por elemento de estos documentos (política y estado actual; la historia completa está en git). |

## Cómo se adopta

Un proyecto declara en su archivo de instrucciones principal:

```
Base obligatoria: /home/ldiaz/proyecto/app/especificacion/ESPECIFICACION-TECNICA-BASE.md vX.Y · perfil: <nombre> · módulos: <lista>
```

Una versión nueva de la especificación no se hereda por arrastre: cada proyecto la adopta cuando migra. Quién está en qué versión está en el «Estado actual» de `CHANGELOG.md`.

## Cómo se cambia

1. Antes de cambiar o mover un documento, buscar quién lo cita (M13), también fuera del repositorio:
   `grep -rIn "especificacion/ESPECIFICACION-TECNICA-BASE\|ESPECIFICACION-TECNICA-BASE.md" /home/ldiaz/proyecto ~/.omp/agent --exclude-dir=.git --exclude-dir=.venv --exclude-dir=node_modules --exclude-dir=sessions --exclude-dir=blobs`
2. Rama propia desde `main` (`git switch main && git switch -c <rama>`), sin upstream `origin/main`; cambio y commit en la rama.
3. Registrar el cambio en `CHANGELOG.md` en el mismo commit (política en su encabezado). Lo valida `../c-aprende/tests/test-changelog-politica.py`.
4. Subir la versión en la línea 3 de la especificación y en la tabla de §16 cuando cambia un mandamiento, un módulo, una regla o una plantilla; migrar o avisar a los proyectos que la adoptan.

## Respaldo

- **Historial:** git local (`git log`). El remoto lo crea el dueño de la credencial en GitLab; después, desde este directorio: `git remote add origin <url>` y `git push -u origin HEAD` (rama propia; nunca a `main` directo una vez que haya remoto con MR).
- **Copia fuera del árbol (M14):** un paquete de git en `~/respaldos/`, que contiene todo el historial en un solo archivo. Se refresca con
  `git bundle create ~/respaldos/especificacion-$(date +%Y%m%d).bundle --all` y se comprueba con `git bundle verify <archivo>`; para restaurar: `git clone <archivo> especificacion`.
- Respaldo hecho el 2026-11-20 (estado inicial): `~/respaldos/especificacion-20261120.bundle`.
- Antes de reemplazar o borrar un documento a mano, copiar a `~/respaldos/` (M14).
