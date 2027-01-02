## 1.8.256 — 2027-01-02

### User Interface
- The assistant's panel now displays publish stages with their state during a build. Stage names follow the selected language.
- Long notes in list rows wrap within the row.
- On mobile, the date range calendar opens next to the field and stays within the window.
- Input fields have clearer borders, focused sortable column headers are indicated, and row menu buttons are easier to select.
- Background list reads no longer display a loading sign below the list.
- Data fetching logic updated: external figures reload on page open, return, time range change, or reload, but not when opening drawers or tabs on the same page.
- Decimal numbers use the language-specific decimal mark. Prices per unit show up to six decimals.
- Updated English and Italian translations for charts, audit, cost, and support pages.

### For Administrators
- New optional fields are available in widget CRDs:
  - `Flex`: `items[].extras` passes request extras to child widgets.
  - `Table`: `hidden` allows a table to declare itself undrawn.
- Install the `frontend-crds` chart of the same version together with the frontend chart.


## 1.8.255 — 2027-01-01

### Breaking

- Install the `frontend-crds` chart of the same version together with the `frontend` chart.
- Snowplow version 1.12.101 or later is required.
- The chart value `config.api.SNOWPLOW_IDENTITY_INJECTION` no longer has an effect, though existing values files remain valid.

### Features and Fixes

- Pages indicate when parts may be out of date and offer retry options.
- Stacked tables respond to keyboard navigation and clicks; one-word headers are read fully, and tags wrap instead of cutting.
- Builder guide titles wrap on narrow screens.
- Busy sign-in services display status with seconds until the next try.
- Pages restored by the browser verify sign-in status.
- The signed-in person's name is no longer sent with each read; identity is declared via `identityContext`.
- New optional CRD fields (no defaults):
  - Form: `submitPost.bodyViewerLanguage` sends visitor language; `textLocales` defines checkbox link words per language.
  - Markdown: `hideWhenFormNotOffered` hides lines when the adjacent form is not offered.
  - Builder: Name, start form, and guide can reference a catalog key.
- Dependency updates include js-yaml and ws.


## 1.8.254 — 2026-12-31

### Breaking

- Administrators must install the `frontend-crds` chart of the same version together with the frontend chart.

### Features and Improvements

- **Navigation:** A back button is now available to return to the previous page where applicable.
- **Confirmations:** Forms can now require confirmation only when specific field values are present, such as when scaling a component to zero.
- **Notifications:** Older notifications are now paginated, showing 50 at a time.
- **Search:** Header search results now highlight matching text and indicate states requiring attention.
- **Page Builder:** Undo actions can now be redone.
- **Login:** The "Request an account" link appears independently when the portal's request page is public, respecting `login.requestAccountUrl` priority.
- **Localization:** Added English and Italian texts explaining action failures, read errors, and next steps.

### For Page Authors

- New optional fields `navigate.back` and `typeToConfirm.when` are available in the actions of Button, Card, Collapse, Form, Listy, and Table widgets.

### Dependencies

- Updated OpenTelemetry to 1.48.0, glob to 15, minimatch to 11, and semver to 7.8.6.


## 1.8.253 — 2026-12-31

### Breaking

- `navigate` actions no longer accept the `resourceRefId` field. Custom Resource Definitions now require `path` or `pathValueKey`. Configurations using `resourceRefId` will fail validation.

### Fixes

- Actions triggered by widgets without forms (such as Button or Card) now correctly apply `payloadToOverride` fixed values and expressions. Previously, these values were silently dropped unless the action originated from a form submission.


## 1.8.252 — 2026-12-30

## Navigation

*   Page-level Menus no longer overwrite global navigation routes, preventing sidebar crashes and redirect loops.
*   Breadcrumb links now use the router to navigate without reloading the portal.
*   Pages with identical names in different namespaces open correctly based on namespace matching.

## Forms

*   DatePicker retains the specific day, month, or year chosen (e.g., "2027-02-10") instead of converting to a UTC midnight timestamp.
*   Composed forms preserve control defaults and labels after creation; untouched defaults are not counted as changes.
*   Upload widgets enforce `maxCount` limits.
*   InputNumber supports the `precision` property for whole numbers.

## Widgets

*   Buttons disabled due to unauthorized roles display "Your role doesn't allow this action." on hover.
*   Widgets serving stale data display an out-of-date indicator with a retry option.
*   FileInput accepts all known file types when the `accept` property is unset.
*   Layout corrections for Card icons, Badge counts, Tab sizes, Tag variants, and Paragraph ellipsis.

## Charts and Tables

*   Pie, Bar, and Line chart tooltips display the row's own value instead of the stacked running total.
*   LineChart areas render in their line's color with a fade effect.
*   FlowCharts center single chains correctly and ignore edges from missing parents instead of crashing.
*   Table cells display correct decimal values and colors for number, boolean, array, and icon types.
*   Filters match any value in a multiple-value list; empty lists match all.


## 1.8.251 — 2026-12-30

### Features

The Listy widget now supports grouping items under headings based on a specific field value.

*   **Grouping:** Configure `groupBy: { field }` to split items into sections. Each section displays a heading with the group name and item count (e.g., "Failed 3").
*   **Ordering:** Use the `order` property to prioritize specific group values. Items without a value appear last under the `otherLabel` (default: "Other").
*   **Customization:**
    *   `labelField`: Derives heading text from a specific field in the group's first item.
    *   `headingLevel`: Adjusts HTML heading level (2-5, default 3).
    *   `showCount`: Set to `false` to hide item counts in headings.
*   **Interaction:** Search and filters apply before grouping. Row actions, pagination, and grid views function within each group.

### Infrastructure

*   Updated `Listy` CRD schema to support grouping configuration.

### Documentation

*   Updated `widgets-api-reference.md` with GroupedListView parameters.
*   Added i18n keys for default group labels.


## 1.8.250 — 2026-12-30

## Breaking

*   **Content Security Policy:** If you enforce a custom CSP with `script-src 'self'`, add the inline script hash `'sha256-W3rvWQut9nVVhVo1kSt77dH3m1msb4jh5OHPeilNy4E='` to ensure the portal loading message appears. `style-src` must allow `'unsafe-inline'`.
*   **CRDs:** Install the `frontend-crds` chart of the same version together with the frontend chart to support new widget fields.

## Features

*   **Live Lists:** Parts now name their keys. Failed reads retry automatically until successful.
*   **Loading States:** The portal indicates loading immediately in the visitor's language. If content fails to load, a message with a "Try again" button is shown.
*   **Forms:** The Save button activates as soon as any field differs from the initial state. A new `refresh` action allows re-reading widget data without reloading the page.
*   **Paragraph Widgets:** Support `textLinks` to embed links within text content using placeholders.
*   **Tables:** Export controls now display reasons why an export is unavailable or incomplete.
*   **Charts:** Line charts with one fixed bound maintain the data range at the other end. Numbers align correctly with words underneath.
*   **Sign-in:** Labels support dynamic names (e.g., "Sign in with {name}"). Invalid browser sessions are reported clearly.
*   **Localization:** Expanded Italian translations, including close buttons and screen reader labels.

## Dependencies

*   **Snowplow:** 1.12.101 required for live list key naming (1.12.98 for signing out on all devices).
*   **Authn:** 0.117.0 required for sign-in label names (0.93.0 for signing out on all devices). Install `authn-crds` before `authn`.


## 1.8.249 — 2026-12-29

Forms retain entered data when performing actions such as connection tests. Refused actions now specify the reason, including not found, name conflicts, concurrent changes, or policy refusals. If a session expires during a write operation, the sign-in window opens automatically. Drafts from previous years display the year in their date.

Lists and pages update more smoothly. Empty states appear only after new data arrives. Live lists display events once and reconnect automatically after interruptions. Widget errors are contained within the widget, keeping the rest of the page functional. File exports use the file name provided by the server.

In the Page Builder, unreadable draft files and invalid YAML chart files are identified by name and reason before publishing. Retried writes are no longer incorrectly marked as failed publishes. Previews now route through the platform rather than calling the render service directly from the browser.

### Configuration for Administrators and Authors

Two new optional chart values are available: `agentNamespace` (frontend) and `remoteMCPServer.namespace` (builder-gate). These allow assistants to run in a dedicated namespace. Both default to empty.

### Localization

Updated English and Italian translations for portal chart pages.


## 1.8.248 — 2026-12-28

### Breaking

*   Routes, links, or redirects cannot use addresses under `/_krateo/` anymore.

### Improvements

*   **Performance:** Initial page load uses less code. Icons and page-specific modules load on demand. If a page component fails to fetch, the rest of the page remains functional.
*   **Themes:** Saved colors now apply correctly to their intended light or dark mode. Theme previews indicate which colors are unused in the current mode. Text contrast improved on buttons, menus, and pagination.
*   **Forms:** Create forms reset after successful submission. Input data is preserved if submission is cancelled or refused. Invalid object names or namespaces are blocked before sending. Unavailable choices are displayed explicitly instead of being dropped silently.
*   **Authentication:** Sign-out ends the portal session on all devices. Browser storage usage reduced. Error messages improved for usernames containing colons or failed sign-in preparation.
*   **Live Updates:** The portal respects wait times requested by services before reconnecting.

### For Administrators

*   Write-only blocks in a schema are treated as secrets.
*   New English and Italian texts added for portal chart pages.
*   CI checks now fail pull requests if the initial load size exceeds limits.


## 1.8.247 — 2026-12-28

### Breaking

*   **Form Reset:** Clicking Reset on a form with unsaved changes now prompts for confirmation before clearing inputs.
*   **Form Layout:** Small forms now render in a compact layout without a frame. Forms are framed only if they have three sections or two sections with more than eight fields.
*   **Navigation:** Canceling a form with changed composition fields now triggers a leave confirmation dialog.

### Fixes and Improvements

*   **Agentiko Rail:** New threads are disabled until messages exist. Absolute links to the current origin open in the same tab via the router.
*   **Form Review:** The "Review" button remains enabled during editing; validation errors now block the final send action within the Review step. Reasons for disabled states are displayed beside the button.
*   **Submit Handling:** Submit failures and event timeouts display as inline notices instead of toasts. The form remains visible with disabled fields during submission.
*   **Validation:** Format errors wait for field blur before displaying and provide specific input requirements (e.g., DNS-1123).
*   **Read-Only Fields:** Read-only scalar fields now render as text while still being submitted.
*   **Dependencies:** Snowplow reference updated to 1.12.100 to match installer pin.


## 1.8.246 — 2026-12-26

### Important for Administrators

Update `frontend-crds` and `frontend` together before installing pages that use the new settings. Widget CRD descriptions are now truncated to 150 characters in `kubectl explain` to stay within Secret size limits; full text remains in schema files and Portal Builder.

### User Improvements

**Forms and Actions**
- Edit forms now send only changed fields as patches. If a conflict is detected (another change occurred meanwhile), the save fails safely.
- Empty fields or groups are removed during edits; create forms preserve defaults for partly filled groups.
- Validation errors appear immediately with guidance on correct formats.
- Actions verify object names and namespaces before sending requests.
- Misconfigured multi-step buttons display clear error messages.
- Confirmation timeouts are reported explicitly if the wait never completes.

**Navigation and Display**
- Changes made within five seconds appear instantly without refresh.
- Filters and date range changes preserve the open tab.
- Keyboard navigation supports ellipsis and drop-down menus.
- Breadcrumbs now describe portal pages and actions in words.
- Tooltips are readable under dark themes; large counts use thousands separators.
- Long names in the left menu wrap correctly.

**Sign-in**
- Pages offer a retry option if no sign-in method is available.
- Verification dialogs remain open if the browser blocks the popup window.

### New Settings for Page Authors

Optional settings added: `onConflict`, `ops[].await`, `confirmation.fields`, `note`, `okDisabledReason`, alert `tone`, `hideWhenEmpty` (Card, Flex, Row, Collapse, Paragraph), `secondaryLines` (tables), `detail` (list sub-line), and per-point tooltip texts on line charts.


## 1.8.245 — 2026-12-26

## 1.8.245

*   Fixed an issue where actions triggered from forms in a drawer or dialog failed with "This action needs a value that isn't here". This occurred when the action path required page address parameters (e.g., `/${id}/people`). Forms in overlays are mounted beside the page route, and while data reads already accessed the page's address parameters, actions did not. Actions now correctly read the same page parameters as reads.
*   Added end-to-end tests covering drawer and dialog scenarios for POST and PATCH actions, including navigation changes while the shell remains mounted.


## 1.8.244 — 2026-12-25

### Breaking

- The web server access log format is now JSON (time, method, path, status, bytes, duration, proxied answer status). Log pipelines parsing the previous format must be updated. See `docs/configuration.md`.

### Changes

- **Theme Consistency:** Saved brand colors now apply to the entire portal, including cards, borders, tables, search fields, windows, drawers, and menus. Previously, some elements retained stock colors.
- **Text Contrast:** Lighter texts are derived from the saved text color to maintain a contrast ratio of 4.5:1 or better on pages, cards, and table headers. Menus use a readable color if no specific menu text color is saved.
- **Theme Switcher:** The light/dark theme switch no longer appears in the header, account menu, or profile.
- **Error Logging:** Web server error logs retain the `crit` level and above. Unreachable agent proxies appear as 502 or 504 in the access line.
- **Unchanged:** Status colors, chart colors, code colors, and the assistant's appearance remain unchanged. Selected rows and links continue to follow the saved primary color.


## 1.8.243 — 2026-12-25

### User Improvements
- First load is faster due to compression and single settings read.
- Users unable to open the page frame see an error page naming the account with a sign-out option.
- Content without an address displays a plain text message instead of failing.
- Refused forms scroll the first invalid field into view while the message opens.
- Italian localization updates include "(facoltativo)" for optional fields and corrections across Marketplace, onboarding, incidents, clusters, and builders.

### Page Author Features
- Rest actions support `readFirst` to read before writing and stop if dependencies change.
- Form checkboxes support `withoutLinkResult`.
- Steps support `hideWhenFormNotOffered`.
- Description lines support `textKey` and `textParams`.

### Operator Features
- The page-ready signal includes the program version and load time breakdown for hard loads.

### Dependencies
- Updated axios, hono, postcss-selector-parser, and GitHub workflows.

### Upgrading
- Install `frontend-crds 1.8.243` alongside this release. No new settings required; widget definitions only gain optional fields.


## 1.8.242 — 2026-12-24

### UI Widgets
*   List cards now display a status line between the description and the note.
*   Card descriptions are truncated after two lines.
*   Row action labels and drawer titles can be derived from the row's own key.
*   Long figures shrink to heading size and wrap only after thousands marks.
*   Button labels wrap vertically instead of expanding container width.
*   Time tokens in pills, tags, and descriptions are formatted as time.
*   Bar row values use the viewer's number format.
*   Select all-count words are now configurable via widget fields.
*   Result reopen actions can clear the form.

### Forms
*   Forms reset after a successful write.
*   Error messages persist through action rereads.
*   Secret fields are resolved in the browser; refused writes show an inline alert without clearing typed data.
*   Field IDs are scoped to the form ID to prevent conflicts when multiple forms exist on one page.
*   Sign-in and step-up window heights adjust dynamically to content.
*   Help text spacing under option cards is standardized.

### Localization and API
*   Added 219 new catalogue keys with updated words in English and Italian (Marketplace, blueprint, onboarding, Costs, audit).
*   Widget types, CRDs, and API reference regenerated to include new fields.
*   Button fit and source text box spacing now use spacing tokens.


## 1.8.241 — 2026-12-24

### Bug Fixes

*   Forms configured to create resources now reset to their default values after a successful submission. Previously, input fields retained the entered data after creation.
*   End-to-end tests for signing out no longer hang when clicking the sign-out button during menu animation.


## 1.8.240 — 2026-12-24

## UI Improvements

*   **Localization:** Corrected 281 catalogue keys for failed reads, audit events, Share drawer, agents, service desk, incidents, settings, and dashboard guide. Texts now display in the reader's language.
*   **Charts:** Legends wrap to prevent cutoff and follow data order. Counts display locale-specific thousands separators. "So far" labels render above bars.
*   **Table Export:** Prompts before saving incomplete files. Notices explain denied parts or row limit cuts.
*   **Forms:** Prevents data submission on blocked forms. Two to four short choices render as segments.
*   **Navigation:** Account menu closes automatically after selection.
*   **Layout:** Public pages maintain top gutter. Phone layouts adjust odd tiles to fill rows.

## Platform Updates

