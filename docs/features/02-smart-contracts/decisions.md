# 02. Smart contracts: decisiones

## Tomadas

### D1. El orden de construcción sigue el guion de demo

**Decisión:** compra y **Escrow Vault**, **Check-in**, cierre, **Resale**, **Bar Cashless**, yield.
**Por qué:** cada hito agrega un tramo de la demo; si falta tiempo se recorta desde el final y la demo igual cierra.
**Descartado:** adelantar **Resale** y **Bar Cashless** antes del cierre.

### D2. El Ticket es una cuenta del programa, no un NFT

**Decisión:** el **Ticket** es una cuenta propia del programa.
**Por qué:** solo cambia de dueño mediante **Resale**, así que el tope de precio no se puede esquivar con una transferencia directa.
**Descartado:** NFT de Metaplex Core. Se vería en la wallet, pero obliga a bloquear las transferencias externas.
**Costo:** el **Ticket** no aparece en la wallet ni en mercados de NFT.

### D3. El Dynamic QR lo emite una Session Key

**Decisión:** la wallet del **Attendee** firma una sola vez la autorización de una **Session Key** para un **Ticket**; esa clave firma el QR cada 30 segundos sin intervención.
**Por qué:** una wallet como Phantom pide confirmación en cada firma, así que firmar con la wallet cada 30 segundos significaría un aviso cada 30 segundos. Es la propuesta de `DECISIONES_MVP.md`.
**Descartado:** firmar con la wallet cada vez que se muestra el QR. Es más simple de construir, pero el QR no rota solo.
**Costo:** `check_in` verifica dos firmas en lugar de una, y es la parte más delicada del programa.
**Historial:** primero se había elegido firmar al mostrar; se cambió al reconciliar con el borrador del equipo.

### D4. El Attendee aprueba cada consumo de barra por su importe

**Decisión:** `pay_bar` lo firma el **Attendee**; la barra no puede debitar por su cuenta.
**Por qué:** el **Dynamic QR** no incluye el monto, así que si la barra debitara leyendo el QR podría cobrar cualquier importe.
**Descartado:** que la barra escanee el QR del **Attendee**, como planteaba el dossier.
**Efecto:** el punto 5 del flujo del dossier ("con el mismo QR dinámico, la barra descuenta") queda reemplazado.
**Relación con `DECISIONES_MVP.md`:** el borrador pide que el QR de pago incluya monto y nonce para que no se reutilice. Acá el pago es una transacción que firma el **Attendee** con el importe, así que no hay QR de pago que reutilizar.

### D5. Yield real en Kamino, con Organizer Bonus visible

**Decisión:** el **Escrow Vault** deposita en Kamino Lend en devnet. El **Organizer** aporta un **Organizer Bonus** que se acredita junto al **Yield Cashback** y se informa por separado.
**Por qué:** el yield real es chico (unos 0,40 USDC para una entrada de 50 USDC al 5% anual durante dos meses) y en minutos de demo es casi cero; el bonus hace visible el cashback sin presentar como rendimiento algo que no lo es.
**Diferencia con `DECISIONES_MVP.md`:** el borrador da por hecho que en devnet no hay protocolos de yield y propone simularlo. Kamino Lend está desplegado en devnet y tiene reserves con el USDC de Circle, aunque falta probar un depósito.
**Descartado:** yield simulado (más débil para el track DeFi) y solo yield real (casi invisible en la demo).
**Salida alternativa:** si Kamino en devnet no funciona, USDC directo en el **Escrow Vault**.

### D6. USDC de Circle en devnet

**Decisión:** el único medio de pago es el mint `4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU`.
**Por qué:** es el que entrega y recibe el sandbox de Pollar.

### D7. Weather Insurance fuera del MVP

**Decisión:** no se construye el seguro.
**Por qué:** problema de solvencia. Si 1.000 personas pagan 2 USDC de prima, el pool tiene 2.000 USDC; si se prometen 50 USDC por persona hacen falta 50.000, y alguien tendría que capitalizar el pool antes. Además se superpone con el **Refund**.
**Descartado:** mantenerlo en el MVP con el pool fondeado por el **Organizer**, y dejarlo como stretch.
**Efecto:** el guion de demo cierra con el **Refund**, sin indemnización.

### D8. El Refund se habilita por cancelación o solo, por vencimiento

**Decisión:** `claim_refund` vale si el **Organizer** canceló, o si pasó la fecha más X horas sin que el **Event** se liquide.
**Por qué:** si la cancelación depende solo del **Organizer**, el que desaparece nunca la declara. La cancelación explícita se conserva porque es lo que se muestra en la demo y porque un **Organizer** honesto puede avisar antes.
**Descartado:** solo automático (la demo necesitaría un **Event** con fecha ya vencida) y solo cancelación.

### D9. Postergación y adelanto con garantía quedan como stretch

**Decisión:** se documentan con las reglas de `DECISIONES_MVP.md`, pero no entran en el MVP.
**Por qué:** no aparecen en el guion de demo y agregan estados y contabilidad al programa.
**Costo:** sin adelanto, una productora que necesita la preventa para pagar proveedores no puede usar Molinete tal como queda el MVP. Es un argumento de adopción que el pitch tiene que reconocer.

## Supuestos (no consultados)

- El **Check-in** lo envía una wallet de puerta que el **Organizer** registra en el **Event**.
- `settle_event` exige al menos un **Check-in** y solo vale dentro del plazo; pasado el plazo queda el **Refund**.
- El saldo de **Bar Cashless** es por **Attendee** y por **Event**, no por **Ticket**.

## Abiertas

- Valor de X, las horas después de la fecha que habilitan el **Refund** automático (pregunta 1 de `DECISIONES_MVP.md`).
- Cuántos **Check-ins** hacen falta para liquidar: uno, o un porcentaje de lo vendido.
- Vencimiento de la autorización de la **Session Key**. Propuesta: la fecha del **Event** más el mismo plazo X.
- Destinatario de los pagos de barra. Propuesta: una cuenta de barra del **Event** que el **Organizer** retira.
- Porcentaje de royalty al **Organizer** en la **Resale**.
- Tolerancia de reloj para la ventana de 30 segundos.
- Para el stretch: cantidad de postergaciones, plazo máximo y duración de la ventana de reembolso voluntario (preguntas 2 y 3 del borrador).
