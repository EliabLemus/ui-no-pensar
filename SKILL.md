---
name: ui-no-pensar
summary: Aplica los frameworks de Steve Krug ("No Me Hagas Pensar") al diseñar UI
description: |
  Skill basada en "Don't Make Me Think" de Steve Krug. Enseña cómo diseñar interfaces que no obliguen al usuario a pensar. Cubre auto-evidencia, diseño para escaneo, jerarquía visual, convenciones, omisión de palabras, navegación y diseño de homepage. Ideal para diseñar UI, escribir copy para Web, y revisar usabilidad.

  Frameworks clave:
  - Tres normas de Krug: No me hagas pensar, ojear no leer, omítanse palabras innecesarias
  - 5 claves de diseño billboard: jerarquía visual, convenciones, zonas definidas, clickeabilidad clara, minimizar ruido
  - Satisficing: primera opción razonable en lugar de óptima
  - Ginger Effect: usuarios solo "escuchan" palabras relevantes
  - Test de bla-bla: identificar texto innecesario

  Uso típico: "Revisa este componente usando frameworks de Krug", "Aplica test de bla-bla a esta copy", "Diseña esta landing para escaneo", "Evalúa jerarquía visual de esta página"
---

# UI - No Me Hagas Pensar

Aplica los frameworks de Steve Krug ("No Me Hagas Pensar") al diseñar UI que sean auto-evidentes, escaneables y usables.

## Frameworks Principales

### Tres Normas de Krug

**1. ¡No me hagas pensar!** (Primera Norma)
- Las páginas deben ser auto-evidentes, obvias, claras
- Usuario debe entender qué es y cómo usarla sin pensar
- Diseña para el usuario menos experto, no para el experto en tu producto
- Ejemplo de aplicación: ¿Entendería mi vecino qué hace esta página en 3 segundos?

**2. Ojear, no leer** (Segunda Norma — Satisficing)
- Los usuarios no leen, escanean buscando palabras/frases clave
- No toman la mejor opción, la primera razonable (satisficing)
- Diseña para "billboard" a 100 km/h, no para lectura cuidadosa
- Ejemplo de aplicación: ¿Puede un usuario encontrar lo que busca sin leer cada palabra?

**3. Omítanse palabras innecesarias** (Tercera Norma)
- Elimina la mitad de las palabras, luego la mitad de lo que queda
- Reduce ruido, realza contenido útil, permite ver más sin scroll
- Aplica a discurso innecesario e instrucciones (no artículos largos)
- Ejemplo de aplicación: Usa "Siguiente" no "Por favor proceda a hacer clic en el botón siguiente"

### 5 Claves de Diseño Billboard
1. **Jerarquía visual clara** — Lo más importante es más prominente (tamaño, peso, color, espacio, posición)
2. **Usar convenciones** — Patrones establecidos que los usuarios ya conocen
3. **Zonas claramente definidas** — Relación lógica = relación visual
4. **Hacer clickeabilidad obvia** — Cursor pointer, hover states, link colors
5. **Minimizar ruido** — Elimina todo que no es esencial

### Frameworks Específicos

**Ginger Effect**
- Como el perro de Far Side, los usuarios solo "escuchan" palabras relevantes para su tarea
- Lo que diseñamos ≠ lo que los usuarios ven
- Diseña pensando: ¿qué buscará mi usuario en esta página?

**Test de Bla-Bla**
- Lee el texto en voz alta; si escuchas "bla-bla-bla" en tu cabeza, es discurso innecesario
- Elimina bienvenida, introducciones, texto preliminar
- Ve directo al contenido

**Trilema de Diseño**
- Opción 1: No innovar en interacción (convenciones) ✅
- Opción 2: Innovar DRAMÁTICAMENTE diferente ✅
- Opción 3: Innovar sutilmente ❌ = confusión

**Señales en la Calle**
- Navegación debe ser como departamento de centro comercial: grande, visible, obvio
- Incluye breadcrumb trail para sitios con profundidad > 2 niveles
- Siempre muestra dónde estás y cómo volver

**Beat the Clock (Homepage)**
- Todos quieren meterse en la homepage = demasiados stakeholders
- Usa "Buscar" no "Enter Keywords"
- División clara entre navegación y contenido
- Test con usuarios para resolver controversias

## Casos de Uso

### Diseñar UI
"Revisa este componente usando frameworks de Krug" → Aplica las tres normas, verifica jerarquía visual, prueba auto-evidencia
"¿Es este botón clickeable?" → Verifica convenciones de clickeability
"¿Hice la jerarquía visual correcta?" → ¿Lo más importante es más prominente?

### Escribir Copy
"Aplica test de bla-bla a esta copy" → Lee en voz alta, elimina lo que suena "bla-bla-bla"
"¿Es esta instrucción lo suficientemente concisa?" → ¿Puedo eliminar la mitad y luego la mitad de lo que queda?
"¿Debería incluir esta introducción?" → Probablemente no — ve directo al contenido

### Diseñar Navegación
"¿Está bien esta navegación?" → ¿Son los nombres convencionales? ¿Es visible? ¿Incluye breadcrumbs?
"¿Dónde debo poner el logo?" → Arriba a la izquierda (convención)
"¿Necesito breadcrumbs?" → Si profundidad > 2 niveles, sí

### Diseñar Homepage
"¿Qué pongo en la homepage?" → Propósito claro + search + navegación convencional + división clara
"¿Debería usar 'Enter Keywords'?" → No, usa "Buscar" o "Search"
"¿Cómo resuelvo conflictos entre stakeholders?" → Test con usuarios, el usuario decide

## Anti-patterns Comunes

- **Nombres clever/ingeniosos**: Usar "RAMA-D-TRAB" en lugar de "Trabajos"
- **Innovación sutil**: Cambios pequeños que no son obviamente diferentes de convenciones
- **Bienvenida al sitio**: "Bienvenido a nuestro fantástico sitio..." (bla-bla-bla)
- **Instrucciones verbosas**: "Por favor proceda a..." (bla-bla-bla)
- **"Enter Keywords"**: Usa "Buscar" universalmente
- **Todo igual importancia**: Sin jerarquía visual
- **Sin breadcrumbs en sitios profundos**: Usuario se pierde

## Conecta Con
- `usability-audit` — Audits más profundos de UX
- `swiftui-core` — Aplicar patrones a SwiftUI
- `focally-ui-audit` — Audits específicos de Focally

## Referencias
- Libro: "Don't Make Me Think" — Steve Krug (2000, 2nd ed 2005)
- Web: www.sensible.com (sitio de Steve Krug)
- Related: Jakob Nielsen's "How Users Read on the Web" (1997)