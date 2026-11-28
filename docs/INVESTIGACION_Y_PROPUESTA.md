# Molinete — Propuesta Estratégica & Dossier de Antecedentes Reales
**Dev3pack Global Hackathon (27–29 Noviembre 2026) — Build Station Jujuy Dev & Superteam Argentina**  
**Tracks Objetivo:** 🏆 *Best App Overall on Solana ($5,000 USDC)* | 💸 *Best DeFi App on Solana ($250 USDC)*  
**Concepto:** Pase Financiero *All-In* para Eventos sobre Solana (Ticketing Anti-Fraude + DeFi Yield Escrow + Seguro Paramétrico + Cashless No-Custodio)

---

## 1. Resumen Ejecutivo: La Tesis Ganadora

Las ticketeras tradicionales (Web2) operan como monopolios extractivos que cobran entre **15% y 50% en cargos por servicio**, retienen el dinero meses sin darle rendimiento al comprador, sufren clonaciones/sobreventas en puerta, bloquean o encarecen la devolución de saldos *cashless* y dejan al fan indefenso si una productora cancela y desaparece. Por su parte, la primera ola de ticketeras NFT (Web3) fracasó porque solo reemplazó un PDF por un JPEG especulativo: enviaban el dinero directo a la wallet del organizador (permitiendo *rug-pulls*), obligaban a usar tokens volátiles y no ofrecían beneficios reales al asistente.

**Molinete convierte la entrada en un activo financiero programable todo-en-uno (*All-In Event Pass*) en USDC sobre Solana:**
1. **Anti-Falsificación y Cero Sobreventa:** `max_supply` inmutable on-chain + **QR dinámico firmado criptográficamente** (`Ed25519`) por la wallet del dueño actual que expira cada 30 segundos. Capturas de pantalla y PDFs clonados rebotan en el molinete.
2. **Escrow DeFi Anti-Rug con Yield para el Fan:** El pago en USDC **no va al organizador al comprar**; queda resguardado en un *Vault* on-chain generando rendimiento. Si el show se cancela, el usuario ejecuta `claim_refund` y recupera el 100% en segundos. Si el show se realiza, el organizador recibe el capital y **el yield generado vuelve al asistente como saldo cashback para la barra**.
3. **Seguro Paramétrico Integrado (Clima / Suspensión):** Micro-cobertura opcional (+1–2 USDC) en un pool paramétrico. Si un oráculo reporta tormenta severa o suspensión el día del evento, el contrato liquida la indemnización automáticamente sin reclamos ni letra chica.
4. **Reventa P2P Atómica con Tope de Precio:** Mercado secundario dentro del contrato donde el intercambio `USDC ↔ Ticket` ocurre en una sola transacción (imposible estafar por fuera) con un techo estricto (ej. máx. **+10%** sobre valor original) y *royalty* automático al artista.
5. **Billetera Cashless Sin Secuestro de Saldo:** El mismo QR dinámico sirve para pagar bebidas/merch en el predio usando el cashback del yield + USDC recargado. El dinero sobrante **nunca queda atrapado**: se retira en 1 clic, sin ventanas de vencimiento ni "gastos de gestión".

---

## 2. Relevamiento Documentado de Antecedentes Reales (Web2 y Web3)

A continuación se detallan los casos reales, cifras oficiales, sanciones regulatorias y fallos estructurales de los competidores actuales que respaldan cada decisión de diseño de **Molinete**.

### 2.1. Ticketmaster / Live Nation — Clonación en Puerta, Monopolio y Comisiones Abusivas
* **Caso Real 1: Escándalo Bad Bunny en Estadio Azteca (Ciudad de México, 9 y 10 de diciembre de 2022)**
  * **Hechos:** Miles de asistentes con entradas legítimas compradas en canales oficiales fueron rechazados en los molinetes acusados de portar boletos "clonados o falsos", mientras sectores enteros del estadio lucían vacíos.
  * **Intervención Regulatoria y Cifras:** La **PROFECO** (Procuraduría Federal del Consumidor de México) determinó que no fue solo falsificación externa sino colapso e intermitencia del sistema centralizado de lectura y validación de Ticketmaster. Para evitar sanciones mayores, Ticketmaster debió devolver más de **$18,1 millones de pesos mexicanos** a **2.155 consumidores afectados**, pagando el **100% del valor + 20% de indemnización legal**.
