# Deploy reference

## GitHub Pages (the default path)

1. Create a new public GitHub repo for the project.
2. Push `index.html`, `styles.css`, `app.js`, the data files, images/assets, `README.md`, `LICENSE`, and a `CNAME` file (just the bare domain, e.g. `starwars.example.com`, one line, no protocol) if the user has a custom domain.
3. Add a `.nojekyll` empty file at repo root — GitHub Pages runs Jekyll by default, which will otherwise mangle files/folders starting with underscores and can interfere with the static site being served as-is.
4. In repo Settings → Pages, set the source to the branch the site lives on (usually `main`, root).
5. If using a custom domain: add the CNAME file (step 2) AND configure the domain's DNS to point at GitHub Pages (an `A` record set to GitHub's IPs, or a `CNAME` record to `<username>.github.io` for a subdomain) — this is done on the domain registrar's side, outside GitHub, so ask the user to confirm they've done it if the custom domain doesn't resolve after Pages is enabled.

### A GitHub Actions Pages deployment can get stuck — here's the fix

Occasionally a "pages build and deployment" run gets stuck indefinitely in "Queued" status — the build artifact gets generated but the deploy step never starts. This happened more than once on the Marvel project and cost real time before the cause was understood: it's a GitHub Actions runner glitch, not a config problem, and re-running the same workflow run does *not* reliably fix it. The actual fix is to push any new commit (even a no-op change, like touching the CNAME file with identical content) — that triggers a brand-new workflow run, which normally completes in under a minute. If Pages hasn't updated a few minutes after a push and the Actions tab shows a run stuck in "Queued," don't debug the config — just push again.

### `raw.githubusercontent.com` and other GitHub CDN layers lag behind the true commit

After confirming a push succeeded, `raw.githubusercontent.com/<owner>/<repo>/<branch>/<path>` (fetched without an explicit commit SHA) and even the GitHub Pages CDN can serve a stale version for anywhere from several seconds to a couple of minutes. This is a separate, independent caching layer from "did the commit land" — don't mistake CDN lag for a failed push. The ground-truth check that's never stale: fetch the file via the GitHub API with the exact commit SHA (`get_file_contents` with `sha: "<commit-sha>"` rather than `ref: "main"`), or check `get_commit` to see the exact diff that landed. If that confirms the commit is correct, the site will catch up shortly — no action needed beyond waiting and re-checking.

## Verifying the deploy actually works

Don't declare the deploy done off a single `curl`/fetch that renders text content only — that misses whether `<script>` tags, CSS, and images actually load and whether the mobile UI behaves correctly. A real verification pass:

1. Fetch the live URL and confirm the HTML has the expected title/meta (catches obvious "old page still cached" cases).
2. If browser automation is available (e.g. via a Chrome extension tool), navigate to the live URL and check the network requests panel for 200s on all the core assets (data files, images, any analytics scripts) and 0 console errors.
3. **Check mobile specifically**, not just desktop viewport — resize the browser or use device emulation at minimum. This is where the Marvel project's real bugs lived (see `architecture.md`'s MSheet section) and where "looks fine on desktop" gave false confidence more than once.
4. If the user can check on an actual phone, that's strictly better evidence than any emulator — ask for it before calling mobile support "verified," especially for anything involving `position:fixed`, `overflow:auto`, or CSS transforms (iOS Safari's rendering quirks there don't reliably reproduce in emulation).

## Analytics (optional — ask the user, don't assume they want tracking)

Both of the following are simple async `<script>` snippets placed right before `</head>`, no build step, no server component — same pattern, different provider. Only add analytics if the user asks for it; some universe-map projects are just for fun and don't need visitor tracking.

**Microsoft Clarity** (heatmaps, session recordings — free tier):
```html
<script type="text/javascript">
(function(c,l,a,r,i,t,y){
c[a]=c[a]||function(){(c[a].q=c[a].q||[]).push(arguments)};
t=l.createElement(r);t.async=1;t.src="https://www.clarity.ms/tag/"+i;
y=l.getElementsByTagName(r)[0];y.parentNode.insertBefore(t,y);
})(window, document, "clarity", "script", "<PROJECT_ID>");
</script>
```
Requires creating a Clarity project first (clarity.microsoft.com) to get `<PROJECT_ID>`.

**Yandex.Metrika** (popular for Russian-speaking audiences — session recording/Вебвизор, click maps, form analytics):
```html
<script type="text/javascript">
(function(m,e,t,r,i,k,a){
m[i]=m[i]||function(){(m[i].a=m[i].a||[]).push(arguments)};
m[i].l=1*new Date();
for (var j = 0; j < document.scripts.length; j++) {if (document.scripts[j].src === r) { return; }}
k=e.createElement(t),a=e.getElementsByTagName(t)[0],k.async=1,k.src=r,a.parentNode.insertBefore(k,a)
})(window, document,'script','https://mc.yandex.ru/metrika/tag.js?id=<COUNTER_ID>', 'ym');
ym(<COUNTER_ID>, 'init', {ssr:true, webvisor:true, clickmap:true, ecommerce:"dataLayer", referrer: document.referrer, url: location.href, accurateTrackBounce:true, trackLinks:true});
</script>
<noscript><div><img src="https://mc.yandex.ru/watch/<COUNTER_ID>" style="position:absolute; left:-9999px;" alt="" /></div></noscript>
```
Requires creating a counter first (metrika.yandex.ru) to get `<COUNTER_ID>`.

Verify either is actually firing by checking network requests on the live site after deploy (Clarity: look for a 204 from `z.clarity.ms/collect`; Yandex: look for 200s from `mc.yandex.com/watch/<id>`) rather than trusting that inserting the snippet was sufficient — a typo'd ID or a snippet placed after a blocking script can silently fail to load.

## README

Ship a README with: a short pitch line, a live-demo link, a stats table (character/story/comic counts — computed, see architecture.md), a features list, an explanation of the data file structure for future contributors, and license/credit info (state clearly that this is a non-commercial fan project if it's built on someone else's IP, and credit the source wikis the data/images came from — same pattern the Marvel project's README uses). If the project is bilingual, ship a `README.<lang>.md` too, cross-linked from the top of each.
