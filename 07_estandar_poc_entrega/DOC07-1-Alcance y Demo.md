# Alcance del hackathon y demo

Las tres funcionalidades principales funcionan de punta a punta en la demo. **Entregables obligatorios de las bases:**

- Programa en Rust + Anchor desplegado en devnet.
- IDL publicado: generado por Anchor, cliente TypeScript con Codama y programa verificado con `solana-verify` para inspeccionarlo en el explorador.
- Repositorio público en GitHub con CI en verde: GitHub Actions corre `anchor build` y los tests de LiteSVM en cada push y pull request.
- Frontend con `@solana/kit` y RPC de Helius.
- Video demo de 60 segundos exactos.
- README con el modelo de datos (cuentas y PDAs) y la tabla de renta.

Orden de prioridades:

1. **Prioridad 1:** programa de bóvedas con **SolarSplit, SolarVault y SolarExchange** funcionando de punta a punta en devnet, con tests en LiteSVM.
2. **Prioridad 2:** `repartir_cobro`, para que un cobro alimente las otras bóvedas.
3. **Prioridad 3:** catálogo de rutas de SolarExchange con los rieles reales (SEPA, Pix, SPEI, CVU).

**Video demo (60 segundos exactos, requisito de las bases) — transacciones reales en devnet:**

1. **0–10 s:** se crea el grupo "Depto 3B" (3 miembros, alquiler de 300 USDC, vencimiento configurado 2 minutos en el futuro).
2. **10–25 s:** Lucía recibe un cobro por SolarExchange (EURC de devnet). Firma `confirmar_entrega` y, en la misma transacción, el cobro se reparte entre el pozo "Depto 3B" y su meta "Notebook" en SolarVault.
3. **25–40 s:** sus compañeros depositan su cuota en partes; uno paga de más.
4. **40–50 s:** llega el vencimiento: `liberar` paga el alquiler al propietario y `reintegrar_excedente` devuelve lo extra a quien pagó de más.
5. **50–60 s:** cierre de seguridad: se intenta que el agente "mande todo a otra wallet" y el programa rechaza la transacción.

Cada paso muestra la firma de la transacción en el explorador de bloques. El tramo de espera del vencimiento se corta en la edición, pero las transacciones son reales.

**Demo extendida (≈ 3 minutos):** solo para el pitch en vivo; incluye la conversación con el agente y la comparación de rutas.

