# Data structure

All selection data will be stored in the following variables:

- __CLXX__: Selection information for click XX
  - __CLXX_01__: Selection/spoke ID (_Note:_ This will contain the value `0` if the selection task ended on the hub page before another selection could be amde)
  - __CLXX_02__: Dwell time on hub page until selection in ms
  - __CLXX_03__: UNIX timestamp of click
- __DTXX__: Spoke dwell time information for click XX
  - __DTXX_01__: Spoke ID
  - __DTXX_02__: Dwell time on spoke page until return to hub/end of selection task
  - __DTXX_03__: UNIX timestamp of return to hub/end of selection task
- __MOXX__: Cursor tracking information on hub page before click XX
  - __MOXX_01__: Vector of cursor x-values
  - __MOXX_02__: Vector of cursor y-values
  - __MOXX_03__: Vector of timestamps of cursor movements (in ms since load of hub page)
- __COYY__: Coordinates of spoke link YY (HTML element) on hub page
  - __COYY_01__: Top position in pixels
  - __COYY_02__: Right position in pixels
  - __COYY_03__: Bottom position in pixels
  - __COYY_04__: Left position in pixels
- __OS01__: General information
  - __OS01_01__: Count of selections made
  - __OS01_02__: ID of last selected page (spoke ID or `0` for hub page)
  - __OS01_03__: UNIX timestamp of selection task start
  - __OS01_04__: UNIX timestamp of selection task end
  - __OS01_05__: Task ended: yes (`1`) / no (`0`)
- __OS02__: Screen info
  - __OS02_01__: Browser window size x-value in pixels
  - __OS02_02__: Browser window size y-value in pixels
- __OS03__: Further checks
  - __OS03_01__: Participant used manual abort: yes (`1`) / no (`0`)
