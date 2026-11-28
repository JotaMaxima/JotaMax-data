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
