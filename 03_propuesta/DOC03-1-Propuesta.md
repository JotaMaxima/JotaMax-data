# Solar — Bóvedas programables en Solana

> **Nombre provisorio.** Opciones en discusión: **SEV** (Split · Exchange · Vault) o **PACTO** (Pozo · Ahorro · Cambio · Transferencia · Objetivo).
> Este documento es el contexto del proyecto para el hackathon de Solana: qué construimos, con qué tecnologías y por qué tiene mercado.

---

## Resumen

Solar es una plataforma de **bóvedas programables** en Solana. Una bóveda guarda dólares digitales (USDC) y los libera **solo cuando se cumple una regla** que nadie puede saltar, ni siquiera la plataforma. Con esa única pieza resolvemos tres problemas:

| Módulo | Problema que resuelve | Regla de la bóveda |
| --- | --- | --- |
| **SolarVault** | Ahorrar para una meta sin que la plata pierda valor ni se gaste antes de tiempo | Se libera al llegar a la fecha o al monto meta |
| **SolarSplit** | Juntar plata en grupo (alquiler, servicios, viajes) sin perseguir a nadie | Paga sola al destinatario al vencimiento, si el pozo está completo |
| **SolarExchange** | Cobrar o pagar entre países, en cualquier moneda, sin intermediarios caros | Se libera cuando el pago llega a destino; si falla, se devuelve |

Los tres módulos se conectan: **un cobro que entra por SolarExchange se reparte automáticamente** entre el pozo del alquiler (SolarSplit) y una meta de ahorro (SolarVault).

---

## 1. El problema

En Latinoamérica, y especialmente en Argentina, manejar plata tiene tres fricciones que se repiten:

1. **Ahorrar es difícil.** La moneda local pierde valor, y la plata disponible se termina gastando. Mucha gente ahorra fuera del sistema formal o no tiene cómo ahorrar en dólares de forma simple.
2. **Juntar plata en grupo genera desconfianza.** En convivencias, viajes o proyectos, alguien tiene que cobrarle a los demás, adelantar plata o llevar la cuenta de quién pagó. Las apps actuales registran las deudas, pero no mueven la plata.
3. **Cobrar del exterior es caro y lento.** Freelancers y familias pierden plata en comisiones y conversiones, y muchas veces dependen de intermediarios: un amigo que recibe y reenvía, o una cuenta en una fintech extranjera que no todos pueden o se animan a abrir.

---

## 2. La solución: una bóveda, tres usos

Las tres ideas son la misma cosa: **plata guardada en una bóveda de Solana que se libera solo cuando se cumple una regla**. Cambia quién aporta, quién recibe y qué condición libera los fondos. Por eso se construye **un solo programa en Rust**, no tres.

| | SolarVault | SolarSplit | SolarExchange |
| --- | --- | --- | --- |
| Para qué | Ahorrar para una meta (una compra, un fondo de reserva) | Juntar entre varios un gasto recurrente | Cobrar o pagar entre países |
| Quién aporta | Una persona | Varios miembros | Quien paga |
| Quién recibe | La misma persona | Un destinatario fijo (por ejemplo, el propietario) | Quien cobra, por la ruta elegida |
| Qué libera la plata | Llegar a la fecha o al monto meta | Fecha de vencimiento + pozo completo | Confirmación de que el pago llegó |
| Si algo falla | Retiro anticipado con 48 h de espera | Días de gracia y aviso al grupo; si se cancela, cada uno recupera lo suyo | Reembolso a quien pagó u otra ruta |
| Excedente | No aplica | Se devuelve a quien pagó de más o queda como saldo a favor | No aplica |

### 2.1 SolarVault — ahorro para una meta

- El usuario crea una meta: nombre, monto objetivo y fecha (por ejemplo, "Notebook — USD 900 — marzo").
- Hace aportes chicos y frecuentes. Como una transacción en Solana cuesta una fracción de centavo, los microaportes no pierden valor por comisiones.
- **Conversión a dólar estable:** si aporta en SOL u otro token, se convierte a USDC en el momento con un exchange descentralizado (Jupiter). Los aportes en pesos requieren un proveedor que convierta moneda local a USDC (en el hackathon se simula).
- La bóveda no se puede vaciar antes de tiempo. Para no dejar la plata atrapada, existe un **retiro anticipado con 48 h de espera**: frena el impulso sin bloquear una emergencia.
- No es un producto de inversión: **no promete rendimientos** ni se presenta como plan de jubilación. Es ahorro en dólares digitales con reglas.

### 2.2 SolarSplit — pozo grupal que paga solo

