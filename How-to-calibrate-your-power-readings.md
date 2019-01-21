

[Same method as any power monitoring device running Tasmota](https://github.com/arendst/Sonoff-Tasmota/wiki/Sonoff-Pow-and-Pow-R2#calibration):

1. Prerequisites
    - Calibrated multimeter :wink: 
    - Optional calibrated power meter :wink: 
    - 60W light bulb
2. Connect the Pow to the optional power meter.
3. Connect the 60W light bulb
4. Open a web browser to Pow showing the main page and another web browser showing the Console
5. Turn power on and wait a few seconds for the pow to settle on a stable power reading
6. Verify the power reading with the power meter or expected 60W and if needed change the power offset in W with command `PowerSet 60.0`.
7. Verify the voltage reading with the multimeter and if needed change the voltage offset in V with command `VoltageSet 235.5`.
8. Verify the current reading with the calculated value of P (step 6) / U (step 7)) and if needed change the current offset in mA with command `CurrentSet 254.777`.   
Example:   
`P/U=I`   
`Volt/Watt=Ampere (A)`   
`A*1000=mA`   
`(60.0/235.5)*1000=254.777`   