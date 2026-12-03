..
   SPDX-License-Identifier: CC-BY-4.0
   Copyright CharIN e.V. and Contributors

####################
 Exchange protocols
####################

This chapter defines how a Unified Error Code and its related telemetry
are exchanged between the parties of a charging system.

*****************************
 EV and EVSE (ISO 15118-202)
*****************************

Unified Error Codes are exchanged between an EV and an EVSE using the
Event Notification Protocol (ENP) of ISO 15118-202, through an ENP
extension.

An ENP message carries a list of extensions. Each extension is an
``extensionID``, a 16-octet identifier, followed by an ``extensionValue``
of the ASN.1 type that identifier selects.

This specification defines one more extension in the same way.

.. list-table:: Error code extension
   :widths: 25 75

   -  -  **extensionID**
      -  ``0F9FA02C-B967-40FF-AF1D-50BF09A1D8DC``
   -  -  **extensionValue**
      -  ``ErrorCodeExtension``
   -  -  **ASN.1 module**
      -  :download:`UnifiedErrorCodeExchange.asn1`
   -  -  **Encoding**
      -  Canonical Octet Encoding Rules (COER, ISO/IEC 8825-7, also
         published as ITU-T X.696)
   -  - **Metadata encoding**
      -  BasicMetadata uses the same ASN.1 definition in every pathway. It is
         encoded as COER here and as JER (ITU-T X.697) for OCPP.
   -  -  **Status**
      -  Proposed, not yet registered with ISO 15118-202 (`issue #65
         <https://github.com/charinev/unified-error-codes/issues/65>`_).

The ASN.1 module is the normative definition of the extension and is
maintained as a separate document. The ``extensionValue`` is the
``ErrorCodeExtension`` type defined in it, a list of one or more error
code reports, so that several errors can be reported in one message. A
sequence contains at most eight reports. Each report carries its own
``sessionRelation`` and ``BasicMetadata``. ``sessionRelation`` identifies
whether the event belongs to the current communication session, a previous
communication session in the same coupling session, or a previous coupling
(charging) session. ``BasicMetadata`` retains the identifiers and context of
that event instead of inheriting the context of another report in the list.

A given report has exactly one valid COER encoding.

Each report has the following fields:

.. list-table:: Fields of an error code report
   :header-rows: 1
   :widths: 20 15 65

   -  -  Field
      -  Presence
      -  Description

   -  -  ``eventId``
      -  Required
      -  A UUID that identifies the error, in the string form of
         chapter 4 of RFC 9562. The side that detects the error creates
         it, and it stays the same when the report is forwarded. The
         ``Started`` and ``Ended`` reports of one error have the same
         ``eventId``.

   -  -  ``timestamp``
      -  Required
      -  When the error was detected, or for an ``Ended`` report when
         it ended, in UTC and to the second, in the form
         ``YYYYMMDDhhmmssZ``.

   -  -  ``origin``
      -  Required
      -  ``EV`` or ``EVSE`` when the detecting side is known, or
         ``Confounded`` when evidence cannot confidently identify either side.

   -  - ``code``
      - Required
      - The name of one error code.

   -  -  ``errorDescription``
      -  Required in this revision
      -  A human-readable description of the reported event.

   -  -  ``telemetry``
      -  Optional
      -  The signals specific to that code.

   -  -  ``state``
      -  Optional
      -  ``Started`` when the error begins, ``Ended`` when it is gone, or
         ``Transient`` when it is over as soon as it is detected.

   -  -  ``severity``
      -  Required in this revision
      -  ``Info``, ``Warning``, or ``Error``, describing the effect of the
         event on charging operation.

   -  -  ``cause``
      -  Optional
      -  The ``eventId`` of the event considered to have caused this event.

   -  -  ``cleared``
      -  Optional
      -  Whether the reported event has been cleared. This field is distinct
         from the ``Started`` or ``Ended`` transition carried by ``state``.

   -  - ``sessionRelation``
      -  Required in this revision
      -  ``CurrentCommunicationSession`` for an event in the session carrying
         the sequence; ``PreviousCommunicationSession`` for an earlier
         communication session in the same coupling session; or
         ``PreviousCouplingSession`` for an earlier EV-to-EVSE coupling
         (charging) session.

   -  - ``basicMetadata``
      - Required in this revision
      - The reporting party, EVSE/EVCC identifiers, communication protocol,
         and session context for this specific error report. For a report from
         a previous session, this field shall describe that earlier session.

The ``telemetry`` type is selected by ``code``. It is absent for a code
without related telemetry.

A value from a fixed list, such as ``origin`` or ``severity``, is a string
limited to the values of that list and written with this specification's
capitalization. ``Finished`` in SAE J3400 is represented by ``Ended`` here.
Error-code-specific ``telemetry`` carries the typed parameter values. OCPP
transport fields remain defined in the OCPP section below; they do not
duplicate the shared event and session metadata.

COER encoding example
=====================

A connector lock failure detected in the current communication session and
a temperature fault retained from a previous charging session. The previous
report keeps its own session context. The reports are shown in JER for
readability. Identifiers and session IDs in this example are illustrative
placeholders; transmitted values shall follow the applicable profile:

.. code-block:: json

   [
     {
       "eventId": "3f0c2b7e-5d1a-4c8e-9b64-7a2e1d90c5f3",
       "timestamp": "20261006143210Z",
       "origin": "EV",
       "code": "ConnectorLockFailure",
       "errorDescription": "Connector lock did not engage",
       "severity": "Error",
       "sessionRelation": "CurrentCommunicationSession",
       "telemetry": { "position": "Unlocked", "command": "Lock" },
       "basicMetadata": {
         "reportingSource": "EV",
         "evseId": "EVSE-ID-FROM-APPLICABLE-PROFILE",
         "evccId": "001122334455",
         "sessionContext": {
           "timestamp": "20261006143210Z"
         }
       }
     },
     {
       "eventId": "aa0c2b7e-5d1a-4c8e-9b64-7a2e1d90c5f3",
       "timestamp": "20261005101500Z",
       "origin": "EVSE",
       "code": "HighTemperature",
       "errorDescription": "Cable temperature exceeded the configured limit",
       "severity": "Warning",
       "sessionRelation": "PreviousCouplingSession",
       "basicMetadata": {
         "reportingSource": "EVSE",
         "evseId": "EVSE-ID-FROM-APPLICABLE-PROFILE",
         "sessionContext": {
           "timestamp": "20261005101500Z",
           "sessionId": "0123456789ABCDEF"
         }
       },
       "telemetry": {
         "actualTemperature": { "value": 950, "multiplier": -1, "unit": "Celsius" },
         "threshold": { "value": 850, "multiplier": -1, "unit": "Celsius" },
         "location": "Cable"
       }
     }
   ]

The corresponding ISO 15118-202 ``extensionValue`` is encoded as COER from
the ASN.1 modules. Its encoded bytes depend on the values present in
``basicMetadata`` and ``telemetry``.

.. include:: definitions_Ocpp16.rst
