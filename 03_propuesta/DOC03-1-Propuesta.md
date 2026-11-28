# Solvex — Bóvedas programables en Solana

> Este documento es el contexto del proyecto para el hackathon de Solana: qué construimos, con qué tecnologías y por qué tiene mercado.

---

## Resumen

Solvex es una plataforma de **bóvedas programables** en Solana. Una bóveda guarda dólares digitales (USDC) y los libera **solo cuando se cumple una regla** que nadie puede saltar, ni siquiera la plataforma. Con esa única pieza resolvemos tres problemas:

| Módulo | Problema que resuelve | Regla de la bóveda |
| --- | --- | --- |
| **SolarSplit** | Juntar plata en grupo (alquiler, servicios, viajes) sin perseguir a nadie | Paga sola al destinatario al vencimiento, si el pozo está completo |
| **SolarVault** | Ahorrar para una meta sin que la plata pierda valor ni se gaste antes de tiempo | Se libera al llegar a la fecha o al monto meta |
| **SolarExchange** | Cobrar o pagar entre países, en cualquier moneda, sin intermediarios caros | Se libera cuando el pago llega a destino; si falla, se devuelve |

**SolarSplit, SolarVault y SolarExchange son las tres funcionalidades principales de la plataforma**, y las tres funcionan de punta a punta en la demo.

Los módulos se conectan: **un cobro que entra por SolarExchange se reparte automáticamente** entre el pozo del alquiler (SolarSplit) y una meta de ahorro (SolarVault).

---

## 1. El problema

En Latinoamérica, y especialmente en Argentina, manejar plata tiene tres fricciones que se repiten:

1. **Juntar plata en grupo genera desconfianza.** En convivencias, viajes o proyectos, alguien tiene que cobrarle a los demás, adelantar plata o llevar la cuenta de quién pagó. Las apps actuales registran las deudas, pero no mueven la plata.
2. **Ahorrar es difícil.** La moneda local pierde valor, y la plata disponible se termina gastando. Mucha gente ahorra fuera del sistema formal o no tiene cómo ahorrar en dólares de forma simple.
3. **Cobrar del exterior es caro y lento.** Freelancers y familias pierden plata en comisiones y conversiones, y muchas veces dependen de intermediarios: un amigo que recibe y reenvía, o una cuenta en una fintech extranjera que no todos pueden o se animan a abrir.

---

## 2. La solución: una bóveda, tres usos

Las tres ideas son la misma cosa: **plata guardada en una bóveda de Solana que se libera solo cuando se cumple una regla**. Cambia quién aporta, quién recibe y qué condición libera los fondos. Por eso se construye **un solo programa en Rust**, no tres.

| | SolarSplit | SolarVault | SolarExchange |
| --- | --- | --- | --- |
| Para qué | Juntar entre varios un gasto recurrente | Ahorrar para una meta (una compra, un fondo de reserva) | Cobrar o pagar entre países |
| Quién aporta | Varios miembros (máximo 10) | Una persona | Quien paga |
| Quién recibe | Un destinatario fijo (por ejemplo, el propietario) | La misma persona | Quien cobra, por la ruta elegida |
| Qué libera la plata | Fecha de vencimiento + pozo completo | Llegar a la fecha o al monto meta | Confirmación de quien cobra |
| Si algo falla | Alerta 5 días antes (off-chain); los demás pueden cubrir al deudor y la deuda se suma a su próxima cuota; tras los días de gracia, cualquier miembro puede cancelar y cada uno recupera lo suyo | Retiro instantáneo; el ahorro entra solo por `repartir_cobro` | Reembolso automático si vence el plazo |
| Excedente | Se devuelve a quien pagó de más o queda como saldo a favor | No aplica | No aplica |

### 2.1 SolarSplit — pozo grupal que paga solo

