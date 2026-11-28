# Solar — Bóvedas programables en Solana

> **Nombre** solVEX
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
