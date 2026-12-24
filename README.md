# indicator-ob-fvg

Indicador de TradingView en Pine Script v6: `Indicator_OB_FVG_HTF_LTF.pine`.

Pega el archivo en el editor de Pine. El gráfico tiene que estar en una temporalidad igual o menor que la LTF más baja que actives. Por defecto eso es 5 minutos o menos, para ver 4H, 1H, 15M y 5M a la vez. Una temporalidad elegida por debajo del gráfico se ignora y aparece como `Below chart` en la tabla de estado.

## Qué dibuja

Hay dos HTF (por defecto `240` y `60`) y dos LTF (por defecto `15` y `5`). Cada una se puede apagar. En HTF y en LTF hay interruptores independientes para Order Block, FVG e IFVG, y un filtro `only with MSS / BOS`.

- `FVG mode` = `Wick-to-Wick` (por defecto): FVG alcista si `low[0] > high[2]`, zona `[high[2], low[0]]`. FVG bajista si `high[0] < low[2]`, zona `[high[0], low[2]]`.
- `FVG mode` = `Body-to-Body`: `bodyHigh = max(open, close)` y `bodyLow = min(open, close)`. FVG alcista si `bodyLow[0] > bodyHigh[2]`, zona `[bodyHigh[2], bodyLow[0]]`. FVG bajista si `bodyHigh[0] < bodyLow[2]`, zona `[bodyHigh[0], bodyLow[2]]`.
- Un IFVG invierte el FVG creado con el modo seleccionado y conserva esa misma zona.
- Order Block: la última vela contraria dentro del lookback. Si hay FVG, la búsqueda empieza en la vela 1 del FVG, la anterior a la vela de desplazamiento. Si hay desplazamiento sin FVG, empieza en la vela anterior a esa vela de desplazamiento. El borde izquierdo de la caja es la vela del OB. El tiempo de confirmación, usado por el encadenamiento, es la vela que cierra el FVG o el desplazamiento.
- IFVG: un FVG queda invertido cuando una vela posterior cierra a través de su lado lejano. El mismo rango se dibuja en la dirección nueva.
- MSS: primer cierre a través de un swing confirmado, o un cierre en contra de la dirección de estructura previa.
- BOS: un cierre posterior a través de un swing en la misma dirección de estructura.

Los pivots usan `Swing Length` y solo quedan disponibles cuando ya cerraron las velas de la derecha en esa temporalidad. Con el filtro de estructura activo, un array se muestra cuando un MSS o BOS de la misma dirección ocurre en esa temporalidad dentro de `MSS / BOS association bars`.

## Kaufman ER

`Kaufman ER filter` viene apagado. Encendido, un array solo se crea si la vela cerrada de confirmación de su temporalidad tiene `ER >= Min ER`.

`ER = abs(close - close[length]) / sum(abs(close - close[1]), length)` sobre las velas cerradas de esa temporalidad. El resultado queda entre `0.0` y `1.0`. Si el denominador es `0`, ER vale `0.0`. `ER length` por defecto es `10` y `Min ER` por defecto es `0.30`.

`Apply ER to HTF` y `Apply ER to LTF` vienen encendidos, así se puede filtrar solo HTF, solo LTF o ambos. Con `Show timeframe status` y el filtro activos, la tabla muestra el ER actual de cada slot y si pasa el umbral.

## Encadenamiento HTF → LTF

`Only LTF arrays after an HTF retest` deja visibles solo los arrays LTF producidos después de un retest de un array HTF activo de la misma dirección.

1. El array HTF tiene que seguir sin invalidar. Un array alcista se invalida con un cierre de su temporalidad por debajo del mínimo. Uno bajista, con un cierre por encima del máximo.
2. El retest ocurre en una vela cerrada del gráfico cuyo máximo y mínimo se solapan con el array HTF, después de que ese array ya existía.
3. Un array LTF queda encadenado si su vela de confirmación es igual o posterior a ese retest, va en la misma dirección, y cae dentro de `Chain window (chart bars)`. `0` deja la ventana abierta hasta que el array HTF se invalida o un retest HTF contrario sustituye la cadena.

La detección HTF y LTF usa solo velas ya cerradas. Las temporalidades superiores se leen con `request.security(..., close[1], lookahead = barmerge.lookahead_on)`, el patrón sin lookahead de este repositorio de trabajo. No se usa información de velas futuras.

## Extensión y mitigación

- `Extend until mitigated` apagado: la caja y su EQ se extienden `HTF extend bars` o `LTF extend bars` velas del gráfico, y ahí se detienen.
- `Extend until mitigated` encendido: la caja y su EQ siguen hasta la vela en la que se alcanza `Mitigation %`, o hasta la vela actual si todavía no se alcanzó.
- `Mitigation %`: `0` es un toque al borde de entrada, `50` es el EQ y `100` es atravesar todo el array. Un array alcista se mide desde el máximo hacia abajo. Uno bajista, desde el mínimo hacia arriba. La vela que crea el array no cuenta como mitigación.

## Visual

Colores de relleno y borde, separados por HTF/LTF, tipo de array y dirección. Estilo de borde sólido, punteado o discontinuo, y ancho de borde independiente para HTF y LTF. El EQ se puede marcar en HTF y en LTF, con color, estilo y grosor propios. Con `Show labels` activo, el nombre del array queda dentro de la caja, alineado a la derecha, y se mueve con el borde derecho cuando la caja se extiende.

`HTF max visible arrays` y `LTF max visible arrays` limitan cuántos arrays quedan dibujados en cada slot, después de los filtros de tipo, MSS/BOS, mitigación y encadenamiento. El valor por defecto es 10 y `1` deja solo el más reciente. Los arrays que quedan fuera del cupo pierden la caja y el EQ, pero siguen guardados para detectar IFVG y retests HTF.
