# Gate.io apalancamiento: ¿125× o 20×? Qué producto usar, cómo calcular un multiplicador que aguante un día normal y cuánto cuesta pedir prestado

Gate.io no tiene un solo apalancamiento máximo. Los futuros perpetuos llegan a 125×, el isolated margin llega a 20× desde la renovación de enero de 2025, y en 2021 hubo pares concretos de margin trading con tope de 3×. El número que te afecta depende de dónde abras la posición, de cuánto nocional muevas y de cuánto patrimonio pongas detrás.

Lo útil para decidir es otra cosa: cuánto movimiento adverso soporta cada multiplicador antes de la liquidación, qué margen de mantenimiento te van a exigir y cuánto cuesta mantener el préstamo abierto. Eso es lo que viene abajo, con las cifras que se pueden verificar hoy.

> **Para decidir rápido.** Si vienes a operar con apalancamiento, el producto son los futuros perpetuos: hasta 125×, con comisión maker del 0,02% y taker del 0,05% sobre el valor de la posición, y el funding liquidado aparte. Si prefieres arriesgar solo el margen de un par, isolated margin llega a 20×. 👉 [Crear cuenta en Gate.io y abrir el par que quieras operar](https://bit.ly/GateVIP)

## Qué producto es cuál: Gate.io no vende paquetes

Gate.io es un exchange, no un servicio de suscripción. No hay planes Basic, Pro ni precios mensuales que comparar, así que la tabla que sigue no es de "paquetes" sino de productos. El apalancamiento se paga por operación, en comisiones, y cuando pides prestado se paga además en intereses.

| Producto | Apalancamiento máximo | Costo | Límite que importa | Entrada |
| --- | --- | --- | --- | --- |
| Futuros perpetuos | Hasta 125× en el tramo de nocional más pequeño; baja por tramos al crecer la posición | Maker 0,02% / taker 0,05% sobre el nocional; funding aparte | Margen de mantenimiento (MMR) en torno al 0,5% en el primer tramo, sube con el tamaño | [Abrir BTC/USDT en Gate.io](https://www.gate.com/trade/BTC_USDT?tab=isolated_margin&ref=BVgVBl9c) |
| Isolated margin | 20× tras la versión nueva de enero de 2025 | Interés del préstamo más comisiones de trading | MML = patrimonio neto / margen de mantenimiento; upgrade automático con MML ≥ 3 | [Entrar a la pestaña de isolated margin](https://www.gate.com/trade/BTC_USDT?tab=isolated_margin&ref=BVgVBl9c) |
| Margin borrowing | Lo fija el mercado de cada par | Interés desde el 0,01% diario | Más de 250 activos disponibles, plazo por defecto de 10 días con renovación automática | [Revisar las tasas de préstamo en tu cuenta](https://bit.ly/GateVIP) |
| Crypto Loan | No es un multiplicador: empeñas una moneda para pedir otra | Interés calculado por horas, desde el 0,01% diario | Ratio de colateral del 70% inicial, aviso al 80%, liquidación al 90%; máximo 5.000.000 USDT por operación | [Ver cómo funciona Crypto Loan](https://bit.ly/GateVIP) |

Las comisiones de maker y taker son las mismas que aparecen en la calculadora de apalancamiento de TradingCalc y en varias fichas de fees del exchange: 0,02% y 0,05% para el nivel base en perpetuos USDT. El 18,0% de comisión de servicio existe, pero lo paga quien presta, no quien opera.

## ¿Cuánto apalancamiento aguanta un día normal? La cuenta que casi nadie hace

Con una tolerancia del 10% de drawdown y BTC moviéndose un 3% al día, el multiplicador que sobrevive a un movimiento normal es de 2,8×. No 125×.

La fórmula es esta:

**Apalancamiento máximo seguro = tolerancia a drawdown % / (volatilidad diaria % + margen de mantenimiento %)**

Con los números del ejemplo: 10% / (3% + 0,5%) = 2,86×. Los parámetros de volatilidad que usa esa calculadora son aproximados y suyos, no datos oficiales de Gate.io:

| Activo | Volatilidad diaria asumida |
| --- | --- |
| BTC | ≈ 3% |
| ETH | ≈ 4% |
| Altcoins | 5% – 10% |

Ese resultado es una cifra de planificación, no un límite del exchange. La propia calculadora avisa de que no cubre huecos de precio ni movimientos mayores que la volatilidad que escribas, no descuenta comisiones ni funding y no incorpora los tramos de límite de riesgo de cada exchange. Úsala para dimensionar, no para saber hasta dónde te dejan llegar.

## Isolated margin: qué cambió con la versión nueva y por qué el 20× no es el dato importante

La versión nueva de isolated margin se lanzó el 6 de enero de 2025 (UTC+8) y desde el 24 de febrero de 2025 las cuentas que cumplen condiciones se actualizan de forma automática. Con el cambio, el máximo disponible sube a 20×, pero el dato que mueve tu precio de liquidación es otro: la cuenta pasa a usar un mecanismo por tramos para calcular el **Maintenance Margin Level (MML)**, definido como patrimonio neto de la cuenta dividido por el margen de mantenimiento.

El MML funciona como un colchón: cuanto más alto, más lejos queda la liquidación. Gate.io lo presenta como una mejora para inversores pequeños, con mejor precio de liquidación y menos riesgo de ser cerrado. Las reglas del upgrade automático son tres:

1. Los mercados de isolated margin inactivos se actualizan solos.
2. Los mercados activos se actualizan solos cuando se cumple la condición: el MML estimado después del upgrade, calculado con tus activos actuales, es 3 o mayor.
3. Si no cumples esa condición, puedes hacer el upgrade manual. Ese proceso **puede exigir que devuelvas el préstamo antes**, así que necesitas activos suficientes en la cuenta.

Si operas con un MML ajustado, el paso a la versión nueva puede obligarte a reducir deuda. Conviene revisarlo antes de abrir posición, no después.

## Cuánto cuesta de verdad mantener una posición apalancada

En perpetuos, una posición de 10.000 USDT abierta y cerrada con órdenes a mercado paga 5 USDT al entrar y 5 al salir: 10 USDT con las comisiones base. Con órdenes limitadas en ambos extremos, el costo baja al 0,02% por lado, 4 USDT en total. Sobre una cuenta pequeña esa diferencia pesa más que el multiplicador que elijas.

Al funding súmale que se liquida aparte del fee de trading, así que una posición mantenida varios días acumula un costo que no aparece en la comisión de entrada.

Cuando pides prestado, el costo es interés:

- **Margin borrowing**: mercado entre usuarios con más de 250 activos disponibles, sin límite de tiempo y con plazo por defecto de 10 días, renovable automáticamente o reembolsable al vencimiento. Tasas desde el 0,01% diario, para posiciones largas y cortas.
- **Crypto Loan**: empeñas una moneda (BTC, ETH, EOS o GT, entre otras) para pedir otra, con más de 200 monedas prestables. Interés por horas, ratio de colateral inicial del 70%, hasta 5.000.000 USDT por operación, plazo por defecto de 10 días con renovación automática. Puedes devolver antes y pagas solo el tiempo real.

Un ejemplo con la tasa mínima: 10.000 USDT prestados al 0,01% diario durante 10 días son 10 USDT de interés. La tasa la fija el mercado, así que el 0,01% es el suelo publicado, no lo que te van a cobrar necesariamente. 👉 [Comprobar las tasas vigentes desde tu cuenta de Gate.io](https://bit.ly/GateVIP)

El ratio de colateral de Crypto Loan tiene tres umbrales que conviene tener escritos: **70% inicial, aviso al 80% (mensaje, notificación de la app o email) y liquidación al 90%**, cuando la plataforma convierte tu colateral para devolver el préstamo. Antes de llegar a ese 90% puedes añadir colateral y bajar el ratio. Si prestas en lugar de pedir prestado, la tasa la fijas tú entre el 0,01% y el 1% diario (hasta 365% anual) y la plataforma retiene el 18,0% de los intereses generados.

## Dónde te liquidan según el multiplicador

Con un MMR del 0,5% en el primer tramo y sin contar comisiones ni funding, el movimiento adverso que agota tu margen es este:

| Apalancamiento | Margen inicial | Movimiento adverso aproximado hasta la liquidación |
| --- | --- | --- |
| 3× | 33,3% | ≈ 32,8% |
| 10× | 10% | ≈ 9,5% |
| 20× | 5% | ≈ 4,5% |
| 50× | 2% | ≈ 1,5% |
| 125× | 0,8% | ≈ 0,3% |

A 125×, un movimiento del 0,3% en contra te deja fuera. BTC hace eso varias veces en una hora cualquiera. Y hay un detalle que la cuenta simple no recoge: el margen de mantenimiento sube por tramos al crecer el tamaño de la posición, así que en posiciones grandes tu precio de liquidación queda más cerca que lo que sugiere el 0,5%.

En margin trading la referencia es la tasa de riesgo, que relaciona el total de la cuenta con el préstamo. Cuanto más alta, menos peso tiene la deuda y menos probable es la liquidación forzosa. El precio estimado de liquidación es el precio en el que la tasa de riesgo iguala el umbral de liquidación, y al alcanzarlo se cierran todas las posiciones de ese par.

👉 [Abrir el par BTC/USDT y revisar el precio de liquidación antes de entrar](https://www.gate.com/trade/BTC_USDT?tab=isolated_margin&ref=BVgVBl9c)

## Errores que se repiten

**Tomar los 125× como recomendación.** Es el techo técnico del tramo más pequeño. Con la fórmula de arriba, un swing tranquilo en BTC se maneja entre 2× y 5×.

**Abrir 50× sobre BTC ignorando la volatilidad.** Con 3% de movimiento diario habitual, la liquidación llega con un 1,5% en contra. No hace falta un cisne negro.

**Olvidar los tramos.** El MMR no es fijo: cuanto más grande es la posición, más alto el margen exigido y más cerca la liquidación.

**Usar Crypto Loan para aguantar una posición semanas.** El plazo por defecto es de 10 días, el reembolso es total (no admite pagos parciales), no puedes retirar el colateral antes de devolver y al 90% de ratio se liquida. Además, si vence y no pagas, el colateral y el préstamo quedan en custodia de la plataforma.

## Preguntas frecuentes

**¿Cuál es el apalancamiento máximo en Gate.io?**
Depende del producto. Futuros perpetuos llegan a 125× en el tramo pequeño de nocional; isolated margin llega a 20× desde la actualización de 2025. Los topes de 3× que aparecen en anuncios antiguos corresponden a pares concretos de margin trading en 2021, no al límite actual de la plataforma.

**¿Qué es el MML y por qué me afecta?**
Es el patrimonio neto de la cuenta dividido por el margen de mantenimiento. Cuanto más alto, más margen de maniobra antes de la liquidación. Si tu MML estimado tras el upgrade es 3 o más, la cuenta se actualiza automáticamente; si no, tienes que hacerlo a mano y puede que debas devolver el préstamo primero.

**¿Cuándo me liquidan?**
En margin trading, cuando la tasa de riesgo toca el umbral de liquidación y el precio llega al precio estimado de liquidación. En Crypto Loan, cuando el ratio de colateral alcanza el 90%. Por debajo de ese nivel recibes un aviso al 80% y puedes añadir colateral.

**¿Cuánto cuesta pedir prestado?**
Margin borrowing y Crypto Loan arrancan en el 0,01% diario, con plazo por defecto de 10 días y renovación automática. Crypto Loan calcula por horas y permite devolver antes pagando solo el tiempo real. El tipo efectivo lo marca el mercado en cada momento.

## Qué elegir según tu caso

Si operas intradía y abres y cierras muchas veces, el costo domina: entra y sal con órdenes limitadas para pagar el 0,02% de maker en lugar del 0,05% de taker, y mantén el multiplicador bajo, porque el funding y las comisiones se comen el margen de un 50×. Si haces swing de días o semanas, la banda razonable está entre 2× y 5× para BTC y algo menos para altcoins con volatilidad del 5% al 10%. Si solo operas al contado, no necesitas nada de esto.

Antes de pulsar el botón, confirma tres cifras: el MMR de tu tramo de nocional, el precio de liquidación que te muestra la plataforma y la fecha de vencimiento del préstamo si estás usando margin borrowing o Crypto Loan. Con esas tres, el multiplicador deja de ser una apuesta.

👉 [Empezar en Gate.io y calcular tu margen antes de abrir la primera posición](https://bit.ly/GateVIP)