*   **Snowplow:** Pin updated to 1.12.98 to match installer 0.3.1015.
*   **Drift Detection:** New `NotInstalled` stage reason code indicates when a stage type is missing on the cluster. Gates display this under `continueOnError` or as a red error with meaning.
*   **Schema:** No widget schema, CRD, or chart file changes.

## Maintenance

*   `PublicPage.module.css` selectors reordered for lint compliance without rule changes.


## 1.8.239 — 2026-12-24

### Authentication
Sign out now ends the session on every device. When configured, the process also ends the provider's session through the authentication service. The sign-out button disables while processing to prevent double-clicks. If the service is unavailable, a note appears on the subsequent sign-in page indicating the session ended on the current device.

### User Interface
*   **Tables:** Columns containing only a download control now fit the control width. On mobile, this prevents empty space from forcing content into wrapped text. Action columns no longer reserve width when all actions are hidden.
*   **Lists:** Statistic tiles in a grid now match the height of the tallest tile in their row.
*   **Mobile:** The account button menu stays within the window bounds on phones.
*   **Agentiko:** The header pill no longer displays "out of credit"; this status appears in the notice above the chat input instead.

### Configuration
*   **Agentiko Notice:** A new `agentikoNotice` configuration block allows installs to show short text above the chat box. Text supports English and Italian, defaults to platform language, and is limited to 240 characters.
*   **FileInput:** Widgets can now define `previewHeight` and `previewWidth` to match the rendered size of the file (e.g., logos in menus).

### Fixes
*   **AI Credits:** The credit address now points to the namespace where the dashboard-page chart installs, ensuring the Agentiko rail correctly tracks credit usage.
*   **Sign-in Page:** The ended sign-in page displays the specific cause title and any wait time required by the service.
*   **Translations:** Updated strings for incident lists, cluster buttons, share confirmations, and sandbox values in English and Italian.


## 1.8.238 — 2026-12-23

### Sign-in and Session
- Redirect-based sign-in methods (OIDC, OAuth) now open in a small window, keeping the current page open instead of navigating away.
- The destination page (`?next=`) is preserved across provider sign-in flows and "start again" actions.
- Expired sign-in pages are identified correctly rather than displaying provider configuration errors.
- The installation's custom name appears on the sign-in page when configured.

### Agentiko
- 401 errors are treated as session endings, offering "Sign in again" instead of marking the agent as unauthorized.
- Failed or canceled tasks preserve partial answers and display clear status messages with retry options.
- Authentication-required tasks end with a notice instead of offering a retry.

### User Interface
- Multi-line text boxes automatically grow with content up to a defined limit.
- Table stacked columns now render tags, links, and formatted values correctly instead of flattening them to text.
- Statistics numbers use language-specific separators (e.g., commas or dots).
- Missing field names in forms wrap fully instead of truncating with ellipses.
- Card row metadata wraps within its container instead of being cut off.

### Internationalization
- Terminology updated from "LLM credit" to "AI credit".
- English catalogue standardized to US spelling (authorize, color, license, canceled, organization).
- Service desk wording neutralized to refer to "support team" instead of vendor names.
- Numerous translations added and corrected for Italian and English, including audit logs, dashboards, and registry removals.


## 1.8.237 — 2026-12-23

### Session Security
Tabs now prevent personal data leakage when switching users. If a different user signs in on another tab, this tab clears conversations, form drafts, and cached data before reloading. Tabs holding an expired session no longer retain data for the next user who signs in. Sign-in flows now land on the intended address after switching users.

### Forms and Actions
Clearing a secret field after typing no longer overwrites the stored secret with an empty value. Step-up verification timeouts now display a notice instead of failing silently. Confirmation messages resolve row values at click time, ensuring correct context. Refused writes can now display help details behind the Details section. Write confirmations no longer show an empty payload box for DELETE requests.

### User Interface
Segmented controls scroll horizontally within their container on narrow screens. Stacked table values break correctly to avoid overlapping pinned columns. Timeline dots align after the longest title. Card cues are now clickable. Widget errors display plain words with technical text under Details. File input previews maintain consistent height side by side.

### Internationalization
Numerous text corrections and additions in English and Italian across sharing, groups, incidents, agents, and access reviews. Group access and share texts now describe actions rather than objects written. Italian revoke confirmations name the subject once.


## 1.8.236 — 2026-12-23

### Fixes

- **Form Nullable Objects:** Objects defined as `type: ["object", "null"]` now edit correctly. Previously, existing objects displayed `[object Object]` and could not be edited.
- **List Card Cues:** Clicks on card footer cues (e.g., "Open incident →") now navigate correctly. Previously, only the title was clickable.
- **Table Layout:** Stacked lines now wrap within the visible width on mobile. Folded action columns keep the main action visible instead of moving it to the menu.
- **FileInput Visibility:** Native file input controls are properly hidden within Forms to prevent duplicate UI elements.
- **Auth Messaging:** Blocked account sign-in attempts show a single page message without duplicate toasts.
- **i18n Formatting:** Messages with missing arguments now show literal text instead of raw ICU patterns.

### Features

- **FileInput Widget:** New form control for uploading single files as data addresses.
- **Table Stacking:** Columns can now stack below the first text column on narrow screens using `stackBelow`.
- **Select Widget:** Supports standalone options pinned below the list, group notes, and improved search filtering.
- **Branding:** Portal branding (logo, symbol) can now be customized via a `portal-brand` ConfigMap mounted at `/config/brand.json`.
- **Agentiko:** Conversation list supports rename and delete actions. Rail is resizable via keyboard. Header icons adapt to narrow widths.

### Internationalization

- Added and updated over 140 texts across Marketplace, Operators, Dashboard, and Forms (English and Italian).
- Fixed request table reading offset when params column was empty.

### Dependencies

- Snowplow tracker pinned to 1.12.97.

### CI

- Release notes generation now uses shared preflight reference check (3.13.0).


## 1.8.235 — 2026-12-22

## 1.8.235

### Fixes

- **Form — false "unsaved changes" prompt after a successful write.** After an accepted write the form marked itself dirty the moment the page re-seeded its fields, so navigating away immediately after creating a blueprint install asked "Leave without creating?" The form now treats the period after a write as clean until a field is touched again.
- **Form — Unicode property escapes in pattern validation.** A schema `pattern` using `\p{L}` (letters by Unicode property) was compiled without the `u` flag and rejected every real value. It is now compiled with the flag first; patterns that are not valid in Unicode mode fall back to the plain compile, as before.
- **Select — infinite re-render loop with two defaulted URL-bound Selects.** Two Selects sharing a container unmounted each other without end (12,000+ calls in a few seconds on the costs page). A URL-bound Select's default now stays, marked retained, when the widget unmounts; it is withdrawn only when another widget claims the key, the container answers without it, or the page changes.
- **BarChart tooltip out of window.** BarChart drew before its container was measured, so its tooltip could appear off-screen. It now waits for the measured width, matching LineChart and PieChart.
- **Lazy widget stuck on skeleton.** A code-split widget whose module arrived between the first render and its mount effect stayed on the skeleton indefinitely. The effect now triggers a re-render when the module is already there.
- **Navigate action — test failures without a browser window.** `window.location` was read on every navigation, including those without `queryKeys`, breaking tests run outside a browser environment. The address is now read only when a message needs it.
- **Read-loop guard — false positives in tests.** React's immediate second render after a throw let a stopped widget continue as if nothing had happened. The throw now follows the stopped state, not a one-time flag.

### New features

- **Widget load performance.** Charts and other code-split widgets no longer wait behind React's 300 ms `FALLBACK_THROTTLE_MS` placeholder throttle. A module ready in 20 ms is now visible in under 100 ms. Widget code is also prefetched in parallel with data when a parent's answer names a child widget kind.
- **Card `hidden`.** A Card whose `widgetDataTemplate` resolves `hidden: true` is not drawn and its children are not fetched. No wrapper widget is needed to conditionally show it.
- **Row/Flex `hidden` and `skeleton: false`.** `hidden` is now in the Row and Flex schemas. An item in either may set `skeleton: false` so that nothing is drawn for it while loading — useful for items that are usually hidden and would otherwise flash a placeholder.
- **Row — hidden children leave no gap.** A `hidden: true` Card left its column in the Row layout, leaving an empty width share. The column is now removed from the layout entirely; a row of only hidden children is removed too.
- **Table `exportOnly` / `notExported` columns.** `exportOnly` keeps a column out of the rendered table but includes it in CSV exports. `notExported` renders the column but omits it from exports.
- **`{unix}` token in `payloadToOverride`.** `{unix}` gives the current time as whole seconds at the moment of the click, alongside the existing `{now}` ISO string. Useful for constructing unique names from actions where `jq`'s `now` would return a cached value.
- **Actions `extrasValues` on `openDrawer` / `openModal`.** A Button or Card can supply server-computed values (`widgetDataTemplate forPath`) when opening a drawer or modal form, without needing a table row to source them.
- **Actions `queryKeysParams`.** `navigate` actions that use `queryKeys` for translated URL parameters can now supply ICU message values via `queryKeysParams`. A built-in `pageAddress` value (origin + path of the current page) is always available.
- **Menu `supersededBy`.** A Menu item may name the address that replaces it; the item is hidden when the viewer's sidebar already renders that address.
- **Menu — deterministic page for duplicate paths.** When several pages claim the same path the sidebar and router now always pick the same one (by openability, then order, then namespace, then name) and log a warning naming all claimants.
- **Shell — locked Agentiko tooltip, empty notifications state, palette "no action" line.** The locked Agentiko header button now labels itself on hover. An empty notifications drawer offers a link to Open Incidents. A palette search that matches pages or resources but no action now says so under the Actions heading.
- **Sign-in wording.** The sign-in page link reads "Request an account" / "Need an account?" New i18n keys cover the public request form, its confirmation and consent pages, the admin account-requests page, and the audit page button.
- **i18n — 160+ new keys (English and Italian).** Covers dashboard first-steps and Health card, access and groups pages, service desk tiles, audit and showback filters, tag governance, agents policies and costs, onboarding prerequisites, composition header and delete notice, marketplace rows, clusters page, invitation states, blueprint Kind-from-chart conditions, composition resource "no signal" state, incident Fix line, and small call-to-action labels. No released key is changed.
- **Form `patternMessage`.** `validationMessages` accepts `patternMessage` (plus `patternMessageKey` and `patternMessageParams`): a human-readable sentence shown when a value fails the field's regex pattern, instead of the expression itself.


## 1.8.234 — 2026-12-22

### Step-up authentication: second-factor round at the step-up exchange

The step-up flow now handles `SecondFactorRequired` from `POST /oidc/stepup` the same way sign-in does. A second-factor prompt is shown for a second round; the typed code and the waiting action are preserved across the redirect. A second consecutive refusal explains that each code works once and offers a fresh start — there is no loop.

Previously the step-up exchange treated `SecondFactorRequired` as a generic failure.

### Sign-in: second factor and redesigned result pages

