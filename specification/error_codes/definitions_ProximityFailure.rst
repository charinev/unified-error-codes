..
   SPDX-License-Identifier: CC-BY-4.0
   Copyright CharIN e.V. and Contributors

.. _error_proximityfailure:

*****************
 ProximityFailure
*****************

Description
===========

A proximity failure occurs when the EV or EVSE cannot correctly detect or
interpret the presence or status of the charging connector through the
proximity detection circuit.

This error is applicable to both EV and EVSE implementations. It covers
failures to detect the proximity pilot, proximity voltage or resistance
values outside the applicable standard range, and unexpected changes in
connector state while the plug is connected. The reporting source shall be
identified by the basic error metadata.

For detachable cordsets, the variable resistance used to indicate the rated
charging capacity shall also be valid and shall not change unexpectedly while
the plug is connected.

Trigger Conditions
==================

- The measured proximity voltage or resistance does not match the expected
  value or is outside the range defined by the applicable charging standard.
- The detected connector state differs from the expected connector state.
- A valid connector state changes unexpectedly while the plug is connected.
- The proximity pilot is not detected when control pilot and/or connector
  communication indicates that a connection is present.
- For a detachable cordset, the measured cordset capacity resistance is
  missing, out of range, or changes unexpectedly.
- The error shall not be raised for a proximity-state mismatch caused by
  user operation of the S3 switch when the equipment detects that switch
  actuation.

The applicable voltage or resistance ranges shall be populated according to
the socket type and charging standard, for example SAE J3400 or the
applicable IEC/CCS requirements. Measurement timing and maximum
rate-of-change limits shall be provided by the equipment manufacturer unless
specified by the applicable standard.

.. note::

   Pressing an S3 switch can intentionally create a mismatch between expected
   and detected proximity states. This user-initiated shutdown can resemble an
   unintended proximity failure.

Related Telemetry
=================

The following telemetry signals are required for analyzing this error:

- :ref:`telemetry_proximity_voltage`
- :ref:`telemetry_proximity_resistance`
- :ref:`telemetry_proximity_socket_type`
- :ref:`telemetry_proximity_standard`
- :ref:`telemetry_proximity_state`
- :ref:`telemetry_proximity_control_pilot_state`
- :ref:`telemetry_proximity_outlet_id`
- :ref:`telemetry_proximity_fault_attribution`
- :ref:`telemetry_ev_health_status`
- :ref:`telemetry_proximity_reporting_path`
- The shared ``BasicMetadata`` defined for all error reports.
