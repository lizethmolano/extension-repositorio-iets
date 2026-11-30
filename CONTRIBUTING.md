# Guía de Buenas Prácticas y Flujo de Trabajo en Git – IETS

Este documento establece las directrices y estándares oficiales para el control de versiones, nomenclatura de ramas, formato de confirmaciones (commits) y ciclo de vida de Pull Requests en los proyectos del **Instituto de Evaluación Tecnológica en Salud (IETS)**.

---

## 1. Diagnóstico de Problemas Comunes

Con el objetivo de garantizar la trazabilidad, estabilidad y rapidez en los despliegues, este estándar previene las siguientes prácticas perjudiciales:

* **Commits ambiguos o genéricos:** Mensajes como `"cambios"`, `"fix 2"` o `"actualización"` impiden auditar o rastrear qué se modificó.
* **Subidas directas a la rama principal (`main`):** Hacer push sin pruebas o revisiones incrementa el riesgo de romper ambientes productivos.
* **Ramas eternas desactualizadas:** Ramas que duran semanas o meses sin sincronizarse con `main` generan conflictos complejos de resolver.
* **Falta de visibilidad:** Ausencia de descripciones claras sobre el estado y alcance de cada desarrollo.

---

## 2. Estrategia y Nomenclatura de Ramas (GitHub Flow Adaptado)

* **`main` (o `master`):**
  * Representa el código 100% estable, probado y listo para producción.
  * **Regla de oro:** Nadie hace `push` directo a `main`. Todos los cambios entran exclusivamente a través de Pull Requests (PR) aprobados.
* **`develop` / `staging`:**
  * Rama de integración y pruebas previas para proyectos grandes que involucren trabajo colaborativo en equipo.
* **Ramas de trabajo temporales:**
  * Nacen siempre a partir de la rama principal actualizada.
  * Se eliminan de inmediato una vez aprobado y fusionado el Pull Request.
  * Deben utilizar estrictamente los prefijos estándar:
    * `feat/<nombre-corto>`: Nuevas funcionalidades (ej. `feat/saneamiento-autores`).
    * `fix/<nombre-corto>`: Corrección de errores en desarrollo o pruebas (ej. `fix/error-parseo-pdf`).
    * `hotfix/<nombre-corto>`: Corrección urgente sobre producción (ej. `hotfix/caida-api-token`).
    * `chore/<nombre-corto>` o `refactor/<nombre-corto>`: Tareas de configuración, mantenimiento de dependencias, limpieza o reestructuración de código sin alterar la funcionalidad.

---

## 3. Anatomía de un Buen Commit (Conventional Commits)

Cada commit debe ser **atómico** (representar un único cambio lógico verificable). Se adopta el estándar **Conventional Commits**:

```text
tipo(alcance): descripción corta en imperativo
```

* **tipo:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.
* **alcance (opcional pero recomendado):** Área, módulo o componente afectado (ej. `usuarios`, `extraccion`, `api`, `auth`).
* **descripción:** Mensaje claro, en minúsculas y redactado en tiempo imperativo (describiendo qué hace el commit al aplicarse).

**Ejemplo:**
```bash
git commit -m "feat(usuarios): agregar endpoint de exportacion a excel"
```

---

## 4. Flujo de Trabajo: Individual vs. En Equipo

### Escenario A: Un desarrollador en su proyecto
1. Crear una rama temporal con prefijo `feat/` desde `main` actualizado.
2. Realizar commits atómicos frecuentes como respaldo en la nube (`git push origin feat/<nombre>`).
3. Abrir el Pull Request hacia `main`, verificando que las validaciones y pruebas automáticas pasen con éxito antes del Merge.

### Escenario B: Varios desarrolladores en el mismo repositorio
1. Cada desarrollador trabaja exclusivamente en su propia rama temporal.
2. **Sincronización diaria obligatoria:** Traer los cambios de la rama base (`main`) a la rama local antes de iniciar la jornada y antes de abrir un PR:
   ```bash
   git pull origin main --rebase
   # o alternativamente:
   git merge main
   ```
3. Abrir el PR y solicitar la revisión obligatoria por parte de un compañero (*Code Reviewer*).
4. Proceder con **Squash and Merge** o **Merge** una vez obtenida la aprobación.

---

## 5. Ciclo de Vida del Pull Request (PR) y Cheat Sheet de Comandos

El Pull Request es el filtro de calidad institucional y se compone de 4 pasos:

1. **Actualizar y probar:** Validar que la rama local compile y pase pruebas sin errores.
2. **Crear el PR documentado:** Explicar brevemente qué se hizo, por qué y cómo probarlo (adjuntar capturas si hay cambios visuales).
3. **Code Review:** Revisión por un compañero verificando legibilidad, seguridad y cumplimiento de estándares.
4. **Merge y eliminación:** Fusión hacia la rama principal y borrado inmediato de la rama temporal.

### 📋 Cheat Sheet de Comandos del Día a Día

```bash
# 1. Iniciar el día sincronizando la rama principal
git checkout main
git pull origin main

# 2. Crear una nueva rama de trabajo temporal
git checkout -b feat/nombre-funcionalidad

# 3. Guardar cambios de forma atómica bajo Conventional Commits
git add .
git commit -m "feat(modulo): descripcion clara del cambio"

# 4. Sincronizar cambios de main antes de subir la rama
git fetch origin
git merge origin/main

# 5. Subir la rama temporal al repositorio remoto
git push -u origin feat/nombre-funcionalidad

# 6. Una vez aprobado y fusionado el PR en la plataforma web, limpiar localmente:
git checkout main
git pull origin main
git branch -d feat/nombre-funcionalidad
```

---

## 6. Acuerdos del Equipo

1. **Protección de `main`:** Configurar regla de protección de rama en todos los repositorios activos de GitHub/GitLab del IETS (bloqueo de push directo y requerimiento de PR).
2. **Adopción inmediata:** Uso estricto de la nomenclatura de ramas (`feat/`, `fix/`, `hotfix/`, etc.) y de la estructura Conventional Commits.
3. **Cero conflictos y descripción obligatoria:** Ningún PR se aprueba si presenta conflictos pendientes con la rama base o carece de una descripción mínima que justifique el cambio.
4. **Higiene del repositorio:** Eliminación semanal sistemática de ramas remotas y locales ya fusionadas.
