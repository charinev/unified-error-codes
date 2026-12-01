..
   SPDX-License-Identifier: CC-BY-4.0
   Copyright CharIN e.V. and Contributors

.. _telemetry_connector_lock_position:

************************
 Connector Lock Position
************************

-  **Description**: This signal reports the current position of the connector
   lock mechanism. The position is determined by comparing the lock actuator's
   feedback signal with the defined thresholds.
-  **Values**: locked, unlocked, unknown
-  **Unit**: N/A
-  **Resolution**: N/A

.. _telemetry_connector_lock_command:

***********************
 Connector Lock Command
***********************

-  **Description**: This signal reports the commanded lock state and is used
   to correlate the command with the reported position feedback during failure
   analysis.
-  **Values**: lock, unlock, none
-  **Unit**: N/A
-  **Resolution**: N/A
