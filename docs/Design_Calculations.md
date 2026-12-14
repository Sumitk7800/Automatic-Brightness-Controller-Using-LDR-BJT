# Design calculations

Reference supply: 9 V; R1 = 50 kΩ; R2 = 500 Ω.

Unloaded divider: Vth = 9 R1 / (R1 + RLDR). Actual base voltage is loaded by the transistor.

With proposed 4.7 kΩ base protection resistor: IB ≈ max(0, (Vth - 0.7)/(R1 || RLDR + 4.7 kΩ)). Here the parallel combination is evaluated first.

For a 2 V LED and 0.2 V saturated VCE, LED current = 13.6 mA and R2 power = 0.0925 W. For a 3 V LED, current = 11.6 mA. These are theoretical estimates, not measured results. See the report for assumptions and test procedure.
