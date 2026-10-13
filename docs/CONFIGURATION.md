# Configuration

1. Discover telemetry sensors in ETHOS.
2. Add the GIB2A widget and select the ECU brand.
3. Select Xicoy Basic (0), Extended (1), Maximum (2), or the relevant brand mode.
4. Use Xicoy AppID, EnJet DTA or JetCat Engine 1 auto-bind when applicable.
5. For Linton/KAVAN, KingTech and Swiwin, assign sources manually.
6. Verify RPM, EGT, Fuel, Pump, ECU Status, radio THR, ECU THR and Heli/TP RPM.

ECU mapping is Xicoy=0, JetCat=1, KingTech=2, Swiwin=3, Linton=4, EnJet=5.
The menu order differs, but maps to these internal values.

JetCat Engine 1 auto-bind supports EngRpm1, EngEgt1, EngPumpV1, EngEcuV1,
EngCurrent1, EngFuel1, EngFuelFlow1, EngAlt1, EngBattCap1, EngShaftRpm1 and
EngState1. Engine 2, 3 and 4 are not automatically bound in V26.3.7.

EnJet DTA Auto Bind preserves sources already assigned manually or restored from
storage. The default EnJet tank capacity is 2,500 ml and remains configurable;
the dashboard displays remaining fuel as a percentage calculated from the
configured capacity and the selected consumption source.

ETHOS manages standard FrSky telemetry sensors. If a selected configuration
needs custom sensors, install the independent GIB2A SENSOR PACK separately or
use a documented manual DIY definition. TURBINE reads and binds existing
sources but does not register sensors. SENSOR PACK is not required for every
manufacturer or telemetry mode and is not included in TURBINE packages.

Radio THR is converted from ETHOS `-1024..+1024` to `0..100%`. Xicoy Fuel Level
After Restart can reset the displayed starting level. Default configurable fuel
thresholds are 35% and 15%; fixed color/sound callouts are 50% and 25%.

After an ECU or simulator restart, rerun ETHOS telemetry discovery if sources do
not recover. Always validate values on the ground before flight.
