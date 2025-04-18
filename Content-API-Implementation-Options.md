## Considerations for the future Implementation of the Content API

There are different options for a production deployment of the Content API and we need to evaluate a Worker-based with Javascript approach over an AEM Java based approach. Both have pros and cons.

<table style="width:100%; table-layout:fixed;">
  <colgroup>
    <col style="width:60%;">
    <col style="width:40%;">
  </colgroup>

  <thead>
    <tr>
      <th style="vertical-align:top; text-align:left;">
        JavaScript&nbsp;(Worker&nbsp;/&nbsp;out‑of‑process)
      </th>
      <th style="vertical-align:top; text-align:left;">
        AEM&nbsp;(Java‑based)
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td style="vertical-align:top;">
        <strong>Pros</strong><br>
        – Multiple orders‑of‑magnitude faster turnaround (PLG) for feature iterations
          (≤&nbsp;30 s&nbsp;vs&nbsp;≥ 10 min)<br>
        – Likely better horizontal scaling via serverless/edge versus JVM<br>
        – Can become a Content API Service to expose other content stores
          (SharePoint, G‑Drive, DA, …)
      </td>
      <td style="vertical-align:top;">
        <strong>Pros</strong><br>
        – API implementation follows other AEM APIs → high code reuse<br>
        – Implementation runs close to the data&nbsp;(JCR)<br>
        – Routes needing several resource look‑ups are fast<br>
        – Security (IMS Auth, ACLs) already built‑in<br>
        – Operational stack (monitoring, Splunk logs, API Router…) already in place<br>
        – Flexible deployment to Author <em>and</em> Publish buckets
      </td>
    </tr>
    <tr>
      <td style="vertical-align:top;">
        <strong>Cons</strong><br>
        – Routes touching many resources require multiple AEM JSON calls<br>
        – No direct code reuse from existing AEM API implementations<br>
        – (For Cloudflare, monitoring &amp; logging need to be set up;
          with EthosFlex they would be included)
      </td>
      <td style="vertical-align:top;">
        <strong>Cons</strong><br>
        – Slower iteration cadence – tied to the AEM release cycle<br>
        – Experimentation today is cumbersome – private releases must be built and
          installed on each selected customer instance, which then has to be removed from
          daily‑update service so the experimental bundle survives updates.<br>
        – In‑progress requests consume JVM resources
      </td>
    </tr>
  </tbody>
</table>
