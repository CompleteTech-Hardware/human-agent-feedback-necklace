# Adafruit Lithium Ion Polymer Battery Ideal For Feathers - 3.7V 400mAh

Product ID: 3898

This import package is for the Adafruit PID 3898 LiIon/LiPoly battery assembly:

- Chemistry: lithium-ion polymer
- Nominal voltage: 3.7 V
- Capacity: 400 mAh, about 1.9 Wh
- Lead: 25 mm cable with 2-pin JST-PH connector
- Battery size: approximately 36 mm x 17 mm x 7.8 mm
- Weight: 8.2 g

This is an off-board battery with a cable, not a PCB module, so Adafruit does not appear to publish a board CAD repository for it. For KiCad, represent the battery electrically with a battery symbol and place the board-side JST-PH connector footprint that mates with the attached plug.

Recommended KiCad mapping:

- Symbol: `Device:Battery_Cell` for the battery cell, or `Connector_Generic:Conn_01x02` for the physical connector if the schematic should show the board jack.
- Board-side connector footprint: `Connector_JST:JST_PH_B2B-PH-K_1x02_P2.00mm_Vertical` for a vertical through-hole JST-PH jack.
- Alternative horizontal jack footprint: `Connector_JST:JST_PH_S2B-PH-K_1x02_P2.00mm_Horizontal`.
- SMD alternatives available in the KiCad image: `Connector_JST:JST_PH_B2B-PH-SM4-TB_1x02-1MP_P2.00mm_Vertical` and `Connector_JST:JST_PH_S2B-PH-SM4-TB_1x02-1MP_P2.00mm_Horizontal`.

Fetched files:

- `3898_specsheet_LP801735_400mAh_3.7V_20161129.pdf`
- `3898_LP801735_MSDS.pdf`
- `3898_LP801735_UN38_3.pdf`
- `assets/3898-05.jpg`
