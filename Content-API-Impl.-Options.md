# Considerations for the future implementation of the Content API

There different options for a production deployment of the Content API and we need to evaluate a Worker-based & Javascript approach over an AEM Java based approach. Both have pros and cons.

## AEM Java based implementation

| Pro                                                                                                | Con                                          |
|----------------------------------------------------------------------------------------------------|----------------------------------------------|
| - API impl. follows other AEM API impls, high re-use of code from others                           | - slow iteration as we depend on AEM release |
| - API impl close to data (JCR)                                                                     | - in-progress consumes JVM resources                                             |
| - API routes which require multiple resource looks are fast                                        |                                              |
| - API Security (IMS Auth etc.) and Content Security (ACLs) are already solved and sort ob build in |                                              |
| - Operational aspects (Monitoring, Logs in Splunk, API Router, etc.) are already solved            |                                              |
| - Flexible deployment for AEM Author & AEM Publish buckets            |                                              |
## JS out of process based implementation

| Pro                                                                         | Con                                                                                           |
|-----------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| - Faster turn arround (PLG)                                                 | - API routes which require multiple resources need multiple AEM JSON calls                    |
| - Likely better scaling by useing serverless/edge stack vs. JVM             | - No code re-use / references from previous AEM API implementations                           |
| - Could be blueprint for other Content API impls for Sharepoint, GDrive, DA | - Operational aspects (Monitoring, Logs in Splunk, API Router, etc.) must be set up seperatly |


## Alternative presentation

<table>
  <thead>
    <tr>
      <th style="vertical-align: top; text-align: left;">
        JavaScript (Worker / out‑of‑process)
      </th>
      <th style="vertical-align: top; text-align: left;">
        AEM (Java‑based)
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="vertical-align: top;">
        <strong>Pros</strong><br>
        – Multiple Orders of magnitude Faster turnaround (PLG) for feature iterations<br>
        – Likely better horizontal scaling via serverless/edge versus JVM<br>
        - Can become a blueprint for future Content‑API variants (SharePoint, G‑Drive, DA, …) 
      </td>
      <td style="vertical-align: top;">
        <strong>Pros</strong><br>
        – API implementation follows other AEM APIs → high code‑reuse<br>
        – Implementation runs close to the data (JCR)<br>
        – Routes needing several resource look‑ups are fast<br>
        – Security (IMS Auth, ACLs) already built‑in<br>
        – Operational stack (monitoring, Splunk logs, API Router…) already in place<br>
        – Flexible deployment to Author <em>and</em> Publish buckets
      </td>
    </tr>
    <tr>
      <td style="vertical-align: top;">
        <strong>Cons</strong><br>
        – Routes touching many resources require multiple AEM JSON calls<br>
        – No direct code‑reuse from existing AEM API implementations<br>
        – (For Cloudflare monitoring, logging etc. needs to be setup, with EthosFlex it would be included)
      </td>
      <td style="vertical-align: top;">
        <strong>Cons</strong><br>
        – Slower iteration cadence—tied to AEM release cycle<br>
        – In‑progress requests consume JVM resources
      </td>
    </tr>
  </tbody>
</table>
