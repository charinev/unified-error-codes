..
   SPDX-License-Identifier: CC-BY-4.0
   Copyright CharIN e.V. and Contributors

###########
 Telemetry
###########

This section defines the telemetry signals that shall be monitored by
the charging station.

.. _telemetry_supply_voltage_l1:

*******************
 Supply Voltage L1
*******************

-  **Description**: This signal reports the continuous AC voltage measured on
   phase L1 at Side A of the EVSE, as defined in IEC 61851-23:2023,
   Sections 3.7.102 and 3.7.103.
-  **Unit**: Volts (V)
-  **Resolution**: `1 V`

.. _telemetry_supply_voltage_l2:

*******************
 Supply Voltage L2
*******************

-  **Description**: This signal reports the continuous AC voltage measured on
   phase L2 at Side A of the EVSE, as defined in IEC 61851-23:2023,
   Sections 3.7.102 and 3.7.103.
-  **Unit**: Volts (V)
-  **Resolution**: `1 V`

.. _telemetry_supply_voltage_l3:

*******************
 Supply Voltage L3
*******************

-  **Description**: This signal reports the continuous AC voltage measured on
   phase L3 at Side A of the EVSE, as defined in IEC 61851-23:2023,
   Sections 3.7.102 and 3.7.103.
-  **Unit**: Volts (V)
-  **Resolution**: `1 V`

.. _telemetry_communication_state:

********************
 Communication State
********************

-  **Description**: This signal identifies the current state of communication
   between the EV and the charging station.
-  **Unit**: N/A
-  **Resolution**: N/A
-  **Source**: DIN DKE SPEC 99003:2024-10, Table 17, CommunicationStateType
   parameter.
-  **Values**:

   -  ``SLAC`` — An error occurred during SLAC.
   -  ``SDP`` — An error occurred during SDP.
   -  ``CommunicationSetup`` — An error occurred during CommunicationSetup.
   -  ``ServiceDiscovery`` — An error occurred during ServiceDiscovery.
   -  ``PaymentSelection`` — An error occurred during PaymentSelection.
   -  ``CertificateInstallation`` — An error occurred during CertificateInstallation.
   -  ``CertificateUpdate`` — An error occurred during CertificateUpdate.
   -  ``Authorization`` — An error occurred during Authorization.
   -  ``ChargeParameterDiscovery`` — An error occurred during ChargeParameterDiscovery.
   -  ``CableCheck`` — An error occurred during CableCheck.
   -  ``PreCharge`` — An error occurred during PreCharge.
   -  ``CurrentDemand`` — An error occurred during CurrentDemand.
   -  ``WeldingDetection`` — An error occurred during WeldingDetection.
   -  ``SessionStop`` — An error occurred during SessionStop.

.. include:: definitions_ConnectorLockTelemetry.rst
.. include:: definitions_TemperatureTelemetry.rst
.. include:: definitions_PowerModuleTelemetry.rst
.. include:: definitions_OverCurrentTelemetry.rst
.. include:: definitions_OverVoltageTelemetry.rst
.. include:: definitions_UnderCurrentTelemetry.rst
.. include:: definitions_UnderVoltageTelemetry.rst
.. include:: definitions_ProximityTelemetry.rst
