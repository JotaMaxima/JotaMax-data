# Programa on-chain (Anchor)

## Cuentas

| Cuenta | Semillas (PDA) | Qué guarda |
| --- | --- | --- |
| `Boveda` | `["boveda", creador, id]` | Tipo (`SolarVault`, `SolarSplit`, `SolarExchange`), miembros (máximo 10) con sus cuotas y aporte acumulado, destinatario, monto meta, fecha, estado, modo de excedente |
| `ReglaReparto` | `["reparto", owner]` | Cómo se divide un cobro entrante entre bóvedas (por ejemplo, 40% alquiler y 20% meta). Máximo 3 o 4 destinos |
| `Acuerdo` | `["acuerdo", pagador, id]` | Monto, monedas, ruta elegida, plazo y estado (SolarExchange) |
| `Politica` | `["politica", boveda]` | Destinos permitidos y límites del agente |
| Cuenta de USDC de la bóveda | ATA de la PDA `Boveda` | Los fondos; solo el programa puede moverlos |

**Renta:** el creador del grupo paga toda la renta de la PDA al crear la bóveda y la recupera al cerrar el grupo.

## Instrucciones

| Instrucción | Quién la llama | Qué valida |
| --- | --- | --- |
| `crear_boveda` | Usuario | Tipo, miembros (máximo 10), cuotas, fecha y destinatario válidos |
| `aportar` | Miembro | Que sea miembro y que el monto sea mayor que 0 |
| `repartir_cobro` | **Dueño de la regla** (`regla.owner`) | Porcentajes de la regla que suman 100% y cada destino coincide con la regla |
| `liberar` | **Cualquiera** (cron en Railway o botón de la UI) | Que se cumpla la regla: fecha alcanzada y pozo completo, o meta alcanzada. **Idempotente:** cambia el estado a `Liberada` y rechaza un segundo llamado |
| `reintegrar_excedente` | Cualquiera, después de `liberar` | Devuelve a cada miembro lo que puso de más |
| `reembolsar` | Miembros / programa | Cancelación o ruta fallida: cada uno recupera lo suyo |
| `retirar` | Dueño (SolarVault) | Retiro anticipado instantáneo |
| `crear_acuerdo` / `aceptar_acuerdo` | Pagador y cobrador | Que ambas partes firmen |
| `ejecutar_ruta` | **Solo el agente** | Destino en la lista permitida (`Politica`) y monto dentro del límite |
| `confirmar_entrega` | **Quien cobra** (`acuerdo.cobrador`) | `require!(signer == acuerdo.cobrador)` más comparación de `Clock` para el plazo. Libera los fondos y cierra el acuerdo. Si vence el plazo sin esta firma, `reembolsar` devuelve la plata a quien pagó |
| `proponer_destinatario` / `aprobar_destinatario` | Miembros | El cambio solo aplica con la aprobación de todos |

## Reglas de diseño

- Montos siempre en enteros (`u64`, unidades mínimas de USDC). Nunca `f64` para dinero.
- Errores con `#[error_code]` y validaciones con `require!`.
- Una sola cuenta `Boveda` por grupo: los datos de los miembros (cuota y aporte acumulado) van adentro. No hay cuenta `Aporte` separada.
- Tope fijo de 10 miembros por grupo para que el tamaño de la cuenta `Boveda` sea conocido y la renta se pueda calcular de antemano.
- Un programa de Solana **no se ejecuta solo en una fecha**: `liberar` lo dispara cualquiera, pero el programa solo lo acepta si se cumple la regla. Por eso quien dispara no puede hacer trampa.
- `liberar` es **idempotente**: cambia el estado a `Liberada` y rechaza un segundo llamado. No importa si el cron y un usuario lo disparan al mismo tiempo.
- En SolarExchange, `confirmar_entrega` la firma quien cobra, no el backend ni un proveedor. Así es literalmente cierto que "la empresa no controla el escrow".
- Las bóvedas de destino de `repartir_cobro` entran como `remaining_accounts`. Se valida con `require!` que cada destino coincida con la regla.
- Las keypairs nunca se suben al repositorio.
