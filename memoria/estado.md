# Estado actual de Delycia

Última actualización: 2026-12-28.

## Negocio
- Restaurante casual de comida casera artesanal. Av. San Pablo de Tarso esq. Las Hortensias (al lado del
  Cond. La Pradera), Santa Cruz de la Sierra. Tel. 33212850. Atención **18:00–23:30** (antes 12:00–15:00; cambio informado el 2026-11-01).
- **Situación: crisis.** Deudas con proveedores y personal, ventas bajas, insumos caros.
- **09/11: se evalúa si seguir o cerrar.** Harumi tampoco querría seguir (sin confirmar); Yasser este mes tendrá menos efectivo para cubrir faltantes. Sociedad con Harumi: 50-50 con Yasser 50+1 (dicho por Yasser).

## Equipo
| Persona | Rol | Nota |
|---|---|---|
| Yasser | Dueño; finanzas, redes y WhatsApp | Trabaja además en remoto (DevOps) |
| Harumi | Control diario de costos, gastos y ventas | |
| Dña. Ely | Cocina | |
| Samuel | (rol: pendiente) | Sueldo adeudado pagado 30/10 (823,50) |
| Yaque | (rol: pendiente) | Sueldo adeudado pagado 30/10 (683,33) |
| Celina | Personal de cocina | Entró el 26/08/2026 (✅ dicho por Yasser 28/12). Sueldo 3.500 Bs/mes según certificado de trabajo del 28/12; ⚠️ sin confirmar: antes se anotó 12,80 Bs/h |

## Números clave
| Dato | Valor | Estado |
|---|---|---|
| Alquiler | 2.000 Bs/mes | ✅ fijo; se paga a fin del mes en curso (~día 28). Octubre pagado el 28/10 por Yasser; **noviembre vence ~28/11** |
| Luz (CRE) | factura 681 / 712,30 / 742 (ago/sep/oct); a pagar −250 = 431 / 462,30 / 492 | ⚠️ "−250" sin confirmar; ago–oct impagos |
| Agua (Saguapac) | factura 108,95 / 196,87 / 99,01 (ago/sep/oct); a pagar −80 = 28,95 / 116,87 / 19,01 | ⚠️ "−80" sin confirmar; ago–oct impagos |
| Gas | pendiente | ❓ sin registros |
| Sueldos mensuales (planilla) | pendiente | ❓ |
| Pago por hora al personal | 12,80 Bs/h | ✅ dicho por Yasser 14/12 (6 h = 76,80 Bs) |
| Precio plato del día | ≈ 38 Bs | ⚠️ confirmar con `datos/ventas_por_plato.csv` |
| Deuda con terceros | ≈ 6.552,13 Bs | al 02/11 (Siesam 1.200 + comida 3.102 + luz 1.385,30 + agua 164,83 + barril 700); ver `deudas.md` |
| Préstamo de Yasser al negocio | 4.806,83 Bs | pagos 28/10–02/11 (los 5.000 de antes quedan descartados); Sheet "Préstamo Yasser" |
| Ventas diarias promedio | ≈ 1.031 Bs | 17/10–31/10: 15.461 Bs ÷ 15 días (`ventas_por_dia.csv`) |
| Food cost % | pendiente | faltan compras de insumos registradas |

## Caja (saldos de inicio de mes, dados por Yasser)
| Fecha | Efectivo (Bs) | Cuenta bancaria (Bs) | Total (Bs) | Nota |
|---|---:|---:|---:|---|
| 2026-11-01 (inicio de noviembre) | 56,70 | 1.792,79 | 1.849,49 | Efectivo = fondo de apertura del 01/11 en `cierres_caja.csv` ✅. Cuenta = saldo de inicio de noviembre, antes de las ventas del 01/11 ✅ |

Cálculo: 56,70 + 1.792,79 = 1.849,49. Es el saldo inicial para el flujo de caja de noviembre.

**Cómo entra el dinero QR:** los cobros QR caen en una **cuenta puente**; de ahí se consolidan y se hace un solo
depósito a la cuenta del negocio (la de 1.792,79). ⚠️ Pendiente: saldo de la cuenta puente al 01/11 y cada cuánto se
pasa a la cuenta principal (si tenía saldo, también es caja del negocio).

## Sistemas y datos
- **Siesam** (sistema anterior): cortado por deuda. Se le deben 1.800 Bs en 3 cuotas mensuales de 600.
- **Sistema propio (`delycia-pos`)**: 1–2 semanas de ventas registradas. Export diario 01:00 → `datos/`.
- **Mejoras v2 del POS** (02/11, `main` 2548528): envío automático a cocina, retiros de efectivo, cuenta de origen y
  n° de comprobante en pagos, reporte "Pagos a proveedores" y **libro de caja y bancos** (reemplaza el cuaderno).
  **Listo en código, falta desplegar** en la EC2.
- **Cuaderno de caja por día** (07/12): vista nueva en Caja y bancos, en la rama `claude/kind-mendel-0xfrlz` de delycia-pos; ⏳ falta fusionar a `main` y desplegar. Detalle en `skills/sistema/SKILL.md` ([v2]).
- Gastos operativos (alquiler, luz, sueldos...) se registran en el POS como compras de la categoría
  "Gastos operativos" (`datos/gastos.csv`, tipo `gasto_operativo`). El préstamo NO va en el POS.
