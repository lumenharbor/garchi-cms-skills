---
name: garchi-render-content
description: Write the application code that fetches and renders Garchi CMS content — the server-side Garchi client, page and section renderers, nested sections, data items (blogs/products), item metadata, assets, SEO metadata, draft/preview mode and endpoints that receive Garchi webhooks — in Next, Nuxt, Laravel, SvelteKit or any other stack, via the Node SDK, PHP SDK or REST API. Use when implementing or fixing the frontend/server integration for Garchi content. Code only — to create or edit the content itself use garchi-manage-content; to plan a whole project or pick a starter kit use garchi-build-site.
---

# Skill: garchi-render-content

## Scope
- ✅ Build or improve the code needed to **fetch and render** Garchi CMS content (pages, sections, data items).
- ✅ Integrate Garchi CMS into an existing codebase without breaking conventions.
- ❌ Do not manage CMS content (create pages/sections/assets/templates) here — that is `garchi-manage-content`, over MCP.
- ❌ Do not choose or bootstrap a starter kit here — that is `garchi-build-site`.

## Quick start: choose your path
1. **Fresh project → a starter kit is probably right.** Hand back to
   `garchi-build-site`, or read
   [starter-kits.md](../garchi-build-site/references/starter-kits.md). Kits ship
   the SDK, env config, a section renderer and example components.
2. **Existing project, Node or PHP backend → use the SDK** (`@garchicms/garchi-node-sdk` or `garchicms/garchi-sdk-php`).
3. **Existing project, any other backend → use the REST API** via the OpenAPI spec.
4. **Always render from the server** (SSR / server runtime). The API/SDK is **server-side only** and does not support client-side calls.

## Configuration contract
Confirm these exist before writing fetch code (starter kits create them for you):

| Env var | Purpose | Required |
| --- | --- | --- |
| `GARCHI_API_KEY` | Account API key used to authenticate all API/SDK calls. Account-level, not space-level: one key covers every space the account owns | Yes |
| `GARCHI_SPACE_UID` | Target space UID passed to most calls | Yes |
| `GARCHI_API_URL` | API base, `https://garchi.co.uk/api/v2` | Yes |
| `GARCHI_PREVIEW_TOKEN` | Enables draft/preview mode. Per space (Space → Settings → Developer → Preview token) | Only if preview is needed |
| `GARCHI_WEBHOOK_SECRET` | Checks that a webhook request came from Garchi. One for each webhook URL (Space → Settings → Developer → Webhooks → Webhook secret) | Only if the app receives webhooks |

In the Nuxt starter kit these names start with `NUXT_`, for example
`NUXT_GARCHI_API_KEY`, so Nuxt loads them from `.env` into `runtimeConfig`. Never put
real values in `nuxt.config.ts`, because it is committed to git. In an existing
project, match the env convention it already uses.

**Rule:** the API key is **server-side only**. Never expose it to the client, never
prefix it with `NEXT_PUBLIC_`/`VITE_`/`PUBLIC_`, never commit it, and never call
the Garchi API from the browser.

## Always (non-negotiable rules)
1. **Preserve Visual Editor attributes**
   - For every section component, forward unknown/extra props/attributes to the **root element** (outermost wrapper).
   - Framework-agnostic rule: "Unknown attributes must not be dropped; attach them to the root/host element."
   - Patterns:
     - React/Preact/Solid: spread `...other` on root
     - Vue: `v-bind="$attrs"` on root (if `inheritAttrs: false`, re-bind manually)
     - Svelte: spread `...$$restProps` on root
     - Angular: preserve/pass through host attributes; do not strip unknown attrs
     - Web Components: keep attrs on host or forward to outer wrapper
     - Laravel Blade: ensure attributes are passed to the root element of the section component `{{ $attributes->merge() }}`

