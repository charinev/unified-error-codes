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

-  **Description**: The continuous measurement of AC voltage for L1
   phase. Measured at Side A of the EVSE as defined in IEC 61851-23:2023
   sections 3.7.102 and 3.7.103.
-  **Unit**: Volts (V)
-  **Resolution**: `1 V`

.. _telemetry_supply_voltage_l2:

*******************
 Supply Voltage L2
*******************

-  **Description**: The continuous measurement of AC voltage for L2
   phase. Measured at Side A of the EVSE as defined in IEC 61851-23:2023
   sections 3.7.102 and 3.7.103.
-  **Unit**: Volts (V)
-  **Resolution**: `1 V`

.. _telemetry_supply_voltage_l3:

*******************
 Supply Voltage L3
*******************

-  **Description**: The continuous measurement of AC voltage for L3
   phase. Measured at Side A of the EVSE as defined in IEC 61851-23:2023
   sections 3.7.102 and 3.7.103.
-  **Unit**: Volts (V)
-  **Resolution**: `1 V`

.. _telemetry_communication_state:

********************
 Communication State
********************

-  **Description**: The state of the communication between EV and charging station.
-  **Unit**: N/A
-  **Resolution**: N/A
-  **Source**: DIN DKE SPEC 99003:2024-10, Table 17 — CommunicationStateType parameter
-  **Values**:

   -  ``SLAC`` — Error occurred during SLAC.
   -  ``SDP`` — Error occurred during SDP.
   -  ``CommunicationSetup`` — Error occurred during CommunicationSetup.
   -  ``ServiceDiscovery`` — Error occurred during ServiceDiscovery.
   -  ``PaymentSelection`` — Error occurred during PaymentSelection.
   -  ``CertificateInstallation`` — Error occurred during CertificateInstallation.
   -  ``CertificateUpdate`` — Error occurred during CertificateUpdate.
   -  ``Authorization`` — Error occurred during Authorization.
   -  ``ChargeParameterDiscovery`` — Error occurred during ChargeParameterDiscovery.
   -  ``CableCheck`` — Error occurred during CableCheck.
   -  ``PreCharge`` — Error occurred during PreCharge.
   -  ``CurrentDemand`` — Error occurred during CurrentDemand.
   -  ``WeldingDetection`` — Error occurred during WeldingDetection.
   -  ``SessionStop`` — Error occurred during SessionStop.

.. _telemetry_unified_error_code_basic_metadata:

**********************************
 Unified Error Code Basic Metadata
**********************************

BasicMetadata provides the charging context for one error-code report. Each
report in an ``ErrorCodeExtension`` shall carry its own ``BasicMetadata`` and
``sessionRelation``. The relation identifies whether the event belongs to the
current communication session or an earlier communication or coupling session.
The metadata then describes that specific event's session, not merely the
session used to send the exchange. The one-to-eight report sequence, event
fields, and shared metadata are defined together in one ASN.1 module.

``reportingSource`` identifies the party that created the metadata record.
``origin`` in the error report separately identifies the party that first
detected the error. A forwarder shall preserve the original report metadata and
shall not replace its session context with the forwarder's current context.

The ``timestamp`` in ``SessionContext`` records when the metadata or error record
was created. It is distinct from the error report's ``timestamp``, which records
when the error was detected or ended. Both timestamps shall be in UTC, to the
second, and use the form ``YYYYMMDDhhmmssZ``. A sender shall include the trailing
``Z``; a local time or an offset is not permitted.

BasicMetadata is defined once in ASN.1 and is used by all communication
pathways. The same semantic fields are encoded as COER (ITU-T X.696) for
EV-to-EVSE communication over ISO 15118-202 and as JER (ITU-T X.697) for OCPP.
The normative schema is the :download:`Unified Error Code ASN.1 module
<../exchange/UnifiedErrorCodeExchange.asn1>`.

Optional identifiers and protocol fields may be absent when they are not known
or available at the time the report is created. Senders should populate each
field when the value is available and shall not fabricate an identifier to
populate it. If an EVSE or EVCC identifier or a session identifier is known, at
least one of those values shall be included. If ``communicationProtocol`` is
present, all of its fields shall be present. ``protocolContext`` identifies the
OSI layer where the failure was observed; its optional ``protocolComponent``
and ``failurePoint`` can further identify the protocol, message, or step. The
component list is extensible so implementations can report protocol-specific
names without requiring a complete common message registry.