- Se crea un grupo (por ejemplo, **"Depto 3B"**) con miembros (máximo 10), la cuota de cada uno, el destinatario y la fecha de vencimiento. **Los miembros y cuotas quedan fijos** al crear el grupo.
- Cada miembro deposita su cuota en USDC cuando quiere, incluso en partes.
- Al vencimiento, si el pozo está completo, la bóveda **paga el total al destinatario** automáticamente.
- **Alerta 5 días antes del cobro:** el backend (cron en Railway) lee el estado on-chain del grupo y envía una notificación (email o push) a los que ya pagaron, preguntando si quieren aportar dinero extra para completar el pago. Es una notificación off-chain: no mueve fondos.
- **Si alguien no pagó y otros cubrieron:** el programa registra la deuda en el campo `deuda` del miembro y suma ese monto a su cuota del período siguiente. Lo que pusieron de más quienes cubrieron queda como `saldo_favor` y se descuenta de su próxima cuota. El programa no puede obligar a nadie a pagar: **la deuda queda registrada on-chain, a la vista de todos, y se cobra en la próxima cuota.**
- **Días de gracia:** al crear el grupo se define `dias_gracia` (por ejemplo, 3). Durante la gracia, `liberar` sigue funcionando apenas el pozo se completa.
- **Si vencen los días de gracia y el pozo sigue incompleto:** cualquier miembro puede llamar `cancelar`. Si se cancela, cada miembro recupera exactamente lo que aportó.
- **Caso especial, quien pagó de más:** el programa guarda cuánto aportó cada miembro dentro de la cuenta del grupo. Después del pago, el excedente **se reintegra a quien lo puso** o queda **como saldo a favor** para el período siguiente (se elige al crear el grupo).
- **Recurrencia:** el grupo decide si es recurrente y define un período de tiempo.
- **Seguridad:** cambiar el destinatario requiere la aprobación de **todos** los miembros. Así nadie puede desviar el pozo a su propia wallet.
- **Para cambiar miembros en el MVP:** se cierra el grupo y se crea uno nuevo. En la UI, un botón "Duplicar grupo" copia los datos y deja editar.

### 2.2 SolarVault — ahorro que se llena solo

- El usuario crea una meta: nombre, monto objetivo y fecha (por ejemplo, "Notebook — USD 900 — marzo").
- Hace aportes chicos y frecuentes. Como una transacción en Solana cuesta una fracción de centavo, los microaportes no pierden valor por comisiones.
- **Conversión a dólar estable:** si aporta en SOL u otro token, se convierte a USDC en el momento con un exchange descentralizado (Jupiter). Los aportes en pesos requieren un proveedor que convierta moneda local a USDC (en el hackathon se simula).
- **Ahorro automático desde el reparto (diferencial frente a una wallet):** SolarVault es destino de `repartir_cobro`. Cada cobro que entra (por ejemplo, por SolarExchange) separa solo un porcentaje para la meta, según la `ReglaReparto` del usuario, en la misma transacción y sin que tenga que hacer nada. Una wallet recibe la plata; SolarVault **ahorra primero, en automático** ("págate a vos primero").
- El retiro es **instantáneo**: el diferencial no está en bloquear la salida, sino en cómo entra la plata.
- No es un producto de inversión: **no promete rendimientos** ni se presenta como plan de jubilación. Es ahorro en dólares digitales con reglas.

### 2.3 SolarExchange — cobros internacionales con un agente de IA

Un agente de IA hace llegar un pago de cualquier moneda a cualquier moneda y cuenta, por la ruta más barata, y garantiza que **la plata llega o se devuelve**.

**Para quién:** freelancers, agencias y familias que cobran o pagan entre países, incluida la gente que no puede o no quiere abrir una cuenta en EE. UU. o en una fintech extranjera.

**Cómo funciona, como una conversación:**

