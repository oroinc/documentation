.. _orocloud-errors:

Error Processing and Log Monitoring
===================================

Troubleshooting performance issues is not always straightforward, as many things can affect application performance, but a good monitoring practice keeps bugs from heavily affecting your production environment.

OroCloud collects logs from every service of your application environment and sends them to **OCI Logging**, part of Oracle Cloud Infrastructure (OCI) Observability & Management. Oro provides you with access to these logs in the OCI Console, where you can search and filter them, identify slow requests, analyze the root cause of issues, and follow errors in your application. If your team prefers to work in its own tools, Oro can instead integrate your environment's logs with your SIEM or logging platform.

Log Access
----------

You can work with your environment's logs in two ways: directly in OCI Logging, or in your own SIEM or logging platform.

Logs in OCI Logging
^^^^^^^^^^^^^^^^^^^

The logs of each OroCloud environment are stored in OCI Logging, grouped in log groups. With access to them, you sign in to the OCI Console and open **Observability & Management > Logging** to:

* Search the logs of one or several environments on the **Logging Search** page.
* Filter log entries by log, host, severity, text and time range.
* Write custom queries in the advanced search mode, using the OCI Logging query language.
* Visualize query results over time, and save searches you run often.

Logs are indexed as they arrive, so new entries can be searched shortly after they are written. For a full description of the search features, see |Logging Search| in the OCI documentation.

Integration with Your SIEM or Logging Platform
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If your team analyzes logs in its own tools, Oro can integrate your environment's logs with your SIEM or logging platform. Logs are delivered from OCI as structured records over an encrypted connection, so you can search them, correlate them with other sources and set up alerts in the platform you already use.

Request Access
^^^^^^^^^^^^^^

To request access to logs in OCI, or integration with your SIEM or logging platform, create a request in the :ref:`Oro Customer Portal <cloud_support>` and include:

* The environments to include (for example, production and staging).
* For OCI access: the people who need access and their email addresses.
* For integration: the platform you use and its log intake endpoint. Share any credentials or tokens only through the secure channel Oro Support provides, not in the ticket text.
* A technical contact for setup and testing.

Oro Support sets up the access or integration and confirms when it is ready. To change or revoke access, or to stop an integration, create a new request.

Log Types
---------

Logs are grouped per host and type. OroCloud sends standard system logs for each service and application-specific logs to OCI Logging. To work with them efficiently, it helps to understand the :ref:`OroCloud deployment architecture <cloud_architecture>`.

The exact set of log types depends on the components of your environment and is defined during the implementation of logging access.

Work with Logs
--------------

On the **Logging Search** page in the OCI Console, select the log group of your environment and filter the logs by their source, severity, time and host. The same steps apply in your SIEM or logging platform if you use an integration.

Follow Application Errors
^^^^^^^^^^^^^^^^^^^^^^^^^

To follow errors in your application, filter corresponding logs by the ``ERROR`` and ``CRITICAL`` levels. Group the results by message to see which errors occur most often and when they started, and save the search so your team can rerun it.

.. include:: /include/include-links-cloud.rst
   :start-after: begin

