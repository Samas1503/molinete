# 02. Smart contracts: decisiones

## Tomadas

### D1. El orden de construcción sigue el guion de demo

**Decisión:** compra y **Escrow Vault**, **Check-in**, cierre, **Resale**, **Bar Cashless**, **Weather Insurance**, yield.
**Por qué:** cada hito agrega un tramo de la demo; si falta tiempo se recorta desde el final y la demo igual cierra.
**Descartado:** adelantar **Resale** y **Bar Cashless** antes del cierre.

### D2. El Ticket es una cuenta del programa, no un NFT

**Decisión:** el **Ticket** es una cuenta propia del programa.
**Por qué:** solo cambia de dueño mediante **Resale**, así que el tope de precio no se puede esquivar con una transferencia directa.
**Descartado:** NFT de Metaplex Core. Se vería en la wallet, pero obliga a bloquear las transferencias externas.
**Costo:** el **Ticket** no aparece en la wallet ni en mercados de NFT.

### D3. El Attendee firma el Dynamic QR al mostrarlo

**Decisión:** una firma por cada vez que se muestra el QR; vale 30 segundos.
**Por qué:** una wallet como Phantom pide confirmación en cada firma, así que rotar solo cada 30 segundos es inviable sin una clave intermedia.
**Descartado:** clave de sesión del navegador. Mejor experiencia, pero el programa tendría que verificar dos firmas. Queda como stretch.

### D4. El Attendee aprueba cada consumo de barra por su importe

**Decisión:** `pay_bar` lo firma el **Attendee**; la barra no puede debitar por su cuenta.
**Por qué:** el **Dynamic QR** no incluye el monto, así que si la barra debitara leyendo el QR podría cobrar cualquier importe.
**Descartado:** que la barra escanee el QR del **Attendee**, como planteaba el dossier.
**Efecto:** el punto 5 del flujo del dossier ("con el mismo QR dinámico, la barra descuenta") queda reemplazado.

### D5. Yield real en Kamino, con Organizer Bonus visible

**Decisión:** el **Escrow Vault** deposita en Kamino Lend en devnet. El **Organizer** aporta un **Organizer Bonus** que se acredita junto al **Yield Cashback** y se informa por separado.
**Por qué:** el yield de unos minutos de demo es casi cero; el bonus hace visible el cashback sin presentar como rendimiento algo que no lo es.
**Descartado:** yield simulado (más débil para el track DeFi) y solo yield real (casi invisible en la demo).
**Salida alternativa:** si Kamino en devnet no funciona, USDC directo en el **Escrow Vault**.

### D6. USDC de Circle en devnet

**Decisión:** el único medio de pago es el mint `4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU`.
**Por qué:** es el que entrega y recibe el sandbox de Pollar.

## Supuestos (no consultados)

- El **Check-in** lo envía una wallet de puerta que el **Organizer** registra en el **Event**.
- La alerta del **Weather Insurance** la declara una autoridad designada, accionada desde el panel del **Organizer**. Limitación conocida: en la demo esa autoridad y el **Organizer** son la misma persona, lo que en producción sería un conflicto de interés.
- El saldo de **Bar Cashless** es por **Attendee** y por **Event**, no por **Ticket**.

## Abiertas

- Destinatario de los pagos de barra. Propuesta: una cuenta de barra del **Event** que el **Organizer** retira.
- Monto de la indemnización del **Weather Insurance** y qué pasa si el pool no alcanza. Propuesta: monto fijo por **Event**, con el pool fondeado por el **Organizer**.
- Porcentaje de royalty al **Organizer** en la **Resale**.
- Tolerancia de reloj para la ventana de 30 segundos.
- Si el **Refund** incluye la prima del **Weather Insurance**.
