# Programa on-chain (Anchor)

## Cuentas

| Cuenta | Semillas (PDA) | Qué guarda |
| --- | --- | --- |
| `Boveda` | `["boveda", creador, id]` | Tipo (`Vault`, `Split`, `Exchange`), miembros, destinatario, monto meta, fecha, estado, modo de excedente |
| `Aporte` | `["aporte", boveda, miembro]` | Cuánto aportó cada miembro en el período |
| `ReglaReparto` | `["reparto", owner]` | Cómo se divide un cobro entrante entre bóvedas (por ejemplo, 40% alquiler y 20% meta) |
| `Acuerdo` | `["acuerdo", pagador, id]` | Monto, monedas, ruta elegida, plazo y estado (SolarExchange) |
| `Politica` | `["politica", boveda]` | Destinos permitidos y límites del agente |
| Cuenta de USDC de la bóveda | ATA de la PDA `Boveda` | Los fondos; solo el programa puede moverlos |

## Instrucciones

| Instrucción | Quién la llama | Qué valida |
| --- | --- | --- |
| `crear_boveda` | Usuario | Tipo, miembros, cuotas, fecha y destinatario válidos |
| `aportar` | Miembro | Que sea miembro y que el monto sea mayor que 0 |
| `repartir_cobro` | Programa / usuario | Porcentajes de la regla que suman 100% |
| `liberar` | **Cualquiera** (cron o Tuk Tuk) | Que se cumpla la regla: fecha alcanzada y pozo completo, o meta alcanzada |
| `reintegrar_excedente` | Cualquiera, después de `liberar` | Devuelve a cada miembro lo que puso de más |
| `reembolsar` | Miembros / programa | Cancelación o ruta fallida: cada uno recupera lo suyo |
| `solicitar_retiro_anticipado` / `retirar` | Dueño (Vault) | Espera de 48 h cumplida |
| `crear_acuerdo` / `aceptar_acuerdo` | Pagador y cobrador | Que ambas partes firmen |
| `ejecutar_ruta` | **Solo el agente** | Destino en la lista permitida y monto dentro del límite |
| `confirmar_entrega` | Proveedor / backend | Cierra el acuerdo |
| `proponer_destinatario` / `aprobar_destinatario` | Miembros | El cambio solo aplica con la aprobación de todos |

## Reglas de diseño

- Montos siempre en enteros (`u64`, unidades mínimas de USDC). Nunca `f64` para dinero.
- Errores con `#[error_code]` y validaciones con `require!`.
- Un programa de Solana **no se ejecuta solo en una fecha**: `liberar` lo dispara cualquiera, pero el programa solo lo acepta si se cumple la regla. Por eso quien dispara no puede hacer trampa.
- Las keypairs nunca se suben al repositorio.