.. list-table:: BasicMetadata fields
   :header-rows: 1
   :widths: 23 14 48 15

   -  - Field
      - Presence
      - Meaning
      - When it may be absent

   -  - ``reportingSource``
      - Required
      - The party that created the metadata record: ``EV`` or ``EVSE``. This is
         distinct from the error report's ``origin`` field.
      - Never.

   -  - ``evseId``
      - Optional
      - The EVSE identifier for the session associated with this report. Its
         value shall follow the format required by the applicable SAE J3400 or
         ISO 15118-202 profile.
      - When the EVSE identifier is not known or available.

   -  - ``evccId``
      - Optional
      - The EVCC identifier as carried by the selected protocol. It is encoded
         as protocol-native octets, not as a display-formatted MAC address.
      - When the EVCC identifier is not known or available.

   -  - ``evseMacAddress`` and ``evccMacAddress``
      - Optional
      - The six-octet MAC addresses associated with the EVSE and EVCC, when
         available.
      - When the relevant address is not known or available.

   -  - ``communicationProtocol``
      - Optional
      - The high-level communication protocol and its major and minor versions.
      - When protocol negotiation has not completed or the selected protocol
         cannot be determined.

   -  - ``hlcProtocol``
      - Required when ``communicationProtocol`` is present
      - The negotiated high-level protocol: ``DIN SPEC 70121``,
         ``ISO 15118-2``, or ``ISO 15118-20``.
      - When ``communicationProtocol`` is absent.

   -  - ``versionMajor`` and ``versionMinor``
      - Required when ``communicationProtocol`` is present
      - The major and minor versions of the selected high-level protocol.
      - When ``communicationProtocol`` is absent.

   -  -  ``protocolContext``
      -  Optional
      -  The OSI layer where the failure was observed, with optional
         ``protocolComponent`` and ``failurePoint`` details. Known component
         names include ``PLC``, ``SLAC``, ``V2GTP``, ``SDP``, ``TCP``, ``TLS``,
         ``EXI``, and ``V2G``. The value list is extensible.
      -  When the layer where the failure occurred is unknown.

   -  -  ``layer``
      -  Required when ``protocolContext`` is present
      -  One of the OSI layers: ``Physical``, ``DataLink``, ``Network``,
         ``Transport``, ``Session``, ``Presentation``, or ``Application``.
      -  When ``protocolContext`` is absent.

   -  -  ``protocolComponent``
      -  Optional
      -  The protocol or component associated with the layer, for example
         ``SLAC``, ``TCP``, ``TLS``, or ``V2G``.
      -  When the protocol or component is unknown.

   -  -  ``failurePoint``
      -  Optional
      -  A message name, handshake step, or other point where the failure
         occurred.
      -  When the specific point is unknown.

   -  - ``sessionContext``
      - Required
      - The context of the charging session associated with this report.
      - Never.

   -  - ``timestamp``
      - Required
      - The UTC time when this metadata or error record was created, to the
         second. This is not the error event time or the charging-session start
         time.
      - Never.

   -  - ``sessionId``
      - Optional
      - The session identifier supplied by the selected protocol.
      - When the protocol does not provide one or it is not available.

   -  - ``energyTransferMode``
      - Optional
      - The energy-transfer mode. ISO 15118-20 modes use the names listed in
         the ASN.1 module. For DIN SPEC 70121 and ISO 15118-2, use ``AC`` or
         ``DC`` for the negotiated AC or DC mode.
      - When the mode is not defined by the selected protocol or is unknown.

   -  - ``controlMode``
      - Optional
      - The control mode. ``Scheduled`` means that the EV and EVSE negotiate a
         charging schedule. ``Dynamic`` means that the EV yields control to the
         EVSE, which provides individual power setpoints without negotiating a
         schedule.
      - When the protocol does not define a control mode or it is unknown.

The bounds for ``VersionNumber`` and ``SessionIdentifier`` and the 68-octet
maximum for ``EVCCIdentifier`` remain provisional pending confirmation against
the applicable protocol specifications. ``EVCCIdentifier`` supports the
six-octet form used by DIN SPEC 70121 and ISO 15118-2 and variable-length values
up to the current provisional maximum. The six-octet ``MACAddress`` constraint
also assumes a 48-bit address and remains subject to confirmation.
The control-mode list is based on ISO 15118-20. It remains to be reconciled
with ISO 15118-202, and the control modes added for AC DER services by
Amendment 1 have not yet been added.

.. literalinclude:: ../exchange/UnifiedErrorCodeExchange.asn1
   :language: text
   :start-at: -- Basic metadata shared by every report and communication pathway.
   :end-at: ControlMode ::= UTF8String ("Scheduled" | "Dynamic", ...)

.. include:: definitions_ConnectorLockTelemetry.rst
.. include:: definitions_TemperatureTelemetry.rst
.. include:: definitions_PowerModuleTelemetry.rst
.. include:: definitions_OverCurrentTelemetry.rst
.. include:: definitions_OverVoltageTelemetry.rst
.. include:: definitions_UnderCurrentTelemetry.rst
.. include:: definitions_UnderVoltageTelemetry.rst
