# Web and JSX differential checklist

Reference sets: axe-core 4.14.1 `getRules()` (A) and eslint-plugin-jsx-a11y 6.10.2 `lib/rules` (J). Mapping by purpose, not identical algorithms or default presets. Use the checks below per applicable template, component and changed UI state. Inspect JSX callers, spreads, custom component mappings and polymorphic `as` props; resolve the rendered host element, DOM and AX result before concluding. Record evidence or unknown for dynamic values. No installation required.

Do not treat every rule as WCAG AA. Separate normative failures, optional AAA, best practices, deprecated and experimental signals. Use tool version, enabled rules and target standard when comparing. In axe these are deprecated: aria-roledescription, audio-caption, duplicate-id-active, duplicate-id, landmark-complementary-is-top-level. Experimental: css-orientation-lock, focus-order-semantics, hidden-content, p-as-heading, table-fake-caption, td-has-header. In JSX review legacy accessible-emoji, label-has-for and no-onchange by intent, not as universal prohibitions.

## Document, language and navigation

- Require a meaningful nonempty title, declared valid primary language and valid language changes; compare base languages of lang and xml:lang when both exist. Check the actual language too.
A: document-title html-has-lang html-lang-valid html-xml-lang-mismatch valid-lang
J: html-has-lang lang
- Check heading text, hierarchy, a clear main heading and visually styled pseudo-headings. A single H1 is a convention, not a universal WCAG requirement. Check bypass of repeated content; activate skip links with the keyboard and verify the destination exists and subsequent focus proceeds there.
A: empty-heading heading-order p-as-heading page-has-heading-one bypass skip-link
J: heading-has-content
- Inspect exposed landmarks per document. Check content outside regions, one visible main, repeated banner/main/contentinfo, inappropriate nesting of banner/main/contentinfo and complementary landmarks. Distinguish repeated regions by purpose/name; allow equivalent navigation sets and separate nested documents where appropriate.
A: region landmark-one-main landmark-banner-is-top-level landmark-complementary-is-top-level landmark-contentinfo-is-top-level landmark-main-is-top-level landmark-no-duplicate-banner landmark-no-duplicate-contentinfo landmark-no-duplicate-main landmark-unique
- Compare link names and destinations in context; flag empty, ambiguous or identical names with unrelated purposes. Check valid href and real navigation versus buttons disguised as anchors. In prose verify permanent non-color cues or adequate link-to-text differentiation plus hover/focus cues.
A: identical-links-same-purpose link-in-text-block link-name
J: anchor-ambiguous-text anchor-has-content anchor-is-valid
- Check frame names and unique descriptive titles. A frame containing reachable content must not be excluded by negative tabindex. Inspect each frame separately using permitted access; mark inaccessible cross-origin or untested frames unknown. Recheck hidden panels when revealed, not only the initial DOM.
A: frame-title frame-title-unique frame-focusable-content frame-tested hidden-content
J: iframe-has-title

## Names, relationships and controls

- Check computed names for buttons, input buttons, image submits, selects and summary toggles. Require persistent visible labels for form entry; trace label/control association in both directions including htmlFor, nesting, custom wrappers and computed IDs. Inspect multiple labels for confusion rather than automatically failing valid HTML. Check visible text is contained in the accessible name, not merely that both exist. Validate autocomplete tokens, order and applicability.
A: button-name input-button-name input-image-alt select-name summary-name label label-title-only form-field-multiple-labels label-content-name-mismatch autocomplete-valid
J: control-has-associated-label label-has-associated-control label-has-for autocomplete-valid
- Inspect ID collisions after repeated rendering, especially controls and targets of labels or ARIA references. Verify target resolution and practical impact. Generic duplicate IDs alone are not a WCAG 2.2 parsing failure.
A: duplicate-id duplicate-id-active duplicate-id-aria
- Check distinct, meaningful names on commands, dialogs/alertdialogs, inputs, meters, progress indicators, tabs, toggles, tooltips and tree items in all states. Check value updates separately.
A: aria-command-name aria-dialog-name aria-input-field-name aria-meter-name aria-progressbar-name aria-tab-name aria-toggle-field-name aria-tooltip-name aria-treeitem-name
- Validate role tokens, deprecated roles, permitted host-role combinations, supported attributes, spelling, types, enum/range and IDREF values. Check conditional/prohibited/required attributes against actual role and state, required parent/owned children in the exposed tree. Prefer native elements. Separate redundant roles from broken semantics. Check presentational conflicts with focus or global ARIA; never strip native behavior silently.
A: aria-allowed-attr aria-allowed-role aria-conditional-attr aria-deprecated-role aria-prohibited-attr aria-required-attr aria-required-children aria-required-parent aria-roles aria-valid-attr-value aria-valid-attr presentation-role-conflict
J: aria-props aria-proptypes aria-role aria-unsupported-elements no-interactive-element-to-noninteractive-role no-noninteractive-element-to-interactive-role no-redundant-roles prefer-tag-over-role role-has-required-aria-props role-supports-aria-props
- Check braille-specific labels and role descriptions have conventional equivalents; role descriptions need meaningful underlying semantics. Check body and ancestor aria-hidden, focusable descendants including those inside role=text, and active descendant ownership, visibility and focus on its controlling widget. Do not equate programmatic focus with sequential tab order.
A: aria-braille-equivalent aria-roledescription aria-hidden-body aria-hidden-focus aria-text
J: aria-activedescendant-has-tabindex no-aria-hidden-on-focusable

