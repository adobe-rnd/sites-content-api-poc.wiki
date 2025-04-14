Dev Notes:
- ✅ Fetching pages via `/_jcr_id/<UUID>.1.json` works, query builder is not needed

- 🛑 ✅ to render HTML for /pages/<uuid>/content in the context of Edge Delivery Services we need the JSON models from UE in order to determine the sequencing of the properties to render. This is tricky as we would need the "external" Edge Delivery Services URL of a page/project.
  
  this is solved: When a block is edited via UE, the modelFields property is written. It is needed to determine the sequence of processing the relevant props, e.g. `modelFields: [image,text]` means, image comes before text.

- 🛑 💡 For now, the URL published and coming from Helix is as follows (let's call it a fetchHtmlUrl):
  
  `https://author-p130360-e1272151.adobeaemcloud.com/bin/franklin.delivery/adobe-rnd/aem-boilerplate-xwalk/main/index.html`
  with ghOwner: adobe-rnd, ghRepo: aem-boilerplate-xwalk ghBranch: main, actual path to page node within site: /index

  In the current implementation, this leads to two request round trips with a GET against AEM QueryBuilder (see `determineAemSiteNameByOwnerAndRepo()` in the code) to get the siteName from /conf  1️⃣  and then fetch the Site and Page infos 2️⃣ (see `determinePageInfoByAemSiteNameAndPageName()` in the code)
  
  💡 To be continued: It would be better to encode the information in a different way in the first place, so that when Helix comes with the fetchHtmlUrl we can read out all the required information to build the pages/byUrl response from the path part 

- ⚠️✅ Passthrough 400, 401 Errors on AEM to caller not implemented

- ⚠️ For this use case, only `/pages?siteId=<siteId>&path=<path>` and `/pages/<pageId>/content` are needed and implemented

- ❓ How can the edge based content API impl be behind the API router?
  
  💡 The /pages endpoint will be bucketed: `author-p<programId>-e<envId>.adobeaemcloud.com/adobe/pages`. The API router is able to route all bucketed requests that have the path /adobe/pages to the same Cloudflare Worker.

- ❓ How does the function how about the AEM context aka. Author endpoint.
  
  💡 The XWalk Renderer will need to extract the program and env information from the XwalkPageId. This is specified in the fstab.yaml and determines the mountpoint. The new mountpoint will be of shape:
  ```
  https://xwalk-renderer.adobeaem.workers.dev/xwalkpage/130360:1272151:1534567d-9937-4e40-85ff-369a8ed45367/main
                                    programId------------^
                                    envId------------------------^
                                    siteId (AEM jcr:uuid)--------------------------^
                                    branch ------------------------------------------------------------------^
  ```


- ℹ️ Example `fetchHtmlUrl` request going into 1️⃣ and response coming out of 2️⃣:

  `http://localhost:8787/pages/byUrl?url=https%3A%2F%2Fauthor-p130360-e1272151.adobeaemcloud.com%2Fbin%2Ffranklin.delivery%2Fadobe-rnd%2Faem-boilerplate-xwalk%2Fmain%2Fdrafts%2Fdrudolph%2Fquote.html`

  Example Response:

  ```json
  {
    "id": "3acd7b64-1bf1-48cb-ad51-5f82f481cdac",
    "siteId": "8a88aa9a-da0f-40d4-9795-055172302541",
    "title": "Quote",
    "parentPageId": "d7eaf451-41a3-4693-ac1b-a8aba8b84f58",
    "description": "If my calculations are correct, when this baby hits 88 miles per hour you're gonna see some serious ...",
    "created": {
      "at": "Wed Jan 08 2025 08:13:23 GMT+0000",
      "by": "drudolph@adobe.com"
    },
    "modified": {
      "at": "Fri Apr 11 2025 11:12:11 GMT+0000",
      "by": "terinmez@adobe.com"
    },
    "published": {
      "at": "Fri Mar 28 2025 08:50:31 GMT+0000",
      "by": "drudolph@adobe.com"
    },
    "path": "/drafts/drudolph/quote"
  }
  ```

# Version 1
- `/pages/byUrl` does not make sense because one needs to know the bucket to actually call the endpoint before.

```mermaid
sequenceDiagram
    participant consumer as Consumer Helix UE
    participant xwalk as XWalk Renderer (Cloudflare)
    box slategray <br/>author-p{programId}-e{envId}.adobeaemcloud.com
      participant pages as /pages Impl (Cloudflare)
      participant aem as AEM Author Instance<br/>(JVM)
    end
    consumer ->> xwalk: GET {fetchHtmlUrl}
    activate xwalk
      xwalk ->> pages: GET /pages/byUrl?url={fetchHtmlUrl}
      activate pages
        pages ->> pages: 1️⃣ determineAemSiteNameByOwnerAndRepo()
        activate pages
          pages ->> aem: 1️⃣ /bin/querybuilder.json
          activate aem
            aem -->> pages: return /conf/{aemSiteName}/ in jcr:path (JSON)
          deactivate aem
          pages -->> pages: return aemSiteName
        deactivate pages
        pages ->> pages: 2️⃣ determinePageInfoByAemSiteNameAndPagePath()
        activate pages
          pages ->> aem: 2️⃣ /bin/querybuilder.json
          activate aem
            aem -->> pages: return JCR Node Hits (JSON)
          deactivate aem
          pages -->> pages: return pageId, siteId, parentPageId ...
        deactivate pages
        pages -->> xwalk: return page data with pageId (JSON)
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

# Version 2
- use `/pages?siteId={siteId}&path={path}` to filter down result set and return 1 item in the result set.

```mermaid
sequenceDiagram
    participant consumer as Consumer Helix UE
    participant xwalk as XWalk Renderer (Cloudflare)
    box slategray <br/>author-p{programId}-e{envId}.adobeaemcloud.com
      participant pages as /adobe/pages Impl (Cloudflare)
      participant aem as AEM Author Instance<br/>(JVM)
    end
    consumer ->> xwalk: GET /xwalkpage/{programId}:{envId}:{siteId}<br/>/{branch}/{path}
    activate xwalk
      xwalk ->> pages: GET /adobe/pages?siteId={siteId}&path={path}
      activate pages
        pages ->> pages: 2️⃣ determinePageInfoBySiteIdAndPagePath()
        activate pages
          pages ->> aem: 2️⃣ /bin/querybuilder.json
          activate aem
            aem -->> pages: return JCR Node Hits (JSON)
          deactivate aem
          pages -->> pages: return pageId, siteId, parentPageId ...
        deactivate pages
        pages -->> xwalk: return page data with pageId (JSON)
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