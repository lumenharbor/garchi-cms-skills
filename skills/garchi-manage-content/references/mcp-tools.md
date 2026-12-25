# Garchi MCP server reference

Server: `https://garchi.co.uk/mcp-oauth` (Streamable HTTP, OAuth 2.1 with PKCE
and dynamic client registration). A bearer-token variant is available at
`https://garchi.co.uk/mcp` for clients without OAuth support.

Argument names below match the tools' own schemas. Each tool still validates its
own input and returns a specific error naming the offending field — read that
error rather than guessing a different shape. Where no tool covers an operation,
the REST API may: <https://garchi.co.uk/docs/v2.openapi>.

`space_uid` is required by every space-scoped tool and comes from
`list-space-tool` (spaces the user owns) or `list-collaborated-spaces-tool`
(spaces the user collaborates on).

## Safety annotations

Every tool declares MCP annotations, which your client may surface as approval
prompts. Summarised:

| Tool | Read-only | Idempotent | Destructive | Reaches outside Garchi |
| --- | :-: | :-: | :-: | :-: |
| `get-garchi-cms-guide` | ✅ | ✅ | — | — |
| `list-space-tool` | ✅ | ✅ | — | — |
| `list-collaborated-spaces-tool` | ✅ | ✅ | — | — |
| `list-pages-tool` | ✅ | ✅ | — | — |
| `list-assets-tool` | ✅ | ✅ | — | — |
| `get-page-tool` | ✅ | ✅ | — | — |
| `list-section-template-tool` | ✅ | ✅ | — | — |
| `list-categories-tool` | ✅ | ✅ | — | — |
| `get-data-item-tool` | ✅ | ✅ | — | — |
| `list-data-items-tool` | ✅ | ✅ | — | — |
| `list-item-meta-tool` | ✅ | ✅ | — | — |
| `list-item-types-tool` | ✅ | ✅ | — | — |
| `review-publish-tool` | ✅ | ✅ | — | — |
| `list-language-tool` | ✅ | ✅ | — | — |
| `list-social-channels-tool` | ✅ | ✅ | — | — |
| `get-social-post-tool` | ✅ | ✅ | — | — |
| `list-social-posts-tool` | ✅ | ✅ | — | — |
| `get-content-checks-tool` | ✅ | ✅ | — | — |
| `list-content-calendar-tool` | ✅ | ✅ | — | — |
| `get-brand-voice-tool` | ✅ | ✅ | — | — |
| `create-page-tool` | — | — | — | — |
| **`update-page-tool`** | — | — | ✅ | — |
| `upload-asset-tool` | — | — | — | — |
| **`generate-image-tool`** | — | — | ✅ | ✅ |
| **`create-section-template-tool`** | — | — | ✅ | — |
| **`update-prop-template-tool`** | — | ✅ | ✅ | — |
| **`upsert-section-content-tool`** | — | ✅ | ✅ | — |
| **`create-section-tool`** | — | — | ✅ | — |
| **`create-nested-section-tool`** | — | — | ✅ | — |
| **`delete-section-tool`** | — | ✅ | ✅ | — |
| **`change-section-rank-tool`** | — | ✅ | ✅ | — |
| **`change-nested-section-rank-tool`** | — | ✅ | ✅ | — |
| `create-category-tool` | — | — | — | — |
| **`update-category-tool`** | — | ✅ | ✅ | — |
| **`create-data-item-tool`** | — | — | — | ✅ |
| **`update-data-item-tool`** | — | — | ✅ | ✅ |
| **`set-data-item-images-tool`** | — | ✅ | ✅ | — |
| **`create-meta-for-item-tool`** | — | — | ✅ | — |
| **`update-item-meta-tool`** | — | ✅ | ✅ | — |
| **`delete-item-meta-tool`** | — | ✅ | ✅ | — |
| `create-item-type-tool` | — | — | — | — |
| **`publish-content-tool`** | — | — | ✅ | ✅ |
| `add-language-to-space-tool` | — | — | — | — |
| **`add-webhook-tool`** | — | ✅ | — | ✅ |
| `create-social-post-tool` | — | — | — | — |
| **`update-social-post-tool`** | — | ✅ | ✅ | — |
| **`request-social-post-approval-tool`** | — | ✅ | ✅ | — |
| **`run-content-check-tool`** | — | — | — | ✅ |
| `update-content-check-tool` | — | ✅ | — | — |
| `edit-image-tool` | — | — | — | — |
| **`update-brand-voice-tool`** | — | ✅ | ✅ | — |

