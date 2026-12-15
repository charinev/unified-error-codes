..
   SPDX-License-Identifier: CC-BY-4.0
   Copyright CharIN e.V. and Contributors

*******************
 Proximity Metadata
*******************

Each proximity failure report shall include the shared ``BasicMetadata``
defined for all error reports. The proximity-specific metadata defined below
supplements the basic metadata and does not constitute a sensor measurement.
Each report shall include both voltage and resistance comparison fields. Each
measured value shall be reported when readable; otherwise, the corresponding
``measurementStatus`` shall be ``NotReadable`` and the measured value omitted.
The party that first detects the mismatch shall set the error code. The error
report's ``origin`` identifies whether the EV or EVSE detected the error, and a
relay shall preserve the original ``origin`` when forwarding it.

.. _telemetry_proximity_voltage:

******************
 Proximity Voltage
******************

-  **Description**: This field reports the expected and measured proximity
   voltage values together. ``expectedMinimum`` and ``expectedMaximum`` define
   the applicable standard's expected range; ``expectedMinimum`` shall not
   exceed ``expectedMaximum``. When the measured value is readable,
   ``measurementStatus`` shall be ``Readable`` and ``measured`` shall be
   present. Otherwise, ``measurementStatus`` shall be ``NotReadable`` and
   ``measured`` shall be absent.
-  **Unit**: Volts (V)
-  **Resolution**: Report expected bounds and measured values in increments
   no coarser than 0.01 V. This reporting resolution does not define
   measurement accuracy; the applicable standard and equipment requirements
   determine measurement accuracy.
-  **Source**: EV or EVSE proximity detection circuit.

.. _telemetry_proximity_resistance:

**********************
 Proximity Resistance
**********************

-  **Description**: This field reports the expected and measured proximity
   resistance values together. ``expectedMinimum`` and ``expectedMaximum``
   define the applicable standard's expected range; ``expectedMinimum`` shall
   not exceed ``expectedMaximum``. When the measured value is readable,
   ``measurementStatus`` shall be ``Readable`` and ``measured`` shall be
   present. Otherwise, ``measurementStatus`` shall be ``NotReadable`` and
   ``measured`` shall be absent. When applicable, the values include the
   resistance used to identify detachable cordset capacity.
-  **Unit**: Ohms (Ohm)
-  **Resolution**: Report expected bounds and measured values in increments
   no coarser than 1 Ohm. This reporting resolution does not define
   measurement accuracy; the applicable standard and equipment requirements
   determine measurement accuracy.
-  **Source**: EV or EVSE proximity detection circuit, connector or detachable
   cordset identification circuit, as applicable.

.. _telemetry_proximity_socket_type:

***********************
 Proximity Socket Type
***********************

-  **Description**: This field identifies the socket or inlet type used to
   select the applicable proximity requirements.
-  **Values**: The socket type shall be one of ``CCS1``, ``CCS2``,
   ``SAEJ3400``, ``SAEJ1772Type1``, or ``IECType2``. These tokens correspond
   to the applicable connector or inlet interface; the applicable standard
   requirements are identified separately by ``standardBasis``.

.. _telemetry_proximity_standard:

*************************
 Proximity Standard Basis
*************************

-  **Description**: This field identifies the standard, edition, applicable
   clause or table, market, and any priority rule used to determine the
   expected proximity limits and failure criteria. It contains configuration
   metadata and does not represent a sensor measurement.
-  **Standard Values**: ``SAEJ3400``, ``SAEJ1772``, ``IEC61851-1``,
   ``IEC61851-23``, or ``IEC62196-3``.
-  **Market Values**: ``NorthAmerica`` or ``Europe``.
-  **Priority Rule Values**: ``SingleApplicableRequirement`` or
   ``HigherPriorityRequirementApplied``.
-  **Requirements**: The reported standard basis shall identify the source
   and requirement used to determine expected voltage and resistance ranges,
   state expectations, and failure criteria. Applicable sources may include
   SAE J3400 and SAE J1772 requirements in North America and IEC requirements
   for CCS2 and detachable cordsets in Europe. The expected limits shall be
   determined using the requirements applicable to the reported socket type
   and market. The ``edition`` and ``clauseTable`` fields identify the
   applicable edition and clause or table. The ``priorityRule`` field shall
   identify whether a single requirement applies or a higher-priority
   requirement was applied.

.. _telemetry_proximity_state:

*****************
 Proximity State
*****************

-  **Description**: This field reports the expected and detected proximity
   states together. State names and valid transitions depend on the applicable
   connector and standard. A measured voltage or resistance outside its
   applicable range is reported in the corresponding comparison field and
   does not use a separate proximity-state value. Control Pilot states A
   through F are not proximity states. When available, they shall be reported
   separately in ``controlPilotState``. These states provide charging context
   and shall not replace the expected/detected proximity-state pair.
-  **Values**:

   -  ``Disconnected`` — The connector is not detected as present at the
      inlet. When available, report the corresponding Control Pilot state
      separately in ``controlPilotState``.
   -  ``SAEJ1772Unlatched`` — The SAE J1772 latch switch indicates an
      unlatched connector.
   -  ``ConnectorInsertedLocked`` — The connector is inserted and detected
      as locked.
   -  ``DCThermalWarning`` — This value indicates the SAE J3400 proximity
      thermal warning state, where supported.
   -  ``DCThermalShutdown`` — This value indicates the SAE J3400 proximity
      thermal shutdown state, where supported.
   -  ``Unknown`` — The detected state cannot be classified using the
      applicable standard. Do not use this value for a readable measurement
      that is outside its valid range; report the measurement and apply the
      applicable failure criteria.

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
-  **Values**:

   -  ``DTCsPresent`` — one or more diagnostic trouble codes are reported in
      ``dtcCodes``.
   -  ``NoRelevantFaults`` — the EV reports no relevant diagnostic trouble
      codes.
   -  ``Unavailable`` — EV diagnostic status cannot be obtained.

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
-  **Values**:

   -  ``EVToEVSEWired`` — wired communication from the EV to the EVSE.
   -  ``EVToEVSEWireless`` — wireless communication from the EV to the EVSE.
   -  ``EVSEToCSMSOCPP`` — OCPP communication from the EVSE to the CSMS.
