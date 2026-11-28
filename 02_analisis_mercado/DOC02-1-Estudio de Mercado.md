# Estudio de mercado

## 5.1 Tamaño del mercado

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

## 5.2 Segmentos objetivo

| Segmento | Módulo principal | Dolor concreto |
| --- | --- | --- |
| Convivientes y estudiantes que comparten alquiler | SolarSplit | Cobrarle a los demás y adelantar plata |
| Grupos de viaje y equipos de trabajo | SolarSplit | Juntar plata antes de un gasto y saber quién pagó |
| Freelancers que cobran del exterior | SolarExchange + reparto | Comisiones, intermediarios y conversiones |
| Familias que envían o reciben remesas | SolarExchange | Costo promedio de 6,49% y demoras |
| Personas que quieren ahorrar en dólares | SolarVault | Inflación y falta de disciplina de ahorro |

## 5.3 Competencia

| Competidor | Qué hace | Qué le falta frente a Solvex |
| --- | --- | --- |
| Splitwise, Tricount, Settle Up | Registran quién debe a quién | No mueven la plata: los pagos siguen siendo manuales |
| SolSplit, Splitfare, "even" (hackathons) | Dividen cuentas y saldan en cripto | Saldan **después** de gastar; no juntan antes ni pagan solos al vencimiento |
| Airtm, exchanges con P2P | Cuentas en dólares, conversión y retiro | Hay que abrir cuenta en su plataforma; comisiones por envío y retiro; sin negociación entre partes |
| APIs de pagos con stablecoins (Bridge, BlindPay, Bitso Business, Conduit) | Convierten stablecoins en moneda local | Son infraestructura para empresas, no un producto para personas. **Para Solvex son proveedores, no competidores** |
| Bancos y billeteras virtuales | Ahorro y transferencias en moneda local | Ahorro en moneda que pierde valor; reglas que puede cambiar la entidad |

## 5.4 Diferenciación

**Por qué no es un "Payment Hub" genérico:** Solvex no es una wallet que transfiere USDC. Su núcleo es lógica on-chain propia: plata que se libera solo si se cumple una regla, aprobación unánime para cambiar el destinatario, deudas registradas on-chain y un agente de IA con límites que impone el programa, no el backend.

1. **Juntar antes y pagar solo**, en lugar de anotar deudas.
2. **Ahorro que se llena solo:** cada cobro se reparte automáticamente y una parte va a la meta de SolarVault, sin acción del usuario.
3. **Reglas que nadie puede cambiar**, ni la plataforma: la confianza está en el código, no en una persona.
4. **Un flujo completo**: cobrar, repartir, ahorrar y pagar en el mismo producto.
5. **Agente que compara proveedores** como un buscador de vuelos, sin custodiar la plata.
6. **Costos de centavos**: microaportes sin comisiones que se coman el ahorro.

## 5.5 Modelo de negocio

| Fuente de ingreso | Cómo funciona | Cuándo |
| --- | --- | --- |
| Comisión por envío (SolarExchange) | Porcentaje chico y visible del monto (por ejemplo, 0,8%), mostrado antes de confirmar | Desde el lanzamiento |
| Comisión por pago ejecutado (SolarSplit) | Monto fijo bajo cuando el pozo paga al destinatario | Desde el lanzamiento |
| Plan para grupos grandes y empresas | Suscripción para consorcios, equipos y empresas que pagan a muchas personas | Después de validar con usuarios |
| Referidos de exchanges | Comisión compartida cuando la ruta termina en un exchange con programa de afiliados | Con volumen |
| SolarVault | Gratis: es la puerta de entrada y genera hábito | Siempre |

**Ejemplo para el pitch (ilustrativo):** con 0,8% de comisión, 1.000 usuarios que mueven USD 500 por mes generan USD 4.000 mensuales solo en SolarExchange.

**Reglas para no perder la confianza:** la ruta se elige por lo que le conviene al usuario, no por el referido (y si una ruta paga referido, se muestra). Al principio no se invierte el saldo de las bóvedas para ganar rendimiento: eso sería custodiar fondos, con más riesgo y más regulación.

## 5.6 Impacto

- **Inclusión financiera:** personas que no pueden o no se animan a abrir una cuenta en el exterior acceden a ahorro en dólares y a cobros internacionales con una wallet.
- **Protección contra la inflación:** el ahorro queda en dólares digitales desde el primer aporte.
- **Menos costo en remesas:** cada punto porcentual menos sobre USD 168.600 M que recibe Latinoamérica equivale a unos USD 1.700 M por año que quedan en manos de las familias (cálculo propio sobre el dato de FIDA).
- **Menos conflictos en grupos:** nadie tiene que cobrarle a nadie ni adelantar plata; las reglas están a la vista de todos.

## 5.7 Riesgos y regulación

| Riesgo | Mitigación |
| --- | --- |
| Regulación de proveedores de servicios de activos virtuales (en Argentina, registro PSAV ante la CNV) | Diseño sin custodia: la plata está en bóvedas que controla el programa, no la empresa. La conversión a moneda local la hacen proveedores con licencia. Consultar con un abogado antes de lanzar |
| Bugs en el programa | Tests en LiteSVM desde el día 1, auditoría externa antes de mainnet y autoridad de actualización en multisig |
| Agente de IA engañado (prompt injection) | El agente solo puede llamar a `ejecutar_ruta`, limitada por el programa |
| Miembros que no pagan (SolarSplit) | Alerta 5 días antes (off-chain), los demás pueden cubrir y la deuda queda registrada on-chain y se suma a la próxima cuota. Tras los días de gracia, cualquier miembro puede cancelar y hay reembolso |
| Disponibilidad de rutas por país | Catálogo solo con rutas legales; mapa de demanda para sumar socios |
| Dependencia de USDC | Soportar más de una stablecoin regulada a futuro |
