..
   SPDX-License-Identifier: CC-BY-4.0
   Copyright CharIN e.V. and Contributors

.. _ocpp2x_exchange:

************************************
 EVSE and CSMS (OCPP 2.0.1 and 2.1)
************************************

An EVSE reports error codes to the CSMS over OCPP 2.0.1 and 2.1 with two
messages: a ``NotifyEventRequest`` that names the error code, and a
``DataTransferRequest`` that carries the details.

.. list-table:: Error code exchange over OCPP 2.0.1 and 2.1
   :widths: 25 75

   -  -  **vendorId**
      -  ``urn:uec:0.1``
   -  -  **Messages**
      -  ``NotifyEventRequest``, ``DataTransferRequest``
   -  -  **messageId**
      -  ``ErrorCodeExtension``
   -  -  **Details**
      -  ``ErrorCodeExtension``, in the ``data`` field of the
         ``DataTransferRequest``
   -  -  **ASN.1 module**
      -  :download:`UnifiedErrorCodeExchange.asn1`
   -  -  **Encoding**
      -  JSON Encoding Rules (JER, ITU-T X.697)

OCPP 2.x has no error code field. ``StatusNotificationRequest`` carries
no error information, and OCPP 2.1 deprecates it. An error is reported
instead in an ``EventDataType`` of a ``NotifyEventRequest``, against a
component and a variable of the device model.

NotifyEventRequest
==================

Each report is sent as one ``EventDataType`` in the ``eventData`` of a
``NotifyEventRequest``.

The ``EventDataType`` carries the ``eventId`` of the report in
``techInfo``. The report in the ``DataTransferRequest`` has the same
``eventId``, so that the two messages can be correlated: they describe
the same event. The ``eventId`` field of ``EventDataType`` is an integer
defined by OCPP and is not the ``eventId`` of the report. Only the
``NotifyEventRequest`` identifies the EVSE and the connector.

.. list-table:: EventDataType fields
   :header-rows: 1
   :widths: 22 24 54

   -  -  Data field
      -  Field type
      -  Description

   -  -  ``eventId``
      -  integer
      -  Required. As defined by OCPP.

   -  -  ``timestamp``
      -  dateTime
      -  Required. The ``timestamp`` of the report, in UTC, as an ISO 8601
         date and time.

   -  -  ``trigger``
      -  ``EventTriggerEnumType``
      -  Required. ``Delta``.

   -  -  ``actualValue``
      -  string[0..2500]
      -  Required. ``"false"`` for a report whose ``state`` is ``Ended``,
         otherwise ``"true"``.

   -  -  ``cleared``
      -  boolean
      -  ``true`` for a report whose ``state`` is ``Ended`` and for a
         report without ``state``. Absent otherwise.

   -  -  ``techCode``
      -  string[0..50]
      -  Required. The ``code`` of the report, as a string: the name of
         the error code in the ``ErrorCodeId`` type of the ASN.1
         module, for example ``ConnectorLockFailure``.

   -  -  ``techInfo``
      -  string[0..500]
      -  Required. The ``eventId`` of the report: 36 characters, in the
         string form of chapter 4 of RFC 9562.

   -  -  ``eventNotificationType``
      -  ``EventNotificationEnumType``
      -  Required. ``HardWiredNotification``.

   -  -  ``component``
      -  ``ComponentType``
      -  Required. ``EVSE`` with ``evse.id`` set to the EVSE the error was
         detected on, and ``evse.connectorId`` set to the connector if the
         error was detected on one connector. ``ChargingStation``, without
         ``evse``, if the error is for the charging station as a whole.

   -  -  ``variable``
      -  ``VariableType``
      -  Required. ``Problem``.

   -  -  ``severity``
      -  integer
      -  Not used. It exists in OCPP 2.1 only.

The other fields of ``EventDataType`` are used as defined by OCPP. Apart
from ``severity``, this section applies unchanged to OCPP 2.0.1 and 2.1.

An error whose report has a ``state`` is reported twice, once when it
starts and once when it ends, with the same ``eventId`` in ``techInfo``.
An error whose report has no ``state`` is reported once, and is already
cleared.

DataTransferRequest
===================

The ``DataTransferRequest`` has the same ``vendorId``, ``messageId`` and
``data`` as the ``DataTransfer.req`` of :ref:`ocpp16_exchange`. ``data``
is a string that holds the JER text of the reports, as in OCPP 1.6.

If the CSMS answers with a ``DataTransferResponse`` whose ``status`` is
not ``Accepted``, the EVSE shall not send that ``DataTransferRequest``
again.

Forwarding error codes from the EV
==================================

An EVSE shall forward the error codes it received from the EV to the CSMS
as described for OCPP 1.6 in :ref:`ocpp16_exchange`, with each report
sent in an ``EventDataType`` of a ``NotifyEventRequest`` instead of a
``StatusNotification.req``. The ``component`` is the EVSE and the
connector the EV is connected to.

Example
=======

A connector lock failure in the EV, detected on connector 1 of EVSE 1.
First the ``NotifyEventRequest``:

.. code-block:: json

   {
     "generatedAt": "2026-10-06T14:32:10Z",
     "seqNo": 0,
     "eventData": [
       {
         "eventId": 1,
         "timestamp": "2026-10-06T14:32:10Z",
         "trigger": "Delta",
         "actualValue": "true",
         "cleared": true,
         "techCode": "ConnectorLockFailure",
         "techInfo": "3f0c2b7e-5d1a-4c8e-9b64-7a2e1d90c5f3",
         "eventNotificationType": "HardWiredNotification",
         "component": {
           "name": "EVSE",
           "evse": { "id": 1, "connectorId": 1 }
         },
         "variable": { "name": "Problem" }
       }
     ]
   }

Then the ``DataTransferRequest``, the same as in OCPP 1.6:

.. code-block:: json

   {
     "vendorId": "urn:uec:0.1",
     "messageId": "ErrorCodeExtension",
     "data": "[{\"eventId\":\"3f0c2b7e-5d1a-4c8e-9b64-7a2e1d90c5f3\",\"timestamp\":\"20261006143210Z\",\"origin\":\"EV\",\"code\":\"ConnectorLockFailure\",\"telemetry\":{\"position\":\"Unlocked\",\"command\":\"Lock\"}}]"
   }