* **Caso Real 2: Colapso en *The Eras Tour* de Taylor Swift (Nov. 2022) y Demanda Antimonopolio del DOJ (Mayo 2024)**
  * **Hechos:** Bots acapararon preventas y dispararon la reventa a miles de dólares mientras fans reales quedaban bloqueados. En **mayo de 2024**, el **Departamento de Justicia de EE.UU. (DOJ)** junto a 30 fiscales generales estatales demandó a Live Nation–Ticketmaster para desmantelar su monopolio.
  * **Cifras Clave:** La demanda documentó que Ticketmaster controla **~80% o más del ticketing primario** en grandes estadios de EE.UU. y **~60% de la promoción de conciertos**, aplicando recargos opacos (*service fees*) que llegan a sumar hasta **+50% sobre el valor facial** de la entrada.

### 2.2. Electric Zoo Festival (Nueva York) — Sobreventa (*Overbooking*) y Cancelación de Última Hora
* **Hechos (1–3 de septiembre de 2023, Randall's Island, NY):** El viernes (Día 1) fue cancelado a horas de abrir porque el escenario principal no estaba terminado. El domingo (Día 3), la productora (*EZ Festivals LLC*) **sobrevendió entradas por encima de la capacidad máxima legal del predio**; la policía y la organización cerraron las puertas dejando afuera a miles de personas con entradas y pulseras pagas, provocando avalanchas en los accesos y múltiples **demandas judiciales colectivas (*class actions*)** por fraude e incumplimiento contractual.

### 2.3. AllAccess + Quentro y Passline (Argentina / Latam) — Estafas P2P, Inflación y Productoras sin Liquidez
* **Desacople Pago–Ticket en Quentro y Estafas Denunciadas en UFECI:**
  * **Fallo estructural:** **Quentro** actúa únicamente como billetera contenedora de códigos QR dinámicos, desconectada del riel de pago. En recitales *sold-out* en el Estadio River Plate (Taylor Swift, Coldplay, Selección Argentina), la modalidad de fraude N°1 reportada ante la **UFECI** (Unidad Fiscal Especializada en Ciberdelincuencia) fue la reventa en redes sociales (Instagram/X/WhatsApp): el comprador transfiere pesos por banco/billetera virtual y el supuesto vendedor bloquea al usuario sin transferir el ticket en Quentro o envía capturas falsas.
* **Cancelación Climática y Fricción de Reembolso — Lollapalooza Argentina Día 3 (18 de marzo de 2018):**
  * **Hechos:** Un severo temporal eléctrico obligó a cancelar la jornada final (Pearl Jam, The National, Kygo). Si bien hubo devolución oficial (100% para tickets del domingo y 1/3 para pases de 3 días), quienes compraron en puntos físicos debieron **acudir presencialmente a boleterías (La Rural, CABA)** con pulsera y ticket físico, afectando gravemente a viajeros del interior del país (como asistentes del NOA/Jujuy), mientras que los reintegros en resúmenes de tarjeta demoraron semanas perdiendo poder adquisitivo frente a la inflación.
* **Productoras Terceras e Insolvencia en Eventos Medianos (Passline / Escena Indie):**
  * **Fallo estructural:** Cuando fiestas o festivales medianos se suspenden el mismo día por falta de habilitación municipal, la productora suele haber gastado la recaudación anticipada en proveedores y carece de caja para devolver. Las plataformas intermediarias se desligan contractualmente alegando actuar solo como procesadores de cobro, derivando en cientos de reclamos en **Defensa del Consumidor (Ley 24.240)**.

### 2.4. Sistemas de Pulseras *Cashless* — Sanciones Judiciales por Retención Abusiva de Saldos
* **Caso Real Documentado: Sanción de €96.000 al Festival Brava Madrid y Denuncias a Mad Cool (España / Europa y réplica en Latam)**
  * **Hechos:** A partir de denuncias de la organización de consumidores **FACUA**, la Comunidad de Madrid impuso una multa de **€96.000** a la promotora de **Brava Madrid** (*Madrid Salvaje AIE*), ratificada en firme por el **Tribunal Superior de Justicia de Madrid (TSJM)**.
  * **Prácticas Sancionadas (idénticas a las aplicadas en festivales de Latam):**
    1. Imponer la pulsera *cashless* como único medio de pago obligatorio.
    2. Fijar un plazo abusivamente corto de apenas **7 días** para pedir la devolución del dinero sobrante.
    3. Cobrar **€3 de "gastos de gestión"** (y €1,50 en casos denunciados como *Mad Cool*) para devolverle al asistente su propio dinero no consumido.

### 2.5. Post-Mortem de la Competencia Web3 — Por Qué Fracasaron las Ticketeras NFT (2021–2025)
1. **YellowHeart / Tixy / Mints NFT Directos (Riesgo de Rug-Pull intacto):** Al mintear la entrada NFT, los fondos viajaban directo a la wallet del creador. Cuando decenas de eventos y festivales cripto se cancelaron entre 2022 y 2024, los usuarios quedaron con un NFT ilíquido y **cero reembolso**.
2. **GET Protocol (rebrandeado a OPEN) y SeatlabNFT (Fricción de Tokens Volátiles y Bypass de Reventa):** Ataron su economía a tokens propios (`$GET`, `$SEAT`) expuestos a caídas severas en mercados bajistas, sin darle rendimiento real al comprador. Además, los topes de precio en NFTs puros se vulneraban vendiendo la cuenta/clave privada entera (*wallet handshake*).
3. **KYD Labs / TIX Protocol en Solana (Abandono del Consumidor B2C):** Ante el bloqueo de contratos exclusivos de Live Nation en estadios de EE.UU., KYD pivotó a infraestructura **B2B / RWA** (adelantos de deuda para grandes recintos), dejando vacante una solución B2C integral de protección al fan, seguro climático y pagos *all-in* para mercados emergentes y eventos independientes en Latinoamérica.

---

## 3. Matriz de Ataque: Debilidad de la Competencia vs. Molinete

| Punto Débil Comprobado | Quién Falla Hoy | Antecedente Real | Cómo lo Aplasta Molinete en Solana |
| :--- | :--- | :--- | :--- |
| **Sobreventa (*Overbooking*) y Tickets Duplicados** | Ticketmaster / Productoras | *Bad Bunny CDMX* (2.155 afectados, $18,1M MXN); *Electric Zoo NY 2023* | `max_supply` inmutable en el contrato Anchor + QR dinámico firmado (`Ed25519`) cada 30s por el dueño actual. |
| **Estafas en Reventa P2P y Sobreprecios de Bots** | AllAccess + Quentro / Redes Sociales | Estafas P2P denunciadas en *UFECI* (River); *Taylor Swift Eras Tour* (DOJ) | **Swap atómico `USDC ↔ Ticket`** dentro de la app con **tope máximo on-chain (+10%)** y *royalty* al artista. |
| **Cancelación sin Devolución o Reembolso Licuado** | Passline / Productoras Indie / NFTs clásicos | Productoras insolubles (Ley 24.240); *YellowHeart / Fyre Festival* | **Escrow Vault en USDC**: el organizador no toca el capital hasta finalizar el show. Cancelación = `claim_refund` 100% instantáneo. |
| **Suspensión por Tormenta y Trámites Físicos** | Festivales al aire libre / Seguros lentos | *Lollapalooza AR 2018 Día 3* (filas en La Rural para tickets físicos) | **Seguro Paramétrico On-Chain**: ante alerta de oráculo climático, liquidación directa en USDC a la wallet sin trámites. |
| **Secuestro de Saldo Sobrante en Pulseras Cashless** | Proveedores Cashless de Festivales | Multa firme de **€96.000** (*Brava Madrid* / TSJM / FACUA) por plazos de 7 días y fees de retiro | **All-In No Custodio**: el yield de tu entrada te da cashback para barra + recarga en USDC; lo no gastado se retira en 1 clic sin costo ni vencimiento. |
| **Tokens Propios Volátiles y Cero Beneficio al Fan** | GET Protocol / SeatlabNFT | Caída de tokens utilitarios y nula adopción masiva B2C | **100% USDC sobre Solana** (fees < $0.001) + **Yield Real**: esperar el recital genera ganancias para el asistente. |

---

## 4. Arquitectura Funcional sobre Solana (MVP Hackathon)

### 4.1. Flujo Económico On-Chain (Anchor + USDC)
1. **`create_event` (Organizador):** Define nombre, fecha, `max_supply`, `ticket_price_usdc`, `max_resale_bps` (ej. `11000` = máx. 110%) y habilita el **Event Escrow Vault** + **Insurance Pool**.
2. **`buy_ticket` (Asistente):** Transfiere USDC al *Escrow Vault* (y opcionalmente +2 USDC al *Weather Insurance Pool*). Recibe su `TicketAccount` (PDA/Token vinculada a su wallet). Mientras falta para el recital, el *Escrow Vault* acumula rendimiento (*Yield Pool*).
3. **`list_resale` & `buy_resale` (Mercado P2P Seguro):** El contrato verifica `resale_price <= original_price * 1.10`. Ejecuta en una sola instrucción atómica el pago en USDC al vendedor, la comisión al organizador y el cambio de `owner` del ticket (invalidando cualquier QR anterior).
4. **`check_in` (Molinete Anti-Fraude):** El celular del asistente genera un QR con `{ ticket_pda, timestamp_30s, signature }`. El escáner de puerta verifica la firma criptográfica contra el `owner` on-chain actual y ejecuta `check_in`, marcando el ticket como ingresado y **desbloqueando el cashback del Yield para consumo en barra**.
5. **`pay_bar` / `top_up_bar` (Modo All-In Cashless):** Con el mismo QR dinámico, la barra descuenta consumos del saldo disponible (cashback ganado + USDC precargado).
6. **`settle_event` o `trigger_cancellation_or_weather` (Cierre Transparente):**
   * **Evento exitoso:** El organizador retira el capital de las entradas; el asistente retira en 1 clic cualquier saldo sobrante de barra (`withdraw_bar_balance`) sin comisiones ni plazos.
   * **Evento cancelado / Lluvia severa:** Se bloquea el retiro del organizador y se habilita `claim_refund` + pago automático del pool de seguro paramétrico a los asegurados.

---

## 5. Estrategia para Ganar los Tracks de Dev3pack (Ejecución en 36h)

* **Por qué gana *Best App Overall ($5.000 USDC)*:** Resuelve un problema cotidiano y sufrido en carne propia en Argentina/Latam con UX directa, validación física en vivo (escaneo de QR con cámara en la demo) y modelo de negocio sostenible (pequeño fee del 1–2% sobre liquidación exitosa y spread del yield, frente al 15–30% de Web2).
* **Por qué gana *Best DeFi App ($250 USDC)*:** Convierte ingresos muertos por venta anticipada en **TVL productivo (Escrow + Yield)** combinado con **micro-seguros paramétricos** y **liquidación atómica con control de precios**.

### Guion de Demo en Vivo (2 Minutos Exactos)
1. **0:00 – 0:25 | El Dolor Real:** *"En Bad Bunny quedaron 2.155 fans afuera en los molinetes; en Brava Madrid multaron con €96.000 por quedarse con el vuelto de las pulseras cashless; y en Argentina si se suspende una fiesta te licúan la devolución."*
2. **0:25 – 0:55 | Compra Protegida + Seguro:** Compramos una entrada en Devnet con USDC + seguro de lluvia (+2 USDC). Mostramos en vivo cómo los fondos entran al **Escrow Vault** (no a la wallet del organizador) y empiezan a generar yield para nuestra barra.
3. **0:55 – 1:25 | Intento de Estafa + Check-In en Molinete:** Intentamos revender la entrada a +50% → **el contrato la rechaza en vivo**. La vendemos a +10% atómicamente. En puerta, escaneamos una captura vieja → **rebota**. Escaneamos el QR dinámico vivo → **Check-in aprobado + $3 USDC de cashback acreditados para la barra**.
4. **1:25 – 2:00 | Pago en Barra + Seguro/Retiro Instantáneo:** Pagamos un trago escaneando el mismo QR y retiramos el sobrante en 1 clic sin comisiones; finalmente mostramos en un segundo evento cómo al dispararse la alerta de tormenta/cancelación, el usuario recupera el 100% + indemnización al instante.
