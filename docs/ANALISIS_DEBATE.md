# Molinete — Análisis crítico por debate multi-modelo

Dos debates de dos rondas entre modelos distintos (Cursor/Composer, Antigravity/Gemini, OpenCode). En la Ronda 1 cada modelo analizó los docs por separado; en la Ronda 2 cada uno leyó los otros informes y los refutó. Las cifras del dossier no fueron verificadas contra fuentes externas.

- **Debate 1:** sobre la propuesta original (`INVESTIGACION_Y_PROPUESTA.md` + PDF).
- **Debate 2:** sobre `DECISIONES_MVP.md` y el scaffold del monorepo (OpenCode participó solo en la Ronda 1).

---

## Debate 1 — Propuesta original

### Puntajes

| Modelo | App Overall (R1 → R2) | DeFi (R1 → R2) |
|---|---|---|
| Gemini | 8.5 → 8.0 | 6.5 → 5.5 |
| Composer | 7.0 → 6.5 | 5.5 → 5.0 |
| OpenCode | 6.0 → 7.0 | 4.0 → 4.0 |

Consenso: **App ~7/10**, **DeFi ~5/10**.

### Puntos fuertes
1. **Escrow USDC anti-rug + `claim_refund`.** El dinero no va al organizador al comprar; diferenciador real frente a ticketeras NFT (YellowHeart) y productoras insolventes (Passline / Ley 24.240).
2. **Dossier de evidencia real.** PROFECO/Bad Bunny, DOJ vs Live Nation, Brava Madrid €96.000, UFECI/Quentro.
3. **Reventa atómica con tope +10%.** Resuelve el desacople pago–ticket de Quentro; el rechazo en vivo de la reventa a +50% es el mejor momento de la demo.
4. **Guion de demo de 2 minutos** pensado para jurado (dolor → ataques que fallan en vivo → QR vivo vs captura).
5. **Encaje Latam y 100% USDC sin token propio** (evita el fracaso de `$GET`/`$SEAT`; protege del reembolso licuado por inflación).

### Puntos débiles
1. **Crítico — Overscope para 36h sin código.** Más de 10 instrucciones + yield + oráculo + seguro + QR + barra.
2. **Crítico — Yield sin fuente y números irreales.** Un PDA con USDC no rinde; 50 USDC al 5–8% anual por 1–3 meses ≈ 0,1–1 USDC, no "$3". Contradicción entre "todo el yield al fan" (§1) y "spread del yield" como negocio (§5).
3. **Crítico — Seguro paramétrico insolvente.** Correlación de siniestro del 100%: un pool por evento solo devuelve lo aportado. Sin oráculo climático en devnet. Riesgo regulatorio con la SSN (Ley 17.418).
4. **Crítico/Alto — Trust model de settle/cancel indefinido.** Sin quórum ni timeout el anti-rug es "trust me"; retener el 100% deja sin capital de trabajo a la productora.
5. **Alto — QR y barra.** El payload `{ticket, ts, sig}` no autoriza montos (un bartender puede drenar el saldo); `signMessage` cada 30s = popup en la fila; replay dentro de la ventana.
6. **Alto — Bypass del tope vendiendo la wallet.** El doc critica a SeatlabNFT por lo mismo; ninguna arquitectura on-chain lo impide.

### Puntos ciegos detectados en la Ronda 2
- Festivales multi-día / cancelación parcial (el propio caso Lollapalooza 2018 canceló solo el día 3).
- `bar_balance` en reventa: si viaja con el ticket, el tope +10% impide revender una entrada con saldo cargado.
- Ticket listado en reventa mientras se hace check-in → venta de una entrada ya usada.
- Validar el mint de USDC (cualquiera puede crear un token llamado "USDC").
- Pérdida de la clave del fan = pérdida irreversible de entrada, saldo y reembolso.
- Asimetría de premios: App $5.000 vs DeFi $250 → priorizar App.

### Resolución de desacuerdos
- Verificar la firma del QR **off-chain en el escáner** (offline-first) y enviar `check_in` en segundo plano; esperar confirmación en la puerta recrea el colapso del Estadio Azteca.
- Token-2022 non-transferable **no** evita la venta de wallet: alcanza un PDA cuyo `owner` solo cambia en `buy_resale`, y decirlo con honestidad.
- Los "$3" solo si se presentan como "~$0,50 de yield + ~$2,50 de rebate del organizador".
- Barra: mantener un `pay_bar(amount)` mínimo con monto firmado.
- Seguro: fuera del núcleo.

---

## Debate 2 — Decisiones del MVP (`DECISIONES_MVP.md`)

### Puntajes

| Modelo | App Overall (R1 → R2) | DeFi (R1 → R2) |
|---|---|---|
| Composer | 7.5 → 7.2 | 4.0 → 4.2 |
| Gemini | 8.2 → 7.8 | 6.5 → 4.5 |
| OpenCode | 7.0 (solo R1) | 4.0 (solo R1) |

Consenso: **App ~7.5/10** (estable), **DeFi ~4.3/10** (baja: sin seguro y con yield simulado, el bond no compensa).