2. **Content belongs in Garchi, not in components**
   - Copy, headings, image URLs and list contents come from section props or data-item fields. Do not hard-code them, and do not "temporarily" inline content that the CMS should own.
   - If a value has nowhere to live in the CMS yet, add the prop or template through `garchi-manage-content` rather than baking the value into code.
   - Components own layout, styling and behaviour. They should not encode which page they appear on.

3. **Do not modify reference snippets/docs**
   - Treat [code-snippets](./references/code-snippet.md) and provided examples as reference. Do not rewrite them unless asked.
   - The reference code is React/Next. Adapt the same logic to the target stack using its native primitives (component resolution, attribute forwarding, HTML sanitization).

4. **Keep codebase conventions**
   - Follow existing linting, formatting, naming, and folder conventions.
   - Reuse existing components (Markdown/HTML sanitizer, typography atoms) instead of adding new ones or new dependencies.
   - Avoid large refactors unless requested.

## Reference resources — load on demand
Read only what the current task needs. Do **not** fetch the full OpenAPI spec upfront.

| When you need to… | Load |
| --- | --- |
| Understand entities & hierarchy (space, page, section, data item, meta) | [garchi-cms-doc.md](./references/garchi-cms-doc.md) |
| Copy-adaptable rendering code (React reference) | [code-snippet.md](./references/code-snippet.md) |
| Node backend call signatures & types | [garchi-sdk-node.md](./references/garchi-sdk-node.md) |
| PHP backend call signatures & types | [garchi-sdk-php.md](./references/garchi-sdk-php.md) |
| Which starter kit ships what | [starter-kits.md](../garchi-build-site/references/starter-kits.md) |
| Exact request/response shapes, or an endpoint not in the SDK | [OpenAPI spec](https://garchi.co.uk/docs/v2.openapi) |

## Recommended implementation workflow
### A) Choose access method
- Prefer starter kits for fresh projects (see Quick start).
- Prefer SDKs where available (Node / PHP).
- If using the raw API, create a small server-side service layer (DRY/SOLID, typed, reusable). Raw API calls must be made from the server. Use the OpenAPI spec for reference.

### B) Build the rendering pipeline
1. Fetch page/data item from server-side (SSR/server runtime).
2. Render sections via a single section renderer (mapper) — `GarchiComponent`.
3. Each section maps to a reusable component (resolved from the section `description`, falling back to `name`).
4. Support nested sections (`subsections`) if present — the renderer is reused recursively.

### C) Quality + safety
- Sanitize HTML before rendering (XSS). Reuse the project's sanitizer/Markdown atom if present.
- Handle errors gracefully (notFound, fallback UI).
- Use stable keys (prefer section id/uid over array index).
- Add a consistent "missing component" fallback that fails gracefully and logs what's missing.
- Cache/revalidate page fetches appropriately; fetch lists (assets/templates) once and reuse.
- Prefer typed section props; validate critical CMS payload shape at boundaries where helpful.
- A section component that maps, parses or conditionally renders a prop (a colour to a class, a toggle, a list) reads its props through the live-props hook in `references/code-snippet.md` (section 4b), so edits in the Garchi live editor show before saving.
- Section prop values arrive as strings. When a prop template has a `show_as`, parse it in the component: `toggle` is `"true"`/`"false"` (compare with `=== "true"`), `multiple` is comma-separated (split on `,`), `list` is one item per line (split on new lines, trim, drop blanks), and `number` is numeric text. `colour` and `palette` values are CSS colours you can use as-is in a style.

### D) Preview mode
- The Garchi editor opens the site with `draft=true`, `preview_token`, `slug` and `lang` in the address. Check the token on the server, then fetch the page in `draft` mode.
- Pass `lang` to the page request, so the preview shows the content language chosen in the editor. If the site has its own language routes, map `lang` to them.
- Read these parameters only for previews. Published pages keep their normal caching and language handling.
- Code: "Preview mode" in `references/code-snippet.md`.

## Receiving webhooks
A space webhook makes Garchi `POST` to a public `https` URL when content changes, for
example to rebuild or revalidate the site. This section covers the receiving endpoint.
Full event list: https://garchi.co.uk/documentation/1.0/basics/space#webhooks

**The secret.** Ask the user to copy it from the dashboard (Space → Settings → Developer →
Webhooks, **Copy** next to the **Webhook secret** for this endpoint's URL) into
`GARCHI_WEBHOOK_SECRET` on the server. No API call or MCP tool returns it. Never ask them to
paste it into the chat, and never log it. Regenerating it takes effect immediately, so update
the variable at the same time.

The secret belongs to the URL. Webhooks of a space with the same URL, such as one for pages
and one for items, share a secret, so one endpoint checks one secret. Another URL has its own:
an app with several webhook endpoints needs a separate variable for each. Older webhooks may
still share one secret across the space.

**The request.**

```json
{
  "id": "0b8f6c0e-5a53-4c0e-9a55-1f6f0c9a7d11",
  "type": "page.published",
  "created_at": "2027-01-04T09:30:00+00:00",
  "space_uid": "YOUR_SPACE_UID",
  "data": { "id": "…", "title": "About", "path": "/about", "status": "published" }
}
```

Headers: `X-GARCHI-SIGNATURE` (`sha256=` + HMAC SHA-256 of the raw body, keyed with the
secret), `X-GARCHI-SECRET` (the secret itself) and `X-GARCHI-EVENT` (same as `type`).

```ts
import { createHmac, timingSafeEqual } from "node:crypto"

export function isFromGarchi(rawBody: string, signature: string | null, secret: string | undefined): boolean {
  if (!secret || !signature) return false

  const expected = Buffer.from("sha256=" + createHmac("sha256", secret).update(rawBody).digest("hex"))
  const received = Buffer.from(signature)

  return expected.length === received.length && timingSafeEqual(expected, received)
}

// Next.js route handler: app/api/garchi-webhook/route.ts
export async function POST(request: Request) {
  const rawBody = await request.text() // before any JSON parsing

  if (!isFromGarchi(rawBody, request.headers.get("x-garchi-signature"), process.env.GARCHI_WEBHOOK_SECRET)) {
    return new Response("Invalid signature", { status: 401 })
  }

  const event = JSON.parse(rawBody)
  // Start or queue the work for event.type here, then answer.
  return new Response(null, { status: 204 })
}
```

In PHP, compare with `hash_equals('sha256='.hash_hmac('sha256', $rawBody, $secret), $signature)`.

**Rules.**
- Verify against the **raw** body. Parsing and re-encoding the JSON changes it, and the check fails.
- Exempt the route from CSRF checks and login (in Laravel, for example); the signature is its authentication.
- Answer with a `2xx` within 10 seconds and do slow work afterwards. Any other answer is retried up to three times, after about 30 seconds, 5 minutes and 30 minutes. Redirects are not followed.
- The same event can arrive twice (same `id`) and events can arrive out of order. Make handling safe to repeat, and fetch the current content from the API instead of relying on `data`.
- Draft edits send events too. For a live site, act on `page.published`, `page.deleted`, `item.published`, `item.unpublished` and `item.deleted`, and ignore the rest with a `2xx`.
- The URL must be public, so `localhost` is refused. Test the handler with a request you sign yourself, or through an `https` tunnel.

## Definition of Done
- Pages/data items render correctly in the chosen stack.
- Visual Editor attributes are preserved on all section components.
- Preview/draft mode works (if required), and follows the content language when the space has more than one.

**If a page or item renders empty in `live`, check whether it is published before
debugging the code.** Garchi serves published content only: page content writes put the
page back into draft, and data items are created unpublished, so freshly authored content
is missing from `live` by design until it is published. Fetch the
same content in `draft` mode to confirm it exists.
- Errors are handled without infinite retries/loops.
- HTML content is sanitized where applicable.
- No content that belongs in Garchi is hard-coded in components.

## Loop prevention (stop conditions)
- Do not retry the same failing operation more than 2 times.
- After an update/fetch, verify state once; if still incorrect, stop and report what's missing.
