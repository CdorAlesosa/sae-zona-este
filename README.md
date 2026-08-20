# SAE — Simulador de Honorarios Contables · Zona Este Mendoza

Simulador de honorarios profesionales para estudios contables, basado en la **Ley 27.799** ("Ley de Inocencia Fiscal") y en los **honorarios mínimos del CPCE Mendoza** (Anexo I).

**Demo en vivo:** https://cdoralesosa.github.io/sae-zona-este/

## Qué incluye
- Presupuesto de servicios medido en **UPS** (unidad interna del estudio, actualizable desde el panel Admin).
- Multiplicador de riesgo y complejidad: volumen × complejidad × riesgo fiscal × urgencia.
- Análisis de exposición a multas de la Ley 11.683 (mod. Ley 27.799).
- Comparativa contra los mínimos éticos del CPCE Mendoza (Anexo I — agosto 2026).
- Cartera de clientes, estructura de costos y punto de equilibrio del estudio.

## Uso
1. El sitio en vivo sirve [`index.html`](./index.html). Es un archivo autocontenido (sin dependencias) y funciona offline.
2. Para configurar el valor UPS y las multas: pestaña **⚙️ Admin** (contraseña por defecto: `CPCE2026ZE`). La configuración se guarda en el navegador.

## Notas
- Los honorarios sugeridos no incluyen IVA.
- La UPS es una unidad interna del estudio; se actualiza por UVA desde el 01/01/2027.
- Los valores del CPCE corresponden al Anexo I de agosto 2026; verificá actualizaciones periódicas en el sitio del consejo.