- Se crea un grupo (por ejemplo, **"Depto 3B"**) con miembros, la cuota de cada uno, el destinatario y la fecha de vencimiento.
- Cada miembro deposita su cuota en USDC cuando quiere, incluso en partes.
- Al vencimiento, si el pozo está completo, la bóveda **paga el total al destinatario** automáticamente.
- **Si alguien no pagó:** no se paga incompleto; se avisa al grupo y se abren días de gracia. Si el grupo cancela, cada miembro recupera exactamente lo que aportó.
- **Caso especial, quien pagó de más:** el programa guarda cuánto aportó cada miembro. Después del pago, el excedente **se reintegra a quien lo puso** o queda **como saldo a favor** para el período siguiente (se elige al crear el grupo).
- **Seguridad:** cambiar el destinatario requiere la aprobación de **todos** los miembros. Así nadie puede desviar el pozo a su propia wallet.

### 2.3 SolarExchange — cobros internacionales con un agente de IA

Un agente de IA hace llegar un pago de cualquier moneda a cualquier moneda y cuenta, por la ruta más barata, y garantiza que **la plata llega o se devuelve**.

**Para quién:** freelancers, agencias y familias que cobran o pagan entre países, incluida la gente que no puede o no quiere abrir una cuenta en EE. UU. o en una fintech extranjera.

**Cómo funciona, como una conversación:**

1. Quien paga y quien cobra hablan en un chat con el agente. Quien paga dice qué tiene ("euros en un banco de España"); quien cobra dice qué quiere ("pesos en mi cuenta de Argentina").
2. El agente arma 2 o 3 rutas y les muestra a los dos lo mismo: cuánto cuesta, cuánto llega y en cuánto tiempo. Ejemplo: euros por SEPA → EURC → USDC en Solana → pesos por transferencia a un CVU.
3. Cuando los dos aceptan, se crea un **acuerdo de pago** en Solana con el monto, la ruta y un plazo. La cotización queda fija por unos minutos.
4. Quien paga deposita por el medio que ya usa. La plata entra a una **bóveda escrow** que no controla ninguna de las partes, ni la empresa.
5. El agente ejecuta la ruta **dentro de los límites del programa**. Cuando el proveedor de salida confirma la acreditación, el acuerdo se cierra.
6. Si algo falla, el programa devuelve los fondos o el agente propone otra ruta.

**El agente nunca custodia la plata.** Decide la ruta, pero solo puede llamar a una instrucción (`ejecutar_ruta`) que el programa limita: destinos permitidos y montos máximos. Si alguien engaña al agente con instrucciones escondidas (prompt injection), igual no puede vaciar la bóveda.

**Cuando no hay ruta:** el agente lo dice, ofrece alternativas (recibir USDC en una wallet, llegar a dólares en lugar de moneda local, o un intercambio P2P protegido por escrow) y registra el corredor pedido en un **mapa de demanda**, que después sirve para buscar alianzas con fintechs y bancos.

### 2.4 Cómo se conectan los módulos

> **Lucía** es diseñadora en Argentina. Una clienta de España le paga 300 € por **SolarExchange**. Al llegar, Solar reparte el cobro solo: su parte del alquiler va al pozo de **"Depto 3B"** en SolarSplit y una parte va a su meta **"Notebook"** en SolarVault. A fin de mes, el pozo completo paga el alquiler al propietario.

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
| Automatización | **Tuk Tuk** (Helium) o un cron en el backend | Disparar `liberar` al vencimiento |
| Agente de IA | LLM con herramientas (*tool calling*) | Negociar el pago y elegir rutas en SolarExchange |
| Backend | **Railway** | API, cron, webhooks de Helius y clave de sesión del agente |
| Hosting del frontend | **Vercel** | Deploy del frontend en cada push |
| Plantilla inicial | `npx create-solana-dapp@latest --template nextjs-anchor` | Arranca todo el stack en un comando |

### 3.2 Programa on-chain (Anchor)

**Cuentas:**

| Cuenta | Semillas (PDA) | Qué guarda |
| --- | --- | --- |
| `Boveda` | `["boveda", creador, id]` | Tipo (`Vault`, `Split`, `Exchange`), miembros, destinatario, monto meta, fecha, estado, modo de excedente |
| `Aporte` | `["aporte", boveda, miembro]` | Cuánto aportó cada miembro en el período |
| `ReglaReparto` | `["reparto", owner]` | Cómo se divide un cobro entrante entre bóvedas (por ejemplo, 40% alquiler y 20% meta) |
| `Acuerdo` | `["acuerdo", pagador, id]` | Monto, monedas, ruta elegida, plazo y estado (SolarExchange) |
| `Politica` | `["politica", boveda]` | Destinos permitidos y límites del agente |
| Cuenta de USDC de la bóveda | ATA de la PDA `Boveda` | Los fondos; solo el programa puede moverlos |

