# Portfolio build log

I’m Angeline Espiritu, I built this portfolio in Cursor using AI-assisted development. This log follows its continued evolution, showing how I orchestrate agents, make design and code decisions, and apply engineering principles to validate changes before release.

**Product Design Portfolio:** [angelineespiritu.ca](https://angelineespiritu.ca)

**Connect with me on LinkedIn!** [linkedin.com/in/angelineespiritu](https://www.linkedin.com/in/angelineespiritu)

## Examples

| Topic | Summary |
|-------|---------|
| [Keeping Notion Images Visible on Cached Pages](./examples/stable-notion-media/) | I traced blank case study images to one-hour Notion links that expired while the pages were still cached. I switched to stable image URLs and verified that all images loaded on the first visit without a reload. New and replaced images get their own URLs when the page refreshes, so visitors can see them as soon as the page picks up the Notion edit. |
| [Keeping a 3D graphics failure from crashing the homepage](./examples/discovery-webgl-fallback/) | An AI-assisted audit found that my homepage showed an error screen when the browser couldn’t use WebGL. I confirmed it myself, then worked with Cursor to trace it to the 3D rock and add a still-image fallback that switches to animation once the browser can draw it. |
| [Refining case-study typography with a live comparison tool](./examples/case-study-typography/) | I built a live comparison tool with Cursor to test two typography treatments on the same case-study page, then used it to clarify the roles of existing fonts and make the outcomes and project details easier to scan. |
| [Refining the case-study reading experience](./examples/case-study-reading-column/) | I used AI to trace visual imbalances to their underlying layout rules, then aligned text and visuals, improved desktop navigation, and simplified the implementation—guided by visual review and responsive checks. |
| [Staged refresh: theme consolidation](./examples/staged-refresh-theme-consolidation/) | Adapted case studies from dark to light using shared design tokens, with production isolation for staged updates (October 2026). |
| [Mobile compact-figure caption](./examples/mobile-compact-figure-caption/) | Fixed unreadable side-by-side captions and horizontal overflow on narrow viewports in a case study (October 2026). |

Each example includes the problem, design decisions, tradeoffs, code excerpts, screenshots, validation notes, and a link to the live page where applicable.
