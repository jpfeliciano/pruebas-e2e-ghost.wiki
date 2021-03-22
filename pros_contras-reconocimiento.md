## Ventajas y desventajas de las herramientas utilizadas para las pruebas de reconocimiento

|Herramienta|Pros|Contras|
|-----------|----|-------|
|Cypress-monkey|<ul><li>Curva de aprendizaje para implementar funcionalidad.</li><li>Útil para detectar casos raros.</li><li>Posibilidad de verificar la adaptabilidad del diseño a diferentes tamaños de pantalla.</li><li>Generar una alta tasa de eventos sobre la interfaz de usuario. </li><li>Ejecución rápida.</li><li>Documentación del API.</li></ul>|<ul><li>Se queda atascado en algunas ventanas o funcionalidades.</li><li>A un desarrollador al que se le reporta la existencia de un error encontrado le puede costar un tiempo considerable entender el defecto y replicarlo.</li><li>El reporte generado no es muy amigable con el usuario final.</li></ul>|
|RIPuppet |<ul><li>Esfuerzo mínimo requerido para ejecutar la herramienta.</li><li>Parametrización del nivel de profundidad.</li><li>El grafo en el reporte de las pruebas y la relación de los errores en cada uno de los nodos facilita la labor del tester.</li><li>Posibilidad de verificar la adaptabilidad del diseño a diferentes tamaños de pantalla.</li></ul>|<ul><li>La implementación usada no ofrece la posibilidad de probar sitios protegidos o que requieran autenticación.</li><li>Curva de aprendizaje para implementar una nueva funcionalidad.</li><li>Cuando el nivel de profundidad es superior a 2, la prueba se demora bastante.</li></ul>|