**Instrucciones:**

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

**Reglas de diseño:**

- Montos siempre en enteros (`u64`, unidades mínimas de USDC). Nunca `f64` para dinero.
- Errores con `#[error_code]` y validaciones con `require!`.
- Un programa de Solana **no se ejecuta solo en una fecha**: `liberar` lo dispara cualquiera, pero el programa solo lo acepta si se cumple la regla. Por eso quien dispara no puede hacer trampa.
- Las keypairs nunca se suben al repositorio.

### 3.3 Flujo general

```
                 ┌───────────────────────────────┐
  Cobro externo  │        SolarExchange          │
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
             │   SolarSplit     │  │   SolarVault     │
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
solar/
├── anchor/
│   ├── programs/solar/src/
│   │   ├── lib.rs              # entrypoint e instrucciones
│   │   ├── state/              # Boveda, Aporte, ReglaReparto, Acuerdo, Politica
│   │   ├── instructions/       # una instrucción por archivo
│   │   └── errors.rs
│   └── tests/                  # LiteSVM
├── app/                        # Next.js + @solana/kit
│   └── generated/              # cliente generado por Codama (no se edita a mano)
├── agent/                      # agente de rutas (SolarExchange) + catálogo simulado
├── backend/                    # cron de liberar, webhooks, API (Railway)
├── codama.json
└── README.md
```

---

## 4. Alcance del hackathon y demo

Tres productos completos no entran en un hackathon; uno bien hecho, sí. Orden de prioridades:

1. **Prioridad 1:** programa de bóvedas con **SolarVault y SolarSplit** funcionando de punta a punta en devnet, con tests en LiteSVM.
2. **Prioridad 2:** `repartir_cobro`, para que un cobro alimente las otras bóvedas.
3. **Prioridad 3:** **SolarExchange** con el agente y un catálogo de rutas simulado (con los rieles reales: SEPA, Pix, SPEI, CVU).

**Demo (≈ 3 minutos):**

1. Lucía recibe 300 € de una clienta en España (SolarExchange: el agente muestra rutas, ambas partes aceptan, el pago entra al escrow y se acredita).
2. El cobro se reparte solo: parte al pozo "Depto 3B" y parte a la meta "Notebook".
3. Sus compañeros de departamento depositan su cuota en partes; uno paga de más.
4. Llega el vencimiento (configurado 2 minutos en el futuro): el pozo paga el alquiler al propietario y el excedente vuelve a quien pagó de más.
5. Cierre de seguridad: se intenta que el agente "mande todo a otra wallet" y el programa lo rechaza en vivo.

Si SolarExchange no llega a tiempo, la demo funciona igual con un cobro simulado que entra y se reparte.

---

## 5. Estudio de mercado

### 5.1 Tamaño del mercado

