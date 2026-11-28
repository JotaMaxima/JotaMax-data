# Próximos pasos después del hackathon

1. Integrar una o dos APIs reales de conversión con sandbox para USD, EUR, BRL, MXN, COP y ARS.
2. Piloto con usuarios reales: un grupo de convivientes y un grupo de freelancers.
3. Ir a exchanges y fintechs locales para cubrir los corredores sin ruta del mapa de demanda.
4. Bancos: entrar por redes que ya conectan instituciones financieras con stablecoins, como la red de pagos de Circle (CPN), primero a través de un socio con licencia.
5. Auditoría del programa y lanzamiento en mainnet.
6. **Tuk Tuk** como automatización on-chain para disparar `liberar` (reemplaza el cron en Railway).
7. Mecanismo de propuestas genérico para cambiar miembros de un grupo SolarSplit: una cuenta `Propuesta` con tipos `CambiarDestinatario`, `AgregarMiembro` y `QuitarMiembro`. Las cuotas se recalculan en la misma propuesta y el programa valida que la suma siga cubriendo el monto total. El cambio se aplica al cierre del período.
8. Sumar como segundo firmante de `confirmar_entrega` la confirmación del proveedor de salida (vía webhook) si el volumen lo justifica.
