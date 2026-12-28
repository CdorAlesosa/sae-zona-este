# Cambios

## v17.1 (28/12/2026)
- Multas 2027 de la RG ARCA 5942/2026 (+32,53%). Los importes cambian solos el 01/01/2027 y se puede elegir el año en que se pagaría la multa.
- Se quitó de Admin el porcentaje de UVA. Los importes vacíos usan el valor oficial de cada año.
- En declaraciones informativas se aclara que el importe es un máximo.
- El cálculo de honorarios no cambió.

## v17 (28/12/2026)
**Valores**
- Tabla CPCE Mendoza de diciembre 2026. SMVM de diciembre: $406.400.
- UPS de $40.000 a $43.000: misma suba que la tabla CPCE entre agosto y diciembre (7,5%).
- Multas de ARCA: reducción del 25% (Ley 27.826, desde el 09/10/2026), reducción a la mitad del art. 38 por presentar y pagar en 15 días, y campo en Admin para la actualización por UVA que rige desde el 01/01/2027.
- El régimen especial del 50% (RG 5927/2026) se explica en "Criterio común" pero no se calcula: venció el 18/12/2026.

**Cálculo**
- Los niveles salen de una lista de hechos comprobables. Se pueden cambiar a mano y queda avisado.
- Los recargos se suman en vez de multiplicarse, con tope de ×2,5 (antes llegaba a ×6,05).
- Ningún servicio con referencia queda por debajo del mínimo CPCE.
- El riesgo arranca en Bajo. Antes arrancaba en Medio y sumaba 20% a todos.
- Empleados y Convenio Multilateral dejan de contar también como complejidad.
- Margen de negociación de ±10%.

**Volumen y comprobantes (segunda revisión del 28/12/2026)**
- Facturación sin IVA: sin recargo hasta 60 SMVM, 35% en 90 y 80% en 150. Entre esos puntos sube de a poco.
- Sucursales: 20% por cada una adicional, hasta 80%. Se toma el mayor entre facturación y sucursales.
- Comprobantes (ventas + compras): 600 electrónicos o 60 en papel por hora. El abono incluye 2 horas; el resto se cobra al valor módulo del CPCE ($9.400), en un renglón aparte y sin recargos. Cada cierre Z cuenta como uno en papel.
- Se quitó "Mayor Volumen Documental / Pyme": el cargo por comprobantes lo reemplaza.
- Los ritmos de carga y las horas incluidas son supuestos. Se cambian en Admin.

**Actualización de valores**
- Al abrirse con internet, busca la tabla nueva del CPCE, avisa y la aplica con un botón. También se puede pegar a mano.
- La UPS se ajusta en la misma proporción. El SMVM cambia solo cada mes hasta abril de 2027 (Res. 4/2026).

**Servicios recalibrados (en UPS)**

| Servicio | v16 | v17 | Motivo |
|---|---|---|---|
| IVA + IIBB local | 5,00 | 3,75 | Valor medio del CPCE (decidido el 28/12/2026) |
| Bienes Personales | 14,00 | 9,05 | Valor medio del CPCE (ídem) |
| Conv. Multilateral ≤2 juris. | 7,14 | 2,45 | Con "IVA solo" da el valor medio del CPCE (ídem) |
| Conv. Multilateral 3-5 juris. | 8,57 | 2,75 | Con "IVA solo" queda entre el valor medio y el alto |
| Conv. Multilateral complejo | 10,43 | 3,05 | Con "IVA solo" da el valor alto del CPCE |
| Monotributo IIBB CM | 2,00 | 1,75 | IIBB solo (0,80) más la diferencia entre CM e IIBB local (0,95) |
| Monotributo IIBB solo | 0,80 | 0,80 | Se mantiene: queda apenas sobre el mínimo mensual de monotributo |
| IVA solo | 3,00 | 2,25 | Mantiene el 60% del paquete IVA + IIBB |
| IVA + IIBB + 1 a 3 empleados | 7,00 | 7,35 | Estaba bajo el mínimo integrado |
| Liquidación ≤5 empleados | 3,00 | 3,25 | Estaba bajo el mínimo |
| Consulta monotributo | 1,00 | 1,10 | Estaba bajo la hora mínima |
| Enlazados, inscripción | 3,00 | 3,15 | Estaba bajo el mínimo |
| Constitución de sociedad | 20,00 | 28,40 | El CPCE la fija en 3 SMVM |

Separar IVA solo y Convenio surgió de una reunión con colegas. El CPCE los publica juntos, así que el importe de cada uno es una estimación.

**Presupuesto y pantallas**
- Totales mensual, semestral, anual y por única vez separados. La v16 los sumaba como "mensual".
- Cantidades por servicio, IVA opcional, valor por hora, texto para comunicar aumentos.
- El presupuesto ya no le muestra al cliente su perfil de riesgo, salvo que lo actives.
- Pestaña "Criterio común", exportar e importar configuración, vista para celular.
- La cartera ya no suma clientes vacíos.
