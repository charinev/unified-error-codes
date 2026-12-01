..
   SPDX-License-Identifier: CC-BY-4.0
   Copyright CharIN e.V. and Contributors

.. _telemetry_temperature_actual:

********************
 Actual Temperature
********************

-  **Description**: This signal reports the measured temperature of the EVSE
   or EV component identified as the source of the temperature fault.
-  **Unit**: Degrees Celsius (°C)
-  **Resolution**: `1 °C`

.. _telemetry_temperature_threshold:

***********************
 Temperature Threshold
***********************

-  **Description**: This signal reports the calibrated safety or performance
   temperature threshold for the reporting component, as defined by the
   applicable standard or the manufacturer. For an overtemperature fault, the
   threshold is the maximum temperature above which the fault is raised. For
   an undertemperature fault, the threshold is the minimum operating
   temperature below which the fault is raised.
-  **Unit**: Degrees Celsius (°C)
-  **Resolution**: `1 °C`

.. _telemetry_temperature_location:

**********************
 Temperature Location
**********************

-  **Description**: This signal identifies the subsystem or device component
   at which the temperature is measured.
-  **Values**:

   -  ``Cable`` — The charging cable.
   -  ``CablePositive`` — The positive conductor in the charging cable.
   -  ``CableNegative`` — The negative conductor in the charging cable.
   -  ``CableHousingPositive`` — The positive side of the cable housing.
   -  ``CableHousingNegative`` — The negative side of the cable housing.
   -  ``ConnectorPositive`` — The positive pin in the connector or plug.
   -  ``ConnectorNegative`` — The negative pin in the connector or plug.
   -  ``PowerModulesSideA`` — The power modules on Side A.
   -  ``PowerModulesSideB`` — The power modules on Side B.
   -  ``Electronics`` — The electronic or control components.
   -  ``Socket`` — The charging socket.
   -  ``SocketPositive`` — The positive pin in the charging socket.
   -  ``SocketNegative`` — The negative pin in the charging socket.
   -  ``Battery`` — The EV battery.
   -  ``Body`` — The body of the EVSE or EV.