- No hay registros previos de gastos ni costos fijos. Al 01/11 `gastos.csv` está vacío (no se registran compras).
- Fiado pendiente al 03/11: 1.820 Bs en 23 órdenes (`cuentas_por_cobrar.csv`). **Tope: 400 Bs por persona** (desde 03/11).
  En el POS, "eli" y "elizabeth" son **la misma persona** (Elizabeth): sumar ambas (688 Bs al 03/11). ✅ dicho por Yasser 03/11

## Datos operativos conocidos
- **Dos papas distintas:** "Papa cruda" (POS, kg) = papa **ya cortada** que vende Fabio papas; "Papa entera con
  cáscara" (kg, se compra por **arroba**) = la que a veces se compra aparte. ✅ dicho por Yasser 05/11.
  **Arroba = 11,5 kg** (dicho por Yasser 05/11; escribió "1,,5", interpretado como 11,5 ⚠️ confirmar).
  **Libra = 0,46 kg** (referencia de internet: arroba = 25 libras → 11,5 ÷ 25; ⚠️ sin confirmar con proveedor).
- **Papa entera pelada (20/11, Yasser):** 1 arroba ≈ 11,5 kg → 9,6 kg pelada (rendimiento 83,5 %, merma 16,5 %).
  Arroba a **120 Bs** (⚠️ escribió "120kg", interpretado como 120 Bs; ¿incluye moto?) → 120 ÷ 9,6 = **12,50 Bs/kg pelada**
  vs Fabio 13 Bs/kg (ya cortada, a crédito). Punto de equilibrio: arroba puesta en local ≤ 124,80 Bs (13 × 9,6).
- Papa frita: ≈ 470 g por kg facturado (≈ 48 % pérdida al freír + ≈ 2 % faltante del proveedor). Referencia
  teórica era 37,5 % de merma. ⚠️ Confirmar con muestras más grandes.
- **Gaseosas 500 ml (28/11, Yasser):** para una promo nos dan **10 % de descuento** en 500 ml y **20 % en Zero**
  (✅ confirmado 28/11: descuento de **Embol** sobre el precio de compra). Último costo
  500 ml: 27,90 ÷ 6 = 4,65 Bs (`gastos.csv` 19/11) → 4,19 Bs con −10 %, 3,72 Bs con −20 %. PVP 9 Bs.
- En reportes viejos de Siesam, "SALCHIPAPA CLASICA" = salchipapa de pollo.

## Pendientes de dato (pedir a Yasser)
1. Gas: monto mensual. Luz y agua: ¿qué es el "−250" (CRE) y el "−80" (Saguapac)? ¿Fecha de corte de CRE?
2. Sueldos mensuales de cada persona (no solo lo adeudado) y roles de Samuel y Yaque.
3. Fechas de las cuotas de Siesam (la 1.ª se pagó el 02/11).
4. Precio exacto de la mozzarella (≈ 140 Bs por 2 kg).
5. ¿Los proveedores (carne, papas, abarrotes, verduras) están cobrando ya? ¿Fechas?
6. **Revisar al terminar la carga en el POS:** cómo manejar la merma de la papa (1 kg cruda ≠ 1 kg frita) en
   compras, inventario y recetas. Yasser pidió no tratarlo todavía.

7. **POS v2:** desplegar (respaldo antes) y cargar saldos iniciales de Efectivo / Banco (QR) / ATC-PeYa en Caja y
   bancos. Decidir: ¿la cuenta puente del QR es la cuenta "Banco"? ¿Harumi ve el libro? ¿traspasos hacia Efectivo?

8. **Tiempo de preparación por plato** (minutos): no está en el archivo de costos ni en el export. Pedir a Dña. Ely
   cronometrar o pedir en delycia-pos un reporte de tiempos de cocina (el KDS guarda las horas). Para decidir qué
   platos sacar de la carta.

9. **POS en celular** (probado 07/12 en `main` 40992b1, a 390 px): todas las pantallas caben salvo **Vender**: al
   cargar la carta la página queda de ~1.026 px de ancho (la fila de categorías estira la grilla) y no se puede
   achicar con los dedos (zoom bloqueado). Arreglo probado: en `pos-screen.tsx` agregar `grid-cols-[minmax(0,1fr)]`
   a la grilla; queda un sobrante de 17 px en la fila Nueva/Guardar/Cobrar. Pedirlo en una sesión de delycia-pos.

10. **Pedido YPFB (final 18/12):** 350 sándwiches + 100 porciones niño, 14.650 Bs, anticipo 7.325 (antes: 300 enteros + 50 partidos = 100 porciones niño con
   ración de papas completa; caja + sticker 2,50 Bs para los 350, adultos y niños) con cocina en el evento. Falta: costos de logística
   (personal, mobiliario, transporte, gas), fecha, datos del cliente, factura sí/no → enviar proforma.

## En espera (no considerar)
- Cierre del 30/10: "cuentas pagadas de yaque −285, samuel −200 y michael −112" (cajón). Yasser lo revisa con
  Harumi; **no tomarlo en cuenta** hasta que avise.
  Los −112 "de michael" **no son de Michael** (Yasser, 03/11): no descontarlos de su fiado (145 Bs).
