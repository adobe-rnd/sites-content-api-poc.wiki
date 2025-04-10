Sequence Diagram

Dev Notes:
- ✅ Fetching pages via `/_jcr_id/<UUID>.1.json` works, query builder not needed Fetch pages from AEM via QueryBuilder, addressing via `/_jcr_id/<UUID>.1.json`

- ⚠️ Pagination not implemented

- 🛑 ✅ to render HTML for /pages/<uuid>/content in the context of Edge Delivery Services we the the JSON models from UE > this is tricky as we would need the "external" Edge Delivery Services URL of a page/project
  
  this is solved: When a block is edited via UE, the modelFields property is written. It is needed to determine the sequence of processing the relevant props, e.g. `modelFields: [image,text]` means, image comes before text.

- Example for how Helix will call back with the following kind of URL (let's call it a fetchHtmlUrl):
  
  `https://author-p130360-e1272151.adobeaemcloud.com/bin/franklin.delivery/adobe-rnd/aem-boilerplate-xwalk/main/index.html`
  with ghOwner = adobe-rnd, ghRepo=aem-boilerplate-xwalk, ghBranch=main, actual path=index.html

- ⚠️ Passthrough 400, 401 Errors on AEM to caller not implemented



```mermaid
sequenceDiagram
    participant consumer as Consumer Helix UE
    participant xwalk as XWalk Service
    participant sites as /sites Impl
    participant pages as /pages Impl
    participant aem as AEM Author Instance

    consumer ->> xwalk: GET <fetchHtmlUrl>
    activate xwalk
    xwalk ->> pages: GET /pages/byUrl?url=<fetchHtmlUrl>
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