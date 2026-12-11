# Keeping Notion Images Visible on Cached Pages

[Live site](https://angelineespiritu.ca)

## What happened

Some Notion-hosted images in my case studies went blank on the first visit. A reload could bring them back, while other images loaded normally. Readers often scan a case study, so the visuals need to communicate a lot at a glance. It’s imperative that the images load reliably so readers can evaluate the design work for themselves.

## How I directed the investigation

Before changing any code, I asked Cursor to investigate the live site without touching deployments or caches. I directed it to compare images that broke with images that still loaded, inspect the page HTML responses and image responses separately, and reproduce the visual failure by simulating failed requests to Notion-hosted uploads.

### The blank images shared one source

I asked Cursor to compare the images that went blank with the ones that still loaded. The affected images were uploads from Notion, which uses temporary download links that expire after one hour. The Notion gallery covers and images hosted on my site used addresses without that one-hour expiry. That gave me a specific question to investigate: **could Vercel still be serving the page after its image links expired?**

### The cached page outlived its image links

I asked Cursor to check which version of the article, The Unit of Work Has Changed, Vercel sent. The response showed that the saved page was generated 13 hours and 19 minutes before Cursor requested it. Vercel marked it `STALE` because it had passed the 60-second window after which a request can trigger a rebuild. Vercel can still send the saved page while it builds a fresh one. By then, the one-hour Notion image links embedded in the saved page had **expired.**

Specifically, the response headers showed `x-vercel-cache: STALE` and `age: 47975`, while the Next.js page configured `export const revalidate = 60`. That single response was enough to prove that cached HTML could outlive the one-hour Notion links embedded inside it.

### Simulating failed image requests reproduced the blanks

The stale HTML observation and the visual reproduction were separate checks. After revalidation, fresh browser runs loaded the images normally. To confirm the failure mode visually, Cursor used Playwright to return HTTP `403` for `prod-files-secure.s3.*` requests. That reproduced the exact symptoms: all 13 body images in the case study *Reporting for Learning Insights,* went blank, the hero cover on article, *The Unit of Work Has Changed,* fell back to its dark background, and on the homepage Articles section the two Notion-uploaded covers broke while the permanent Notion gallery cover and local assets still rendered.

![Reporting for Learning Insights body image broken after simulating HTTP 403](./assets/reporting-before-simulated403.png)

*Missing case study image: Returning HTTP 403 for the Notion-hosted body image in Reporting for Learning Insights left the "Shipped: Redesigned reporting experience" figure blank.*

|                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![Homepage Field Notes card for The Unit of Work Has Changed with missing thumbnail (simulated HTTP 403 failure)](./assets/field-notes-unit-of-work-before-simulated403.png) *Missing thumbnail: The homepage article thumbnail was blank.* | ![The Unit of Work Has Changed hero cover blank after simulating HTTP 403 for Notion file uploads](./assets/unit-of-work-hero-before-simulated403.png) *Missing article image: The cover image failed to load and fell back to the dark background.* |

**Before the fix: How a cached page could load with blank images**

```mermaid
flowchart LR
  Visitor["Visitor browser"] -->|"1. GET page"| Edge["Vercel CDN"]
  Edge -->|"2. Cached HTML (STALE, age > 1h)<br/>embeds 1h Notion S3 URLs"| Visitor
  Visitor -->|"3. GET Notion S3 URL<br/>(signature expired)"| S3["Notion S3"]
  S3 -->|"4. HTTP 403"| Visitor
```

*Vercel serves a cached page, then the browser requests an image using a Notion link that has already expired. **Any custom site that embeds temporary image links in cached HTML can hit this problem.** If a page opens but its images are blank, inspect the age of the page response and the lifetime of the image URLs separately. This behavior follows directly from how [Next.js Incremental Static Regeneration (ISR)](https://nextjs.org/docs/app/guides/incremental-static-regeneration) serves cached pages and how [Notion's File Object API](https://developers.notion.com/reference/file-object) issues temporary download URLs that expire after one hour.*

## The decision and tradeoff

I rarely replace images on published case studies and articles, so I chose to reuse cached copies and avoid checking Notion on every image request. I kept the 60-second page revalidation setting and gave Notion images versioned URLs on my portfolio (`/api/notion-media/v1/{cover|block}/{notionId}/{assetKey}`). The route handles both image blocks and uploaded page covers. I can still add or replace images directly in Notion.

I considered using the Notion block ID alone. That would solve link expiry, but replacing an image would leave its URL the same. Even a refreshed page could still show the previous image if it was cached at that address. I used a version key derived from the Notion file path so the refreshed page can request the replacement as soon as it picks up the edit.

An older page can still show the previous image while that version is cached. If the previous image isn’t cached and I replaced it in the same Notion block or cover, the old URL returns an uncached `302` redirect to the new URL. The browser follows it automatically and displays the replacement without a page reload.

**After the fix: How the site serves cached images or fetches them from Notion**

```mermaid
flowchart LR
  Browser -->|"GET /api/notion-media/v1/..."| CDN
  CDN -->|HIT| Browser
  CDN -->|MISS| Route["Route handler"]
  Route -->|retrieve block or page| NotionAPI
  Route -->|stale assetKey + still published| Redirect["302 to current assetKey"]
  Redirect -->|"no-store"| Browser
  Route -->|fresh signed URL| NotionS3
  Route -->|bytes + Cache-Control| CDN
  CDN --> Browser
```

*A **cached page** is a saved copy of the webpage. It contains the text, layout, and addresses the browser uses to request the images. Those addresses now point to my site on Vercel. Before the fix, the page contained Notion download links that expired after one hour. If Vercel has a cached copy of the image, it sends it. Otherwise, my site gets a fresh download link from Notion, fetches the image, and sends it to the browser.*

| Timing or action | What it applies to | Before the fix | After the fix |
|---|---|---|---|
| Page refresh | The page saved by Vercel | 60 seconds before a request can trigger a background refresh. The page contains temporary image links. | Same 60-second setting. The page contains portfolio-owned image URLs. |
| Notion download link | Temporary access to the uploaded file | Valid for 1 hour. The browser uses the link saved in the page. | Valid for 1 hour. The site gets a fresh link when it needs to download the image. |
| Browser image cache | An image saved on one visitor’s device | The browser requests the image from Notion. The portfolio doesn’t set its cache duration. | Up to 24 hours for the same portfolio image URL. |
| Vercel image cache | The downloaded copy shared across visitors | Vercel caches the page. The browser requests the image directly from Notion. | Up to 7 days for a downloaded image. On a miss, the site fetches it from Notion. |
| Fix a typo | Page text | The correction appears after a successful page refresh. | Same. The image URLs stay the same, so the browser can reuse saved images. |
| Replace an image | An existing Notion block or cover | The page has to refresh to pick up the replacement’s download link. | The refreshed page uses a new image URL. An older page can show the cached previous image or load the replacement if the old image isn’t cached. |
| Add an image block | Page content | The image appears after the page refreshes and includes the block. | Same. The refreshed page gives the new block a portfolio-owned image URL. |

## How I verified it

After approving the plan, I asked Cursor to implement the route and URL rewrites, test real Notion edits against an isolated test database on a local production build, and verify the first-visit experience on the live site after deployment.

In the isolated test database (keeping production content untouched), Cursor verified three lifecycle checks:

- **Same-block replacement:** **An older page could load the replacement image without a reload when there was no saved copy of the previous image.** Replacing an uploaded PNG in place caused the old URL to return `302` (`Cache-Control: private, no-store`) to the new versioned URL, serving the replacement bytes.
- **New image block:** **An image added in Notion appeared after the page refreshed, without a code change or redeploy.** Appending a new uploaded image block and waiting past the 60-second revalidation window produced regenerated HTML containing the new portfolio-owned URL and serving the uploaded bytes.
- **Unpublished upload:** **The site blocked a direct request for an image on an unpublished test page.** Requesting a real uploaded image from an unpublished test page on a cache miss returned `404` with `Cache-Control: private, no-store`.

On the live production deployment (`angelineespiritu.ca`), Cursor tested in fresh browser contexts with no prior cache or cookies:

- ***Reporting for Learning Insights*:** **A first-time visitor could see every image even when Vercel had to fetch all of them.** All 13 body images loaded on the first visit without a reload. All 13 returned HTTP `200` on Vercel CDN misses (`x-vercel-cache: MISS`), with zero direct Notion S3 links in the HTML.

![Reporting for Learning Insights body image loaded on the live site](./assets/reporting-after-live.png)

*After the fix (live site): This image from the case, Reporting for Learning Insights, loaded on the first visit without a reload, even though Vercel had to fetch it from Notion.*

- **Homepage Field Notes & *The Unit of Work Has Changed*:** **The homepage thumbnail can load on the first visit, and the article cover can reuse the copy Vercel just saved.** The homepage thumbnail can fetch the image on a CDN miss (`x-vercel-cache: MISS`), and the article cover can then use that same image URL to receive the cached copy (`x-vercel-cache: HIT`).

|                                                                                                                                                                                                                                                  |                                                                                                                                                                                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![Homepage Field Notes card for The Unit of Work Has Changed with thumbnail loaded on the live site](./assets/field-notes-unit-of-work-after-live.png) *After the fix (live site): The homepage article thumbnail displayed the article’s cover image.* | ![The Unit of Work Has Changed hero cover loaded on the live site in a fresh browser](./assets/unit-of-work-hero-after-live.png) *After the fix (live site): The article displayed the same cover image on the first visit without a reload.* |

- **Saved HTML older than one hour (separate preview check):** **A page more than an hour old could still display its cover using Vercel’s saved copy.** Before merging, saved HTML from article, *The Unit of Work Has Changed*, that was more than an hour old was tested separately in preview with the browser cache disabled while the preview CDN copy of the image was warm (`x-vercel-cache: HIT`); the cover rendered without reloading.

This fix addresses blank images caused by expired Notion links embedded in cached pages.
