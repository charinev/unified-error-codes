..
   SPDX-License-Identifier: CC-BY-4.0
   Copyright CharIN e.V. and Contributors

Each proximity failure report shall include
:ref:`telemetry_unified_error_code_basic_metadata`. The basic metadata
applies to all error reports. The proximity-specific metadata defined below
supplements the basic metadata and does not constitute a sensor measurement.

Proximity Metadata
==================

The following ASN.1-style structure defines the proximity-specific metadata.
For each measured quantity, the expected and measured values shall be reported
together. The expected and detected states shall be reported in the same
``state`` field.

.. code-block:: text

   ProximityMetadata ::= SEQUENCE {
       basicMetadata BasicMetadata,
       socketType ProximitySocketType,
       standardBasis ProximityStandardBasis,
       outletId OutletIdentifier OPTIONAL,
       voltage ProximityVoltageComparison OPTIONAL,
       resistance ProximityResistanceComparison OPTIONAL,
       state ProximityStateComparison OPTIONAL,
       controlPilotState J1772ControlPilotState OPTIONAL,
       firstMismatchDetector ReportingSource OPTIONAL,
       faultAttribution ProximityFaultAttribution OPTIONAL,
       evHealthStatus EVHealthStatus OPTIONAL,
       reportingPath ProximityReportingPath OPTIONAL,
       ...
   }

   ProximityVoltageComparison ::= SEQUENCE {
       expected ExpectedVoltage,
       measured MeasuredVoltage,
       ...
   }

   ProximityResistanceComparison ::= SEQUENCE {
       expected ExpectedResistance,
       measured MeasuredResistance,
       ...
   }

   ProximityStateComparison ::= SEQUENCE {
       expected ExpectedProximityState,
       detected DetectedProximityState,
       ...
   }

   ProximitySocketType ::= UTF8String
   ProximityStandardBasis ::= UTF8String
   OutletIdentifier ::= UTF8String (SIZE (1..MAX))
   ExpectedVoltage ::= REAL
   MeasuredVoltage ::= REAL
   ExpectedResistance ::= REAL
   MeasuredResistance ::= REAL
   ExpectedProximityState ::= UTF8String
   DetectedProximityState ::= UTF8String
   ReportingSource ::= UTF8String ("EV" | "EVSE", ...)
   ProximityFaultAttribution ::= UTF8String (
       "EV" | "EVSE" | "Confounded", ...)
   EVHealthStatus ::= UTF8String
   ProximityReportingPath ::= UTF8String
   J1772ControlPilotState ::= UTF8String ("A" | "B" | "C" | "D" | "E" | "F")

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
-  **Unit**: Ohms (Ω)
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
-  **Unit**: N/A
-  **Resolution**: N/A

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
   connector and standard.
-  **Common Values**:

   -  ``Disconnected``
   -  ``Connected`` — connector present and proximity circuit indicates
      connection.
   -  ``LatchReleaseRequested`` — J1772 connector release/latch switch
      indicates a request to disconnect.
   -  ``ConnectorInsertedLocked`` — connector is inserted and detected as
      locked, where supported by the applicable interface.
   -  ``DCThermalWarning`` — SAE J3400 proximity state, where supported.
   -  ``DCThermalShutdown`` — SAE J3400 proximity state, where supported.
   -  ``OutOfRange``
   -  ``Unknown``
-  **Unit**: N/A
-  **Resolution**: N/A

   SAE J1772 Control Pilot states A through F are not proximity states. When
   available, they shall be reported separately in ``controlPilotState``.
   These states provide charging context and shall not replace the
   expected/detected proximity-state pair.

.. _telemetry_proximity_control_pilot_state:

**********************************
 SAE J1772 Control Pilot State
**********************************

-  **Description**: This field identifies the SAE J1772 control-pilot state
   associated with the proximity report. The control-pilot state is distinct
   from the proximity-pilot state.
-  **Values**:

   -  ``A`` — The control pilot has not detected a vehicle.
   -  ``B`` — The control pilot has detected a vehicle that is not requesting
      energy transfer.
   -  ``C`` — The vehicle is ready for energy transfer, and ventilation is not
      required.
   -  ``D`` — The vehicle is ready for energy transfer, and ventilation is
      required.
   -  ``E`` — The control pilot is in an error state.
   -  ``F`` — The EVSE is unavailable or in a fault state.
-  **Unit**: N/A
-  **Resolution**: N/A
-  **Source**: SAE J1772, applicable edition.

.. _telemetry_proximity_outlet_id:

**********
 Outlet ID
**********

-  **Description**: This field identifies the outlet associated with the
   proximity failure. It distinguishes between outlets when an EVSE or
   dispenser provides more than one charging outlet.
-  **Values**: The value shall be an outlet identifier defined by the EVSE or
   operator.
-  **Unit**: N/A
-  **Resolution**: N/A

.. _telemetry_proximity_first_detector:

*******************************
 First Mismatch Detector
*******************************

-  **Description**: This field identifies the EV or EVSE that first detected a
   mismatch between expected and measured values or between expected and
   detected states. The entity that first detects the mismatch shall set the
   error code. The basic metadata ``reportingSource`` shall identify the
   detector. The ``firstMismatchDetector`` field is necessary only when the
   detector differs from the entity relaying the report.
-  **Values**: ``EV`` or ``EVSE``.
-  **Unit**: N/A
-  **Resolution**: N/A

.. _telemetry_proximity_fault_attribution:

*******************************
 Proximity Fault Attribution
*******************************

-  **Description**: This field identifies the assessed source of the proximity
   fault, which may differ from the reporting source and first detector. The
   value ``Confounded`` shall be used when the available evidence cannot
   distinguish an EV fault from an EVSE, connector, or cordset fault. EV
   diagnostic trouble codes (DTCs) or an explicit indication that the EV has
   no relevant faults should be used to support the assessment when available.
-  **Values**: ``EV``, ``EVSE``, or ``Confounded``.
-  **Unit**: N/A
-  **Resolution**: N/A

.. _telemetry_ev_health_status:

*******************
 EV Health Status
*******************

-  **Description**: This field reports the EV diagnostic status used to assess
   a proximity failure.
-  **Values**: The value shall contain the applicable EV diagnostic trouble
   code or codes, an explicit indication that the EV has no relevant faults,
   or an indication that the information is unavailable.
-  **Unit**: N/A
-  **Resolution**: N/A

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
-  **Unit**: N/A
-  **Resolution**: N/A