1. Quien paga y quien cobra hablan en un chat con el agente. Quien paga dice qué tiene ("euros en un banco de España"); quien cobra dice qué quiere ("pesos en mi cuenta de Argentina").
2. El agente arma 2 o 3 rutas y les muestra a los dos lo mismo: cuánto cuesta, cuánto llega y en cuánto tiempo. Ejemplo: euros por SEPA → EURC → USDC en Solana → pesos por transferencia a un CVU.
3. Cuando los dos aceptan, se crea un **acuerdo de pago** en Solana con el monto, la ruta y un plazo. La cotización queda fija por unos minutos.
4. Quien paga deposita por el medio que ya usa. La plata entra a una **bóveda escrow** que no controla ninguna de las partes, ni la empresa.
5. El agente elige la ruta y llama `ejecutar_ruta`, que **solo la registra en el `Acuerdo` y no mueve fondos**. El programa valida que el destino esté en la lista permitida de `Politica` (la wallet de quien cobra o una dirección de depósito de un proveedor ligada a quien cobra) y que el monto no supere el máximo.
6. **Quien cobra firma `confirmar_entrega`**: es la **única instrucción que saca la plata del escrow**. La envía al destino registrado en el paso 5 y cierra el acuerdo. Si quien cobra tiene una `ReglaReparto`, el reparto se hace en la misma transacción. Si vence el plazo sin esa firma, cualquiera puede llamar `reembolsar` y la plata, que sigue entera en el escrow, vuelve a quien pagó.

**El agente nunca custodia la plata.** Decide la ruta, pero solo puede llamar a una instrucción (`ejecutar_ruta`) que el programa limita: destinos permitidos y montos máximos. Si alguien engaña al agente con instrucciones escondidas (prompt injection), igual no puede vaciar la bóveda.

**Límite que hay que decir con honestidad en el pitch:** la parte on-chain no depende de confiar en nadie. La conversión a pesos (CVU) depende del proveedor con licencia, y ningún programa puede verificar una transferencia bancaria.

**En el MVP:** la ruta termina on-chain, en la wallet de quien cobra. La garantía de "llega o se devuelve" se cumple completa dentro de Solana. La conversión a moneda local es un paso aparte que hace quien cobra con un proveedor con licencia.

**Cuando no hay ruta:** el agente lo dice, ofrece alternativas (recibir USDC en una wallet, llegar a dólares en lugar de moneda local, o un intercambio P2P protegido por escrow) y registra el corredor pedido en un **mapa de demanda**, que después sirve para buscar alianzas con fintechs y bancos.

### 2.4 Cómo se conectan los módulos

> **Lucía** es diseñadora en Argentina. Una clienta de España le paga 300 € por **SolarExchange**. Al llegar, Solvex reparte el cobro solo: su parte del alquiler va al pozo de **"Depto 3B"** en SolarSplit y una parte va a su meta **"Notebook"** en SolarVault. A fin de mes, el pozo completo paga el alquiler al propietario.

Esa conexión (cobrar, repartir, ahorrar y pagar en un mismo flujo) es lo que no tiene ningún competidor que hace solo "dividir gastos" o solo "ahorro".

---

## 3. Arquitectura técnica

### 3.1 Tecnologías del hackathon

| Capa | Tecnología | Para qué |
| --- | --- | --- |
| Lenguaje del programa | **Rust** | Programa on-chain; compila a sBPF, el bytecode que ejecuta la SVM de Solana |
| Framework on-chain | **Anchor** (versión de la plantilla `create-solana-dapp`) | Cuentas, validaciones, errores y generación del IDL |
| Red | **Solana devnet** (desarrollo) y **localnet** con **Surfpool** o `solana-test-validator` | Pruebas gratis e instantáneas; demo pública en devnet |
| CLI | **Solana CLI** + **Anchor CLI** | Claves, airdrops, build y deploy |
| Tests | **LiteSVM** | Tests del programa en memoria, en milisegundos; permite adelantar el reloj para probar vencimientos |
| Tokens | **USDC** (SPL Token) y **EURC** | Dólar y euro digitales de las bóvedas |
| Conversión on-chain | **Jupiter** | SOL/EURC → USDC al aportar |
| Frontend | **Next.js + React** | Interfaz web |
| SDK cliente | **`@solana/kit`** | RPC, transacciones y firmas desde TypeScript |
| Cliente tipado | **Codama** | Genera el cliente TypeScript a partir del IDL; nada se arma a mano |
| Wallets | **Wallet Standard** (Phantom, Solflare, Backpack) | Conectar y firmar |
| Pagos por QR | **Solana Pay** | Links y QR de cobro |
| RPC | Proveedor como **Helius** (no el endpoint público) | Límites más altos y webhooks |
| Automatización | **Cron en Railway** (vía principal); botón en la UI como respaldo | Disparar `liberar` al vencimiento |
| Agente de IA | LLM con herramientas (*tool calling*) | Negociar el pago y elegir rutas en SolarExchange |
| Backend | **Railway** | API, cron, webhooks de Helius y clave de sesión del agente |
| Hosting del frontend | **Vercel** | Deploy del frontend en cada push |
| Plantilla inicial | `npx create-solana-dapp@latest --template nextjs-anchor` | Arranca todo el stack en un comando |

