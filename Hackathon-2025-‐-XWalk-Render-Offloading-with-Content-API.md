The hackathon focused on implementing the new Content API Specification for an AEM Edge variant (known internally as “XWalk”). The primary goal was to accelerate development by moving certain functionalities out of AEM Sites and into lightweight Cloudflare-based services in front of the AEM Cloud instances. A related objective was to evaluate the developer experience of using the new Content API and identify opportunities to improve it.

### Innovations
- Microservices: Two prototype services were created—one to translate incoming requests to Content API calls, and another acting as the Content API Service itself.

- Standardized Content API: By adopting a single, standardized Content API, future features and products within Adobe such as automated content improvements (auto-fix agents in Sites Optimizer) and direct navigation to last-edited pages (in LaunchPad) become significantly easier to implement.

- Rapid Iteration: Thanks to the Cloudflare Workers approach, development and deployment cycles took minutes rather than hours, allowing frequent experimentation.

### Business Impact
- Faster Time-to-Market: Offloading rendering and content retrieval tasks to microservices cut down on reliance on core AEM infrastructure and reduced IT overhead.

- Enhanced Developer Productivity: Standardizing content operations under one API simplified the integration process across multiple platforms (AEM, Edge, SharePoint, etc.), lowering the learning curve and increasing reusability.

- Scalability: The decoupled architecture allows services to be updated, tested, and scaled independently without disrupting the main AEM environment. Experimentation with new Content API use cases become very agile.

### Key Takeaways
- Positive Developer Experience: Lightweight tooling and zero IT involvement were key enablers for rapid prototyping and innovation.

- Content API Design Feedback: The hackathon surfaced the need for parts of the Content API (/pages/byUrl in particular) to be on api.adobeaemcloud.com and not in a bucket. Reason being, the user of the API wants to work off a public page URL and should not need to be burdened how to locate the service endpoint first before he can actually start working with the page.

- Caching & Performance: Each Edge Delivery Services rendering request currently triggers three separate calls to AEM—one for site name resolution, one for page data, and one for page content. Introducing a caching strategy (to store site ID-to-name mappings) could reduce these calls to two. Additionally, combining /pages/{pageId} and /pages/{pageId}/content into a single query could theoretically reduce calls to just one.

### Next Steps
- Finalize Authentication: Replace the current 24-hour development token with a TECC-based service account to support production-level security.

- Production Deployment: Evaluate a Worker-based & Javascript developer friendly way to deploy on EthosFlex without bringing in heavy platforms such as OpenWhisk. 

- Extend API Coverage: Implement additional Content API endpoints, formalize the caching strategy for site name lookups. Identify discovery use cases in the Content API and propose to move those to api.adobeaemcloud.com .


### End-to-End Flow

