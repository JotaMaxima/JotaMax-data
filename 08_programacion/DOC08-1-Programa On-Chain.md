# Programa on-chain (Anchor)

## Cuentas

| Cuenta | Semillas (PDA) | Qué guarda |
| --- | --- | --- |
| `Boveda` | `["boveda", creador, id]` | Tipo (`SolarVault`, `SolarSplit`, `SolarExchange`), miembros (máximo 10) con su cuota, aporte acumulado, `deuda` y `saldo_favor`; destinatario, monto meta, fecha, `dias_gracia`, estado, modo de excedente |
| `ReglaReparto` | `["reparto", owner]` | Cómo se divide un cobro entrante entre bóvedas (por ejemplo, 40% alquiler y 20% meta). Máximo 3 o 4 destinos |
| `Acuerdo` | `["acuerdo", pagador, id]` | Monto, monedas, ruta elegida, plazo y estado (SolarExchange) |
| `Politica` | `["politica", boveda]` | Destinos permitidos y límites del agente |
| Cuenta de USDC de la bóveda | ATA de la PDA `Boveda` | Los fondos; solo el programa puede moverlos |

**Renta (exención de renta):** cada cuenta guarda el mínimo de SOL que la deja exenta de renta, calculado con `Rent::get()?.minimum_balance(tamaño)` (≈ (128 + bytes) × 6.960 lamports). No es un gasto: se devuelve entero al cerrar la cuenta.

| Cuenta | Tamaño aprox. | Renta aprox. | Quién paga | Cuándo se cierra y a quién vuelve |
| --- | --- | --- | --- | --- |
| `Boveda` (10 miembros) | ~690 bytes | ~0,0057 SOL | Creador | `cerrar_boveda`, al creador |
| Cuenta de USDC de la bóveda | 165 bytes | ~0,0020 SOL | Creador | `cerrar_boveda`, al creador |
| `Politica` | ~180 bytes | ~0,0021 SOL | Creador de la bóveda | `cerrar_boveda`, al creador |
| `ReglaReparto` (4 destinos) | ~180 bytes | ~0,0021 SOL | Dueño de la regla | `cerrar_regla`, al dueño |
| `Acuerdo` | ~200 bytes | ~0,0023 SOL | Quien paga | `confirmar_entrega` o `reembolsar`, a quien paga |
| Cuenta de USDC del escrow del acuerdo | 165 bytes | ~0,0020 SOL | Quien paga | `confirmar_entrega` o `reembolsar`, a quien paga |

Los miembros de un grupo solo necesitan USDC para aportar: no pagan renta. Los tamaños exactos se miden en un test de LiteSVM y se actualizan en el README.

## Instrucciones

| Instrucción | Quién la llama | Qué valida |
| --- | --- | --- |
| `crear_boveda` | Usuario | Tipo, miembros (máximo 10), cuotas, fecha y destinatario válidos |
| `aportar` | Miembro | Que sea miembro y que el monto sea mayor que 0 |
| `repartir_cobro` | **Dueño de la regla** (`regla.owner`) | Porcentajes de la regla que suman 100% y cada destino coincide con la regla |
| `liberar` | **Cualquiera** (cron en Railway o botón de la UI) | Que se cumpla la regla: fecha alcanzada y pozo completo, o meta alcanzada. **Idempotente:** cambia el estado a `Liberada` y rechaza un segundo llamado |
| `reintegrar_excedente` | Cualquiera, después de `liberar` | Devuelve a cada miembro lo que puso de más |
| `cancelar` | **Cualquier miembro** (SolarSplit) | Que haya pasado `vencimiento + dias_gracia` y el pozo siga incompleto. Cambia el estado a `Cancelada` |
| `reembolsar` | Miembros / cualquiera | Grupo cancelado o acuerdo vencido sin `confirmar_entrega`: cada uno recupera lo suyo |
| `cerrar_boveda` | Creador | Saldo de la cuenta de USDC en 0. Cierra la cuenta de USDC, `Politica` y `Boveda` y devuelve la renta al creador |
| `cerrar_regla` | Dueño de la regla (`regla.owner`) | Que sea el dueño. Cierra `ReglaReparto` y le devuelve la renta |
| `retirar` | Dueño (SolarVault) | Que sea el dueño. Retiro instantáneo |
| `crear_acuerdo` / `aceptar_acuerdo` | Pagador y cobrador | Que ambas partes firmen |
| `ejecutar_ruta` | **Solo el agente** | Destino en la lista permitida (`Politica`) y monto dentro del límite. **Solo registra la ruta en el `Acuerdo`; no mueve fondos** |
| `confirmar_entrega` | **Quien cobra** (`acuerdo.cobrador`) | `require!(signer == acuerdo.cobrador)` más comparación de `Clock` para el plazo. **Única instrucción que mueve la plata del escrow**: la envía al destino registrado por `ejecutar_ruta` y, si existe `ReglaReparto` de quien cobra, reparte en la misma transacción. Cierra el acuerdo. Si vence el plazo sin esta firma, `reembolsar` devuelve la plata, que sigue entera en el escrow, a quien pagó |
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
