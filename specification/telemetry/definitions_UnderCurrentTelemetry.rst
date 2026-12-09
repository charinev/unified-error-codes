..
   SPDX-License-Identifier: CC-BY-4.0
   Copyright CharIN e.V. and Contributors

.. _telemetry_undercurrent_expected:

***************************
 Expected Current Output
***************************

-  **Description**: This signal reports the current that the EVSE has agreed
   to supply to the EV at Side B.
-  **Unit**: Amperes (A)
-  **Resolution**: `0.1 A`

.. _telemetry_undercurrent_actual:

*************************
 Actual Current Output
*************************

-  **Description**: This signal reports the current measured at Side B when
   the error was raised.
-  **Unit**: Amperes (A)
-  **Resolution**: `0.1 A`

.. _telemetry_undercurrent_duration:

************************
 Under-Current Duration
************************

-  **Description**: This signal reports the duration for which the actual
   current output remained below the expected current output before the error
   was raised.
-  **Unit**: Milliseconds (ms)
-  **Resolution**: `1 ms`