### Nuevos puntos fuertes
1. **Reembolso automático por timeout (§2.1).** Elimina la dependencia de que el organizador declare la cancelación.
2. **Invariante "adelanto ≤ garantía" (§2.3).** Garantiza el 100% a los fans y es auditable. Simplificación propuesta: un solo `escrow_vault` por evento con la regla `vault ≥ tickets_activos × precio`, que se conserva en compra, adelanto, postergación y reembolsos parciales.
3. **Postergación acotada + ventana de reembolso de 7 días (§2.2).** Caso real que ninguna ticketera resuelve programáticamente.
4. **Session key + monto/nonce en barra (§3).** Elimina el popup cada 30s y el replay de cobros.
5. **Honestidad del alcance (§1).** Seguro insolvente fuera; yield corregido a ~0,40 USDC.

### Puntos débiles
1. **Crítico, nuevo — Un solo check-in anula el reembolso automático.** "No hubo check-ins" se rompe con una entrada propia escaneada. Requiere quórum.
2. **Crítico, heredado — Sin lógica de negocio.** `apps/contracts` es la plantilla (`initialize`/`increment`); siguen pendientes ~8–13 instrucciones (salió el seguro, entraron bond y postergación).
3. **Crítico, nuevo — El bond no da liquidez neta.** Depositar 3.000 para retirar 3.000 = Δ0. Garantiza solvencia, no capital para la productora sin caja (el caso Passline del pitch). Nota: si se cancela, el organizador pierde lo pagado al proveedor (3.000), igual que sin Molinete; solo deja de poder trasladar esa pérdida a los fans.
4. **Alto, nuevo — Contabilidad tras reembolsos parciales.** Si `claim_refund` no decrementa `active_tickets`, tras una postergación con muchos reembolsos el quórum es inalcanzable y los cupos no se pueden revender.
5. **Alto, nuevo — Session key incompleta.** Falta `revoke` (robo del celular), falta un campo `purpose` (un QR de puerta podría usarse como pago de barra). Guardar `session_key` + `expiry` en el `TicketAccount`.
6. **Alto, nuevo — El cashback simulado descalza el vault.** Acreditar 2 USDC "de yield" por check-in y cobrarlos del vault deja un faltante de 2.000 USDC con 1.000 asistentes. Debe salir de un `promo_pool` fondeado por el organizador.
7. **Medio, heredado — Docs contradictorias.** README y PDF siguen prometiendo seguro, oráculo y "$3 de cashback".

### Resolución de desacuerdos
- **¿A quién se reembolsa?** Al **dueño actual**, siempre el precio de cara `P` (nunca 1.1P). Reembolsar al pagador original le roba al comprador de reventa.
- **¿Quién envía `check_in`?** **Doble firma:** el escáner (`gate_authority`, paga el gas, el fan no necesita señal) **y** la session key del fan verificada on-chain (el organizador no puede inventar asistencia ni un tercero quemar la entrada antes de llegar).
- **Quórum:** **30% de `active_tickets`**, parametrizable, y **bloquear `buy_ticket` al iniciar el evento**. Con 10%, robar 10.000 USDC de fans requiere auto-comprar solo ~1.111 USDC de entradas (`q/(1−q)`), que además recupera al liquidar. Parametrizable porque en shows chicos el no-show es alto.
- **Barra:** `bar_balance` dentro del ticket. Una session key no puede mover USDC de la ATA del fan sin `approve` previo.
- **Timeout:** 24h desde `event_end_ts`, parametrizable (corto en la demo).
- **Sponsor bond:** solo el campo `bond_provider`, sin fee ni venderlo como DeFi (un tercero asumiría el 100% de la primera pérdida a cambio de una comisión chica).
- **Postergación:** máximo 1, hasta 60–90 días, con `nueva_fecha ≥ ahora + 7 días` para que la ventana de reembolso no quede vacía.
- **Reventa:** listing in-place (`resale_price: Option<u64>` en el `TicketAccount`); `check_in` y `claim_refund` lo limpian solos; `buy_resale` limpia `session_key`.

### Respuestas a las preguntas abiertas (§5)

| # | Pregunta | Respuesta |
|---|---|---|
| 1 | X del timeout | 24h desde el fin del evento |
| 2 | Postergaciones | 1, hasta 60–90 días |
| 3 | Ventana de reembolso | 7 días |
| 4 | Modelo de garantía | Sí, presentado como "solvencia garantizada", no como liquidez |
| 5 | Barra | Solo `pay_bar` contra `bar_balance` |
| 6 | Stack y roles | Anchor + Next.js; API Hono fuera del camino crítico. Una persona en contrato, una en app del fan + QR, una en escáner/organizador/pitch |

### Recomendación
Congelar ya `EventAccount` y `TicketAccount` (estado `Active | Listed | CheckedIn | Refunded`) y las instrucciones principales con tests LiteSVM antes de tocar la interfaz. Priorizar Best App Overall ($5.000) sobre Best DeFi ($250).