The read-only tools are safe to call freely to orient yourself.

**Destructive** covers any tool that can delete, replace or unpublish something,
or put a published page into draft. Most of these are ordinary draft edits. The
skill lists the changes that need an explicit yes first.

**Reaches outside Garchi** covers tools whose effect leaves Garchi:
- `publish-content-tool` puts content on the live site.
- `create-data-item-tool` and `update-data-item-tool` can schedule an item to
  publish.
- `add-webhook-tool` makes Garchi send events to a URL.
- `run-content-check-tool` sends content to Anthropic.
- `generate-image-tool` sends the prompt to OpenAI.

`edit-image-tool`, `list-content-calendar-tool` and the two brand voice tools
appear only on Garchi Pro, and the content check tools on Basic and above.

## Orientation

**`get-garchi-cms-guide`** — no arguments. Returns the current content model,
field rules and tool ordering from the server. Call it first in any session that
will write content.

**`list-space-tool`** — no arguments. Returns every space the authenticated user
owns: `space_uid`, `name`, `agent_description`, `pages_count`, `items_count`,
`categories_count`, `section_templates_count`, `assets_count`, and
`front_end_url` when set. Start here. No tool creates a space — the user makes
one in the dashboard.

**`list-collaborated-spaces-tool`** — no arguments. Returns the spaces another
account owns that the user was invited to: `space_uid`, `name`,
`agent_description`, `front_end_url`, `available`, `unavailable_reason`, and
`access` — `write`, `read` or `none` for `items`, `pages`, `assets`, `social`
and `space_settings` (brand voice and languages). In such a space every tool
works only within that access and refuses the rest; when `available` is false,
pass on `unavailable_reason` instead of retrying. The space owner's plan limits
and AI image allowance apply there.

## Pages

**`list-pages-tool`** (`space_uid`) — every page in the space, with the
`page_id` that the section tools require, plus each page's `is_published`
state — false means it has unpublished changes waiting for the owner.

**`get-page-tool`** (`space_uid`, `slug`, `mode`, `lang?`) — one page with its
full section tree, section ids and current prop values. `slug` is the URL path
(`/`, `/about`), **not** an id. `mode` is required and is `draft` or `live`.
Unpublished changes only appear under `draft`; `live` returns the last published
version, or errors when the page has never been published. `lang` selects a
language variant.

**`create-page-tool`** (`space_uid`, `title`, `description`, `path`, `json_ld?`,
`agent_description?`) — creates the shell only, with no content. `title` and
`path` are unique within the space. `description` is the meta description;
`json_ld` is emitted as structured data. Counts against the plan's page limit.

**`update-page-tool`** (`id`, `space_uid`, plus any of `title`, `description`,
`path`, `json_ld`, `agent_description`) — page-level fields, including SEO. Only
the fields you send are written; sending one as `null` clears it, and `title`,
`description` and `path` cannot be emptied because the page requires them.
Changing `path` changes the page's URL, so check what links to it first.

## Sections

**`create-section-tool`** (`space_uid`, `page_id`, `section_template_id`) — adds
a top-level section instantiating a template. Returns the new section's `id`,
`order`, `page_id` and template details. Adds no content.

**`create-nested-section-tool`** — same, plus `parent_id`. Use this, not
`create-section-tool`, when placing a section inside another. Sections nest up
to 5 levels deep.

