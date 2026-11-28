# Molinete — Decisiones del MVP (borrador para discutir)

Resumen de lo charlado sobre la propuesta original (`INVESTIGACION_Y_PROPUESTA.md`). Algunas cosas ya están decididas; otras quedan abiertas para que opine el equipo.

---

## 1. Alcance del MVP

**Entra:**
- Escrow de entradas en USDC + reembolso automático.
- Adelanto al organizador con garantía (bond).
- Postergación de fecha con ventana de reembolso.
- QR dinámico con *session key* + check-in on-chain.
- Reventa P2P con tope (+10%).
- Barra cashless en versión simple.

**Queda afuera por ahora:**
- **Seguro paramétrico.** Problema de solvencia: si 1.000 personas pagan 2 USDC de prima, el pool tiene 2.000 USDC, pero si llueve y se prometen 50 USDC por persona hacen falta 50.000. Alguien tiene que capitalizar el pool antes (inversores que ganan las primas cuando no llueve). Además se superpone con el reembolso del escrow. Se retoma cuando la idea esté más ordenada.

**A tener en cuenta:**
- **Yield:** con una entrada de 50 USDC al ~5% anual durante 2 meses se generan ~0,40 USDC, no $3. En devnet no hay protocolos de yield reales, así que en la demo va simulado. Hay que ajustar los números del pitch.

---

## 2. Reembolsos (el problema central)

### 2.1. Reembolso automático
Nadie tiene que "declarar" la cancelación (si lo decide el organizador, nunca lo va a hacer).

> Si pasa **la fecha del evento + X horas** y no hubo check-ins (o el organizador no cerró el evento), se habilita `claim_refund` automáticamente.

### 2.2. Postergación de fecha
El organizador llama a `reschedule_event(nueva_fecha)`:
1. El plazo del reembolso automático se corre a la nueva fecha + X horas.
2. Se abre una **ventana de reembolso voluntario** (ej. 7 días): quien no puede ir pide `claim_refund` y recupera el 100%; quien puede ir no hace nada y su entrada sigue valiendo.
3. **Límites** para que no se postergue para siempre:
   - Máximo 1–2 postergaciones.
   - La nueva fecha no puede pasar de ~90 días desde la original.
   - Si rompe un límite → reembolso habilitado para todos.

### 2.3. Adelanto con garantía (bond)
Las productoras usan la preventa para pagar proveedores; con escrow 100% no podrían. Solución: funciona como **el depósito de un alquiler**, pero lo deja el organizador.

**Regla única del contrato:** nunca puede retirar más adelanto que la garantía que depositó.

Ejemplo: se venden entradas por 10.000 USDC y el organizador necesita 3.000 ya.

| Qué pasa | Vault de entradas | Garantía | Resultado |
| :--- | :--- | :--- | :--- |
| Deposita 3.000 de garantía y retira 3.000 de adelanto | 7.000 | 3.000 | Hay 10.000 en total |
| **Se cancela** | 7.000 → fans | 3.000 → fans | Los fans recuperan el 100% |
| **El show se hace** | 7.000 → organizador | 3.000 → vuelven al organizador | El organizador cobra todo |

- Si no tiene capital, no pide adelanto y cobra todo después del show.
- En una postergación, si muchos piden reembolso, la garantía cubre lo ya retirado.

Alternativas descartadas (por ahora):
- Escrow 100% sin adelanto: seguro para el fan, pero las productoras no lo adoptarían.
- Adelanto sin garantía ("70% garantizado"): honesto, pero el reembolso deja de ser completo.

---

## 3. QR dinámico (session key)

Firmar con la wallet cada 30 s implicaría un popup cada 30 s. Solución:
1. Al abrir el ticket, la app genera una **clave temporal** en el celular.
2. La wallet firma **una sola vez**: "autorizo la clave X para el ticket Y hasta el día Z".
3. La clave temporal firma el QR cada 30 s sin intervención del usuario.
4. El escáner verifica: (a) que la autorización la firmó el dueño actual on-chain, y (b) que el QR es reciente.
5. Si el ticket se revende, cambia el dueño → todos los QR viejos dejan de servir.

Para pagos en barra, el QR firmado tiene que incluir **monto + nonce**, si no se puede reusar para cobrar varias veces.

---

## 4. Sobreventa y reventa

- **Sobreventa (prioridad):** `max_supply` en el contrato (no se venden más entradas que el cupo) + `check_in` marca el ticket como usado on-chain (el mismo ticket no entra dos veces aunque se copie el QR).
- **Reventa:** queda como está (tope +10% y swap atómico). Limitación conocida: se puede saltear vendiendo la wallet entera; no venderlo como infalible.

---

## 5. Preguntas abiertas para el equipo

1. ¿Cuánto vale X (horas después del evento para habilitar el reembolso automático)?
2. ¿Cuántas postergaciones se permiten y con qué plazo máximo?
3. ¿Cuántos días dura la ventana de reembolso voluntario tras una postergación?
4. ¿Nos cierra el modelo de garantía para los adelantos?
5. ¿Qué tan simple hacemos la barra para la demo?
6. Stack: ¿Anchor + Next.js con wallet adapter? ¿Quién hace qué?
