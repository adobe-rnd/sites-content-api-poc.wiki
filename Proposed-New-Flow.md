```mermaid
sequenceDiagram
    participant consumer as Consumer Helix UE
    participant xwalk as XWalk Renderer (Cloudflare)
    box lightslategray: <br/>author-p{programId}-e{envId}.adobeaemcloud.com
      participant pages as /adobe/pages Service (Cloudflare)
      participant aem as AEM Author Instance<br/>(JVM)
    end
    consumer ->> xwalk: GET {fetchHtmlUrl}
    activate xwalk
      xwalk ->> pages: GET /pages/byUrl?url={fetchHtmlUrl}
      activate pages
        pages ->> pages: 1️⃣ determineAemSiteNameBySiteId(), unless cached
        activate pages
          pages ->> aem: /bin/querybuilder.json
          activate aem
            aem -->> pages: return /conf/{aemSiteName}/ in jcr:path (JSON)
          deactivate aem
          pages -->> pages: return aemSiteName
        deactivate pages
        pages ->> pages: 2️⃣ determinePageInfoByAemSiteNameAndPagePath()
        activate pages
          pages ->> aem: /bin/querybuilder.json
          activate aem
            aem -->> pages: return JCR Node Hits (JSON)
          deactivate aem
          pages -->> pages: return pageId, siteId, parentPageId ...
        deactivate pages
        pages -->> xwalk: return page data with pageId (JSON)
      deactivate pages
      xwalk ->> pages: GET /pages/{pageId}/content
      activate pages
        pages ->> aem: GET /_jcr_id/{pageId}.6.json
        activate aem
          aem -->> pages: return JCR Nodes (JSON)
        deactivate aem
        pages ->> pages: json2html()
        pages -->> xwalk: return page content (HTML)
      deactivate pages
      xwalk -->> consumer: return
    deactivate xwalk

```


