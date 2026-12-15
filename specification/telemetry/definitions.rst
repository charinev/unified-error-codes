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
present, all of its fields shall be present. If ``evccId`` is present,
``communicationProtocol`` shall be present, because the protocol decides whether
``evccId`` holds binary octets or the UTF-8 octets of a string.

.. list-table:: BasicMetadata fields
   :header-rows: 1
   :widths: 23 14 48 15

   -  -  Field
      -  Presence
      -  Meaning
      -  When it may be absent

   -  -  ``reportingSource``
      -  Required
      -  The party that created the metadata record: ``EV`` or ``EVSE``. This is
         distinct from the error report's ``origin`` field.
      -  Never.

   -  -  ``evseId``
      -  Optional
      -  The EVSE identifier for the session associated with this report. Its
         value shall follow the format required by the applicable SAE J3400 or
         ISO 15118-202 profile.
      -  When the EVSE identifier is not known or available.

   -  -  ``evccId``
      -  Optional
      -  The EVCC identifier as carried by the selected protocol. It is encoded
         as protocol-native octets, not as a display-formatted MAC address:
         up to 8 octets in DIN SPEC 70121, 6 octets in ISO 15118-2, and the
         UTF-8 octets of a string of up to 255 characters in ISO 15118-20.
      -  When the EVCC identifier is not known or available.

   -  -  ``evseMacAddress`` and ``evccMacAddress``
      -  Optional
      -  The six-octet MAC addresses associated with the EVSE and EVCC, when
         available.
      -  When the relevant address is not known or available.

   -  -  ``communicationProtocol``
      -  Optional
      -  The high-level communication protocol and its major and minor versions.
      -  When protocol negotiation has not completed or the selected protocol
         cannot be determined.

   -  -  ``hlcProtocol``
      -  Required when ``communicationProtocol`` is present
      -  The negotiated high-level protocol: ``DIN SPEC 70121``,
         ``ISO 15118-2``, or ``ISO 15118-20``.
      -  When ``communicationProtocol`` is absent.

   -  -  ``versionMajor`` and ``versionMinor``
      -  Required when ``communicationProtocol`` is present
      -  ``VersionNumberMajor`` and ``VersionNumberMinor`` of the protocol
         selected in the supportedAppProtocol handshake, not the edition of
         the standard.
      -  When ``communicationProtocol`` is absent.

   -  -  ``sessionContext``
      -  Optional
      -  The context of the charging session associated with this report.
      -  When none of its fields is known.

   -  -  ``sessionId``
      -  Optional
      -  The session identifier supplied by the selected protocol.
      -  When the protocol does not provide one or it is not available.

   -  -  ``energyTransferMode``
      -  Optional
      -  The energy-transfer mode. ISO 15118-20 modes use the names listed in
         the ASN.1 module. For DIN SPEC 70121 and ISO 15118-2, use ``AC`` or
         ``DC`` for the negotiated AC or DC mode.
      -  When the mode is not defined by the selected protocol or is unknown.

   -  -  ``controlMode``
      -  Optional
      -  The control mode. ``Scheduled`` means that the EV and EVSE negotiate a
         charging schedule. ``Dynamic`` means that the EV yields control to the
         EVSE, which provides individual power setpoints without negotiating a
         schedule.
      -  When the protocol does not define a control mode or it is unknown.

The six-octet ``MACAddress`` constraint assumes a 48-bit address and remains
subject to confirmation.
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
.. include:: definitions_ProximityTelemetry.rst