### 3.2 Programa on-chain (Anchor)

**Cuentas:**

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

**Instrucciones:**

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

**Reglas de diseño:**

- Montos siempre en enteros (`u64`, unidades mínimas de USDC). Nunca `f64` para dinero.
- Errores con `#[error_code]` y validaciones con `require!`.
- Una sola cuenta `Boveda` por grupo: los datos de los miembros (cuota y aporte acumulado) van adentro. No hay cuenta `Aporte` separada.
- Tope fijo de 10 miembros por grupo para que el tamaño de la cuenta `Boveda` sea conocido y la renta se pueda calcular de antemano.
- Un programa de Solana **no se ejecuta solo en una fecha**: `liberar` lo dispara cualquiera, pero el programa solo lo acepta si se cumple la regla. Por eso quien dispara no puede hacer trampa.
- `liberar` es **idempotente**: cambia el estado a `Liberada` y rechaza un segundo llamado. No importa si el cron y un usuario lo disparan al mismo tiempo.
- En SolarExchange, `confirmar_entrega` la firma quien cobra, no el backend ni un proveedor. Así es literalmente cierto que "la empresa no controla el escrow".
- Las keypairs nunca se suben al repositorio.

### 3.3 Flujo general

```
                 ┌───────────────────────────────┐
  Cobro externo  │           SolarExchange              │
  (EUR, USD...)  │  chat + agente elige la ruta  │
  ─────────────► │  escrow: llega o se devuelve  │
                 └───────────────┬───────────────┘
                                 │ USDC
                                 ▼
                       ┌───────────────────┐
                       │  repartir_cobro   │
                       │  (ReglaReparto)   │
                       └───┬───────────┬───┘
                     40%   │           │  20%
                           ▼           ▼
             ┌──────────────────┐  ┌──────────────────┐
             │     SolarSplit        │  │     SolarVault        │
             │  pozo "Depto 3B" │  │  meta "Notebook" │
             └────────┬─────────┘  └────────┬─────────┘
                      │ liberar             │ liberar
                      │ (vencimiento +      │ (fecha o meta)
                      │  pozo completo)     │
                      ▼                     ▼
               Propietario            Wallet de Lucía
```

### 3.4 Estructura sugerida del repositorio

```
solvex/
├── anchor/
│   ├── programs/solvex/src/
│   │   ├── lib.rs              # entrypoint e instrucciones
│   │   ├── state/              # Boveda, ReglaReparto, Acuerdo, Politica
│   │   ├── instructions/       # una instrucción por archivo
│   │   └── errors.rs
│   └── tests/                  # LiteSVM
├── app/                        # Next.js + @solana/kit
│   └── generated/              # cliente generado por Codama (no se edita a mano)
├── agent/                      # agente de rutas (SolarExchange) + catálogo de rutas
├── backend/                    # cron de liberar, webhooks, API (Railway)
├── codama.json
└── README.md
```

---

## 4. Alcance del hackathon y demo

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


---

## 5. Estudio de mercado

### 5.1 Tamaño del mercado

