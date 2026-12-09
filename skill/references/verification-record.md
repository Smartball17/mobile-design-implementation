# Registro de verificación móvil

Usar solo secciones que apliquen al alcance; dejar visible lo que no se pudo ejecutar.

## Alcance

- Proyecto/versión de código:
- Pantallas y flujos incluidos/excluidos:
- Fuente visual y snapshot:
- Plataformas, dispositivo/emulador, OS y tamaños:

## Casos

| Caso | Entrada/acción | Resultado esperado | Resultado observado | Evidencia | Estado |
|---|---|---|---|---|---|
| Normal | Flujo principal de cada pantalla |  |  | Build, captura, test o traza |  |
| Límite | Ancho/alto, texto largo, teclado, lista vacía/única o borde elegido |  |  |  |  |
| Negativo | Entrada inválida, error/cancelación o ruta no solicitada |  |  |  |  |
| Privacidad/permisos/coste | Solo si aplica; si no, explicar por qué |  |  |  |  |

## Clasificar la evidencia

- **Estructural:** validador, typecheck, lint, test de unidad o build. No prueba render/uso real.
- **Revisión manual:** lectura de código, diff, accesibilidad visual o comparación de capturas. Indicar el entorno.
- **Ejecución real:** interacción en simulador/dispositivo nativo. Anotar modelo/plataforma y flujo que se completó.
- **No probado:** plataforma, gesto, teclado, permiso o dispositivo que no estuvo disponible.

Una ejecución en iOS no prueba Android (ni al revés); una web preview no prueba safe areas, teclado ni render nativo. No extrapolar un viewport a todos los teléfonos.

## Resumen de entrega

- Código/archivos cambiados:
- Diferencias visuales aceptadas y motivo:
- Dependencias/activos añadidos y licencias:
- Fallos abiertos y limitaciones:
- Siguiente acción humana:

No afirmar cobertura total, conformidad HIG, accesibilidad completa o “100% funcional” salvo que cada requisito definido tenga evidencia suficiente en todos los targets acordados.