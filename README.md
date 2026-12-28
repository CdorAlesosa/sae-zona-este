# SAE — Simulador de Honorarios Contables · Zona Este Mendoza

Simulador de honorarios profesionales para estudios contables, basado en la **Ley 27.799** ("Ley de Inocencia Fiscal") y en los **honorarios mínimos del CPCE Mendoza** (Anexo I).

**Demo en vivo:** https://cdoralesosa.github.io/sae-zona-este/

## Qué incluye
- Presupuesto de servicios medido en **UPS** (unidad interna del estudio, actualizable desde el panel Admin).
- Ajuste por volumen, complejidad, riesgo y urgencia según hechos comprobables, con tope de ×2,5. El criterio completo está en la pestaña "Criterio común".
- Análisis de exposición a multas de la Ley 11.683 (Leyes 27.799 y 27.826).
- Comparativa contra los mínimos éticos del CPCE Mendoza (Anexo I — diciembre 2026).
- Cartera de clientes, estructura de costos y punto de equilibrio del estudio.

## Uso
1. El sitio en vivo sirve [`index.html`](./index.html). Es un archivo autocontenido (sin dependencias) y funciona offline.
2. Para configurar el valor UPS y las multas: pestaña **⚙️ Admin** (contraseña por defecto: `CPCE2026ZE`). La configuración se guarda en el navegador.

## Notas
- Los honorarios sugeridos no incluyen IVA.
- La UPS es una unidad interna del estudio. Se ajusta en la misma proporción que la tabla del CPCE Mendoza.
- Los valores del CPCE corresponden al Anexo I de diciembre 2026; verificá actualizaciones periódicas en el sitio del consejo.