| Indicador | Dato | Por qué importa |
| --- | --- | --- |
| Stablecoins en circulación (mundo) | USD 315.000 M en el primer trimestre de 2026, récord ([Yahoo Finance / Cryptonews](https://finance.yahoo.com/markets/crypto/articles/stablecoin-crypto-supply-hits-315b-122608768.html)) | El dólar digital es infraestructura masiva, no un nicho |
| Volumen de transacciones con stablecoins | Más de USD 28 billones en el primer trimestre de 2026 (misma fuente) | Ya se usan para pagar, no solo para especular |
| Stablecoins en Solana | Récord de USD 17.300 M (25 sep 2026); Solana es la tercera red en stablecoins ([Solana Compass](https://solanacompass.com/news/solana-stablecoin-supply-hits-new-all-time-high-of-173b)) | Hay liquidez en USDC en la red que usamos |
| Argentina | 1 de cada 5 personas usa cripto ([a16z crypto](https://a16zcrypto.com/posts/article/how-argentina-uses-crypto-5-charts)) | Mercado de prueba natural para el equipo |
| Remesas a países de ingreso bajo y medio | USD 728.600 M en 2025; Latinoamérica y el Caribe recibieron USD 168.600 M, la región que más creció ([FIDA / IFAD](https://www.ifad.org/en/w/news/remittances-nearly-doubled-in-a-decade-to-reach-us-729-billion-in-2025-new-ifad-report-finds)) | Mercado directo de SolarExchange |
| Costo promedio de una remesa | 6,49% del monto para enviar USD 200 ([Banco Mundial](https://remittanceprices.worldbank.org)); la meta de la ONU es 3% | Hay margen para cobrar una comisión y aun así ser más barato |
| Ahorro formal | 40% de los adultos de países de ingreso bajo y medio ahorra en una cuenta formal (2024), 16 puntos más que en 2021 ([Banco Mundial, Global Findex 2025](https://www.worldbank.org/en/news/press-release/2025/07/16/mobile-phone-technology-powers-saving-surge-in-developing-economies)) | El ahorro digital crece, pero 6 de cada 10 todavía no ahorran formalmente |
| Desconfianza | Casi 1 de cada 3 adultos sin cuenta en Latinoamérica y el Caribe desconfía de las instituciones financieras ([CGAP](https://www.cgap.org/blog/findex-2025-why-financial-inclusion-needs-to-be-more-responsible)) | Reglas transparentes que nadie puede cambiar atacan ese problema |
| Apps de gastos compartidos | Splitwise: unos 31 millones de instalaciones en Android y unos 950.000 usuarios activos por mes (estimación de [AppGoblin](https://appgoblin.info/apps/com.Splitwise.SplitwiseMobile)) | Demanda probada para dividir gastos, sin pago automático |

### 5.2 Segmentos objetivo

| Segmento | Módulo principal | Dolor concreto |
| --- | --- | --- |
| Convivientes y estudiantes que comparten alquiler | SolarSplit | Cobrarle a los demás y adelantar plata |
| Grupos de viaje y equipos de trabajo | SolarSplit | Juntar plata antes de un gasto y saber quién pagó |
| Freelancers que cobran del exterior | SolarExchange + reparto | Comisiones, intermediarios y conversiones |
| Familias que envían o reciben remesas | SolarExchange | Costo promedio de 6,49% y demoras |
| Personas que quieren ahorrar en dólares | SolarVault | Inflación y falta de disciplina de ahorro |

### 5.3 Competencia

| Competidor | Qué hace | Qué le falta frente a Solvex |
| --- | --- | --- |
| Splitwise, Tricount, Settle Up | Registran quién debe a quién | No mueven la plata: los pagos siguen siendo manuales |
| SolSplit, Splitfare, "even" (hackathons) | Dividen cuentas y saldan en cripto | Saldan **después** de gastar; no juntan antes ni pagan solos al vencimiento |
| Airtm, exchanges con P2P | Cuentas en dólares, conversión y retiro | Hay que abrir cuenta en su plataforma; comisiones por envío y retiro; sin negociación entre partes |
| APIs de pagos con stablecoins (Bridge, BlindPay, Bitso Business, Conduit) | Convierten stablecoins en moneda local | Son infraestructura para empresas, no un producto para personas. **Para Solvex son proveedores, no competidores** |
| Bancos y billeteras virtuales | Ahorro y transferencias en moneda local | Ahorro en moneda que pierde valor; reglas que puede cambiar la entidad |

### 5.4 Diferenciación

**Por qué no es un "Payment Hub" genérico:** Solvex no es una wallet que transfiere USDC. Su núcleo es lógica on-chain propia: plata que se libera solo si se cumple una regla, aprobación unánime para cambiar el destinatario, deudas registradas on-chain y un agente de IA con límites que impone el programa, no el backend.

1. **Juntar antes y pagar solo**, en lugar de anotar deudas.
2. **Ahorro que se llena solo:** cada cobro se reparte automáticamente y una parte va a la meta de SolarVault, sin acción del usuario.
3. **Reglas que nadie puede cambiar**, ni la plataforma: la confianza está en el código, no en una persona.
4. **Un flujo completo**: cobrar, repartir, ahorrar y pagar en el mismo producto.
5. **Agente que compara proveedores** como un buscador de vuelos, sin custodiar la plata.
6. **Costos de centavos**: microaportes sin comisiones que se coman el ahorro.

### 5.5 Modelo de negocio

| Fuente de ingreso | Cómo funciona | Cuándo |
| --- | --- | --- |
| Comisión por envío (SolarExchange) | Porcentaje chico y visible del monto (por ejemplo, 0,8%), mostrado antes de confirmar | Desde el lanzamiento |
| Comisión por pago ejecutado (SolarSplit) | Monto fijo bajo cuando el pozo paga al destinatario | Desde el lanzamiento |
| Plan para grupos grandes y empresas | Suscripción para consorcios, equipos y empresas que pagan a muchas personas | Después de validar con usuarios |
| Referidos de exchanges | Comisión compartida cuando la ruta termina en un exchange con programa de afiliados | Con volumen |
| SolarVault | Gratis: es la puerta de entrada y genera hábito | Siempre |

**Ejemplo para el pitch (ilustrativo):** con 0,8% de comisión, 1.000 usuarios que mueven USD 500 por mes generan USD 4.000 mensuales solo en SolarExchange.

**Reglas para no perder la confianza:** la ruta se elige por lo que le conviene al usuario, no por el referido (y si una ruta paga referido, se muestra). Al principio no se invierte el saldo de las bóvedas para ganar rendimiento: eso sería custodiar fondos, con más riesgo y más regulación.

### 5.6 Impacto

- **Inclusión financiera:** personas que no pueden o no se animan a abrir una cuenta en el exterior acceden a ahorro en dólares y a cobros internacionales con una wallet.
- **Protección contra la inflación:** el ahorro queda en dólares digitales desde el primer aporte.
- **Menos costo en remesas:** cada punto porcentual menos sobre USD 168.600 M que recibe Latinoamérica equivale a unos USD 1.700 M por año que quedan en manos de las familias (cálculo propio sobre el dato de FIDA).
- **Menos conflictos en grupos:** nadie tiene que cobrarle a nadie ni adelantar plata; las reglas están a la vista de todos.

### 5.7 Riesgos y regulación

| Riesgo | Mitigación |
| --- | --- |
| Regulación de proveedores de servicios de activos virtuales (en Argentina, registro PSAV ante la CNV) | Diseño sin custodia: la plata está en bóvedas que controla el programa, no la empresa. La conversión a moneda local la hacen proveedores con licencia. Consultar con un abogado antes de lanzar |
| Bugs en el programa | Tests en LiteSVM desde el día 1, auditoría externa antes de mainnet y autoridad de actualización en multisig |
| Agente de IA engañado (prompt injection) | El agente solo puede llamar a `ejecutar_ruta`, limitada por el programa |
| Miembros que no pagan (SolarSplit) | Alerta 5 días antes (off-chain), los demás pueden cubrir y la deuda queda registrada on-chain y se suma a la próxima cuota. Tras los días de gracia, cualquier miembro puede cancelar y hay reembolso |
| Disponibilidad de rutas por país | Catálogo solo con rutas legales; mapa de demanda para sumar socios |
| Dependencia de USDC | Soportar más de una stablecoin regulada a futuro |

---

## 6. Próximos pasos después del hackathon

1. Integrar una o dos APIs reales de conversión con sandbox para USD, EUR, BRL, MXN, COP y ARS.
2. Piloto con usuarios reales: un grupo de convivientes y un grupo de freelancers.
3. Ir a exchanges y fintechs locales para cubrir los corredores sin ruta del mapa de demanda.
4. Bancos: entrar por redes que ya conectan instituciones financieras con stablecoins, como la red de pagos de Circle (CPN), primero a través de un socio con licencia.
5. Auditoría del programa y lanzamiento en mainnet.
6. **Tuk Tuk** como automatización on-chain para disparar `liberar` (reemplaza el cron en Railway).
7. Mecanismo de propuestas genérico para cambiar miembros de un grupo SolarSplit: una cuenta `Propuesta` con tipos `CambiarDestinatario`, `AgregarMiembro` y `QuitarMiembro`. Las cuotas se recalculan en la misma propuesta y el programa valida que la suma siga cubriendo el monto total. El cambio se aplica al cierre del período.
8. Sumar como segundo firmante de `confirmar_entrega` la confirmación del proveedor de salida (vía webhook) si el volumen lo justifica.

---

## Fuentes

- Banco Mundial — [Remittance Prices Worldwide](https://remittanceprices.worldbank.org)
- Banco Mundial — [Global Findex 2025, comunicado](https://www.worldbank.org/en/news/press-release/2025/07/16/mobile-phone-technology-powers-saving-surge-in-developing-economies)
- CGAP — [Findex 2025: why financial inclusion needs to be more responsible](https://www.cgap.org/blog/findex-2025-why-financial-inclusion-needs-to-be-more-responsible)
- FIDA / IFAD — [Remittances nearly doubled in a decade to reach US$729 billion in 2025](https://www.ifad.org/en/w/news/remittances-nearly-doubled-in-a-decade-to-reach-us-729-billion-in-2025-new-ifad-report-finds)
- Yahoo Finance / Cryptonews — [Stablecoin supply hits $315B in Q1](https://finance.yahoo.com/markets/crypto/articles/stablecoin-crypto-supply-hits-315b-122608768.html)
- Solana Compass — [Solana stablecoin supply hits new all-time high of $17.3B](https://solanacompass.com/news/solana-stablecoin-supply-hits-new-all-time-high-of-173b)
- a16z crypto — [How Argentina uses stablecoins, in 5 charts](https://a16zcrypto.com/posts/article/how-argentina-uses-crypto-5-charts)
- AppGoblin — [Splitwise (Android)](https://appgoblin.info/apps/com.Splitwise.SplitwiseMobile)
- Helium / Solana Compass — [Tuk Tuk: on-chain cron jobs](https://solanacompass.com/learn/accelerate-25/scale-or-die-at-accelerate-2025-tuk-tuk-on-chain-cron-jobs)
- Comparativas de proveedores de conversión: [BlindPay](https://blindpay.com/resources/more/best-stablecoin-offramp-latin-america-2026), [Lumx](https://lumx.io/blog-posts/best-stablecoin-off-ramp-apis-2026), [Paymentscan](https://paymentscan.xyz/blog/best-stablecoin-payout-providers-latin-america)
- Circle — [Circle Payments Network](https://www.circle.com/cpn)
- CNV — [Régimen de PSAV (RG 1172/2026)](https://www.argentina.gob.ar/normativa/recurso/219405/texact-TituloXIV-CapIII/htm)
- Solana — [Instalación del entorno](https://solana.com/docs/intro/installation)

*Datos consultados el 28 de noviembre de 2026.*