| Indicador | Dato | Por qué importa |
| --- | --- | --- |
| Stablecoins en circulación (mundo) | USD 315.000 M en el primer trimestre de 2026, récord ([Yahoo Finance / Cryptonews](https://finance.yahoo.com/markets/crypto/articles/stablecoin-crypto-supply-hits-315b-122608768.html)) | El dólar digital es infraestructura masiva, no un nicho |
| Volumen de transacciones con stablecoins | Más de USD 28 billones en el primer trimestre de 2026, más que Visa y Mastercard juntas (misma fuente) | Ya se usan para pagar, no solo para especular |
| Stablecoins en Solana | Récord de USD 17.300 M (25 sep 2026); Solana es la tercera red en stablecoins ([Solana Compass](https://solanacompass.com/news/solana-stablecoin-supply-hits-new-all-time-high-of-173b)) | Hay liquidez en USDC en la red que usamos |
| Stablecoins en Latinoamérica | USD 324.000 M movidos en 2025, +89% anual ([Stablecoin Insider](https://mx.linkedin.com/in/gabroit/de)) | La región es el laboratorio mundial del dólar digital |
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

| Competidor | Qué hace | Qué le falta frente a Solar |
| --- | --- | --- |
| Splitwise, Tricount, Settle Up | Registran quién debe a quién | No mueven la plata: los pagos siguen siendo manuales |
| SolSplit, Splitfare, "even" (hackathons) | Dividen cuentas y saldan en cripto | Saldan **después** de gastar; no juntan antes ni pagan solos al vencimiento |
| Airtm, exchanges con P2P | Cuentas en dólares, conversión y retiro | Hay que abrir cuenta en su plataforma; comisiones por envío y retiro; sin negociación entre partes |
| APIs de pagos con stablecoins (Bridge, BlindPay, Bitso Business, Conduit) | Convierten stablecoins en moneda local | Son infraestructura para empresas, no un producto para personas. **Para Solar son proveedores, no competidores** |
| Bancos y billeteras virtuales | Ahorro y transferencias en moneda local | Ahorro en moneda que pierde valor; reglas que puede cambiar la entidad |

### 5.4 Diferenciación

1. **Juntar antes y pagar solo**, en lugar de anotar deudas.
2. **Reglas que nadie puede cambiar**, ni la plataforma: la confianza está en el código, no en una persona.
3. **Un flujo completo**: cobrar, repartir, ahorrar y pagar en el mismo producto.
4. **Agente que compara proveedores** como un buscador de vuelos, sin custodiar la plata.
5. **Costos de centavos**: microaportes sin comisiones que se coman el ahorro.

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
| Miembros que no pagan (SolarSplit) | Días de gracia, avisos y reembolso si se cancela |
| Disponibilidad de rutas por país | Catálogo solo con rutas legales; mapa de demanda para sumar socios |
| Dependencia de USDC | Soportar más de una stablecoin regulada a futuro |

---

## 6. Próximos pasos después del hackathon

1. Integrar una o dos APIs reales de conversión con sandbox para USD, EUR, BRL, MXN, COP y ARS.
2. Piloto con usuarios reales: un grupo de convivientes y un grupo de freelancers.
3. Ir a exchanges y fintechs locales para cubrir los corredores sin ruta del mapa de demanda.
4. Bancos: entrar por redes que ya conectan instituciones financieras con stablecoins, como la red de pagos de Circle (CPN), primero a través de un socio con licencia.
5. Auditoría del programa y lanzamiento en mainnet.

---

## Fuentes

- Banco Mundial — [Remittance Prices Worldwide](https://remittanceprices.worldbank.org)
- Banco Mundial — [Global Findex 2025, comunicado](https://www.worldbank.org/en/news/press-release/2025/07/16/mobile-phone-technology-powers-saving-surge-in-developing-economies)
- CGAP — [Findex 2025: why financial inclusion needs to be more responsible](https://www.cgap.org/blog/findex-2025-why-financial-inclusion-needs-to-be-more-responsible)
- FIDA / IFAD — [Remittances nearly doubled in a decade to reach US$729 billion in 2025](https://www.ifad.org/en/w/news/remittances-nearly-doubled-in-a-decade-to-reach-us-729-billion-in-2025-new-ifad-report-finds)
- Yahoo Finance / Cryptonews — [Stablecoin supply hits $315B in Q1](https://finance.yahoo.com/markets/crypto/articles/stablecoin-crypto-supply-hits-315b-122608768.html)
- Solana Compass — [Solana stablecoin supply hits new all-time high of $17.3B](https://solanacompass.com/news/solana-stablecoin-supply-hits-new-all-time-high-of-173b)
- Stablecoin Insider — [The LATAM Stablecoin Economy 2026 (resumen)](https://mx.linkedin.com/in/gabroit/de)
- a16z crypto — [How Argentina uses stablecoins, in 5 charts](https://a16zcrypto.com/posts/article/how-argentina-uses-crypto-5-charts)
- AppGoblin — [Splitwise (Android)](https://appgoblin.info/apps/com.Splitwise.SplitwiseMobile)
- Helium / Solana Compass — [Tuk Tuk: on-chain cron jobs](https://solanacompass.com/learn/accelerate-25/scale-or-die-at-accelerate-2025-tuk-tuk-on-chain-cron-jobs)
- Comparativas de proveedores de conversión: [BlindPay](https://blindpay.com/resources/more/best-stablecoin-offramp-latin-america-2026), [Lumx](https://lumx.io/blog-posts/best-stablecoin-off-ramp-apis-2026), [Paymentscan](https://paymentscan.xyz/blog/best-stablecoin-payout-providers-latin-america)
- Circle — [Circle Payments Network](https://www.circle.com/cpn)
- CNV — [Régimen de PSAV (RG 1172/2026)](https://www.argentina.gob.ar/normativa/recurso/219405/texact-TituloXIV-CapIII/htm)
- Solana — [Instalación del entorno](https://solana.com/docs/intro/installation)

*Datos consultados el 28 de noviembre de 2026.*
