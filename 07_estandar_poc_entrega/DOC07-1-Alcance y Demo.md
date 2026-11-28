# Alcance del hackathon y demo

Las tres funcionalidades principales funcionan de punta a punta en la demo. Orden de prioridades:

1. **Prioridad 1:** programa de bóvedas con **SolarSplit, SolarVault y SolarExchange** funcionando de punta a punta en devnet, con tests en LiteSVM.
2. **Prioridad 2:** `repartir_cobro`, para que un cobro alimente las otras bóvedas.
3. **Prioridad 3:** catálogo de rutas de SolarExchange con los rieles reales (SEPA, Pix, SPEI, CVU).

**Demo (≈ 3 minutos) — se graba en pantalla y se edita:**

1. Lucía recibe 300 € de una clienta en España (SolarExchange: el agente muestra rutas, ambas partes aceptan, el pago entra al escrow y quien cobra firma `confirmar_entrega`).
2. El cobro se reparte solo: parte al pozo "Depto 3B" y parte a la meta "Notebook".
3. Sus compañeros de departamento depositan su cuota en partes; uno paga de más.
4. Llega el vencimiento (configurado 2 minutos en el futuro): el pozo paga el alquiler al propietario y el excedente vuelve a quien pagó de más.
5. Cierre de seguridad: se intenta que el agente "mande todo a otra wallet" y el programa lo rechaza en vivo.