The sign-in flow gains a "One more step" page for `SecondFactorRequired` (authn#255). A `SignInMethodNotAllowed` response names the providers that can satisfy the second factor, sourced from `/strategies`. No page hints that an account is locked.

The not-found, forbidden, sign-in outcome and compact widget-state pages now share a single `IconTile` component (soft tint, glyph in the accent colour, no border). `WidgetForbidden` and `WidgetNotFound` gain **Go back** and **Copy details** actions; a 401/403 on a write names the resource, namespace and verb in the refusal message. Widget parts (non-full-page) use ordinary buttons; only whole pages keep the primary way-out button.

An import cycle (`WidgetStates → RoutesContext → WidgetPage → WidgetRenderer`) that deadlocked module loading in tests is broken: the routes context object moves to `context/routesContextObject.ts` and `isPublicPath` to `public/publicPath.ts`.

### Result page titles

Result titles now use the theme's bold weight to match page titles; previously they were in the display face at regular weight.

### i18n

- **Tenancy-word keys**: every sentence that says "tenant" gains a `-organization` counterpart for installations that call their customers organisations. Existing keys are unchanged; a lint rule refuses a new "tenant" sentence without a counterpart.
- **Add user by invitation** (request 154): 73 keys for the add-user page, its follow-up page, Users table states and the Grant access sentence.
- **Blueprint refusal texts** (request 156): six reworded blueprint refusal texts; forty keys under `app.blueprint-onboarding.refuse.` and `.approve.`; usage and gate-box lines keyed per line.
- **Showback and announcements** (184 keys): showback list and announcement texts in English and Italian. The never-released plural key `app.showback.admin.tenants.lines` is replaced by `.line-one` and `.line-other`; two keys added (`admin.form.created`, `admin.form.label.reason`).
- **Cost pages**: nine sentences gain `-organization` counterparts; the enable-all confirmation for an organisation omits the namespace.
- **Audit groups**: lines for unknown sources (plural-aware), what a group is, and the state without a groups service.
- **Detail pages**: refused, gone and not-known texts for composition, alert, incident, blueprint, cluster and agent pages; being-deleted notice for a composition held by its finalizer.
- **Agent gateway** (5 keys): not-installed notice, reason Add policy is disabled, policy-list read failure.
- **Alerts/incidents scope line** (4 keys): one or several namespaces chosen from Dashboard or header picker.
- **Policies page**: purpose text and uncountable-figures sentence.
- **Marketplace**: `version-where` and `detail.where-value` sentences built with ICU select; filter value names; `sandbox-values` not-plain-yaml refusal key.
- Italian corrections: showback product noun ("composition"), gate sentence wording, full stop on unit text.
- Invitation page: two joining texts removed (request 154).


## 1.8.233 — 2026-12-22

## 1.8.233

### Auth & Login

- After an automatic sign-in the shell shows "You're signed in as {name}. Not you? Sign out" until the person answers it. The note clears when a different sign-in begins, so a session that the page did not start does not leave the wrong name. (#78eb7946, #1cd7298a, #92c5affd)
- A return from a provider this browser did not initiate (e.g. a password-reset email link landing on `/auth?code=…`) now starts one fresh ordinary sign-in instead of showing an error. A second mismatch still shows the error. (#8d217ca5)
- The "Request access" link on the login form is now shown only when the target public page is actually served by this portal; a 401 hides it, any other failure keeps it. (#a19eba4c)
- The public-page settings call is made once per config object, not on every render. (#967696a8)
- A sign-in begun in a second tab, while the first already holds a valid session, leaves the existing session alone and shows a short page rather than starting an exchange. (#78eb7946)
- The sign-in note's buttons now wrap to a row below the sentence on narrow screens (390 px, long translations). (#f34e536e)

### Security / nginx

- Security headers (`X-Content-Type-Options`, `Content-Security-Policy frame-ancestors`, `Referrer-Policy`, `Permissions-Policy`) are now sent on every response, including error pages. The nginx version is not disclosed. (#33217c42)
- `frame-ancestors` defaults to `'none'` with `X-Frame-Options: DENY`. The chart's `frameAncestors` field lists origins that may embed the portal; an invalid origin stops the container at start. (#33217c42)
- `.mjs` files are now served as `application/javascript`. Previously they answered `application/octet-stream`, which a browser with `nosniff` refuses as a module. (#595269dd, #84c0b541)
- Frame-origin validation now runs before the listen port is substituted, so a bad origin stops nginx rather than leaving an unresolved placeholder. (#cb155636)

### Navigate action — query keys

- A `navigate` action may now give query parameters by catalog key (`queryKeys`). On click, each key is resolved to the viewer's translated text and appended to the address URL-encoded. A key the catalog does not have adds nothing; a parameter already in the path keeps the path's value. (#7e76c7df)

### `causeLinks` labels

- A `causeLinks` entry may now carry `label` / `labelKey` / `labelParams` to show a formatted sentence (e.g. "Declared by ${name} in ${namespace}") instead of the raw field. Placeholders are filled from the cause object as plain text. (#67f7ac34)

### Blueprint Builder publish stages

- The publish panel now shows four stages (claim, repository, files, change request) with their state and the platform's reason when stuck. The headline and colour reflect the actual stage states: a running or failed stage is no longer shown as Published. (#d956c8bc, #bd99e1ca, #700abc7f, #d28520ca)
- The "Open change request" button moved below the stages so narrow screens are not squeezed. (#700abc7f)

### `disabledOnTabs`

- `Segmented`, `Select`, and `Button` accept a new `disabledOnTabs` property: a list of tab keys that, when open in any ancestor `Tabs`, disable the control with an optional reason. (#4aa688ec)

### Flowchart / architecture nodes

- A node whose health cannot be evaluated (no readiness, not observed, `ready` not set) is now drawn with a dashed outline, in addition to muted ink, so it is visually distinct from a node with a known health state. (#d55916c5)

### App links

- Links to pages the signed-in person cannot open now render as text ("This page isn't available to you") instead of a broken link. External links and app routes (login, profile, builders, public) stay as links. (#0680b88c)
- Refused pages are no longer considered offerable routes, so link checks and the notification drawer agree. (#073556f2)

### Path hardening

- Control characters (tab, CR, LF) are now rejected everywhere a same-origin path is accepted; previously they were silently removed by the URL parser, allowing `/<tab>/host/x` to become `//host/x`. A backslash inside a query string or hash value is now accepted. (#fb34475a)

### i18n

- Italian strings corrected for two sentences that were not substituting their parameters. (#70ff2292)
- Alert card namespace parameter renamed to avoid a name reserved by the i18n library. (#316655bc)
- New catalog keys: audit-page actions and people, service-desk card titles, Alerts page (signal, no-incident copy), Agents pages (assistant not installed), confirmations for Sync/Resume/Delete, pinned-version card, non-automatic fix. (#bface0ce, #e81cb980, #d2e810b0, #5f677142)

### Bug fixes

- A `Select`'s registered page default no longer causes its parent containers to reload in a loop. Containers above any registrant now read without page defaults for the lifetime of the page. (#15c92e09)
- Nested `Tabs`: only the outermost `Tabs` publishes the open tab; a `Tabs` widget only clears what it published. (#110e1739)
- Blueprint Builder: "Go to {page}" in the shell now names the declared landing page, or the first non-refused page. (#e6bc9ceb)


## 1.8.232 — 2026-12-22

## 1.8.232

### Breaking

- **`app.settings.install.how-to-change` renamed to `app.settings.install.row-how-to-change`** (request 120). The old key is released with new text; update any custom translation overrides.
- **Service action free-form payload removed.** A service action's body is now `payloadToOverride` with named, typed entries — no open-ended node. The schema also rejects a service entry whose `path` is absolute. Regenerated types, CRDs, and API reference ship with this release.

### Service actions (`actions.service[]`)

New action kind on every widget that supports actions. A service action calls a configured back-end service with the signed-in user's token:

- Only services listed in `SERVICE_ACTIONS` in `values.yaml` are permitted; the address is validated against the declared prefix before the token is attached.
- An entry that names an `audience` exchanges the session token at the sign-in service and uses the result for that one request; the exchanged token is never stored.
- A 502/504 with no `Status`, or an `OutcomeUnknown` response, reads as "Not sure this was done": the page rereads, nothing is resent, and no wait is offered. An `errorMessageCases` entry can supply a custom sentence.
- Each operation in an ops set reports its own failure via `errorMessage`, `errorMessageCases`, and `onErrorSetExtras`.
- A Form can submit through a service action; the submit button is disabled with a reason when the service is unavailable, and a refusal shows in the form with its causes while keeping what was typed.
- Agentiko now always dispatches through a service action; a change is never triggered on mount.

### Shell and navigation

- **Refused pages** (identity returned `allowed: false`) now show a "not available to you" page with the details to send, instead of 404. These pages are excluded from the command palette, next-step links, notification links, and the landing.
- **Sign-in timeouts:** after 5 s without an answer the login, callback, and session-resume surfaces say the sign-in service is not responding yet; after 30 s the read is aborted and the existing unreachable-service failure is shown with "Try again". The OAuth callback's code exchange is now covered by the same limit.
- Account menu fits at 320 px: the language line wraps, the dot stays on its word, groups appear as pills, and the panel stays within the window.
- When the sign-in service cannot be reached the session dialog shows the HTTP status code and time, and offers "Try again".

### Form

- **`secondaryActions` in drawer forms** (e.g. "Test connection") were never drawn. They now appear in the drawer footer before Cancel, including while the form is edited, and the footer wraps on narrow screens. Fixes #1439.
- **Concurrent-edit race condition fixed.** An edit form that was open while another user saved the same resource was sending the newer `resourceVersion` and silently overwriting their change. The write now comes from the same answer the form was opened with.

### Markdown

- Images are restricted to the same origin; external image URLs are dropped.
- The widget and chat now share one renderer.
- A plain-text mode is available.

### Alert widget

- `rowItems[].href` makes an open-list item a link (portal paths go through the router; external URLs open in a new tab).

### Other fixes

- **Search:** a widget whose status is a plain error string no longer contributes hit counts.
- **Profile:** the page now reports that the header scope selector has no effect on it.
- **Command palette:** "See all results" now shows the actual count ("See all 11 results").
- **Agentiko:** a locked (not enabled) entry point stays visible and clickable; clicking it opens the licence panel and a canvas note explains why it is unavailable.

### i18n

- New keys covering: administration pages, onboarding, marketplace (requests 109–121), catalog, groups page, sandbox test values (requests 106–107), and new reason codes (`CredentialsNotExplicit`, agents/gateway not installed, incident action refused for lack of permission).
- Missing Italian accents corrected across multiple strings; a test now rejects unaccented words that only exist with their accent.


## 1.8.231 — 2026-12-21

### i18n

- Added translations (EN + IT) for service desk reply strings and the audit page's privileged-access user label (keys requests 95 and 101).
- Added translations (EN + IT) for the alerts and incidents pages' scope line covering every-namespace and no-namespace states (keys request 102).


## 1.8.214 — 2026-12-15

## 1.8.214

### Actions

- **Row-built targets for rest actions.** A `rest` action can now declare `target {apiVersion, resource, name, namespace}` with `${field}` placeholders that are filled from the clicked row at runtime. This overrides the path of the named ref while keeping its verb and payload. Rows missing any required field silently suppress the action rather than firing with an incomplete target.
- **Typed-name confirmation.** A rest action's confirmation can require the user to type a specific value (`confirmation.typeToConfirm.value`) before the OK button is enabled. The value, alert text, and confirmation copy may also use `${field}` placeholders filled from the clicked row or submitting form.
- **Row-aware confirmation text.** `${field}` placeholders in confirmation copy are resolved from the row or form at click time. A list field formats as "a, b and c" or "a, b, c and N more" in the viewer's language.
- **`disabledReason` for buttons and row actions.** A `Button`'s `disabledReason` and row actions' `disabledWhenKey` + `disabledReason` now render the reason accessibly: disabled buttons are wrapped in a focusable note; disabled menu items show the reason beneath their label.
- **Refused writes always show one plain sentence.** The `plainRefusal` opt-in is removed — every refused write now shows a plain title and one sentence (the action's `errorMessage` or a catalog default), with the HTTP status and server detail behind a collapsed "Details" disclosure. Any chart that relied on `plainRefusal` being absent (verbose toast) will now see the compact form.
- **Copy action.** `actions.copy[{id, type: copy, text, successMessage}]` copies a data-driven value to the clipboard from a Button, Table, Listy, or Collapse row action. `text` supports `${field}` placeholders; a placeholder with no resolved value copies nothing and shows a toast. Works on plain-HTTP pages via the `execCommand` fallback.

### Error messages

- Raw error text is no longer shown on the widget render-error card, the session-expired modal, or the sign-in and callback pages. Each surface now shows a plain sentence (EN + IT). Closes #1087.
- The server-reported reason on shell write errors is collapsed behind a "Details" disclosure instead of printed inline.

### i18n — 344 new catalog keys (EN + IT)

Both `en.json` and `it.json` now carry 4 208 keys. Areas covered:

- Agents: registration journey, tabs, tool-server drawer, list columns, Edit / Duplicate / Delete actions (AGT-1, AGT-2, AGT-3)
- Blueprints: list empty / refused / not-ready / certification states, Builder hub columns and next-step labels, Onboard entry, detail inputs, About and certification evidence (BP-1, BP-2, BLD-2, ONB-2, BPD-1, BPD-2)
- Clusters: diagnosis button, empty-registry checklist, cluster cards, Show all, Open in Compositions, Re-check now (CLU-1, CLU-2)
- Compositions: empty state, blueprint picker, failed state, conditions, status evidence, values, upgrade signal and resources graph (CMP-2, DET-1, DET-2, DET-3)
- Incidents: next-step header, Delete incident confirmation, refused-Apply sentence (replaces Discard; old discard keys retained for existing charts)
- Marketplace: install form summary and prerequisites (MKT-2)
- Observability: failed-tab results and action buttons (OBS-2)
- Resource page: Events card, failure states, owners, namespace link (RES-2, RES-3)
- Service desk: empty queue and unavailable states (SD-1)
- Dashboard: first-composition card, returning-page copy
- Namespace activity history: no-access message
- The `app.observability.state.<tab>.*` keys that were renamed before this release (never shipped) are removed.

### Fixes

- The row-built target example in the demo data now carries `allowedResources` correctly.
- Upgrade-signal i18n keys aligned to core-provider's approval contract (DET-2).
- Unused Krateo-certified evidence keys removed (no row is rendered until there is data).
- One unused catalog key removed.
- The typed-name input no longer shows placeholder text that looks like already-typed content.
- A rest action target with only a verb (no `resourceRefId`) no longer declares a placeholder ref for filtering.

### Internal

- gitleaks false-positive on `PASSWORD_ALPHABET` (a character set constant, not a credential) suppressed by fingerprint; the constant itself is now computed rather than a literal string.


## 1.8.190 — 2026-12-08

## 1.8.190

### Form: dependent field UX improvements

Fields whose options depend on another field now give clearer feedback at every stage:

- **Placeholder** tells the user what to pick in the parent field before this one is usable.
- **Inline loading state** appears inside the field itself while its options are fetched, rather than replacing the whole form area.
- **Load errors** name the field and the HTTP status, with Retry and "Type it" fallback options.
- Fields revealed by a `displayingDependencies` rule (equals / notEmpty) now show a short explanation of why they appeared.

Reveal-rule tests that lacked an option registry have been fixed; a rule with no wording no longer emits a visible note.

### RUM export: batch capped at 128 spans to avoid 413 errors

The span export batch size is now capped at 128 (down from the library default of 512). The library's default fits 360–520 KiB against Snowplow's 512 KiB body limit, and a 413 is never retried. 128 spans leaves a 4× per-span margin. The span processor has been moved to `exportLimits.ts`, with Snowplow's limits and the retry behaviour documented and covered by tests.

### i18n: dashboard catalog keys (English and Italian)

Adds 31 `app.dashboard.*` i18n keys matching the portal's dashboard-page field names (`portal#524`). Both `en.json` and `it.json` are populated. These are chart-side keys; no code in `ui/src` references them directly — `chromeKeys.test.ts` now exempts the `app.dashboard.` prefix from the unused-key check and asserts Italian coverage. The Italian translation has been reviewed by the product owner.

### i18n: gender-neutral Italian dashboard welcome header

The Italian welcome header is now "Ti diamo il benvenuto in Krateo: cosa vuoi creare?" — reviewed and approved by the product owner.


## 1.8.189 — 2026-12-08

## 1.8.189

### Form: dedicated controls for lists, maps, and short choices

Fields that previously fell back to a raw JSON box now get purpose-built controls:

- **Chip input** — string and number lists; each chip is validated against the item schema before it is added.
- **Object grid** — arrays of objects with up to four scalar fields rendered as an editable table.
- **Key/value rows** — maps rendered as labelled pairs with an "Edit as YAML" escape hatch for values the row editor cannot express; YAML that does not parse blocks submission.
- **Segments** — short enums rendered as a segmented control instead of a dropdown.
- **Switch row** — boolean fields rendered as a labelled toggle that shows its current state.

The Controller Builder preview and the Create Widget modal are updated to use these controls. The modal also renames "Add Items" → "Add item" and "Edit as JSON" → "Edit as YAML".

### Bug fixes

- **Disabled form state not respected by new controls** — the Controller Builder preview (read-only mode) now disables chip inputs, the object grid, map rows, the YAML box, segments, and switch rows, matching the existing behaviour of Select and the JSON box.
- **Error message spacing** — antd was rendering a field's error message over its bottom margin, causing the next field label to visually touch the sentence. A single CSS rule on the explain element now preserves the full field gap. The object grid's list also drops a redundant top margin so section-grouped rows sit flush under their title.

### Internal

- Two `minimatch` overrides in `ui/package.json` are now covered by tests that fail when the underlying constraint they compensate for is resolved, preventing silent staleness. `semver` and `@types/semver` are promoted to explicit devDependencies.
- Fixed a lockfile rejection (`npm ci` refused since minimatch 11.0.11 published) caused by npm/arborist leaking a scoped `minimatch` override into eslint's dependency edges; eslint now has its own override pinned to its declared range.
- Release-notes workflow pinned to reusable workflow 3.8.0.


## 1.8.170 — 2026-12-02

### i18n: run timeline step labels now use the message catalog

Step labels in the run timeline (Agentiko) are now driven by ICU messages in the catalog (`en.json`) rather than hardcoded English strings. Each of the 49 tools has its own message entry, with object names and counts as named parameters and proper ICU plural handling. Fold labels and fallback phrases (e.g. "a pod", "a release") are catalog messages as well.

A regression fixture capturing 580 distinct label inputs across all tools was added to hold English output byte-for-byte.

**Files changed:** `stepLabels.ts`, `runSteps.ts`, `en.json`, new fixture and corpus test.


## 1.8.169 — 2026-12-02

## 1.8.169

### Agentiko page lint: i18n via the portal catalog

Page lint problems are now expressed as `{ code, params }` data rather than English strings, and the portal resolves them through `pageLintDiagnostics.ts` into the viewer's language using the i18n catalog. The gate and the agent continue to receive the same English-rendered messages via `pageProblemEnglish`, so builder-side behaviour is unchanged. `problemDiagnostics` is attached to the page preview payload and the surface prefers it when present. A new test pins the English rendering of every code so the two paths stay in sync.

**Files changed:** `pageLint.ts`, `pageLintDiagnostics.ts` (new), `pageLintDiagnostics.test.ts` (new), `previewBus.ts`, `previewPageV2.ts`, `previewSandbox.ts`, `previewSurface.tsx`, `ui/src/i18n/en.json`.


## 1.8.168 — 2026-12-02

## 1.8.168

### Blueprint lint diagnostics (i18n)

Blueprint lint output for the chart identity, descriptor, names, graph block, empty-image, values-schema, and size/missing-file checks is now surfaced as structured diagnostics (`blueprint.lint.*`) rather than raw strings. Lines that originate from other modules (own-definition, architecture parser, chart-name rules) are passed through verbatim.

`lintBlueprintDraft` is the English-language rendering of those diagnostics.

A test for the catch-all line and its English view was also added.

**Files changed:** `blueprintDraft.ts`, `proposedChart.ts`, `en.json`, `blueprintLintDiagnostics.test.ts`


## 1.8.167 — 2026-12-01

## 1.8.167

### Agentiko: refusal and cancellation state moved to structured fields

Refusal chips and cancelled publish actions now carry their state in explicit fields (`refused`, `reason`, `cancelled: true`) rather than encoding it in prose prefixes. This affects:

- **`chartVerbs`** — previously distinguished refusals by a label prefix; now reads `chip.refused` / `chip.reason`.
- **`claimCheck`** — reads `chip.reason` directly instead of parsing the chip's text.
- **`publishDraft`** — a cancelled publish sets `cancelled: true` on the chip instead of prepending `"publish cancelled"` to the content string.
- **`conversationStore` / `legacyChips`** — chips persisted before this change are migrated on read: the one known English prefix pattern is matched and the structured fields are added once.

**If you store or inspect Agentiko chip objects externally**, update any code that tests for the `"publish cancelled"` prefix or parses refusal reason from prose — those fields are now `chip.cancelled` and `chip.reason`.

### Internal

- Import order in `actionBridge` corrected.
- Test fixtures updated to carry the new refusal fields; cancelled-publish assertions now target `chip.cancelled` rather than string content.


## 1.8.166 — 2026-12-01

## 1.8.166

### Controller Builder — lint diagnostics now localised

The Controller Builder's lint problems are now represented as structured `Diagnostic[]` objects rather than plain English strings. `DraftProblemsAlert` renders them through `renderDiagnostic`, so problem messages in the Builder panel now respect the viewer's language setting.

The agent-facing path and the publish gate are unaffected: `lintHeldDraft` continues to return the English text those consumers expect. Blueprint chart-lint and gate-drift results are still carried as verbatim strings until that side of the builder is similarly structured.

The `draft-changed` broadcast gains an optional `problemDiagnostics` field alongside the existing `problems` field. No schema changes are required on the wire; receivers that do not read `problemDiagnostics` continue to work without modification.

A new test file (`lintDiagnostics.test.tsx`, 59 lines) covers the structured diagnostic output.


## 1.8.9 — 2026-10-20

## 1.8.9

### Listy widget

Two new fields on the `Listy` widget, both aimed at reducing dense walls of text on composition-detail pages:

- **`footerNavigateTo`** — renders the card footer as a real navigable link to the specified route. Previously a footer that looked like a link could not receive keyboard focus or respond to Enter.
- **`itemTemplate.ellipsis`** — truncates each row's title and sub-line to one line, with the full text available in a tooltip. Incident titles (root-cause sentences) and event rows (full backend error strings) no longer overflow their cards.

Both fields are added to the `Listy` schema, the CRD, and the generated widget-kinds registry. Tests are included for both behaviours.


## 1.8.8 — 2026-10-20

## 1.8.8

### Builder

**Page sets no longer carry a `tiers` namespace knob.**

Previously, every page set published by the Portal Builder included a `_tiers.tpl` partial, a `{{ include "page.tierNamespace" ... }}` call in each CR's `metadata.namespace`, and a `tiers.common` property in `values.schema.json`. That property propagated through core-provider into the CRD, so it appeared as a field in the page set's install form — asking deployers to supply a namespace they had already chosen via `__composition_namespace__`.

The knob was redundant: a page set is installed by a composition, so `.Release.Namespace` is already the deployer's chosen namespace. The portal sidebar now discovers the namespaces it may read page roots in (portal#261), so nothing needs to be told where a page set's pages landed.

The fix replaces the helper call with `{{ .Release.Namespace }}` directly, removes `_tiers.tpl`, and drops the `tiers` property from `values.schema.json`. The schema's only remaining property is `global`. `values.yaml` is kept (required by `helm lint`) but now contains only a comment explaining where the namespace comes from rather than an empty or misleading value.

**Already-published page sets are unaffected** — they are self-contained Helm charts and continue to work. Existing drafts re-emit cleanly; `pageDraftFiles` rebuilds its file map from scratch, so no stale `_tiers.tpl` key survives a re-publish.

Tests now assert the new contract: the schema advertises exactly `[global]`, `values.yaml` declares no value, and a new case confirms no emitted file contains a `page.tierNamespace` helper call or a `_tiers.tpl` definition.


## 1.8.7 — 2026-10-19

## 1.8.7

### Bug fixes

**Chrome widgets no longer bleed page route params into their cache keys** (`fix #777`)

Widgets mounted in the Shell (header context, tenant chip, project select) sit above the router outlet. React Router made the current page's route params and query string visible to them, causing snowplow's L1 cache to treat each page navigation as a distinct cache cell — even though the request body was byte-identical. This produced 74 unnecessary `/call` declines over 7 days (33 % of all logged declines). Shell now marks its top-level `WidgetRenderer` as chrome, which scopes it to only the route inputs owned at or above the root layout (none). Page widgets are unaffected: their cache keys are byte-identical before and after.

### New features

**`useWidgetQuery` accepts caller-supplied extras**

The hook previously read only ambient inputs (route params, query string, identity). Hosts whose relevant state lives in client memory — not the URL — had no way to contribute a key and had to re-implement endpoint resolution, auth, and caching themselves. A new `options.extras` field is merged last, so caller values win over route, identity, and query-string inputs. Callers that pass nothing get a byte-identical cache key to before (asserted with `toBe`); key insertion order is preserved so existing warm cells are not invalidated.

No existing caller uses this yet; it closes the API asymmetry identified in issue #493 as a prerequisite for retiring the hand-rolled fetch in `useSearchTypeahead`.


## 1.8.6 — 2026-10-19

## 1.8.6

### Topology / FlowChart

**Node hover now shows full names and apiVersion** (portal#311)

Architecture cards display a shortened name — the composition prefix is stripped, and a forEach range is written as `first … last`. The tooltip was showing this already-shortened string, making the full object names unreachable from the UI. Hovering `…-repo` returned `…-repo`.

- A `names` field has been added to the FlowChart widget schema and CRD. It carries every object a node stands for, by full name. The field is optional; charts from backends predating portal 1.8.74 omit it and the card renders as before.
- Hover and keyboard-focus now disclose up to 12 full names (with a count of any remainder) followed by the `apiVersion`.
- The eyebrow label becomes `kind · apiVersion` when the chart supplies a `version`.

**Graph overflow is now signalled** (#310)

A wide architecture graph is drawn at true size and clipped on the right. Nothing on screen indicated that content continued beyond the visible edge, making a truncated card look like a rendering bug rather than an invitation to drag.

- A width calculation (`architectureGraphWidth`) derives the drawn width from the node geometry dagre produces; it is depth-capped to avoid hanging on a malformed cyclic payload.
- A `ResizeObserver` on the container sets `data-overflows` when the drawing is wider than its box.
- A 48 px fade appears on the right edge when overflow is detected. It is purely decorative (`pointer-events: none`, no accessible name); the clipped card itself is the signal, and all content is reachable by drag or Tab.

### Internal / CI

- `widgetKinds.generated.ts` is now regenerated as part of the test job (`gen-widget-kinds.ts --check`). A CRD change that omits this step fails the job rather than silently shipping stale output.
- The shipped FlowChart CRD (`helm/frontend-crds/templates/FlowChart.crd.yaml`) is now derived from `npm run generate-crds` rather than hand-edited, making it byte-identical to the generator's reference copy and satisfying the drift gate.


## 1.8.5 — 2026-10-14

## 1.8.5

### Form widget — list rows and review step fixes

Three issues found while testing array-of-object fields (e.g. `ingress.hosts`, `ingress.tls`, `imagePullSecrets`) on the live portal:

- **List rows opened empty.** A newly added row (e.g. "hosts 1") rendered as a closed card when all of its fields were optional, because the "Advanced · N settings" collapsible had nothing to distinguish it from required fields. Sections with no required fields now render open by default.
- **Review step showed JSON; confirm dialog showed YAML.** The Review step rendered object values as compact JSON while the write-confirm dialog one click later used YAML. Both now share a common `YamlBlock` component. Sections where nothing was entered (`{}` or all keys left undefined) are omitted from the review summary, matching the existing behaviour for empty lists. The label column is constrained to one quarter of the width.
- **Wizard header stayed on "Step 2 · Configure" during review.** The `Steps` widget used a static `current` prop and did not react to the form entering its review phase. The form now publishes its review state via `reviewPhase.ts`, and `Steps` gains a `reviewCurrent` prop that overrides the active step indicator while the review is shown. The Steps CRD and widget-kinds registry are updated accordingly.

**Files of note:** `ui/src/widgets/Form/reviewPhase.ts` (new), `ui/src/components/YamlBlock/` (new shared component extracted from `BlastRadiusConfirm`), `ui/src/widgets/Steps/Steps.schema.json` / `Steps.type.d.ts` / `Steps.tsx` (new `reviewCurrent` prop), `helm/frontend-crds/templates/Steps.crd.yaml` (updated).


## 1.8.4 — 2026-10-13

## 1.8.4

### Helm: frontend pod promoted from BestEffort to Burstable

`helm/frontend/values.yaml` previously shipped with `resources: {}` — the scaffold default — which placed the frontend pod in the BestEffort QoS class: no CPU budget on the node, first evicted under memory pressure. That is the wrong trade-off for the component that serves the entire portal UI.

Resources are now set from live measurements (1m CPU / 7Mi memory across repeated samples on krateo-057):

```yaml
resources:
  requests:
    cpu: 5m
    memory: 32Mi
```

No CPU limit is set deliberately; throttling a request-serving process under contention turns a slow portal into a restarting one.

The `resources` key is already declared in `values.schema.json` and consumed by `deployment.yaml`. The live Installer CR's `componentValues.frontend` does not carry it, so this chart default is what was in effect for existing clusters. Upgrading applies the requests without any manual step.

### Scripts: regenerator refusals are now tested

`scripts/status-projection-regenerate.mts` had no test coverage. The script also exited at module scope, making it unimportable. It has been refactored so that `process.exit` runs only when the file is the entry point; `main` receives its argv and side-effects (tag lookup, kubectl) as arguments.

A suite of 18 offline cases now covers the two version-stamp refusals (unknown tag, untagged checkout), the fact that they fire before any cluster read, `--server-dry-run` path guards, `--as-version` override, drift reporting from an untagged checkout, kubeconfig/context propagation, and all four documented exit codes. Each case was verified by mutation testing.


## 1.8.3 — 2026-10-13

## 1.8.3

### Design system fixes

**`strong` renders as bold, not as a page title (C25, T3)**
`Paragraph` with `strong: true` was rendering at 30 px — the same size as the page title — so section labels such as "Audit log" and the Observability tab headings were visually indistinguishable from top-level headings. It now uses antd's standard bold weight.

**Card extra-variant pills are StatusPill (C24)**
`extraVariant: badge` and `extraVariant: tag` re-derived their own pill style, producing mono-uppercase text ("NOTSYNCED") beneath a correctly-styled header pill. Both variants now render as StatusPill for consistency.

**Composition lint: one primary per container (P6)**
A new `one-primary` lint rule catches Buttons that default to the primary style (no explicit `type`). A live-portal scan found an "I applied it" button competing with "Run apply" inside the same container. The Autopilot entry point is explicitly exempted — it sits beside the container's primary by design and is not counted.

**Composition lint: A4 follows `?ask=` links into RESTAction**
The agent-parity lint for A4 previously matched `askHref` by name only, so two "Diagnose" buttons that read a `diagnoseHref` built with `?ask=` were passed as plain navigation. The lint now follows any `…Href` a Button's template reads to the RESTAction that constructs it.

### Regenerator fix

**`status-projection-regenerate` stamps its own real version (scripts/)**
When the regenerator ran headless it resolved `__APP_VERSION__` — a Vite compile-time constant — to `undefined`, then wrote `krateo.io/generated-by: frontend-unknown` onto objects it repaired. `frontend-unknown` looks like a real answer and is not. The script now requires its own version, resolved from `--as-version` or the checkout's nearest git tag, and refuses `--apply` if that cannot be determined. The browser publish path and the shipped Docker image are unaffected (the build context is `ui/`, scripts are not included). 25 tests pass; the repair is idempotent.


## 1.8.2 — 2026-10-13

## 1.8.2

### Blueprint composer: stale status projections can now be detected and repaired

Blueprints published before 1.8.1 (which fixed the `readyWhen` condition form) continue running the filter they were compiled with. Two new operational tools and a provenance mechanism address this.

#### Provenance stamping

The composer now writes two annotations onto every emitted `<chart>-status` RESTAction at publish time:

- `krateo.io/generated-by` — `frontend-<version>`
- `krateo.io/filter-digest` — FNV-1a hash of the filter that actually shipped

The digest is computed after the filter is built, so it reflects what is in `spec.filter`, not a template. Neither annotation is inside `spec.filter`, so provenance cannot alter what the filter computes.

#### Drift detection: `scripts/status-projection-drift.mts`

Queries a live cluster and reports which `<chart>-status` RESTActions still embed the **current** `S11_TOP_FILTER`. Uses the `krateo.io/generated-from` annotation to identify copies, so it works retroactively on blueprints published before this stamping existed and does not require any annotation on the object itself.

#### In-place regeneration: `scripts/status-projection-regenerate.mts`

Recompiles a published blueprint's status filter from the information already on the live object (chart name, listed kinds, node ids) and patches just the RESTAction's `spec` and provenance annotations — no CompositionDefinition, no chart re-render, no re-publish.

**Dry-run by default.** `--server-dry-run` sends the patch with `--dry-run=server`; `--apply` requires explicit `--kubeconfig` and `--context` flags (refuses to run against whatever the ambient context happens to name).

Stage paths are recovered from the live object rather than recomputed, so they come back identical; core-provider's RBAC read-set is derived from those paths, meaning a regeneration cannot widen or break a grant.

A bug found during verification — where `JSON.stringify` comparison called every stage changed on every run because the apiserver returns stage keys alphabetically while the compiler emits them in insertion order — is fixed with a canonical compare and covered by a test.


## 1.7.0 — 2026-10-08

## 1.7.0

### Bug fixes

**Collection POST missing `name` parameter caused 400 errors and infinite spinner.**
Widget write paths (create flows) took `metadata.name` from the payload and skipped the
`COLLECTION_POST_NAME` placeholder rewrite when the field was absent or empty. An empty
string passes `??` but is falsy, so both `name` and `namespace` were dropped from the
query, and snowplow returned `400 missing 'name' query parameter`. The affected path was
any `BuilderPublish` (or similar) created from a drawer whose `widgetDataTemplate` resolves
the claim name to an empty string — e.g. the Platform Review drawer before a claim exists.
`writeTargetName()` now applies the documented placeholder fallback for POST only; PUT/PATCH/DELETE
are unchanged.

### Design system

**Header layout (P26).** `PageHeader` and `ScreenHeader` now render as two columns: the
text block (title + optional subtitle) on the left, and status + action buttons in a single
row on the right, vertically centred on the text block. The row never stacks into multiple
lines — on narrow viewports the text wraps first, and the action row drops below it as one
unit. The `<Space wrap>` the composers used is removed.

**Ask Autopilot button (A4).** Every Autopilot entry point is now a filled primary button
labelled "Ask Autopilot →" with the magic-wand icon. A new lint rule `autopilot-button`
enforces this. The button sits in the header actions row like any other action (no special
primacy).

**Button roles (C26).** Button colour now signals intent:
- Dismissing without destructive effect (Cancel, Close, Keep editing) — amber, outlined (`intent: dismiss`)
- Deleting or discarding content (Delete, Discard, Remove) — red/danger

`DismissButton` and `dismissButtonProps` are provided for Popovers, Modals, and
`modal.confirm` Cancel targets. The Form widget's navigating Cancel adopts this role
automatically. The Button widget CRD gains `intent: dismiss`. A new `button-role` lint rule
covers compositions.

**Visual harness.** The harness now registers the same FontAwesome icons as `App.tsx`; 12
widget baselines are updated to include icons, and Button #34 (dismiss example) is new.


## 1.6.99 — 2026-10-06

## 1.6.99

### Design system: header and breadcrumb layout (P26, P27)

Two layout rules are now enforced across the app:

**P26 — status and actions on the title row.** `ComposerHost` previously built its own `<header>` per frame, placing Preview/Undo/Publish/Close below the description on the left in the Page composer and top-right in the Controller Builder. Both are replaced by the new `ScreenHeader` component (title left, status + actions trailing, subtitle below), used consistently in every frame.

**P27 — one breadcrumb per page.** Three composer frames were printing an eyebrow (e.g. `"<Builder> / Compose"`) beneath the shell breadcrumb that already contained the same path — a duplicate visible to users. Those eyebrows are removed (9 → 0).

### New component: `ScreenHeader`

`ui/src/components/ScreenHeader` is the in-app counterpart of the `PageHeader` widget. It has no eyebrow or crumb slot and no alignment prop; the title yields to actions when the row is tight.

### New tests and lint

- `ui/src/test/screenHeaders.test.ts` — static check that fails on any hand-built `<header>` holding a button, a path-spelling eyebrow, or an `antd` `Breadcrumb` outside its two permitted owners.
- `ui/visual/layout.spec.ts` — Playwright geometry check at 1440 / 1024 / 600 px. Caught the first defect (actions wrapping under a long `h2` at 1024 px) before any manual page review did.
- `design/lint/lint-portal-consistency.py` — new `second-breadcrumb` rule (P27) fails on a `Breadcrumb` widget or path-spelling eyebrow `Paragraph` in a chart. Opt out with annotation `krateo.io/own-breadcrumb`. Portal chart: 0 violations.

### Snapshot changes

Composer structure snapshots changed only inside `<header>` blocks (verified by diffing with header blocks stripped).

### Docs

P26 and P27 documented in `design/03-composition.md`. `design/README.md` rule count updated (27 of 107, now including the app-side layout rule).


## 1.6.98 — 2026-10-06

## 1.6.98

### Accessibility

Three keyboard/screen-reader gaps are now enforced in CI and fixed:

- **C8/C9 (new CI gate):** `eslint-plugin-jsx-a11y` rules run on every build. Found and fixed four icon-only buttons with no accessible name: Card help, Markdown copy, Markdown download, YamlViewer copy.
- **Select tag-remove** was a `<span onClick>` with no keyboard access; replaced with a named `<button>`.
- **C10:** A new vitest check ensures every Popover, Dropdown, and Popconfirm opens from a focusable child.

### Visual changes (design system T2/T3 completion)

All antd component tokens now come from the theme rather than CSS overrides. Visible pixel changes on screen:

| Element | Before | After |
|---|---|---|
| Strong paragraph titles (portal chart, blueprint detail) | 26 px | 30 px |
| Blueprint detail level-2 headings | 26 px | 22 px |
| Result widget title (404, auth, error states) | 20 px | 22 px |
| InputNumber, Radio button-style controls | 28 px | 32 px (matches Input/Select) |
| Slider handle | 8.75 px | 10 px |
| Vertical form labels (login, composer modals, Filters) | 4 px gap | 6 px gap |

### Visual regression suite

`ui/visual/` adds a Playwright suite that renders each widget from its example CR against 72 PNG baselines in both light and dark mode. Runs in a new `design-system` CI job inside the official Playwright container (fonts from `@fontsource`, no network dependency).

### Example CRs fixed

46 of 166 widget example documents failed their widget's JSON schema; a further 6 were rejected by a server-side dry run. All are fixed. Field renames applied to examples (these reflect existing widget API, not new changes):

- Card: `headerRight` → `extra`; `actions` → `widgetActions`
- ButtonGroup: `gap` → `size` (`medium` → `middle`)
- Col: `size` → `span`; `allowedResources` keys (`columns`/`panels`/`tablists`/`datagrids` → `cols`/`cards`/`tabs`/`listies`)
- List: migrated from DataGrid-era shape to `dataSource` + `grid`
- Filters: inline `fields` → `items` with Input widget references
- `resourcesRefs`: resolved shape replaced with CR shape (`apiVersion`/`name`/`namespace`/`resource`/`verb`)

A new test (`src/test/widgetExamples.test.ts`) validates every example against its CRD on each run.


## 1.6.97 — 2026-10-05

## 1.6.97

### Bug fix

**Controller Composer charts were silently excluded from the Marketplace.** The Marketplace blueprints index requires an `https` icon URL in `Chart.yaml`. The Blueprint Composer already included this icon (added in #454), but the Controller Composer's `chartYaml()` did not, so every controller chart published to GHCR was skipped by the index job — the Controller Builder's own "Next step: Register" led to a tile that did not exist.

`controllerStart.ts` now writes the same Krateo brand icon path that `startChart.ts` does, inserted after `description` and before `type`. The icon can be overridden in the Files tab like any other `Chart.yaml` field.

A new test (`controllerStart.test.ts`) pins the generated `Chart.yaml` content, including the icon, its position, and that the rest of the file is unchanged. Snapshots for `ControllerComposer.test.tsx` were regenerated to match the one-line addition.


## 1.6.86 — 2026-10-01

## 1.6.86

### Autopilot: Controller Builder authoring

Autopilot now drives the Controller Builder instead of publishing a standalone RestDefinition directly. Six new draft verbs (`controllerStart`, `controllerPlace`, `controllerMapVerb`, `controllerSetIdentifiers`, `controllerSetStatusFields`, `controllerRemoveKind`) route through the composer's own kernels and buses. Publishing a controller now requires a held, previewed draft; the old path that published directly from `oasStore` and `previewGate.lastDraft` is removed.

**Removed:** `kogPublish.ts`, `previewGate.ts`, `previewEditBus.ts`, the `restdef` publish-form kind, and the KOG narrated-publish nudge. Any code depending on those modules will need to migrate to the controller-verb path.

### Security hardening on the controller start flow

- Spec URLs and base URLs that contain credentials (user:pass@, or query parameters named key, token, secret, password, or signature) are refused on both the interactive and agent paths. A hand-edited URL with such a parameter is masked on the envelope and flagged by the linter.
- `readSpecUrl` now streams with a byte counter, aborts downloads larger than 8 MiB, refuses redirects, and sends no `Referer` header.

### Other fixes

- RestDefinition resources can no longer be written through `applyResourceSet`; the set kernel refuses them by name (`RESTDEFINITION_WRITE_DENIAL`).
- Controller verbs are gated on the Controller Builder's `verbs.allowed`; a verb that is not allowed produces a distinct error message from a wrong-kind draft.


## 1.6.85 — 2026-10-01

## 1.6.85

### Builders loaded from the cluster

Builders are now read from the cluster as the signed-in user rather than bundled as fixtures in the registry. After sign-in, the shell fetches Builder CRs via `GET /list?category=builders&ns=<BUILDERS_NAMESPACE>` using the user's bearer token.

**New required config: `BUILDERS_NAMESPACE`** — set this in `values.yaml` (defaults to `krateo-system` in the chart). Without it, no Builders will load.

Behaviour when the read fails or is in progress:

- A builder's address (hub prefix or a route a Builder previously declared) shows a "Builders could not be read from the cluster: `<reason>`" page instead of a 404.
- All other unknown addresses remain plain 404s.
- Failures other than 403 are retried with bounded backoff (2 s / 6 s / 18 s); the page reports "Reload the page to retry."
- The read times out after 15 s.
- A failed re-read while Builders are already loaded keeps them running and shows the error as a banner.

The router is rebuilt only when the set of mounted Builder routes actually changes, so loading state and re-reads with unchanged Builders do not remount the router.

The three Builder fixtures are now test data only (injected by the vitest setup and used as the portal chart's CRs). A test pins their sha256 and blocks any accidental product import.

### Fixed: "Confirm 1 writes" pluralisation

The blast-radius confirm dialog rendered "Confirm 1 writes" for a single-operation set. A `countNoun()` helper now handles all count-plus-noun strings on the confirm path: the dialog title and OK button, the "apply N objects" headline, branch / file / change-request counts on the publish card, the audit outcome, the draft-resume discard notice, the draft size refusal, and the Controller Builder's OpenAPI summary.


## 1.6.84 — 2026-09-30

## 1.6.84

### Controller Builder

This release delivers the Controller Builder end-to-end: composition, preview, and publish all wired together.

#### Composer (T8)

The Controller Builder's three plugins ship: `openapi` palette, `restdef-graph` canvas, and `restdef-mapping` inspector, served at `/controller-builder/compose`.

- **Start modal** accepts an OAS document by paste, file upload, or URL; parses it once per text+base-URL pair; enforces an 8 MiB input cap, refuses YAML aliases, and rejects output more than 10× the source size; URL fetches omit credentials, cap at `Content-Length`, and time out after 20 s.
- **Chart structure**: a controller draft is a Helm chart — `Chart.yaml`, `values.yaml`, `values.schema.json` (closed, no defaults), one `configmap-oas-<name>.yaml` per OAS file, one `restdefinition-<kind>.yaml` per Kind, and `compositiondefinition.yaml` written at publish.
- **Verb conflicts** are never auto-resolved; the new `restdef-validate` lint names them and leaves resolution to the person.
- **Server rewriting**: every `servers` entry (root, path-item, and operation level) is rewritten to the base URL; `{variables}` in the base URL are refused; the lint flags any server URL a hand-edit reintroduces.
- **Immutable fields**: a landed publish snapshots each RestDefinition's CEL-immutable fields; the inspector and lint refuse changes to those fields with `"cannot update <Kind> in place: …"`.
- **Reserved groups**: Krateo system groups, `*.k8s.io`, `*.x-k8s.io`, `kubernetes.io`, and the core group are refused with an explanation.
- **Helm actions** left in an OAS ConfigMap are refused by lint (Publish blocked); files outside the expected set (`Chart.yaml`, `values*`, the RestDefinition and ConfigMap-OAS templates, `compositiondefinition.yaml`) are also refused.
- New config key **`AUTOPILOT_KOG_BUILDER_TEMPLATE`** (no schema default) points to the builder-scaffold template used at publish.

#### Preview (T9)

Preview lints the held controller, writes `draft.json` (RestDefinitions with the release namespace resolved to the sandbox's) through the audited writer, calls the Builder's `controller-render-draft` RESTAction via snowplow `/call` as the person, and deletes the ConfigMap.

- `/call` errors are named: 403 → RBAC, 5xx → snowplow/server, 404 → missing RESTAction.
- An unreadable sandbox ConfigMap is reported as unavailable, not a controller problem.
- Publish arms only when the render produced CRDs and zero problems.
- `oasgen-render` missing, a portal without the RESTAction, or a refused write is stated plainly and leaves Publish unarmed.
- Rendered shows each generated CRD's create form; specs nested more than 12 levels deep are flagged.
- `CONTROLLER_PREVIEW_UNAVAILABLE` is removed.

#### Generic composer host and routing (T4)

`ComposerHost` is extracted as a shared host for all Builders: it holds the draft, owns the header (save indicator, Preview/Publish/Undo/Close), handles publish and resume, and mounts the plugins the Builder names from the registry.

- Routes are now generated one-per-Builder from the registry (`builderRoutes`), replacing the previous static `/portal-builder/compose` and `/blueprint-builder/compose` entries at the same URLs.
- A Builder claiming a duplicate route, name, draft kind, or publish verb is refused at registry load; duplicate kinds mean neither Builder holds drafts, which would otherwise silently drop saves.
- A chart held before the composer mounts is now replayed correctly; previously, placement and edges were planned against an empty draft until the next broadcast.

#### Draft records (T3)

Draft-kind handling is deny-by-default: the store, file-bus, and preview-surface claim accept a kind only when this build has a plugin for it **and** a loaded Builder declares it.

- Controller drafts autosave as `draft-controller-<owner>-<slug>`, flush before render, resume, survive discard while held, flip `draft-previewed` on Preview, and clear it on edit.

### CI fix

Snapshot tests masked the save indicator's local wall-clock time (`Saved · HH:MM`) so they pass under any timezone.


## 1.6.83 — 2026-09-30

## 1.6.83

### Secret field handling in Forms

Fields marked `format: password` or `writeOnly: true` in a Form schema are now treated as secrets end-to-end:

- **Never sent to `/jq`**: any `payloadToOverride` expression that names a secret field, reads the whole form (bare `.`, `..`, `getpath`, interpolation, etc.), or reaches a secret indirectly is refused in the browser before any network request. The refused expression is identified by name. Expressions that do not touch secrets continue to work and produce byte-identical `/jq` requests.
- **Never pre-filled**: secret fields are not populated from schema defaults, `initialValues`, refetch, saved drafts, or Autopilot drafts, and are excluded from the Autopilot field inventory.
- **Masked everywhere**: rendered as password inputs; shown as `••••••` in the review step; blast-radius confirm masks `Secret` `data`/`stringData` values (keys are kept); toasts and audit records are scrubbed of secret values, including JSON-escaped variants and short tokens appearing as whole quoted tokens.
- **Response trimming**: success/error/navigate templates receive only `apiVersion/kind/metadata/status/reason/code` from the response — never `spec`, a full `Status` message, or `details`; any `Secret`'s `data`/`stringData` is stripped.
- **Composable Forms**: a child `Input` with `type: 'password'` registers itself with the parent Form and inherits all secret guarantees.

`buildPayload` has moved to `hooks/buildPayload.ts` (re-exported from its previous location; no call-site changes required).

Known gaps tracked in #425 (N3, N6, N8).

### Builder-driven composer engine (headless, T2)

The composer engine is now driven by Builder CRs rather than hard-coded conditionals:

- `builderRegistry` is the single dispatch point for resolving a Builder by draft kind, route, name, or verb. When multiple Builders match the same key, the registry reports a conflict and denies the operation.
- `publishDraft` consolidates the former `kogPublishDispatch` module; publish routing reads `spec.publish.builder`, `spec.targetKey`, and `spec.templateKey` from the Builder.
- Draft display names, lint rules, verb gating, summarizer dispatch, and preview ownership all resolve through the registry.
- A verb now publishes only if it is in the known publish-verb set **and** the Builder allows it — previously any verb in `verbs.allowed` could route to the publish form.
- `kogPublishDispatch.ts` has been deleted; its logic is in `publishDraft.ts`.


## 1.6.82 — 2026-09-30

## 1.6.82

### Controller Builder kernels (no UI yet)

Five pure-logic modules land in `ui/src/pages/ControllerComposer/` as the data layer for the upcoming Controller Builder UI (T7):

- **oasImport** — parses OpenAPI 3.x JSON/YAML (including multi-document YAML streams), trims to selected paths with transitive `#/components` refs, enforces `BLUEPRINT_DRAFT_MAX_BYTES`, and supports the security schemes oasgen emits (basic/bearer/header apiKey; oauth2/openIdConnect skipped).
- **paletteModel** — groups parsed operations by first path segment with filtering support.
- **operationMapping** — infers HTTP verbs from path shape, surfaces conflicts without auto-resolving them, accepts per-operation overrides, and suggests identifier/status-field candidates and `fieldMapping` pairings (e.g. `petId ↔ id`).
- **restDefinitionBuild** — assembles an oasgen 0.23.0 `RestDefinition` and validates it against the schema introduced in #419 plus an OAS cross-check.
- **immutableDiff** — compares the six CEL-immutable fields against a published `RestDefinition` to surface required replacements before apply.

All five modules ship with full test coverage including the real Swagger Petstore v3 spec and github-provider-kog fixtures.

### Builder CRD and plugin registry

A new `Builder` custom resource (`builders.templates.krateo.io/v1alpha1`) is added in `helm/frontend-crds/templates/builders/Builder.yaml`. It declares configuration and names the code plugins the frontend ships. Key design points:

- Strict schema: no `preserve-unknown`, no `default:`, one CEL rule (a render preview must name its `RESTAction`).
- Lives outside every `*.crd.yaml` glob so it is invisible to the widgets palette, widget generator, and drift gate.
- `ui/src/builders/pluginRegistry.ts` provides a name → implementation map (palette, canvas, inspector, parser, summariser, lint, gate). Unknown names return a refusal sentence rather than throwing.
- `ui/src/builders/builderSpec.ts` is the typed mirror of the CRD with a non-throwing parser.
- Fixtures for the Portal Builder and Blueprint Builder are held by tests against both the CRD and the constants the composers currently hardcode.
- Architecture decision recorded in `docs/adr/0001-builders-as-crs.md`.

### KOG RestDefinition validator updated to oasgen 0.23.0

The `kogMapping` validator was targeting oasgen-provider 0.8.1; the live cluster (krateo-057) runs 0.23.0. The validator now follows the 0.23.0 CRD schema: `fieldMapping` (anchors, `valueMapping`, `resolver`), `request`/`responseTransform` and `notFoundBody` jq programs, `async` (`operationRef`, `poll`, `{handleParam}` token), `continuationToken` pagination, `headers`/`queries`, status-code lists, `compareScope`, and `observe`/`create`/`update`/`deleteApiRef` delegations with their CEL rules. Unknown keys are rejected at every level. Schema split into `kogRestDefSchema.ts` and `kogRestDefVerbs.ts` to keep `kogMapping.ts` under the line-count limit.


## 1.6.81 — 2026-09-30

## 1.6.81

### Composer — Data binding

The "Use one that exists" picker in the Data modal now shows RESTActions that belong to the current draft, listed first under an **"In this draft"** group, before the cluster-wide list. Previously only cluster RESTActions were offered, so a second widget on the same page could not be bound to a RESTAction that had just been authored in the same draft session.

When picking a draft RESTAction, the template row pre-selects the widget's own data field (`data` for a PieChart, `dataSource` for a Table) and pre-populates the kind's widgetData paths, reducing the binding to a single field and expression.

### Composer — Create widget form (SchemaFields)

Arrays of objects with declared sub-fields are now rendered as an `antd` Form.List — one card per row — instead of being collapsed into a raw JSON textarea. This means:

- **Table** `columns` and **Breadcrumb** `items` are editable row-by-row in the create form.
- Maps with a typed value (`additionalProperties`) render as key → value rows.
- The form labels a row that is missing a required sub-field by name.

**PieChart** `colorMap` is now offered as key → palette-name rows, with colour names drawn from the theme token table.


## 1.6.80 — 2026-09-30

## 1.6.80

### Bug fixes

- **Charts no longer stay blank after data arrives late.** `PieChart` and `LineChart` show a placeholder while they have no data, which meant the measured container did not exist at mount. `useMeasuredWidth` attached its `ResizeObserver` only once at mount, so the observer never fired, the width stayed 0, and the chart remained empty even after its data loaded. This was reproducible in Portal Builder: binding a pod-sizing pie chart to a Snowplow data source yielded four resolved slices but a blank canvas. The hook now uses a callback ref and attaches the observer whenever the element appears, so late-mounting containers are handled correctly.


## 1.6.79 — 2026-09-30

### Bug fixes

- **Autopilot:** The delegation label and its brief no longer run together as one word. In the live-activity row, the label now carries a right margin so there is visible space between it and the adjacent mono brief (e.g. "frontend-agent" and "Build a page…" are correctly separated).


## 1.6.78 — 2026-09-29

## 1.6.78

### Portal Builder — live preview fixes

**"Not found" flash on edit.** Editing a page deleted every widget name and re-posted it, causing a brief window where widgets showed "Not found" cards. Writes now use merge-PATCH for existing names, POST for new ones, and DELETE only for names that were removed — in that order. A POST that hits an orphan (409) falls back to PATCH; a PATCH that finds the object gone (404) falls back to POST.

**RESTActions appeared as layout nodes on the canvas.** The object tree was emitting RESTActions as root nodes, so the canvas rendered them as layout boxes. They now appear attached to the widget that reads them (`dataSource` on the data tag). This also prevents a RESTAction that shares a name with a widget from shadowing that widget.

**First row of a virtual table was clipped.** When a table had 100 or more rows, the virtual list's scroll-jump correction opened the list scrolled down past the first row. The row height estimate now accounts for wrapped cells. Non-virtual tables are unaffected.

**PageComposer result pane collapsed when opening Files.** At full width the result pane was given a zero flex-basis, shrinking the Layout canvas to a thin strip. Fixed with an explicit `flex-basis`.

### Portal Builder — accurate UI labels

**Canvas tag showed "only" when it shouldn't.** The container tag printed `"<type> only"` for any non-empty `allowedResources` list, including lists the composer builds dynamically as children are placed. The tag now shows the restriction only when the page author declared it.

**Publish form described Autopilot involvement on a manual publish.** The form said "Autopilot pushes to a branch" regardless of who initiated the publish. It now distinguishes between a person's Publish action and an Autopilot-initiated one. The branch/change-request sentence is no longer duplicated.

**Preview strip showed wrong publish target.** The strip said "Publishes to portal" while the form proposed the page's own repository. The strip now reads the page slug the same way `publishDraft` does.

**Blue and geekblue tags failed contrast in dark theme.** `geekblue` rendered at 4.16:1 (below WCAG AA). The dark theme now seeds those antd colour ramps from `colorDark`, reaching 7.16:1 and 7.91:1. Light theme is unchanged.

### Autopilot — draft summary includes data sources

The object tree no longer lists RESTActions as nodes, which caused the agent's `DraftSummary` to lose visibility of which data source backs each widget and to miss orphan RESTActions. `DraftNodeSummary` now carries a `dataSource` field, and a new `dataSources` section in `DraftSummary` lists every RESTAction in the draft alongside the widgets that read it (cap: 20, with a `dataSourcesTruncated` flag). The draft fingerprint includes this list, so rebinding a widget triggers a re-send.


## 1.6.77 — 2026-09-29

## 1.6.77

### Bug fixes

- **Autopilot:** In the live-activity row, a delegation's label (e.g. "asking core-provider-agent") was being squeezed to a single character wide when placed next to a long request brief. The label is now fixed-width and no longer shrinks; the request text takes the remaining space and wraps when the rail is narrow.


## 1.6.76 — 2026-09-29

### Bug fixes

- **Drafts:** A draft is now attributed to an Autopilot thread only when Autopilot actually changed it. Previously, autosave latched the active rail thread on a draft's first save regardless of what triggered it, so a fully hand-composed chart was incorrectly labelled as an "Autopilot thread" and showed a misleading "Autopilot's thread is re-linked" resume banner. Now the Autopilot thread is recorded only when an agent proposal (compose, chart, `previewBlueprint`, or `previewPage`) edits the held draft; hand-composed drafts carry no thread attribution.


## 1.6.75 — 2026-09-29

### Bug fixes

**Listy: keyboard activation inside navigable rows now reaches the control** — the row's Enter/Space handler was intercepting key events from any element inside the row, not just the row itself. This caused Enter on a row-actions kebab (⋮) to navigate the row instead of opening the menu, and Enter on a card action button to navigate instead of running the action. The row now checks `event.target === currentTarget` before handling, so controls inside default, tree, card, and rich row variants all receive their own key events correctly.


## 1.6.74 — 2026-09-29

## 1.6.74

### Draft resume and autosave

Drafts are now autosaved to a ConfigMap in the preview sandbox while you work (debounced ~2 s). A closed or crashed tab loses at most the last ~2 s of edits. Composer headers show **Saving…**, **Saved · HH:MM**, or **Not saved — \<reason\>**.

Both the Blueprint Composer and the Page Composer accept a `?resume=<record-name>` query parameter to restore a previously saved draft. Undo history starts at the restored tree; Publish re-arms only when the rendered hash matches the restored tree.

Closing a draft no longer discards it — a pending save is flushed on close and the record is preserved. The close-confirm dialog now says the draft stays saved when a record exists; the discard warning is shown only when there is no record.

**Legacy page drafts** stored in the old (shared-name) format can be migrated in-place via `?adopt=<page-slug-root>` on the Page Composer, or deleted via `?discard-legacy=<root>` (requires the blast-radius confirmation).

> **Chart update required.** The sandbox author Role's ConfigMap RBAC rule gains `update` and `patch` verbs. Apply the updated Helm chart before using autosave.

### Bug fix: concurrent page previews no longer overwrite each other

Two users previewing the same page slug previously wrote to identically-named sandbox objects, so the pre-apply sweep or a 409 reclaim could delete a colleague's live preview. Every sandbox draft name now includes an 8-hex owner tag derived from the authenticated user, making names per-user and collision-free.

### Listy: row actions as inline buttons

`itemTemplate.rowActionsDisplay` accepts a new value `'buttons'`. When set, a row's actions are rendered as Ant Design Buttons at the end of the row (first action primary, subsequent ones default, `danger` entries styled danger) instead of the default kebab menu. Omitting the field or setting it to `'menu'` is unchanged. The Listy CRD and TypeScript types are updated accordingly (requires krateoctl ≥ 0.8.9 for CRD drift checks).


## 1.6.71 — 2026-09-28

## 1.6.71

### Blueprint Preview — gate stand-ins and lookup reporting

Chart preview now renders gated resources correctly. Previously, the preview rendered nothing behind a generated gate because the render service is client-only and every dependency lookup came back empty — a Deployment gated on a ConfigMap would preview as the ConfigMap alone, and image placeholders first appeared only after deployment to the cluster.

A new `previewStubs.ts` module builds one stand-in per resource kind that any graph edge depends on, shaped to satisfy each gate's readiness check:

- `readyWhen` field or condition gates
- Composition `Ready+Synced` gates
- Native kind kstatus rules
- Ready `Service` / `Endpoints` gates

Stand-ins are forwarded to both transports as `lookupStubs`. The render service's lookup report is surfaced in two places: under **Source** and in the **Preview verdict**, listing which gates were opened with stand-ins and which remained closed.

Published charts (no descriptor) receive no stubs. Services that predate the `lookupStubs` field ignore it gracefully.


## 1.6.62 — 2026-09-26

## 1.6.62

### Bug fixes

- **DependencyGraph**: graph canvases are no longer spurious Tab stops. G6 sets `tabIndex=1` on every canvas layer, which placed four unnamed, invisible focusable elements ahead of the page navigation in the Tab order (WCAG 2.4.3, 2.4.7, 4.1.2). `DependencyGraph` now removes all canvas layers from the Tab order and accessibility tree on creation and after every canvas reinitialisation (`aftercanvasinit`, `afterrender`, `afterrendererchange`). Keyboard focus now reaches the node cards directly.


## 1.6.61 — 2026-09-26

## 1.6.61

### Deployment note

Install `frontend` and `frontend-crds` together before merging portal S11c. Until the updated FlowChart CRD is live, snowplow rejects resolved widgets that carry the new `variant` field.

---

### FlowChart — architecture variant (#372)

`FlowChart` gains a `widgetData.variant` field (`resource`, the existing default, or `architecture`). The architecture variant draws a composition's declared resources as a topology with live state from the portal's `composition-architecture` RESTAction. Each node renders one of six states: `done` (neutral), `waiting` (primary border), `withheld` (dashed, faded), and `unreadable`/`unavailable`/`unknown` (muted with a detail line). A red exception dot appears on `NotSynced` or `NotReady`, with `label: reason — message` in a tooltip. The canvas is keyboard-accessible: Tab walks all cards, each panning into view; focus opens the exception tooltip, Escape closes it. Contrast on withheld cards meets AA (≥4.5:1 in both themes).

`FlowChart.schema.json`, `FlowChart.type.d.ts`, the CRD, and `widgetKinds.generated.ts` are all updated in this release.

`Row` now returns null instead of an empty div when all items are absent or denied, so a topology section backed by an empty item list collapses rather than leaving a gap.

### Blueprint composer — node naming and graph block (S11a, #373)

Each architecture descriptor now carries a `name` field: the bare Helm pipeline that the template's `metadata.name` evaluates to. A `krateo:graph` block is compiled into the architecture ConfigMap template, resolving each node's name, state conditions, and `forEach` range at `helm template` time so the composition-detail page can match nodes to live objects.

Five new lint rules block Preview (and therefore Publish) when names are invalid:

- **L1** every sequenced node must have a name
- **L2** the descriptor's `chart` must match `Chart.yaml`'s name
- **L3** the graph block must be present and match what the descriptor compiles to
- **L4** a node's name must equal its template's `metadata.name`
- **L5** no two sequenced nodes may share a name

The graph block regenerates automatically on every save (Chart files, Undo, Start, the composer). A `template "x" .` name expression is refused; use `include "x" .` instead.

### Blueprint composer — palette, placing, and form editor (S4a, #374)

Three new screens in the blueprint composer:

**Palette (screen 4):** Browse available kinds fetched from the portal's `blueprint-palette` RESTAction. Kinds are grouped by API group; native kinds (Deployment, StatefulSet, etc.) are a fixed table. A 403 or missing config shows an inline message rather than blocking the whole pane. Filtering or folding a group clears any placement error under it.

**Placing (screen 5):** Selecting a kind from the palette adds a node to the canvas and generates a template. The template is seeded from the CRD's required spec fields at the served version. One CRD read at a time is enforced; a 15-second timeout surfaces as a note rather than a silent failure. A placement is tied to the draft it was made on and is dropped if the draft is replaced before the read completes.

**Form editor (screen 10):** A 1180px drawer for editing the node's schema JSON, with inline problem markers from the lint's findings. "Fix it for me" patches individual problems; "Add a field" appends a new one. An open edit locks the schema until applied or cancelled; a write by another action (palette placement, Undo) is refused in words rather than silently overwritten. The field `global` is reserved; a declared global that conflicts with CDC's object shape is refused.


## 1.6.60 — 2026-09-25

## 1.6.60

### Blueprint publish chain: registration, seeding, and one repo per artifact

This release completes the frontend side of the blueprint publish chain. Before this change, a blueprint could be composed, previewed, published, and merged — and still never be installable: no `CompositionDefinition` was written for it, its repository was not seeded with a release workflow, and the publish form defaulted new artifacts into the previous artifact's repository.

**Registration.** Both the blueprint builder and the page-set builder now commit a `blueprintCompositionDefinition` file at publish time, alongside the existing `ociChartLocation`. The version in that file is taken from `Chart.yaml` — so merging the change request releases exactly that version. Owner values are now lower-cased to match GHCR path requirements; `ociChartLocation` also lower-cases, so the composer shows the real chart URL.

**Seeding.** A new environment variable `AUTOPILOT_BLUEPRINT_BUILDER_TEMPLATE` controls the scaffold template for blueprint publishes. Both builder types now default to `krateo-blueprints/builder-scaffold`, a chart-free and CD-free scaffold. The previous portal-builder template injected its own example chart and CD pipeline into every page-set repository; those are gone. The scaffold must exist before deploying this version — see the configuration notes below.

**One repository per artifact.** The publish form now prefills the repository field with the artifact's slug and, when a template is configured, refuses any other value — both in the form as the user types and in `buildClaimPublish`. This prevents accidentally folding a new artifact into an existing repository.

**Seed branch isolation.** Blueprint publishes now send the scaffold and chart files into a `builder/<slug>` branch rather than directly onto `main`. A new repository's `main` stays README-only until the change request is merged; the merge push brings in the release workflow and publishes the exact version from `Chart.yaml`.

**Generated values schemas declare `global`.** `pageValuesSchema` and `kogValuesSchema` previously closed their root (`additionalProperties: false`) without declaring `properties.global`. `composition-dynamic-controller` injects a top-level `global` block into every render's values, so Helm rejected it and no pages were created — even though the publish, merge, release, and `Register` steps all succeeded. Both schemas now declare `global` as an open property under the closed root.

**E6 lint check.** A blueprint whose `values.schema.json` closes its root without declaring `properties.global` is now refused at publish time with an explanation. Page-set schemas are generated (not authored) and are not subject to this check.

### Configuration

- `AUTOPILOT_BLUEPRINT_BUILDER_TEMPLATE` — new optional key; defaults to `krateo-blueprints/builder-scaffold`. On a self-hosted SCM, mirror that repository at the same slug or set both template keys to `""`, otherwise every publish will wait on a failing clone.
- `AUTOPILOT_GIT_HOST` — the template URL is built by joining the template slug to this host. Ensure `krateo-blueprints/builder-scaffold` exists on the configured host before deploying.
- `values.schema.json` regenerated; run `scripts/gen-config-schema.py` if you maintain a derived schema.


## 1.6.59 — 2026-09-25

## 1.6.59

### Blueprint Composer page (`/blueprint-builder/compose`)

The Blueprint Composer is now live at `/blueprint-builder/compose`. It mirrors the Page Composer for chart drafts: start a chart, view its architecture as a dependency graph, step through derived states, inspect each resource, preview the chart, and publish — without Autopilot in the loop. The page fetches nothing directly; all reads go through the provider over snowplow `/call`.

State coverage: no draft open (Start modal), a held page draft (parked with a link to Portal Builder), and a held chart (header, lint problems, Architecture pane, side panels, Chart files, and Source).

### Blueprints are now render-gated

Any write to a held chart draft forgets its render arming; only a successful render re-arms it. Publish is off until a preview runs on the current files. Pages stay lint-gated. An unconfigured render service no longer arms a chart that was never rendered.

### Chart and page name limit tightened to 36 characters

The `publish-<name>` claim core-provider's admission policy accepts is capped at 44 characters, so any name over 36 would reach the last step of Publish and fail. Names over 36 are now refused at Start (for new charts and pages) and at Publish before the destination is asked. Existing charts with longer names remain openable and previewable; only publishing is blocked.

### Bug fixes

- **Kubernetes YAML booleans in chart names**: a chart named `on`, `off`, `yes`, `no`, `true`, `false`, or `null` wrote an unquoted YAML value that Kubernetes read as a boolean/null, failing the architecture ConfigMap apply. The value is now written quoted.
- **CRD plural overflow**: a 63-character dash-free chart name generated a 64-character CRD plural, refused by the API server. The Kind length cap is now computed per-Kind from flect's actual plural-growth rules (not a flat +3), accepting names like `aws-sagemaker-notebookinstancelifecycleconfig` while refusing only names that truly overflow.
- **Object prototype keys as resource IDs**: a resource with an id such as `constructor` or `toString` read `Object.prototype` through plain key lookups, producing `NaN` levels and an empty stepper. Lookups now go through a `Map`; `__proto__` is refused as an id.
- **Graph handle stayed null**: `graphRef` was never filled because `BaseGraph` sets its forwarded ref before the G6 graph is created. The handle now comes from `onInit` and is cleared on `beforedestroy`.
- **Light/dark flip re-laid the graph**: changing theme re-ran dagre and autoFit, losing pan and zoom. The palette is now read without being a reactive dependency; a flip repaints with `setEdge + draw` only.
- **Descriptor lint could throw**: `parseArchitecture` threw on malformed `dependsOn` values, escaping the store write after the tree was replaced — leaving a draft armed-but-unrendered and breaking subsequent draft-bus answers. The lint now reports an unreadable descriptor instead of throwing.
- **Arming outlived its draft**: the render gate is keyed by chart name, so renaming, replacing, or discarding a chart left the old name armed. The store forgets the old name whenever the held draft changes identity.
- **Chart.yaml name read inconsistently**: the lint and the gate used different regexes; `name:\n  pg-app` (valid YAML) passed one but not the other. Both now use a single YAML reader.
- **Page-set slug must start with a letter**: a digit-led slug could never create its CRD (CompositionDefinition registration). The page Start modal now refuses it at the field.


## 1.6.58 — 2026-09-25

### 1.6.58

#### Fix: 1.6.57 Helm charts were not published

The `frontend` and `frontend-crds` charts from 1.6.57 were never pushed to GHCR. A `Chart.yaml` inside a test fixture (`builder-publish`) was picked up by the org release workflow, packaged as a spurious `builder-publish` chart, and rejected with a 403. The job exited at that point — before publishing the real charts.

The fixture's `Chart.yaml` has been removed (a `README.md` now explains why it is absent). A new test (`chartsOnlyUnderHelm.test.ts`) fails the build if any `Chart.yaml` is found outside `helm/`, preventing the same class of breakage in future releases.

**No action required** — the 1.6.57 image shipped correctly; only its charts were missing. Re-publishing is handled by the release pipeline for 1.6.58.


## 1.6.57 — 2026-09-25

## 1.6.57

### Breaking

- **`AUTOPILOT_PUBLISH_VIA_GIT_PROVIDER` config key removed.** The legacy GitHub publish path is gone. Any install that still sets this key in chart values is unaffected (the config block accepts unknown keys), but the feature it gated no longer exists.
- **`$fileContent` substitution removed.** An apply-set carrying the token is now refused by name, pointing callers at `publishBlueprint` / `publishPage` / `publishRestDef` instead.
- **`github.krateo.io` gitrefs / repocontents / pullrequests are permanently blocked from `applyResourceSet`.** A model-emitted or hand-written set targeting those kinds is refused with an explicit denial.

### Publish path consolidated (#367)

The git-provider publish path now posts a single `BuilderPublish` claim regardless of chart size. The previous limit of ten files per publish (inherited from the write-set cap `MAX_APPLY_SET_OPS`) is removed; a blueprint with `architecture.yaml` and pod-sizing templates no longer hits the ceiling. The legacy GitHub path — `pagePublish.ts`, `blueprintPublish.ts`, `buildKogPublishAsPrOps` — is deleted. The autopilot prompt and the blueprint gate are updated to match: recovery nudges now describe the claim path, not git object fan-out, and the model-facing verb contract drops `configurationRef` / `message` / `body`.

### Builder draft lifecycle fixes (#366)

Several defects in how held drafts are linted, routed, displayed, and discarded:

- **Lint-gated publish.** A blueprint draft is now linted on every write; a lint-dirty draft is refused at publish before the destination dialog. Previously, a hand edit that added a bad object default to `values.schema.json` could pass through and wedge the `CompositionDefinition` at `Ready=False`.
- **Discard is a real discard.** Closing a draft now drops it in the provider (gate arming, undo history, compose refusals, queued re-apply). Before this fix, files stayed publishable after close and every subsequent "Start a page" was silently refused.
- **Blueprint vs. page routing.** Previews carry a `builder` field; the page composer adopts only page previews and the drawer defers only those to it. A chart proposed on `/portal-builder/compose` is no longer silently dropped.
- **Concurrency: discard after failed apply.** A discard queued behind a failed or empty apply pass now runs and tears the sandbox down. Previously the apply loop left through `break` or `catch` without checking a pending discard flag.
- **Sandbox render deleted on discard** via the bridge's teardown session, serialised into the apply loop so it cannot race in-flight POSTs.

### Blueprint Composer: architecture file and gate extractor (#365)

Pure library modules, no UI or routes shipped yet:

- `architecture.ts` — parse, serialise, and derive a blueprint's dependency graph; packages it as a `ConfigMap` so it ships in the chart and renders per composition.
- `gateExtract.ts` — reads existing Helm templates and produces a gate descriptor (migration direction).
- `gateGen.ts` — takes a descriptor and writes a `krateo:gate` block into templates (authoring direction); never touches unmarked lookups.

The extractor validates its model against the real `builder-publish` chart: five ordering states, six lookup classes (dependency, preflight, capability, self, shim, support), zero unclassified.


## 1.6.56 — 2026-09-24

### Bug fixes

**Preview: previewing the same draft twice destroyed the live render** (`previewPageV2.ts`)

A second "Preview page" of an unchanged draft produced a 409 conflict on the objects the first preview had just created. The failure path then tore down those drafts, removing the "Rendered (live)" tab. This happened because the pre-apply sweep deleted the conflicting names before a POST, but `dispatchBestEffort` discarded the per-op result, so a refused DELETE was indistinguishable from a successful one — the sweep appeared to succeed, the same name was POSTed again, and the 409 triggered the teardown.

Two changes fix this:

- `dispatchSilent` now returns the operation results so the caller can act on a failed sweep rather than assume success.
- On a 409, the apply now reclaims the name: delete it, confirm the delete succeeded, then retry the create once. A 409 that survives its own delete is treated as a distinct fault and surfaces rather than retrying further.

Three tests were added covering: reclaim-then-succeed, a non-409 failure that must not be retried, and a 409 whose DELETE is refused (which must still report the original "already exists" message).


## 1.6.55 — 2026-09-23

### Bug fixes

**Composer preview caption no longer refers to a drawer that doesn't exist** — when the live preview is embedded inline in the composer's split view, the caption previously ended with "Closing this drawer removes them", referring to a drawer control that isn't present in that context. The composer now shows a distinct caption that names "Close draft" rather than a drawer. The drawer's original wording is unchanged.


## 1.6.54 — 2026-09-23

## 1.6.54

### Bug fixes

**Autopilot:** `composeCreate` + `composeBind` in the same reply now both execute (#361).

The one-proposal-per-reply cap existed to prevent page-flash when two navigate actions fired back to back. That guard was applied to every verb, including compose verbs that edit the held draft and never navigate. The result: when the agent created a widget and then bound it to a data source in the same reply, the bind was always the second proposal and was silently dropped. The widget appeared on the page but with no data attached.

Compose proposals now run as an ordered sequence, awaited one at a time. All other verbs retain the single-action rule.


## 1.6.53 — 2026-09-23

## 1.6.53

### Bug fixes

**Autopilot: compose `create` + `bind` pairs now both execute**

When the autopilot agent authored a widget and immediately bound it to a data source, only the `create` directive ran — the `bind` was silently discarded. The one-proposal-per-reply cap existed to prevent page-flashing when two navigation actions arrived in the same reply, but compose verbs edit the held draft and navigate nothing, so the cap should never have applied to them.

The result was that a Table could be created but left unbound even when the agent's reply explicitly described — and believed it had performed — the binding step. No error was surfaced to either side.

Compose proposals now execute as an ordered sequence; everything else keeps the single-action rule. The fix is accompanied by six new tests, four of which fail against the previous flat cap.

`selectProposalsToRun` is co-located with `parseAutopilotDirectives` in `AutopilotProvider` rather than extracted to its own module, as it is directive-dispatch policy.


## 1.6.52 — 2026-09-23

## 1.6.52

### Bug fixes

**Builder:** The agent no longer places widgets left behind by a different draft. Previously, the placement check searched both the authoring namespace and the shared preview sandbox. Because the sandbox is scratch space rather than a catalogue, it could contain residual widgets from unrelated drafts — the agent would find them, report placing them, and add a widget wired to a data source nobody requested. The sandbox is now excluded from the search; the current draft's own widgets remain placeable via the held draft directly, and another draft's leftovers are refused.

Files changed: `PageComposer.tsx`, `PageComposer.agent.test.tsx`.


## 1.6.51 — 2026-09-23

## 1.6.51

### Bug fixes

**Widget placement timed out on every attempt (regression from 1.6.50)**

The placement validation introduced in 1.6.50 enumerated all widgets in both
namespaces — on a real cluster this took ~7 100 ms against a 4 000 ms budget,
so every placement silently failed with a misleading "no page composer is open"
message. The fix asks for the single widget being placed (one GET: ~111 ms when
it exists, ~58 ms when it does not). As a side effect, the error message is now
precise: a 404 means the widget does not exist; a 403 means access was denied.
Previously the listing could not distinguish the two and the refusal hedged both.

**Card header action overprinted card body content**

The `extraRefId` action was positioned relative to the full panel height, so on
taller cards it drifted down into the body. On the portal-builder card with a
four-step sequence (~200 px), the "Ask Autopilot" button rendered on top of the
last step and made it partially illegible. The containing block is now the card
header, not the panel. The action always stays in the title row regardless of
body height.

Visible side effect: on the alert-detail card the action shifts from
panel-centred to title-aligned. This is intentional — the previous behaviour is
only safe when the body is short.


## 1.6.50 — 2026-09-22

## 1.6.50

### Agent widget authoring

The builder agent can now **create** widgets of any kind, not only place widgets that already exist.

Previously the agent had three operations — move, addExisting, addContainer — none of which creates a widget. When asked to add a table or chart the agent reached for `addExisting`, named a widget that did not exist, and the page published cleanly with a hole in it. #353 turned that silent hole into a loud refusal; this release adds the missing capability so a refusal is not the final answer.

**New composer operations (builder):**

- `addWidget` — creates a widget of any kind inside a container, the same as a palette drop. LIST fields (`columns`, `data`, etc.) default to empty, matching the drop form, because widgetDataTemplate fills them from a RESTAction result.
- `bindData` — authors a RESTAction (or names an existing one), sets `apiRef`, and fills `widgetDataTemplate` / `resourcesRefsTemplate` — the agent's equivalent of the Data modal.

Both validate against the generated CRD table, so a new kind added to the chart is immediately authorable with no further code change. Placement is still enforced through `planAdd`, so the agent cannot put a child where a person could not drag one.

**New autopilot directives:**

- `composeAdd` extended with a `kind` field — when kind is present the directive unambiguously creates a widget, bypassing the place arm. The ambiguity-refusal message now names all three arms.
- `composeBind` — authors or names a RESTAction, sets `apiRef`, and fills data templates, wiring the autopilot agent's instructions to the new builder operations.

The compose logic was extracted to `composeAuthoring.ts` because `PageComposer` reached its 500-line cap. The new module is pure, making all proposal-evaluation logic testable without a DOM. A sweep test asserts all 44 widget kinds are authorable, preventing the kind list from going stale.


## 1.6.49 — 2026-09-22

## 1.6.49

### Bug fixes

**Agent could place widgets that don't exist on the cluster (#355)**

When the AI agent authored a page, it could insert a `resourcesRefs` entry naming a widget that had never been created, producing a draft that rendered zero rows with no error. A human author cannot do this — the palette and PlaceWidgetModal are constrained to real, listed widgets — but the agent accepted any string. The check now consults the same catalogue the palette uses, so both paths agree on what is placeable.

Two additional corrections came with this fix:

- The refusal wording was changed from "does not exist" to "not visible to you". The catalogue is scoped to the caller's RBAC and namespace, so an absent widget may be real but unreadable by the author; calling it imaginary was a false statement that would send someone hunting a non-existent bug.
- The check now looks in both the authoring namespace and the preview sandbox. A widget the agent just created lives in the sandbox, so a check limited to `authoringNamespace` would have refused the agent's own freshly-created widget — breaking the author-then-place flow the validation exists to protect.

**Widgets dropped into a container were invisible in the object tree (#354)**

Dropping a widget (e.g. a Table) into a container (e.g. a Row) would draw correctly on the canvas but the widget would not appear in the object tree panel. With no row in the tree, the Data action, Move, and Remove controls were unreachable. The cause was `defaultExpandAll`, an uncontrolled antd prop that is read only at first mount; all nodes added after mount landed under collapsed parents that antd does not render into the DOM. The tree is now fully controlled, seeded with all existing keys and expanded to reveal ancestors of any newly added node. Deliberate collapses are preserved across subsequent edits.


## 1.6.48 — 2026-09-22

## 1.6.48

### Bug fixes

**Dropping fourteen widget kinds no longer fails with a missing-field error.**
Table, BarChart, LineChart, PieChart, FlowChart, Breadcrumb, ButtonGroup, Checkbox, Descriptions, Filters, Menu, Radio, Select, and Steps all have required CRD fields whose schema type is `array`. The drop form treated an untouched array field as missing and refused with "‹Kind› requires ‹field› — the CRD rejects it without them". The only workaround was adding a tag and deleting it, leaving the `[]` that the form now writes automatically.

The fix writes `[]` for required array fields that the author has not filled in, which satisfies the CRD. Required scalar fields (blank strings, etc.) are still validated and refused by name. The check is generated from the CRD table rather than a hardcoded list, so future required array fields are covered automatically.


## 1.6.47 — 2026-09-22

## 1.6.47

### Bug fixes

- **Builder: RESTAction picker was always empty** — The "use one that exists" list in the Data modal silently discarded every RESTAction returned by the server. `listPlaceableByCategory` resolved each row's kind through `WIDGET_KINDS`, which only covers the forty-four widget types generated from `helm/frontend-crds`. RESTAction belongs to `templates.krateo.io` and is not in that table, so every row was dropped with no error shown — indistinguishable from an empty namespace. The plural is now passed as a parameter rather than looked up through the shared table: widget rows still resolve through the generated table; action rows use the fixed plural `restactions`. Covered by four new tests against a real listing response shape.


## 1.6.46 — 2026-09-22

## 1.6.46

### Bug fixes

**Data modal never opened in the page composer** (`ObjectTreePanel`). The modal's render guard required a resolved `namespace`, but page drafts intentionally store a templated namespace (`{{ include "page.tierNamespace" ... }}`) so that the published chart does not hardcode an authoring namespace. `draftNamespace()` returns `null` for any namespace containing `{{`, so the guard always failed — the button appeared, the click registered, and nothing rendered. The fix applies the same fallback already used elsewhere in the composer (`draftNamespace(files) ?? NEW_DRAFT_NAMESPACE`) and adds a mount-level test that exercises a real `pageDraftFiles` output rather than a hand-written fixture, ensuring the modal opens with its three surfaces and both `apiRef` routes.


## 1.6.45 — 2026-09-22

## 1.6.45

### Builder: RESTAction authoring and full data-binding UI

The Page Composer can now author the three fields that control what a widget does with its data source — `apiRef`, `widgetDataTemplate`, and `resourcesRefsTemplate` — all of which have been declared by every widget CRD all along but were previously inaccessible through the UI.

A **Data** action now appears on every drafted widget (not only containers). It opens a modal with three tabs:

- **apiRef** — choose a RESTAction already on the cluster (listed via the same `/list?category=actions` endpoint the widget palette uses, which returned 92 RESTActions on the dev cluster) or write a new one inline that will be published with the page.
- **widgetDataTemplate** — jq expressions, each mapped to a `forPath`, filling widget data fields. The `${ }` wrapper is added automatically if omitted, since omitting it causes the raw program text to appear as data rather than being evaluated.
- **resourcesRefsTemplate** — jq that generates a page's child resource references.

The previous `bind-data` shortcut continues to work and now represents one narrow path through the same mechanism (one API source, one template entry at `forPath: dataSource`). It is intentionally left in place for this release.

**What is validated:** duplicate RESTAction step names, forward/self `dependsOn` references, a full URL where an apiserver path is expected (the most common external-RA bug), two templates writing to the same `forPath`, a refs template with no `resource` field, an empty iterator. jq expressions and filters are deliberately not validated — the server quotes the failing token in its error response, and the preview already surfaces that message.

**YAML is edited line-by-line**, not round-tripped through a parser, so key ordering and any comments the author added in the Files tab are preserved.

44 new tests cover the two new modules; 344 composer tests pass; eslint at the existing baseline; tsc clean.

**Files changed:** `DataBindingModal.tsx` (new), `ObjectTreePanel.tsx`, `placeableWidgets.ts`, `restActionDraft.ts` (new), `restActionDraft.test.ts` (new) — 931 lines net added.


## 1.6.44 — 2026-09-22

## 1.6.44

### Builder

**bind-data now accepts jq expressions** (pipes, `if/then/else`, arithmetic, `join`, alternatives, etc.) that were previously rejected by the form validator.

The old validator refused anything beyond a simple path on the premise that authors would be left debugging blind. That premise was wrong: the server (snowplow) already returns precise error messages — quoting the bad query, naming the unexpected token, or naming the offending value for runtime faults — and `useWidgetQuery.readErrorDetail` already surfaces those messages in the live preview panel. Authors who write a bad expression see the server's own words immediately, so the blanket rejection provided no safety, only friction.

**What is still refused:** expressions that are structurally unbalanced (e.g. `1) } ], evil: (2`). The expression is interpolated inside a generated `(try ( … ) catch null)` wrapper; a balanced expression cannot escape that wrapper regardless of content, but an unbalanced one can rewrite the generated program. `isContainedExpression` counts delimiters outside string literals, honours backslash escapes, rejects control characters, and caps length. It makes no judgement about whether the jq is semantically correct — that is the server's job.

Typos in field names (`.metadata.nmae`) produce empty cells, not errors; that is the existing `try/catch + == null → ""` behaviour in the emitter, unchanged.

Test expectations are rewritten to match the new contract: pipes and functions are accepted, the six unbalanced shapes are refused by name.


## 1.6.43 — 2026-09-22

## 1.6.43

### Bug fixes

**Widget validation incorrectly rejected valid CRs** — The portal validated widget manifests against two separate schemas: the live cluster's CRD (via `validate_manifest`) and a co-located `<Kind>.schema.json` used by ajv with `additionalProperties: false`. The `allowedResources` property, declared in six container CRDs (Breadcrumb, Card, Descriptions, Filters, Form, Steps), was absent from all six co-located schemas. As a result, a widget the cluster accepted would be rejected by the portal with a spurious validation error, silently dropping the live preview and falling back to source-only display. The failure read as an agent authoring error when the agent was correct.

`allowedResources` has been added to all six co-located schemas, sourced from the CRD's own definition. The six CRDs and the generated `widgetKinds.generated.ts` have been regenerated to reflect the updated key ordering in the schemas (semantically identical — same 22 properties on Card, same 8 on Steps).

A new drift gate test (`schemaCrdDrift.test.ts`) now fails at build time if any closed co-located schema is missing a property its CRD declares, preventing this class of divergence from recurring.


## 1.6.42 — 2026-09-22

## 1.6.42

### Bug fixes

**Builder: concurrent preview applies no longer produce 409 conflicts** (`useDraftFileBuses.ts`)

When editing a draft, each change triggered a full apply cycle — DELETE existing objects, then POST the new ones. If two applies overlapped, the sweep from the second could race between the delete and create of the first, causing the API server to return a 409 (`already exists`). The affected apply was rolled back and the "Rendered (live)" tab disappeared from that drawer until a later apply succeeded. The issue self-healed, which made it easy to miss in normal use.

The fix introduces a lock-and-drain gate: a new apply arriving while one is in flight sets a pending flag instead of starting immediately. When the in-flight apply finishes, exactly one more apply runs against the final state at that moment — not one per intermediate edit. The initial apply at draft start goes through the same gate.


## 1.6.41 — 2026-09-22

## 1.6.41

### Bug fixes

**Builder: rendered pane now refetches after an apply** (#346, follow-up to #345)

After #345 made the sandbox serve the updated draft, the preview pane still displayed stale data. Widget queries are keyed on the fetched URL, and that URL never changed when an apply updated what the sandbox served — so the pane had no trigger to refetch. A query going stale is not the same as fetching; a mounted pane whose URL is unchanged will not re-request data on its own.

The fix invalidates the entire `['widgets']` query key after a successful apply, mirroring what widget write actions already do via `useHandleActions`. The full key (not just the page root) is invalidated because a page renders its children through their own queries — invalidating only the root would refresh the frame while leaving child widgets stale.

The invalidation is announced over a bus rather than called directly because `AutopilotProvider` is mounted outside `QueryClientProvider` in several test trees; calling `useQueryClient` there would have broken 8 test suites. `AppInitializer`, which already hosts the live-refresh subscription for the app, handles the bus event. Invalidation fires only on a resolved apply; a failed apply leaves the sandbox unchanged, so a refetch would return the same bytes.

Files changed: `App.tsx`, `previewApplied.ts` (new), `useDraftFileBuses.ts`, plus 2 new test files. 5 new tests; 1952 total pass; tsc clean.


## 1.6.40 — 2026-09-22

## 1.6.40

### Bug fixes

**Builder sandbox now reflects all draft edits, not just the initial seed** (`#345`)

The "Rendered (live)" preview was only ever accurate at the moment a draft was created. Any subsequent edit — dragging a widget onto the canvas, binding a data source, wiring a child into a container — updated the held draft store but never reached the preview sandbox. The sandbox silently served a stale page while the UI showed it as live.

The fix: every accepted draft write now schedules a debounced re-apply of the full held draft to the sandbox via the existing `previewLive` / `previewPage` path. The debounce (700 ms) coalesces the several writes that a single gesture produces so the sandbox is torn down and rebuilt once per interaction, not once per file touched. The timer is cleared on unmount to prevent a late-firing apply from writing into an already-closed sandbox.

Files changed: `pageDraft.ts`, `useDraftFileBuses.ts`, four new tests added and mutation-checked.


## 1.6.39 — 2026-09-21

## 1.6.39

### Builder

The canvas and preview pane now share the centre column of the Page Composer, split by a draggable divider. Previously the preview rendered below the entire builder row, which meant it was off-screen whenever the draft was short enough that the row did not fill the viewport — the common case for work in progress. The two panes are now visible simultaneously without scrolling, so edits and their rendered output are always on the same screen.

The divider is keyboard-operable (arrow keys nudge, Home/End snap to bounds) and is clamped so neither pane can be collapsed entirely. Each column scrolls independently; the document no longer scrolls. Below the narrow-viewport threshold the previous wrapping behaviour is preserved.

### Autopilot

Removed a redundant "executing" indicator from the Autopilot rail. While streaming, a yellow blinking caret appeared above the live-activity strip, which already shows its own yellow "working…" mark — two stacked indicators for the same state. The caret was removed; the live-activity mark remains. The surviving indicator is now guarded with `prefers-reduced-motion` so the indefinite blink stops for users who have requested reduced motion.


## 1.6.38 — 2026-09-21

## 1.6.38

### Builder / Page Composer fixes

Three visual defects in the composer, all visible during normal use:

- **Drag chip was illegible.** The chip shown while dragging a widget was 27px wide, translucent, and rendered directly over the label of the widget beneath it. It is now an opaque, elevated chip offset clear of the pointer, with the drop-target accent as its border.

- **Palette labels wrapped mid-word.** Kind names such as "ButtonGroup" and "PageHeader" broke across lines ("ButtonGrou" / "p"). Kind rows no longer wrap, and the plural badge is suppressed on kind rows — it could not fit alongside the full name and caused the name to truncate. Instance rows retain the plural. Filtering still matches on plural forms.

- **Objects count badge rendered red.** `<Badge color='default'>` fell through antd's preset-colour check with `default` as a CSS value (invalid, silently dropped), leaving the pill red. A red count beside "Objects" implies errors where there are none. It is now a neutral `<Tag>`, matching the adjacent "N data" tag. A new test in `designTokens.test.ts` fails if a status keyword is passed as a Badge or Tag colour, preventing the same regression.


## 1.6.37 — 2026-09-21

## 1.6.37

### Builder: live data binding extended to all widget kinds

Previously, binding an API response to a widget only worked for Tables. Any other kind that accepts live data (LineChart, BarChart, etc.) had to be hand-written in YAML after creation. The binding emitter now targets the correct array property for each kind, derived from the widget's CRD:

- Kinds with `dataSource` use that field; kinds with `data` use that; structural arrays (`items`, `allowedResources`) on containers are never filled with fetched rows.
- A kind that has neither is refused by name rather than silently emitting a no-op template.
- Chart data keys are emitted using column titles (quoted), not internal generated keys, so `xField` references in chart config resolve against names the author actually sees.
- Table output is unchanged.

Eleven new tests cover the target-field selection logic, container exclusion, refusal of unbound kinds, and title-quoting.

### Builder: named slots are now visible in the tree and canvas

Widgets with named single-child slots (`cover`, `extraRefId`, `content`, `header`, `footer`) were silently absent from the composer's tree and canvas view. A Card with a cover showed as an empty Card. The projection now surfaces these children.

Named-slot children are read-only in the current composer: move and remove operations refuse by name and direct the author to the Files tab. Drag-into-slot placement is not yet supported.

### Builder: three keyboard-drag bugs fixed

Keyboard dragging was advertised but non-functional:

1. `onKeyDown` was declared after `{...listeners}` on the drag handle, overwriting the sensor's own key handler — Space did nothing.
2. `setActivatorNodeRef` was never passed, so the sensor had no starting coordinates for a keyboard-initiated drag.
3. `collisionDetection` used `pointerWithin` only, which requires a pointer position; keyboard drags have none, so the drop target was always null.

All three are fixed. Full end-to-end keyboard drop is verified in a real browser only — jsdom's ResizeObserver stub prevents asserting `over` in the test harness.

The canvas drag announcements previously read internal opaque IDs aloud (e.g. `node:card-b:c:0`). Announcements now use human-readable names, and drop announcements do not prematurely claim success.


## 1.6.36 — 2026-09-21

## 1.6.36

### Builder / Page Composer

**Keyboard editing in the tree now works end-to-end.** Move-up/move-down and reparent operations in the Object Tree previously produced no feedback, no announcement, and destroyed focus after every action (activeElement became `body`, costing ~100 keystrokes to recover position). A live ARIA region now announces every outcome — successes and refusals — mounted unconditionally so it exists before its first message. Focus is restored by `aria-label` after each operation.

**Widget icons now cover the full palette.** The icon map covered 11 widget kinds while the palette offered 44. The 33 unrecognised kinds all rendered the same generic block glyph, implying distinctions that were not there. Every kind now has its own icon. A test asserts coverage against the generated kind set, so a kind added to the CRDs will fail the test rather than silently joining the undifferentiated rows.

**Palette discovery no longer requires a hand-maintained list.** Previously, placeable widgets were enumerated by a RESTAction in the portal chart (`page-composable`) with seven kinds hardcoded across eight API steps in a separate repository. Any kind missing from that list was absent from the palette with no error. The palette now queries snowplow's `/list?category=widgets` endpoint, which discovers all widget GVRs server-side and returns every instance the user may see across all 44 kinds. The `page-composable` resource in the portal chart can be deleted whenever that repo next releases; nothing here reads it and leaving it deployed is harmless.

**`generateBinding` returns the plural it actually emitted.** The call site had `resource: 'tables'` hardcoded. This was true by coincidence (the generator emits a Table), but a wrong plural renders nothing and reports nothing. The generator now returns the plural, making the correct value available by construction.

**Tooltip duplication on tree controls fixed.** A single `<Tooltip>` wrapped both the reparent and move-up buttons, so at most one received the tooltip text and the text was wrong for the other. Each button now has its own tooltip.

**Preview button added to the composer header.** The live render sits below the canvas; editing and then scrolling to check the result broke the feedback loop. A Preview button scrolls the render into view without rearranging the layout.

### Tests

**Flaky `act()` warnings from antd transition timers eliminated.** `@rc-component/util`'s `useDelayState` (used by Modal, Popconfirm, Collapse) schedules a `setTimeout` with no unmount cleanup. The timer could fire while a different test file was running, causing React to reach for a torn-down `window`. The failure attributed itself to whichever suite happened to be running at that moment and failed the run without failing any test. A setup-file guard now suppresses these callbacks in jsdom environments only.

**Empty-list test loop in the widget registry fixed.** The structural-kinds test iterated `STRUCTURAL_KINDS`, which is `[]`. The loop passed while asserting nothing. The empty set is now asserted directly.


## 1.6.35 — 2026-09-21

## 1.6.35

### Builder: create any widget kind, not only reference existing ones

The palette previously allowed creating five layout kinds (Flex, Row, Col, Card, Tabs) and could only reference widgets already present on the cluster. All other forty-four widget kinds were unreachable to the builder. This release removes that constraint.

**What changed:**

- **Palette now offers all 44 widget kinds** — eleven containers and thirty-three widgets — derived directly from the CRDs rather than maintained by hand. PageHeader, which the composer always treated as a leaf, is now correctly offered as a container.
- **New widgets can be created, not just referenced.** Dropping a new kind that has required `widgetData` fields opens a modal form so those fields can be filled before the resource is submitted. Without this gate, a missing required field would be rejected at publish — long after the gesture that caused it — with nothing connecting the two.
- **The form is the CRD schema.** Fields are named as the schema names them. Any future field added to a CRD appears in the form automatically; the drift gate (`--check` in CI) keeps the generated module in sync.
- **Widget kind data is derived at build time**, not discovered at runtime. The CRDs ship from this repository and are pinned to the same image version, so a runtime discovery call would ask a remote service for something compiled from local source.

### Builder: palette is now filterable

With the kind list growing to forty-four and instance counts reaching into the hundreds, the palette was not navigable. A single filter now narrows both the kind lists and the instance list simultaneously, matching on kind name and plural form. Existing widget instances are grouped by plural under a disclosure that opens only when the filter finds something inside it. Counts appear on every group heading.

### Fix: Files tab showed a stale snapshot, not the live draft

The Files tab read a one-shot `payload` built when the draft was first proposed. The canvas and the tree had already been moved to a separate live `files` state; the Files tab was not. As a result the tab labelled as the write set the publish confirmation acts on was the only view of the draft that was neither live nor authoritative. It now reads the same `files` the canvas and tree read.

### Fix: composer now supports undo

The composer had no undo. Two operations were silently irreversible: the first drop into a container permanently narrowed it, and Remove permanently orphaned a file. Undo is now implemented as whole-tree snapshots (the `{path: content}` map copied before each accepted mutation). It covers structural drags, file edits, the agent's compose edits, and Remove on the same footing. The stack clears when a new draft starts.

### Internal

- `widgetKinds.generated.ts` is now committed and verified by CI; a drift between it and the CRDs is a failing build.
- Fake timers added to modal tests to drain antd's transition timer, fixing a CI failure where 1,910 tests passed but the run exited non-zero due to a `window is not defined` error fired after jsdom teardown.


## 1.6.34 — 2026-09-21

## 1.6.34

### Builder: drag-and-drop rewritten (dnd-kit)

The canvas now uses [dnd-kit](https://dndkit.com/) instead of the browser's native HTML5 drag API. Four structural defects in the old implementation are fixed as a result:

- **Refusals were silent.** Native DnD requires `preventDefault` on `dragover` to allow a drop, so declining it (the correct way to block an illegal placement) meant the `drop` event never fired and the reason computed by `planAdd`/`planMove` could never surface. Every container is now a droppable; the kernel refuses, and the reason reaches the UI.
- **Touch did not work at all.** Native DnD does not fire on coarse pointers. The canvas was inert on tablets; tree controls were hidden behind `:hover`. `PointerSensor` covers mouse, trackpad, and touch.
- **No keyboard path existed.** The canvas and palette had no tab stops, no roles, and no aria labels. The widget kind label is now a real drag handle with `role`, `tabIndex`, and `aria-roledescription`.
- **The drag image occluded drop targets.** A translucent copy of the whole dragged subtree covered what it was being aimed at. A `DragOverlay` chip replaces it.

Also fixed in the same change:

- Drop gaps had a 3 px hit area; a 6 px aiming error silently changed "insert at position 1" into "append last". Gaps are now 24 px (WCAG 2.5.8); the visible ink remains 3 px and laid-out height is unchanged.
- Six destinations used to highlight simultaneously. The canvas now shows the legal set (faint tint) and the current target (ring) separately.
- The palette could measure at 16,793 px beside a 120 px canvas, making any widget below the fold impossible to drag. It now scrolls itself.

`resolveDrop` is a new pure function that separates "what does this finished gesture mean" from the DOM event handler. The kernel (`planAdd`, `planMove`, `canAccept`) is unchanged.

### Builder: container no longer locks after the first drop

Dragging a Row onto a blank page, then dragging a Card onto the same page, produced no result and no message. `placeChild` writes a widget's plural into `allowedResources` (required for CRD rendering), and `canAccept` honoured a non-empty list as a declaration of intent — so the composer's own side-effect became a constraint that blocked everything else.

Containers the composer creates now carry the annotation `krateo.io/allowed-resources: derived`. `canAccept` reads such a list as a description of what the container currently holds, not a restriction. Hand-written, chart-supplied, or agent-proposed CRs without the annotation are honoured as declarations, exactly as before.

### Builder: Remove now removes

Pressing Remove on a widget deleted the parent's reference but left the child's file in the held draft. `buildObjectTree` then drew the orphaned file as a page root — the removed widget reappeared on the canvas with no buttons, and it shipped in the next publish. A remove bus now exists alongside the existing add and edit buses; `removeFile` refuses an unknown path rather than succeeding vacuously. The operation is confirmed before executing (it was a bare `onClick`; it is a decision now). External widgets are never touched.

### Builder: agent context corrected

The page context reported each container's `allows` list to the agent. After the provenance fix above, that list is no longer enforced for composer-created containers, so reporting it would cause the agent to refuse a placement that a drag succeeds. Only authored lists are now reported.

### CI: 1,891 unit tests now run on every pull request

No workflow was executing any unit tests. A PR that broke every one showed all-green checks. A `test.yaml` job now calls `vitest run`. Alongside it, `ObjectTreePanel` is wrapped in the required `<AntdApp>` provider in the test harness — outside one, `App.useApp()` returns a stub whose `.warning` is `undefined`, causing every refusal path to throw a `TypeError` that escaped silently as an unhandled exception rather than a test failure. Production was not affected.