## Input and behavior

- Trace activation on static and noninteractive elements, nested controls, tab stops with no meaningful role, missing focus, positive tabindex, accesskey collisions, unexpected autofocus and reachability of scroll containers. Focusable children may make a container usable. Respect composite widgets with roving tabindex. Check pointer clicks and hover information have keyboard equivalents. Test change handlers for surprise submission/navigation, not mere presence. Prefer native controls over duplicate key handlers.
A: accesskeys focus-order-semantics nested-interactive scrollable-region-focusable tabindex
J: click-events-have-key-events interactive-supports-focus mouse-events-have-key-events no-access-key no-autofocus no-noninteractive-element-interactions no-noninteractive-tabindex no-onchange no-static-element-interactions tabindex-no-positive
- Inspect delayed refresh/redirect and user control, including delays below 20 hours and the stricter no-exception check separately. Check blinking, scrolling/marquee and autoplay sound over three seconds for stop/pause or independent volume. Do not fail silent autoplay under audio control alone.
A: meta-refresh meta-refresh-no-exceptions blink marquee no-autoplay-audio
J: no-distracting-elements

## Media and rendering

- Check purpose-specific alternatives for image maps and active areas, server-side map coordinate dependence, embedded objects, ARIA images, SVG and meaningful emoji. Verify decorative silence; flag needless adjacent repetition and redundant words such as “image of” only in context. For recorded media verify caption/transcript content and synchronization as applicable, not just track markup. An audio-only transcript may suffice without a captions track.
A: area-alt server-side-image-map object-alt role-img-alt svg-img-alt image-alt image-redundant-alt audio-caption video-caption
J: accessible-emoji alt-text img-redundant-alt media-has-caption
- Check measured AA contrast, separately AAA 7:1 normal/4.5:1 large where requested. Test orientation locks and viewport zoom restrictions, including advisory 500% zoom support. Override inline spacing: line height 1.5×, paragraph spacing 2×, letter spacing 0.12em, word spacing 0.16em; inspect clipping and loss of function. For targets under 24 CSS px check spacing with centered 24px diameter circles and equivalent, inline, user-agent and essential exceptions before reporting.
A: color-contrast color-contrast-enhanced css-orientation-lock meta-viewport meta-viewport-large avoid-inline-spacing target-size

## Structured content

- Inspect list parent/child relations in both directions: ul/ol and li, dl and ordered dt/dd groups. Allow valid wrappers for definition groups and permitted script/template nodes. Check exposed semantics after CSS or role overrides.
A: definition-list dlitem list listitem
- Distinguish data from layout tables. Check empty headers, fake captions in cells, repeated summary/caption, valid scope on th, header association for populated data cells and data belonging to headers. Resolve each ID in the headers attribute to a different th in the same table. Check row/column spans and grouped headers manually. Do not require explicit scope when associations are unambiguous.
A: empty-table-header scope-attr-valid table-duplicate-name table-fake-caption td-has-header td-headers-attr th-has-data-cells
J: scope