```mermaid
sequenceDiagram
    participant consumer as Consumer Helix UE
    participant xwalk as XWalk Renderer (Cloudflare)
    box slategray <br/>author-p{programId}-e{envId}.adobeaemcloud.com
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


### Development Notes:
- In this repo the Content API Service Endpoint is implemented as a Cloudflare Worker and it is deployed as `sites-content-api.adobeaem.workers.dev`

- The XWalk Renderer is at https://github.com/adobe-rnd/xwalk-renderer-poc and is deployed to Cloudflare as `xwalk-renderer-poc.adobeaem.workers.dev`

- ⚠️ For this use case, only `/pages/byUrl?url=<url>` and `/pages/<pageId>/content` of the Content API are needed and implemented

- ⚠️ `sites-content-api.adobeaem.workers.dev` keeps a development token in its secret store in order to be able to access the AEM instance. This token is only 24h valid. This needs to be changed to a TECC based service account approach.


- ✅ Fetching the content of the page via `/_jcr_id/<UUID>.6.json` works, thus query builder is not needed

- 🛑 ✅ to render HTML for /pages/<uuid>/content in the context of Edge Delivery Services we need the JSON models from UE in order to determine the sequencing of the properties to render. This is tricky as we would need the "external" Edge Delivery Services URL of a page/project.
  
  this is solved: When a block is edited via UE, the modelFields property is written. It is needed to determine the sequence of processing the relevant props, e.g. `modelFields: [image,text]` means, image comes before text.

- ⚠️✅ Passthrough 400, 401 Errors on AEM to caller not implemented, e.g. when token Content API -> AEM has expired.

- ⚠️ determineAemSiteNameBySiteId() (see 1️⃣) returns the aemSiteName for a given siteId (which is the jcr:uuid of the site node). This will be resolved on each render request. A performance optimization could be:

  1. look in your cache if a mapping for a given siteId exists
  2. if it exists, serve it, otherwise do lookup via querybuilder & populate the cache
  3. if 2️⃣ fails with served cache entry:
     1. invalidate mapping entry
     2. do a lookup via querybuilder
     3. repopulate the cache with new siteId->aemSiteName entry
  4. try 2️⃣ again
  
- ❓ How can the edge based content API Impl be behind the API router?
  
  💡 The /pages endpoint will be bucketed: for production the endpoint will be:

   `author-p<programId>-e<envId>.adobeaemcloud.com/adobe/pages` 
   
   For the time being, it is published under an experimental endpoint:

   `author-p<programId>-e<envId>.adobeaemcloud.com/adobe/experimental/aspm-expires-20251231/pages`
   
   The API router is able to route all bucketed requests that have the path /adobe/pages to the same Cloudflare Worker. The Cloudflare Worker receives a request on the /adobe/pages path. The X-ADOBE-ROUTING header contains the program and environment information (eg. program=1234,environment=567) so that it can deduce which AEM authoring instance (also bucketed) to query.

- ❓ How does the function know about the AEM context aka. Author endpoint.
  
  💡 The XWalk Renderer will need to extract the program and env information from the XwalkPageId. This is specified in the fstab.yaml and determines the mountpoint. The new mountpoint will be of shape:
  ```
  https://xwalk-renderer.adobeaem.workers.dev/xwalkpages/130360:1272151:1534567d-9937-4e40-85ff-369a8ed45367/main
                                    programId------------^
                                    envId------------------------^
                                    siteId (AEM jcr:uuid)--------------------------^
                                    branch ------------------------------------------------------------------^
  ```


- ℹ️ Example `fetchHtmlUrl` requests:
  
  1️⃣ `https://xwalk-renderer-poc.adobeaem.workers.dev/xwalkpages/130360%3A1272151%3A1534567d-9937-4e40-85ff-369a8ed45367/main/index.html`

  this will be mapped internally to a new request:

  2️⃣ `https://author-p130360-e1272151.adobeaemcloud.com/adobe/experimental/aspm-expires-20251231/pages/byUrl?url=https%3A%2F%2Fxwalk-renderer-poc.adobeaem.workers.dev%2Fxwalkpages%2F130360%3A1272151%3A1534567d-9937-4e40-85ff-369a8ed45367%2Fmain%2Findex.html'`

  Response:
  ```json
  {
    "id":"22f28cd6-d6b1-40c2-abee-7461a7cbacc8",
    "siteId":"1534567d-9937-4e40-85ff-369a8ed45367",
    "title":"Index",
    "created": { "at":"Sun Apr 13 2025 20:25:56 GMT+0000", "by":"terinmez@adobe.com" },
    "modified": { "at":"Sun Apr 13 2025 20:54:44 GMT+0000","by":"terinmez@adobe.com"},
    "path":"index"
  }
  ```

  3️⃣ `https://author-p130360-e1272151.adobeaemcloud.com/adobe/experimental/aspm-expires-20251231/pages/22f28cd6-d6b1-40c2-abee-7461a7cbacc8/content`

  Response:
  ```html
  <!DOCTYPE html>
  <html>
    <head>
      <title>Index</title>
    </head>
    <body>
      <header></header>
      <main>
        <div>
          <div class="hero"></div>
        </div>
        <div>
          <h1>Lorem Ipsum</h1>

            <p>Neque porro quisquam est qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit...<br>There is no one who loves pain itself, who seeks after it and wants to have it, simply because it is pain... Tanju was here ...</p>

        </div>
        <div></div>
        <div>
          <h1>Boilerplate Highlights?</h1>

            <p>Find some of our favorite staff picks below:</p>

          <div class="cards"></div>
        </div>
      </main>
      <footer></footer>
    </body>
  </html>
  ```