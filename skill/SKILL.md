---
name: mobile-design-implementation
description: "Implementa y valida diseños móviles aprobados en React Native/Expo, adaptándolos al proyecto y comprobando navegación, safe areas, teclado, estados funcionales y fidelidad por plataforma. Úsala para llevar mockups/Figma/exportaciones a una app Expo existente o auditar una pantalla nativa contra una referencia aprobada. No la uses para idear solo una dirección visual, crear una web ni levantar un producto full-stack desde cero; coordina con `apple-style-design` para dirección visual y `webdev` para bootstrap/infraestructura."
---

# Mobile Design Implementation

Convierte una especificación visual móvil aprobada en una implementación React Native/Expo que funcione dentro del proyecto existente. La responsabilidad principal es la traducción visual-técnica y su verificación nativa; no sustituye la dirección visual, la configuración de un proyecto nuevo ni un backend.

## Flujo

1. **Confirmar el encargo.** Identifica plataformas, pantallas, flujos y artefacto de referencia. Trabaja con mockups, capturas, Figma/exportaciones o código de diseño proporcionado. Si falta el diseño aprobado, el repositorio Expo o una decisión que cambie navegación/comportamiento, pregunta antes de inferir. No declares exactitud respecto a una referencia inaccesible.
2. **Inspeccionar proyecto y fuentes.** Lee `package.json`, SDK/React Native instalados, navegación, sistema de estilos, tokens, componentes e imágenes existentes. Si el diseño fija una versión/snapshot, usa solo ese snapshot; si falta, detente y explica el bloqueo. Trata nombres, textos y datos del mockup como contenido de ejemplo hasta confirmar qué es producto real. No llames a Sleek ni a APIs de diseño; no solicites ni almacenes claves.
3. **Mapear la app antes de codificar.** Lee el conjunto de pantallas como una experiencia: identifica rutas, tabs, stack, drawer, modales y chrome compartido. Conserva el navegador existente y dibuja cada barra/header compartido una sola vez. Separa estructura visual de contenido/datos y enumera estados de cada flujo. Consulta [la lista de portabilidad nativa](references/native-porting-checklist.md) antes de convertir estilos o navegación.
4. **Implementar dentro del sistema del proyecto.** Mantén lenguaje, componentes y librerías existentes. Extrae tokens de color/tipo/espaciado/radios en el lugar adecuado; adapta propiedades web que React Native no soporte en vez de copiarlas literalmente. No añadas dependencias, descargues fuentes/iconos ni actualices Expo sin explicar necesidad, licencia, coste potencial y pedir aprobación cuando corresponda. Usa `apple-style-design` solo como capa de diseño cuando el usuario la pida o no haya una identidad más específica; no copies Apple ni afirmes afiliación o cumplimiento HIG.
5. **Conectar función, no solo apariencia.** Sustituye placeholders por estado/props/contexto/API ya autorizados; conecta controles, navegación, validación y persistencia existentes. Implementa estados vacío, carga, error y contenido aplicables. No inventes backend, contenido real, rutas o acciones que el diseño no especifica; pregunta o registra el supuesto.
6. **Verificar en los targets disponibles.** Ejecuta checks/builds del proyecto y prueba cada pantalla/flujo en el simulador o dispositivo nativo disponible. Compara con la referencia a tamaño equivalente y revisa teclado, safe areas, orientación/plataforma, accesibilidad y estados. Una web preview o compilación sin ejecución nativa no demuestra el comportamiento de iOS/Android. Usa [el registro de verificación](references/verification-record.md) y etiqueta cada evidencia como estructural, revisión manual o ejecución real.
7. **Entregar sin exagerar.** Resume pantallas/código cambiado, correspondencia con referencias, dependencias añadidas, pruebas y plataformas ejecutadas, limitaciones no verificadas y siguiente decisión. No prometas «100% funcional» ni fidelidad total sin evidencia para todos los flujos y dispositivos del alcance.

## Límites y coordinación

- Si la petición es elegir una dirección visual o criticar un diseño sin implementarlo, usa `apple-style-design`.
- Si falta un proyecto móvil y se necesita crear/configurar la app o su infraestructura, usa `webdev` y sus reglas específicas de Expo antes de construir.
- Si el objetivo es web, no fuerces React Native: deriva a `webdev`.
- Si un mockup depende de API/servicio de pago, cuenta externa o material de derechos inciertos, no lo invoques ni lo añadas; explica la alternativa local y pide aprobación cuando la decisión sea material.
- No guardes tokens, credenciales ni datos de clientes en el paquete o en fixtures. Minimiza/redacta datos personales incluidos en capturas antes de compartirlas.

Consulta [la lista de portabilidad nativa](references/native-porting-checklist.md) durante inspección/implementación y [el registro de verificación](references/verification-record.md) antes de informar resultados.