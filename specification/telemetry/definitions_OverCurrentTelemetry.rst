..
   SPDX-License-Identifier: CC-BY-4.0
   Copyright CharIN e.V. and Contributors

.. _Telemetry_OverCurrent_Location:

************************
 OverCurrent Location
************************
-  **Description**: This signal identifies the location at which the
   overcurrent condition was detected.
-  **Values**: EVSE, EV, unknown
-  **Unit**: N/A
-  **Resolution**: N/A

.. _Telemetry_OverCurrent_ActualCurrent:

***********************
 Actual Current
***********************

-  **Description**: This signal reports the current measured at the location
   of the overcurrent condition when the condition was detected.
-  **Values**: The value shall be a positive number representing current in
   amperes.
-  **Unit**: Amperes (A)
-  **Resolution**: 0.1 A

.. _Telemetry_OverCurrent_ThresholdCurrent:

***********************
 Threshold Current
***********************

-  **Description**: This signal reports the current threshold defined by the
   EVSE or EV that triggers the overcurrent condition.
-  **Values**: The value shall be a positive number representing current in
   amperes.
-  **Unit**: Amperes (A)
-  **Resolution**: 0.1 A
