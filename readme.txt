EJERCICIO 1 – PRUEBA DE CARGA EN JMETER
---------------------------------------

OBJETIVO:
Evaluar el rendimiento del servicio de autenticación:
https://fakestoreapi.com/auth/login

REQUISITOS DE SOFTWARE:
• Apache JMeter 5.6.3
• Java JDK 11 o superior
• Sistema operativo: Windows 10/11 o Linux
• Conexión estable a Internet

CRITERIOS DE ACEPTACIÓN:
• Alcanzar al menos 20 TPS (transacciones por segundo)
• Tiempo de respuesta permitido (p95): ≤ 1.5 segundos
• Tasa de error máxima: < 3% del total de peticiones

CONTENIDO DEL EJERCICIO:
• Login_Request.jmx     → Plan de prueba principal
• users.csv             → Archivo con usuarios parametrizados
• conclusiones.txt      → Hallazgos y conclusiones
• readme.txt            → Instrucciones de ejecución

PASOS DE EJECUCIÓN:
1. Abrir Apache JMeter.
2. File → Open → seleccionar el archivo “Login_Request.jmx”.
3. Validar que el componente **CSV Data Set Config** apunte al archivo “users.csv”.
4. Revisar la configuración del Thread Group:
   - Number of Threads (Users): 50 (puede ajustarse para lograr 20 TPS)
   - Ramp-Up Period: 10 segundos
   - Duration o Loop Count: 60 segundos (1 minuto)
5. Ejecutar el plan (botón ▶ Run).
6. Observar resultados en los listeners “Summary Report” y “View Results Tree”.
7. Exportar las métricas:
   - Botón derecho → Save Table Data → CSV
   - Copiar datos clave: Throughput, Average, 90%, 95%, 99%, Error %.
8. Completar el archivo “conclusiones.txt” con los hallazgos reales.

CONFIGURACIÓN DEL REQUEST:
• Método: POST
• Endpoint: https://fakestoreapi.com/auth/login
• Body Data:
  {
    "username": "${username}",
    "password": "${password}"
  }
• Header: Content-Type → application/json
• Assertions:
  ✓ Código de respuesta = 200
  ✓ El cuerpo contiene la palabra “token”

VALIDACIONES:
✔ p95 ≤ 1.5 segundos  
✔ Error rate < 3%  
✔ Throughput ≥ 20 TPS

RECOMENDACIÓN:
Si el Throughput no alcanza los 20 TPS:
- Incrementar hilos o reducir ramp-up.
- Aumentar capacidad de red o probar desde otro host.