**`upsert-section-content-tool`** (`space_uid`, `page_id`, `section_id`,
`props[]`, `language_id?`) — sets prop values. Merges by prop template id:
props sent are written, props omitted are untouched. Each `props` entry takes
`id` (the prop template id) plus `value` or `asset_id` per the type contract in
the skill. Send every prop for a section in one call. An `asset_id` must belong
to the same space; one from another space is rejected.

Removing an image is an explicit `asset_id: null` on that prop, and blanking a
text prop is an explicit `value: ""` — omitting a prop leaves it in place,
because omitted props are untouched. A `select` prop can be blanked the same way,
and only a non-empty value is checked against `allowed_values`.

**This puts the page back into draft.** `mode=live` keeps serving the last
published version, so the live site stays intact — and the change is invisible
to visitors until the draft is published. Say so when you finish.

**`change-section-rank-tool`** (`space_uid`, `page_id`, `section_id`,
`new_index`) — moves a top-level section to a new zero-based position.

**`change-nested-section-rank-tool`** — same, plus `parent_id`, for children.

**`delete-section-tool`** (`space_uid`, `section_id`, `page_id`) —
**destructive.** Removes the section, every nested section beneath it, and all
their prop values. The page goes into draft, and a published version keeps
serving the section until the draft is published. Section ids come from `get-page-tool` with `mode=draft`. No MCP tool undoes this.

## Section templates and props

**`list-section-template-tool`** (`space_uid`) — every template with its props:
prop ids, keys, types, `allowed_values` and `show_as`. Read this before creating
or filling any section.

**`create-section-template-tool`** (`space_uid`, `name`, `description?`,
`agent_description?`, `props[]`) — a reusable blueprint. `name` should match the
component name in the codebase (`Hero`, `TeamCard`). `description` doubles as
the component import path used by the section renderer (`components/garchi/Hero`).
Each prop takes `key` (lowercase snake_case), `type`, `allowed_values`
(comma-separated, required when `type` is `select`), and an optional `show_as`.

Prop types: `text`, `longtext`, `richtext`, `media`, `select`, `icon_lucid`,
`icon_hero`, `date`.

`show_as` gives editors a better control without a new type, and the value
the site receives stays a plain string. A `text` prop can be `colour`, `link`,
`number`, `toggle` or `phone`; a `select` prop can be `palette` (every allowed
value must be a CSS colour), `multiple` or `buttons`; a `longtext` prop can be
`list`. Other types take none. A combination that doesn't fit is rejected.
Allowed values may contain commas inside brackets, so `rgb(206, 46, 34)` stays
one option. The value each one accepts is in the skill's prop table.

**`update-prop-template-tool`** (`space_uid`, `section_template_id`,
`prop_template_id`, plus any of `key`, `type`, `allowed_values`, `show_as`) —
**destructive.** A prop template belongs to a template that may be reused across
many pages, so changing `key` or `type` changes every section built from it and
can leave existing values invalid for the new type. Published pages using it keep
serving their last published content and become drafts. Setting `type` to `select`
requires `allowed_values` in the same call. Send `show_as: ""` to go back to the
plain control; changing `type` to one without that presentation clears it.
Renaming a key also breaks the matching component prop until the code is updated.

## Data items

**`list-data-items-tool`** (`space_uid`) — items in the space, each with its
`parent_id` (the item it is inside, or null), so one call shows how items nest.

**`get-data-item-tool`** (`space_uid`, `item_id`, `mode?`) — one item. `item_id` is
numeric. Returns the item with its draft by default, or as published with `mode`
`live`.

