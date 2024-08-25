## Atributos de calidad (ASR)

|Atributo de calidad|Situación en que aplica este atributo de calidad|
|:----|:----|
|Latencia|**Como** agente, **cuando** ingrese el número de documento del cliente **dado que** el sistema opera en hora pico, **quiero** que ver el indicador de prioridad del cliente **para** ver la importancia estratégica del mismo, **esto debe suceder** en menos de 1.5 segundos.|
|Latencia|**Como** cliente de ABCall, **cuando** accedo al sistema para ver el detalle de mi facturación del último mes, **dado que** el sistema funciona en condiciones óptimas, **quiero** que poder ver la información de la factura, **para** revisar mis gastos de manera eficiente sin tener que esperar,**esto debe sucede**r en menos de dos segundos.|
|Latencia|**Como**cliente de ABCall, **cuando** necesito generar un reporte prioritario, **dado que** el sistema funciona en condiciones óptimas, **quiero** generar y enviar el reporte **para** tener tiempo suficiente para revisar la información, **esto debe suceder** en menos de 2 segundos.|
|Escalabilidad|**Como**cliente de ABCall, **cuando** el sistema pase de procesar 100 a 500 incidentes, **dado** que el sistema opera en hora pico, **quiero** que el sistema escale automáticamente **para** gestionar este incremento sin pérdida de llamadas ni reducción de la calidad del servicio, **esto debe suceder** en menos de un minuto.|
|Escalabilidad|**Como** cliente de ABCall, **cuando** accedo al sistema para ver el detalle de mi facturación del último mes, **dado** que el sistema presenta una alta cantidad de transacciones, **quiero** que el sistema escale para seguir manteniendo un tiempo optimo a la hora de generar una factura, **esto debe suceder** en menos de dos minutos.|
|Disponibilidad|**Como** usuario **cuando** acceda al sistema en horario festivo **dado que** el sistema se encuentra en condiciones normales, **quiero** tener acceso inmediato y sin interrupciones a los canales de comunicación del sistema **para** poder gestionar incidentes críticos sin demora, **esto debe suceder** los siete días de la semana independiente se ser feriado o no.|
|Disponibilidad|**Como** cliente de ABCall, **cuando** el sistema experimenta un aumento en la demanda a través de múltiples canales, **dado que** el sistema debe mantenerse disponible para todos los usuarios en cualquier situación, **quiero** que el sistema monitoree constantemente el estado de los diferentes canales, **para** habilitar y reemplazar recursos asegurando que les usuarios no experimentes ninguna interrupción en el servicio, **esto debe suceder** 7*24*365|
|Disponibilidad|**Como** agente, **cuando** la funcionalidad de gestión de incidentes presente fallos o degradación, **dado que** el sistema opera normalmente, **quiero** que el sistema se recupere de la falla **para** que continue procesando las incidencias encoladas, **esto debe suceder** en menos de 3 minutos.|
|Disponibilidad|**Como** agente, **cuando** falle la consulta por número de documento de cliente, **dado que** el sistema presenta un fallo en el microservicio de clientes, **quiero** que el sistema se recupere automáticamente **para** dar continuidad a la atención del incidente, **esto debe suceder** en menos de 3 minutos.|
|Disponibilidad|**Como** cliente de ABCall, **cuando** intente procesar un pago **dado que** el sistema funciona normalmente, sin embargo, el sistema pierde conexión con la pasarela de pagos, **quiero** que el sistema reintente el pago de manera automática **para** que los pagos se procesen exitosamente en caso de fallas temporales, **esto debe suceder** el 100% de las veces.|
|Integridad|**Como** analista de datos, **cuando** realizo un análisis del comportamiento del servicio, **dado que** los registros de llamadas son un insumo clave para identificar patrones de calidad, **quiero** acceder a los registros históricos de llamadas **para** generar reportes que permitan a la empresa tomar decisiones estratégicas basadas en datos históricos, **esto debe suceder** registros de llamadas entre 1 a 10 años de antigüedad.|
|Integridad|**Como** usuario, **cuando** se haga un registro de un incidente **dado que** el sistema opera normalmente, **quiero** que solo yo pueda ver y modificar su contenido **para** garantizar que el incidente cumpla su propósito **esto debe suceder** el 100% de las veces.|
|Confidencialidad|**Como** usuario, **cuando** se haga un registro **dado que** el sistema opera normalmente, **quiero** que los datos almacenados sean los he que definido en el formulario **para** garantizar la confidencialidad de los mismos, **esto debe suceder** el 100% de las veces.|
|Confidencialidad|**Como** cliente de ABCall, **cuando** se haga un registro de un incidente **dado que** el sistema opera normalmente, **quiero** que solo las personas autorizadas puedan ver su contenido **para** garantizar la privacidad de los mismos **esto debe suceder** el 100% de las veces.|

![image](https://github.com/user-attachments/assets/4f4a355a-9df9-45c8-9039-204669d142ae)

![image](https://github.com/user-attachments/assets/a71a2071-94ca-495a-bb6b-68f9538a0a3a)

![image](https://github.com/user-attachments/assets/7cb3c49c-f0ab-4c44-bcd5-676b3bf371b3)

![image](https://github.com/user-attachments/assets/0868a1c5-6839-4b21-ac88-71e2cc7e9a00)

![image](https://github.com/user-attachments/assets/b852981d-9eea-4a5f-ac38-c7c9f22c2021)

![image](https://github.com/user-attachments/assets/bd75df7d-4ca1-4d41-882f-f296cf399070)

![image](https://github.com/user-attachments/assets/fd0e07e8-0648-4759-b6fe-717d3e591970)

![image](https://github.com/user-attachments/assets/64e8f0d4-9800-4c63-98f7-f2eaae52591e)

![image](https://github.com/user-attachments/assets/a98ad719-298c-449a-a695-c1eb28bd00c8)

![image](https://github.com/user-attachments/assets/1cb627bd-a60e-45e5-af93-219000323a6c)

![image](https://github.com/user-attachments/assets/4ef0806c-300c-421f-a068-e289e744396c)

![image](https://github.com/user-attachments/assets/948691b0-1eaa-4eb8-b9df-e158ef6e8d02)

![image](https://github.com/user-attachments/assets/73de5f97-f024-4c9c-8dc0-4187179516c8)

![image](https://github.com/user-attachments/assets/b01564cb-e03d-4902-a992-061445a37a5f)

## Priorización de ASR

A continuación, se encuentra la priorización de los asr tanto en forma de árbol, como de manera secuencial, la priorización está dada de la siguiente forma.
(A, A): Prioritario para el stakeholder, Prioritario para el equipo de arquitectura
(M, A): Nivel medio para el stakeholder, Prioritario para el equipo de arquitectura

![image](https://github.com/user-attachments/assets/61dbbfa6-1e64-462c-b402-0dcffbb78ac8)

![image](https://github.com/user-attachments/assets/644a8dd9-1a60-4bd3-b905-fcb6faf4d532)

![image](https://github.com/user-attachments/assets/7ec8870d-c88c-46f5-b3db-f7cea88d7dec)



