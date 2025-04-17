# Considerations for the future implementation of the Content API

There different options for a production deployment of the Content API and we need to evaluate a Worker-based & Javascript approach over an AEM Java based approach. Both have pros and cons.

## AEM Java based impl

| Pro                                                                                                                                                                                                                                                                                                                                                            | Con                                          |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------|
| - API impl. follows other AEM API impls, high re-use of code from others - API impl close to data (JCR) - API routes which require multiple resource looks are fast - API Security (IMS Auth etc.) and Content Security (ACLs) are already solved and sort ob build in - Operational aspects (Monitoring, Logs in Splunk, API Router, etc.) are already solved | - slow iteration as we depend on AEM release |
|                                                                                                                                                                                                                                                                                                                                                                |                                              |
|                                                                                                                                                                                                                                                                                                                                                                |                                              |

## JS out of process based impl

| Pro | Con |
|-----|-----|
|     |     |
|     |     |
|     |     |