**`create-data-item-tool`** (`space_uid`, `name`, `slug`, `categories[]`,
`detail_description`, plus optional `one_liner`, `agent_description`,
`parent_id`, `item_type_id`, `sku`, `stock`, `price`, `scheduled_for_datetime`)
— `slug` is unique in the space. `parent_id` puts the new item inside another
item of the same space (see "Items inside items" below). `item_type_id` links the item to an item type from
`list-item-types-tool` in the same space (see "Item types" below).
`detail_description` is the HTML body; `one_liner` is a one line summary, max
1000 characters. `categories` needs at least one valid id.
`sku`/`stock`/`price` apply only to sellable items: `price` accepts decimals
(`19.99`) and `sku` is unique **within the space**, so the same sku may exist in
another space. There is no image argument: an item's images are set afterwards
with `set-data-item-images-tool` (space assets, by asset id) or
`generate-image-tool` (`image_for: data_item` plus the new item's id). Images inside `detail_description` are `<img>` tags
pointing at an asset's `path`, never base64 `data:` images. Counts against the
plan's item limit.

**The item is created as a draft** (`published: false`) and the content API
serves published items only, so it is not on the user's site yet. Pass
`scheduled_for_datetime` (`Y-m-d H:i`, in the future) to have Garchi publish it
automatically at that time, whether or not the space allows AI agents to publish;
otherwise it stays a draft until it is published.
The result carries `published` and `scheduled_for` so you can confirm the state
and say so.

**`update-data-item-tool`** (`item_id`, `space_uid`, plus any creatable field) —
same fields, all optional. Only the fields you send are written, and they are
written as given: `stock: 0`, `price: 0` and an empty `one_liner` all land rather
than being ignored. `item_type_id: null` removes the item's type and keeps all its
metadata; leaving `item_type_id` out keeps the type. Likewise `parent_id: null`
takes the item out on its own, and leaving `parent_id` out keeps its place. When a live item has drafts, the change goes into its
draft (`has_draft: true`) and the published version stays live. Otherwise the
update sets the item to `published: false`, which takes a live item off the site
until it is published again. Moving an item into or out of a parent applies
straight away. `categories` replaces the full list.

**`list-categories-tool`** (`space_uid`) — categories in the space.

**`create-category-tool`** (`space_uid`, `category`) — creates a category and
returns it with its `id`. Calling it twice makes two. Counts against the plan's
category limit.

**`update-category-tool`** (`space_uid`, `category_id`, `category`) — renames a
category. Its id, position and items stay as they are, and the items stay
published. Marked destructive because the old name is replaced.

There is no category delete over MCP.

**`list-item-meta-tool`** (`space_uid`) — the metadata keys and types already in
use across the space. Read this before adding metadata so similar items stay
consistent and the frontend can rely on the shape.

**`create-meta-for-item-tool`** (`item_id`, `key`, `type`, `value`) — one extra
field on an item. `key` is at most 50 characters. `value` is always stored as a
string; `type` says how to read it:

| Type | Value format |
| --- | --- |
| `string`, `url`, `email`, `color`, `icon_lucid`, `icon_hero` | plain string |
| `numeric` | numeric string, e.g. `"42"`, `"19.99"` |
| `date` | date string, e.g. `"2026-07-08"` |
| `array` | JSON-stringified array, e.g. `"[\"a\",\"b\"]"` |
| `object` | JSON-stringified object, e.g. `"{\"author\":\"Ada\"}"` |

**`update-item-meta-tool`** (`space_uid`, `item_id`, `meta_id`, plus any of `key`,
`type`, `value`) — changes one metadata entry. Entry ids are in the item's `meta`
array from `get-data-item-tool`; entries added in a draft have negative ids.

**`delete-item-meta-tool`** (`space_uid`, `item_id`, `meta_id`) —
**destructive.** Deletes one metadata entry and returns its key, type and value,
so it can be created again.

Creating, changing or deleting metadata on a live item goes into its draft where
the space has item drafts (`in_draft: true`). Otherwise it sets the item to
`published: false`.

## Publishing

**`review-publish-tool`** (`space_uid`, `content_type`, `content_id`) — changes
nothing. `content_type` is `page` or `data_item`; `content_id` is the id, or for a
page its path. Returns what publishing would change, a `review_url`,
`can_publish`, `blocked_reason` and, when publishing is allowed, a one-time
`review_token`.

**`publish-content-tool`** (`space_uid`, `content_type`, `content_id`,
`review_token`) — **destructive.** Puts the reviewed page or item on the live
site and cancels any schedule on an item that was not live. Call it only after the
user has seen the review and asked to publish. The token belongs to the caller,
expires after 30 minutes, works once, and is refused if the content changed after
the review. Needs "Allow AI agents to publish" on in Space settings and, for a
collaborator, publish access for AI agents.

## Items inside items

A data item can sit inside another data item of the same space: a variant
inside its product, a lesson inside a module inside a course. Items nest at
most **three levels**, and the items inside a parent keep an order.

- `parent_id` on `create-data-item-tool` / `update-data-item-tool` sets it; the
  item goes after the items already inside that parent. On update, `null` takes
  it out on its own.
- Every item result carries `parent_id`, `children_ids` (in order, drafts
  included) and `children_count`.
- Refused, with nothing saved: a parent in another space, the item itself or
  anything inside it (a loop), or a move that would nest deeper than three
  levels.
- Reordering the items inside a parent, and deleting a parent, are done in the
  dashboard. Deleting a parent keeps the items inside it, at the top level.

## Item types

An item type is the blueprint for one kind of data item — Product, Event, Team
member, Changelog entry — with a fixed set of fields. It keeps similar items
consistent for the user's frontend, and gives editors a proper form in the
dashboard. A typed item's values are **ordinary metadata entries**, one per
field, so the content API serves them like any other metadata.

**`list-item-types-tool`** (`space_uid`) — the space's types and the ready-made
`templates`. Each type has `id`, `name`, `slug`, `items_count` and `fields`.
Each field gives you everything needed to fill it:

| Field property | Use it as |
| --- | --- |
| `key` | the metadata `key` |
| `meta_type` | the metadata `type` |
| `value_format` | how to write the metadata `value` string |
| `required` | fill it on every item of the type |
| `choices` | for a choice field, the only allowed values |
| `group_fields` | for a group field, the keys of its JSON object |

**`create-item-type-tool`** (`space_uid`, then either `template`, or `name` +
`fields[]`; optional `description`, `icon`) — creates a type. Templates:
`product`, `blog_post`, `event`, `changelog`, `team_member`, `faq`; `name`
renames a template. Each field is `label` + `kind` (`text`, `long_text`,
`number`, `yes_no`, `date`, `link`, `email`, `color`, `icon`, `choice`, `tags`,
`group`), optional `key` (made from the label when omitted), `required`,
`help_text`, `choices` (choice only) and `group_fields` (group only; each
`label` + `kind` of `text`, `number`, `yes_no`, `date` or `link`). A name the
space already uses is refused with the existing type's id — use that type. The
result has the same shape as one listed type. Creating a type changes no item.

There is no update or delete for types over MCP; the user changes fields or
deletes a type in the dashboard (Data Items → Item types). Deleting a type keeps
every item and its values.

## Assets

**`list-assets-tool`** (`space_uid`) — the complete asset list in one response,
so pick an id from it directly and never loop. Clients that support MCP UI also
show the user a gallery of the same assets; if the user picks some, their ids
arrive as a follow-up message.

The list is the space's media library: page section media, data item images,
and images the user pasted into rich-text editors. Assets belong to the space
that owns them: `upsert-section-content-tool` and `set-data-item-images-tool`
reject an asset id from a different space. To show an image inside rich text, use the asset's
`path` as the `<img>` `src`. An asset still in use cannot be deleted from the
dashboard until it is removed from where it is used.

**`set-data-item-images-tool`** (`space_uid`, `item_id`,
`main_image_asset_id?`, `other_image_asset_ids?`) — sets a data item's images
from the space's assets, as the dashboard does: the item links to each asset,
nothing is copied and storage is counted once. Only `uploaded-image` assets of
the item's own space, each once per item. `main_image_asset_id` is an id, or
`null` to remove the main image; `other_image_asset_ids` is the full ordered
list of other images (up to 10) and replaces the current ones, `[]` removes
them. Omit an argument to leave it unchanged; call with only `space_uid` and
`item_id` to read the images. The reply lists `main` and `others`, each with
`asset_id` and `url`, plus `has_draft`. A live item with drafts gets the change
in its draft; any other item becomes a draft (`published: false`). An image the
item stops using is deleted from the media library when nothing else uses it:
no page, other item, social post, rich text or unpublished changes.

**`upload-asset-tool`** (`space_uid`, `file_name`, `file_type`,
`file_raw_content?`, `agent_description?`) — `file_type` must be an allowed MIME
type (images, PDF, Office documents, plain text and CSV) and the `file_name`
extension has to match it. For images, PDFs and documents, send only `space_uid`,
`file_name` and `file_type`: the tool opens an upload window for the user to pick
the file and returns a short-lived signed upload URL for hosts that cannot render
that window. That is the only route for those types — you cannot read the user's
files, so never try to send the bytes. `file_raw_content` is for `text/plain` and
`text/csv` only, where you pass the plain text body. The reply's `mode` says which
happened: `direct` (stored already) or `browser_upload` (the user finishes it, so
wait for confirmation before using the asset). Rate-limited per user.

**`edit-image-tool`** (`space_uid`, `asset_id`, plus any of `name`, `crop`,
`preset`, `brightness`, `contrast`, `filter`) — Garchi Pro. Saves an edited copy
as a new asset, counted against storage. The original is not changed.

**`generate-image-tool`** (`prompt`, `space_uid`, `image_for`, `orientation`,
`data_item_id?`) — sends the prompt to an image model run by OpenAI and **spends the account's monthly
AI image allowance, shared across all spaces**. Ask the user first.
`image_for: page` saves a reusable space asset and returns an `asset_id` for a
section's media prop. `image_for: data_item` requires `data_item_id` and
generates that item's main image, replacing the current one. `orientation` is `landscape`, `portrait` or `square` —
match it to the slot. Prompt maximum 200 words; describe subject, style, colour
and composition, leave a clear area for any text overlay, and do not ask for
text inside the image.

## Languages

**`list-language-tool`** (`space_uid`) — languages configured on the space.
Every space starts with `en-US`.

**`add-language-to-space-tool`** (`space_uid`, `language_id`) — adds a language
by i18n code (`fr-FR`, `es-ES`). Prop values are then writable per language via
`upsert-section-content-tool`'s `language_id`.

## Webhooks

**`add-webhook-tool`** (`space_uid`, `entity`, `url`) — makes Garchi send a `POST`
request to `url` each time that kind of content changes, drafts included, with
details such as ids, titles and status. `entity` is `pages`, `items`, `assets`,
`space` or `social`. `url` must be public and `https`. It takes effect
immediately. Up to 20 webhooks per space; adding the same entity and URL again is
refused. Only the space owner, or a collaborator with full MCP access, can add
one. The secret is never returned: the user copies it from the dashboard, where
webhooks are also viewed and removed.

## Content checks

Basic plan and above. A Claude model run by Anthropic does the comparison.

**`run-content-check-tool`** (`space_uid`, then `url` or `asset_id`) — compares a
public web page or an asset with the text of the space's pages and data items, and
sends both to Anthropic. Uses one monthly run and changes no content. Returns a
`check_id` that starts as `pending`.

**`get-content-checks-tool`** (`space_uid`, `check_id?`, `asset_id?`) — one check
with its differences, or the latest check of each source and the monthly
allowance. Uses no run.

**`update-content-check-tool`** (`space_uid`, `check_id`, plus any of `ignore`,
`restore`, `save_page`) — records the user's decisions. `save_page: true` saves the
checked web page's text to the media library. Applies immediately and changes no
page or item.

## Brand voice and calendar

Garchi Pro.

**`get-brand-voice-tool`** (`space_uid`) — the space's writing style guide and the
answers it was drafted from.

**`update-brand-voice-tool`** (`space_uid`, `guide?`, `answers?`) —
**destructive.** Each one you send replaces the current one in full, immediately.
An empty `guide` clears it.

**`list-content-calendar-tool`** (`space_uid`, `from`, `to`, `timezone?`,
`sources?`, `kinds?`) — scheduled, planned, published, failed and updated content
over up to 93 days.

## Social publishing

Drafting and approval requests only. No social tool approves, schedules, publishes,
retries, or edits or deletes a post that is live on a network — a person does
all of that in the dashboard. Full rules and examples:
[social-publishing.md](./social-publishing.md).

**`list-social-channels-tool`** (`space_uid`) — connected channels with
`channel_id`, `provider`, `account_name`, `status` and `usable`. Connecting a
channel is done in the dashboard.

**`create-social-post-tool`** (`space_uid`, `body`, `channel_ids[]?`, `media[]?`,
`source_type?`, `source_id?`) — creates a draft. `media` entries are
`{source: space_asset|data_item_image, id, alt_text?}` referencing existing
Garchi media; nothing is uploaded and URLs are not accepted. A post holds text
only, images, or one video.

**`update-social-post-tool`** (`space_uid`, `post_id`, plus any of `body`,
`channel_ids[]`, `media[]`) — `channel_ids` and `media` each replace the whole
list. Editing an approved or scheduled post withdraws its approval.

**`get-social-post-tool`** (`space_uid`, `post_id`) — the full post, per-channel
delivery status and recent activity.

**`list-social-posts-tool`** (`space_uid`, `status?`, `limit?`) — newest first,
optionally filtered by status.

**`request-social-post-approval-tool`** (`space_uid`, `post_id`) — checks the
post against each selected network's rules and hands it to a person. The last
step an agent can take.

Every social tool returns `publishing_allowance`. Credits are counted per space,
one per successful publish to one channel.

## Resources and prompt

The server also exposes MCP **resources**, useful when the task moves from
managing content to writing integration code. Load them on demand; they are not
needed for content operations:

| Resource | Contents |
| --- | --- |
| `garchi-cms-docs` | Garchi CMS features and content model |
| `garchi-api-docs` | The OpenAPI specification |
| `garchi-cms-node-sdk-resource` | Node SDK guide |
| `garchi-cms-php-sdk-resource` | PHP SDK guide |
| `garchi-cms-starter-kit-resource` | Starter-kit bootstrap commands |

There is also a `garchi-cms-assistant` prompt taking `tech_stack`
(`laravel`, `next`, `nuxt`, `node`, `php`, `other`) and an optional `goal`
(`continue`, `generate_code`, `troubleshoot`, `integrate`), which returns
guidance for that combination.

## What the server will not do

- Create a space.
- Publish without a review token, or while "Allow AI agents to publish" is off.
  Scheduling a data item is separate: it publishes at the set time either way.
- Delete a page, data item, category, item type, section template or webhook.
- Restore anything. Garchi keeps automatic restore points for recent page,
  section-template and data item changes, available from the content history in
  the dashboard for a limited window, but no tool here rolls a change back.
- Approve, schedule, publish, cancel or retry a social post, edit or delete a
  post that is live on a network, or connect a social channel.
- Upload video. `upload-asset-tool` accepts images, PDF, Office documents, plain
  text and CSV; a video for a social post is uploaded in the dashboard.

## Safety model

- The server acts as the authenticated user. Their Garchi permissions bound
  everything an agent can do; the plugin adds no privileges of its own, and a
  space that is not theirs returns an authorization error.
- Read tools are free to call. Page edits go into draft. Item edits do too,
  or unpublish the item where the space has no item drafts. Shared settings and the
  media library change immediately. Read, write, then verify.
- Publishing, scheduling, deleting, changing a template prop, removing an image
  and adding a webhook need an explicit yes from the user, on top of whatever
  approval your client asks for. The server does not check for that yes, so it is
  yours to get.
- Creating pages, items, categories and generated images is capped by the user's
  plan. A limit error is a billing state, not a transient failure — stop and
  report it instead of retrying.
- Tool calls are recorded against the user's account for their own audit and
  troubleshooting, so retry loops are neither free nor invisible.
- No credentials belong in this repository, in a skill or in a manifest.
  Authentication is the client's OAuth flow against Garchi.
