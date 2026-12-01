..
   SPDX-License-Identifier: CC-BY-4.0
   Copyright CharIN e.V. and Contributors

.. _telemetry_overvoltage_actual:

*****************
 Actual Voltage
*****************

-  **Description**: This signal reports the voltage measured on the reporting
   side, Side B, when the overvoltage condition was detected.
-  **Unit**: Volts (V)
-  **Resolution**: `1 V`

.. _telemetry_overvoltage_threshold:

********************
 Threshold Voltage
********************

-  **Description**: This signal reports the allowable voltage limit for Side B,
   as defined by the applicable standard or the manufacturer. The overvoltage
   fault is raised when the measured voltage exceeds this limit.
-  **Unit**: Volts (V)
-  **Resolution**: `1 V`

.. _telemetry_overvoltage_side:

**********************
 Overvoltage Side
**********************

-  **Description**: This signal identifies the measurement location at which
   the overvoltage was observed.
-  **Values**:

   -  ``SideA`` — The supply interface at the EVSE terminals connected to the
      upstream power source.
   -  ``SideB`` — The vehicle interface at the physical connection between the
      EVSE and the vehicle.

.. _telemetry_overvoltage_duration:

**************************
 Exceedance Duration
**************************

-  **Description**: This signal reports the duration for which the measured
   voltage exceeded the threshold before the fault was raised. A value of zero
   indicates that the exceedance was reported without time qualification.
-  **Unit**: Milliseconds (ms)
-  **Resolution**: `1 ms`
