Problem Statement

Design a Python-based Temperature Monitoring System that simulates an IoT temperature sensor.

The system should:

Accept minimum and maximum temperature limits from the user.

Generate random temperature readings at every 2-second interval.

Compare each temperature reading with the defined limits.

Display appropriate alert messages if the temperature goes below or above the specified range.


Approach

Import required modules:

random → To generate random temperature values.

time → To create a 2-second delay between readings.

Accept input from user:

Minimum temperature limit.

Maximum temperature limit.

Generate random temperature values (e.g., between 0°C and 100°C).

Use conditional statements:

If temperature < minimum limit → Display Low Temperature Alert

If temperature > maximum limit → Display High Temperature Alert

Otherwise → Display Temperature within Safe Range

Repeat the process every 2 seconds to simulate real-time monitoring.

SSAMPLE OUTPUT 
Enter minimum temperature limit: 25
Enter maximum temperature limit: 60

Temperature Monitoring Started...

Current Temperature: 93.37 °C
⚠️ Temperature is ABOVE maximum limit!

Current Temperature: 87.73 °C
⚠️ Temperature is ABOVE maximum limit!

Current Temperature: 99.76 °C
⚠️ Temperature is ABOVE maximum limit!

Current Temperature: 81.64 °C
⚠️ Temperature is ABOVE maximum limit!

Current Temperature: 91.55 °C
⚠️ Temperature is ABOVE maximum limit!

Current Temperature: 52.85 °C
✅ Temperature is within safe range.

Current Temperature: 47.32 °C
✅ Temperature is within safe range.

Current Temperature: 52.45 °C
✅ Temperature is within safe range.

Current Temperature: 23.99 °C
⚠️ Temperature is BELOW minimum limit!

Current Temperature: 4.24 °C
⚠️ Temperature is BELOW minimum limit!
