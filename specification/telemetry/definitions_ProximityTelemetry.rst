..
   SPDX-License-Identifier: CC-BY-4.0
   Copyright CharIN e.V. and Contributors

*******************
 Proximity Metadata
*******************

Each proximity failure report shall include the shared ``BasicMetadata``
defined for all error reports. The proximity-specific metadata defined below
supplements the basic metadata and does not constitute a sensor measurement.
The party that first detects the mismatch shall set the error code. The error
report's ``origin`` identifies whether the EV or EVSE detected the error, and a
relay shall preserve the original ``origin`` when forwarding it.

.. _telemetry_proximity_voltage:

******************
 Proximity Voltage
******************

-  **Description**: This field reports the expected and measured proximity
   voltage values together. The expected value and acceptable range shall
   correspond to the socket type and applicable standard.
-  **Unit**: Volts (V)
-  **Resolution**: As defined by the applicable charging standard and
   measurement equipment.
-  **Source**: EV or EVSE proximity detection circuit.

.. _telemetry_proximity_resistance:

**********************
 Proximity Resistance
**********************

-  **Description**: This field reports the expected and measured proximity
   resistance values together. When applicable, the values include the
   resistance used to identify detachable cordset capacity.
-  **Unit**: Ohms (Ohm)
-  **Resolution**: As defined by the applicable charging standard and
   measurement equipment.
-  **Source**: EV or EVSE proximity detection circuit, connector or detachable
   cordset identification circuit, as applicable.

.. _telemetry_proximity_socket_type:

***********************
 Proximity Socket Type
***********************

-  **Description**: This field identifies the socket or inlet type used to
   select the applicable proximity requirements, as defined in the relevant
   Section 202.
-  **Values**: CCS1, CCS2, SAE J3400, SAE J1772 Type 1, IEC Type 2, or another
   applicable standard-defined socket type.

.. _telemetry_proximity_standard:

*************************
 Proximity Standard Basis
*************************

-  **Description**: This field identifies the standard, edition, applicable
   clause or table, market, and any priority rule used to determine the
   expected proximity limits and failure criteria. It contains configuration
   metadata and does not represent a sensor measurement.
-  **Requirements**: The reported standard basis shall identify the source
   and requirement used to determine expected voltage and resistance ranges,
   state expectations, and failure criteria. Applicable sources may include
   SAE J3400 and SAE J1772 requirements in North America and IEC requirements
   for CCS2 and detachable cordsets in Europe. The expected limits shall be
   determined using the requirements applicable to the reported socket type
   and market.

.. _telemetry_proximity_state:

*****************
 Proximity State
*****************

-  **Description**: This field reports the expected and detected proximity
   states together. State names and valid transitions depend on the applicable
   connector and standard. A measured voltage or resistance outside its
   applicable range is reported in the corresponding comparison field and
   does not use a separate proximity-state value.
-  **Common Values**:

   -  ``Disconnected`` — the connector is not detected as present at the
      inlet. When available, report the corresponding Control Pilot state
      separately in ``controlPilotState``.
   -  ``Connected`` — connector present and proximity circuit indicates
      connection.
   -  ``LatchReleaseRequested`` — J1772 connector release/latch switch
      indicates a request to disconnect.
   -  ``ConnectorInsertedLocked`` — connector is inserted and detected as
      locked, where supported by the applicable interface.
   -  ``DCThermalWarning`` — SAE J3400 proximity state, where supported.
   -  ``DCThermalShutdown`` — SAE J3400 proximity state, where supported.
   -  ``Unknown``

   Control Pilot states A through F are not proximity states. When
   available, they shall be reported separately in ``controlPilotState``.
   These states provide charging context and shall not replace the
   expected/detected proximity-state pair.

.. _telemetry_proximity_control_pilot_state:

********************
 Control Pilot State
********************

-  **Description**: This field identifies the control-pilot state associated
   with the proximity report. The control-pilot state is distinct from the
   proximity-pilot state.
-  **Values**:

   -  ``A`` — The control pilot has not detected a vehicle.
   -  ``B`` — The control pilot has detected a vehicle that is not requesting
      energy transfer.
   -  ``C`` — The vehicle is ready for energy transfer, and ventilation is not
      required.
   -  ``D`` — The vehicle is ready for energy transfer, and ventilation is
      required.
   -  ``E`` — The control-pilot signal indicates an error state.
   -  ``F`` — The EVSE is not available.
-  **Source**: SAE J3400, SAE J1772, or IEC 61851-1, as applicable to the
   connector and market.

.. _telemetry_proximity_outlet_id:

**********
 Outlet ID
**********

-  **Description**: This field identifies the outlet associated with the
   proximity failure. It distinguishes between outlets when an EVSE or
   dispenser provides more than one charging outlet.
-  **Values**: The value shall be an outlet identifier defined by the EVSE or
   operator.

.. _telemetry_proximity_fault_attribution:

*******************************
 Proximity Fault Attribution
*******************************

-  **Description**: This field identifies the assessed source of the proximity
   fault, which may differ from the error report's ``origin``. The value
   ``Confounded`` shall be used when the available evidence cannot distinguish
   an EV fault from an EVSE, connector, or cordset fault. EV diagnostic trouble
   codes (DTCs) or an explicit indication that the EV has no relevant faults
   should be used to support the assessment when available.
-  **Values**: ``EV``, ``EVSE``, or ``Confounded``.

.. _telemetry_ev_health_status:

*******************
 EV Health Status
*******************

-  **Description**: This field reports the EV diagnostic status used to assess
   a proximity failure.
-  **Values**: The value shall contain the applicable EV diagnostic trouble
   code or codes, an explicit indication that the EV has no relevant faults,
   or an indication that the information is unavailable.

.. _telemetry_proximity_reporting_path:

**************************
 Proximity Reporting Path
**************************

-  **Description**: This field identifies the communication path used to
   transmit or relay the proximity failure. Wired communication between the
   EV and EVSE may be unavailable when the proximity fault prevents
   communication over the cable. In that case, the EVSE may report the fault
   to the CPO or CSO through OCPP. When wireless communication is available,
   the EV and EVSE may exchange their reports.
-  **Values**: The value shall identify wired EV-EVSE communication, wireless
   EV-EVSE communication, an EVSE backend connection using OCPP, or another
   communication path.
