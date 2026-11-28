# Arquitectura técnica

## 3.1 Tecnologías del hackathon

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
| Animación | **Lenis** + **GSAP** (ScrollTrigger) + **@gsap/react** (`useGSAP`) | Scroll suave y animaciones de scroll en la landing; las pantallas de transacciones usan scroll nativo |
| Animación de UI | **Motion** (`motion/react`) | Transiciones de componentes en la app: entrada y salida, layout, estados de carga y confirmación de transacciones |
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

## 3.3 Flujo general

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

## 3.4 Estructura sugerida del repositorio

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
