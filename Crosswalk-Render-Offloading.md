Welcome to the sites-content-api-poc wiki!

Sequence Diagram

```mermaid
sequenceDiagram
    participant consumer as Consumer Helix UE
    participant xwalk as XWalk Service
    participant sites as /sites Impl
    participant pages as /pages Impl
    participant aem as AEM Author Instance

    consumer ->> xwalk: GET /content/org/site/path
    activate xwalk
    xwalk ->> sites: GET /sites/search?org=org&site=site
    activate sites
    sites -->> xwalk: return siteId
    deactivate sites
    xwalk ->> pages: GET /pages/byUrl?path=/path&siteId=xyz
    activate pages
    pages ->> aem: GET /content/(org)/site/path.json
    activate aem
    aem -->> pages: return JCR Nodes(JSON)
    deactivate aem
    pages -->> xwalk: return page data (JSON)
    deactivate pages
    xwalk ->> pages: GET /pages/<pageId>/content
    activate pages
    pages ->> aem: GET /content/(org)/site/path.json
    activate aem
    aem -->> pages: return JCR Nodes(JSON)
    deactivate aem
    pages -->> xwalk: return page content (HTML)
    deactivate pages
    xwalk -->> consumer: return
    deactivate xwalk

```