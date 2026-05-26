# Chapter 6: Señales en la calle y migas

## Core Idea
Un usuario no utilizará su sitio web si no se siente cómodo al utilizarlo. La navegación es como las señales en un centro comercial — debe ser clara, sencilla y coherente.

## Frameworks Introduced
- **Señales en la calle**: Navegación visible, clara y convencional como señales en centro comercial
  - When to use: Al diseñar cualquier sistema de navegación
  - How: Nombres grandes, ubicación visible, breadcrumb trail, indicaciones en cada pasillo

- **Breadcrumb trail**: Migas de pan que muestran dónde estás y cómo volver
  - When to use: En sitios con múltiples niveles de navegación
  - How: Home > Categoría > Subcategoría > Página actual (clickeables excepto la actual)

## Key Concepts
- **Confianza en navegación**: Si el usuario no puede encontrar lo que busca ni cómo está organizado, no volverá
- **Navegación convencional**: Como señales en centro comercial, ubicadas donde se espera
- **Breadcrumb**: Rastro de migas de pan que muestra el camino recorrido
- **Deshacer fácil**: Si el usuario se equivoca, debe poder corregir sin esfuerzo

## Mental Models
- Los usuarios no memorizan tu sitio; confían en la navegación para encontrar su camino
- Navegación es como mapa: siempre debe mostrar dónde estás y cómo volver
- La confianza = usability; si no saben dónde están, no se quedan

## Anti-patterns
- **Navegación oculta**: Menús que no son obviamente navegación
- **Nombres inventados**: Departamentos con nombres clever que no significan nada para el usuario
- **Sin deshacer**: Usuario hace clic equivocado y no hay forma de volver fácilmente
- **Breadcrumb faltante**: Sitio profundo sin breadcrumbs para saber dónde estás

## Key Takeaways
1. Navegación clara = usuario cómodo = usuario que regresa
2. Usa señales visibles como las de un centro comercial: grandes, obvias, ubicadas convencionalmente
3. Implementa breadcrumbs en sitios con profundidad > 2 niveles
4. Siempre permite al usuario saber dónde está y cómo volver

## Connects To
- **Ch 1**: ¡No me hagas pensar! (navegación clara = sin pensar dónde estás)
- **Ch 3**: Diseño de rótulos (zonas claramente definidas para navegación)
- **Ch 7**: Página principal (el primer paso de la navegación)