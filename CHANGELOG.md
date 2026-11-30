# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.11.4]
### Changes
- Compatibility: verified against WordPress 7.2 (Abilities API and REST API, no code changes required); readme `Tested up to` bumped to 7.2.

## [1.11.3]
### Fixes
- Translate row action: the **Translate** row action no longer disappears when every configured target language already has a translation. For multi-post adapters (Polylang, WPGlobus, WP Multilang) already-translated languages landed only in `$existing_languages`, never in `$missing_languages`, so the early `return` in `ListTableTranslation::add_row_actions()` fired and removed the action — the only per-row entry point to the picker dialog where the *Overwrite existing translation* control lives. The action now stays when at least one existing translation is present; the dialog reads `data-all-langs` / `data-existing-langs` for the overwrite gate, so an empty `data-langs` is fine. ([#20](https://github.com/SlyBase/wordpress-slytranslate/issues/20))

## [1.11.2]
### Fixes
- ACF Clone fields: cloned `text`, `textarea`, and `wysiwyg` fields are now translated correctly. `AcfFieldIntrospector::get_field_for_ref()` previously passed the combined reference key ACF Clone fields store in the hidden `_{meta_key}` entry (`field_clonekey_field_originalkey`) straight to `acf_get_field()`, which only accepts a single field key, so the lookup failed and the fields were silently skipped. The original field key (the part starting at the final `_field_`) is now extracted and looked up as a fallback. ([#18](https://github.com/SlyBase/wordpress-slytranslate/issues/18))

## [1.11.1]
### Changes
- Compatibility: verified against WordPress 7.1 on the production site (Abilities API `public`-flag unification, iframed post editor, jQuery UI 1.14.2, REST attachment changes) — ability registration and execution (`ai-translate/*`) confirmed working, no code changes required; readme `Tested up to` bumped to 7.1.

## [1.11.0]
### Features
- ACF blocks in Gutenberg: field data stored in the block-comment JSON of `acf/*` blocks (`attrs.data`) is now translated automatically, including repeater/group sub-keys (`slides_0_caption`). Short values are batched into a single AI call; the client translation workflow exposes ACF block fields as their own units (`acf_block:{path}:{key}`).
- ACF options pages: new MCP ability `ai-translate/translate-options` translates ACF fields on options pages (global content such as footer texts or CTAs). WPGlobus/WP Multilang write inline language markup; Polylang-style per-language storage is opt-in via the `slytranslate_acf_options_post_id` filter; TranslatePress reports `not_required` because its string table already covers option output.
- Meta-key exclusion list: new `slytranslate_meta_keys_exclude` option (whitespace-separated, also exposed through the `configure` ability as `meta_keys_exclude`) excludes keys from translation uniformly across manual, SEO-detected, and field-plugin-resolved keys. Implemented as a priority-5 callback on `slytranslate_translate_meta_key`, so third-party filters can still override it.
- Per-field opt-out in the ACF field editor: a new "Exclude from AI translation" toggle (`slytranslate_exclude`) in every ACF field definition skips that field during automatic translation.
- Structured field types: ACF `link` fields are now translated selectively — only the `title` sub-key is sent to the model, `url`/`target` are copied unchanged. Extensible via the new `slytranslate_meta_value_translation_spec` filter.
- Meta Box (metabox.io) support: `text`, `textarea`, and `wysiwyg` fields are detected via the field registry and translated automatically (filter: `slytranslate_metabox_translatable_field_types`).
- Pods support: `text`, `paragraph`, and `wysiwyg` fields are detected via the pod definition and translated automatically (filter: `slytranslate_pods_translatable_field_types`).
- New introspection helper `MetaTranslationService::describe_effective_meta_keys()` reports every effective meta key with its source (`acf`/`seo`/`manual`/`filter`), ACF field label/type, and exclusion state — groundwork for the settings UI and a future `get-translatable-fields` ability.
- Taxonomy-term translation (opt-in via `translate_terms`): when a translated post references terms without a target-language translation, Polylang setups now create and link AI-translated terms instead of silently dropping categories/tags. New MCP ability `ai-translate/translate-terms` bulk-translates whole taxonomies for existing sites (with `dry_run` preview).
- Image alt texts: `_wp_attachment_image_alt` is now translated by default (new `default` source in the effective meta-key resolution; the exclusion list and filter API can veto it). Polylang media duplication (`pll_translate_media`) translates alt text, caption, and description of the duplicated attachment, and post translation back-fills the featured image's alt text on the target attachment when it is still empty.
- Background processing for bulk jobs: new `TranslationQueue` runs one post per scheduled action — Action Scheduler when available, WP-Cron single events otherwise. `translate-content-bulk` accepts `background=true` and returns a `job_id`; `get-progress` and `cancel-translation` accept `job_id` to poll and cancel queue jobs. Jobs survive closed tabs and PHP timeouts; the browser-driven REST path remains the fallback for sites without a working cron.
- Auto-translate on publish: the previously unused `slytranslate_new_post` option is now consumed — publishing a source-language post queues draft translations for all missing target languages (never auto-published; requires the background queue). Plugin-created translations carry a `_slytranslate_generated` marker as loop guard.
- Glossary / do-not-translate list: new `slytranslate_glossary` option (exposed via `configure` as `glossary`) with `keep` entries (never translate) and `translate` entries (fixed per-language translations). Injected into every prompt as a compact block; large glossaries are pre-filtered to terms present in the source text.
- Slug translation (opt-in via `translate_slugs`): slugs of newly created translations are derived from the translated title via `sanitize_title()` + `wp_unique_post_slug()` — no extra model call. Existing translation slugs are never touched unless they are still the auto-generated stub.
- Diff-based retranslation: overwriting an existing translation now hashes source blocks and meta values (`_slytranslate_unit_hashes` / `_slytranslate_meta_hashes` on the target) and only sends changed blocks/keys through the model; unchanged parts are reused from the existing translation. Falls back to full retranslation when the block structure diverged. The shared fingerprint helper `TranslationFingerprint` also backs the client workflow's stale-source detection.
- New readonly MCP ability `ai-translate/get-translatable-fields`: reports which meta fields a `translate-content` call would translate or clear, including per-key source attribution (`manual`/`seo`/`acf`/`default`/`filter`), exclusion state, detected SEO plugin, and active field-plugin resolvers.
- Admin settings page (Settings → SlyTranslate): the first in-WordPress configuration surface. Status row (detected language/SEO/field plugins, AI-client availability, effective model), model picker with refresh, site-wide prompt add-on, glossary editor, meta-field list with per-key exclusion checkboxes (fed by `get-translatable-fields`, including a per-post preview), automation toggles, and a collapsed Advanced section (prompt template with reset, context-window override, direct-API URL with probe status, string-table concurrency with a "Test concurrency" probe shown only for string-table adapters, transport diagnostics). Saves through the same `ConfigurationService::save()` path as the MCP `configure` ability — probe side effects and SSRF validation apply identically. New REST route `ai-translate/probe-string-table-concurrency/run` exposes the concurrency probe to the UI.
- The settings page and the ACF field-editor toggle ship with German translations (`de_DE`); the settings app receives its strings server-side via `wp_localize_script`, so no JS translation files are needed.

### Changes
- Shared ACF introspection extracted into `AcfFieldIntrospector`; `AcfMetaResolver` is now a thin consumer of it. The `slytranslate_acf_translatable_field_types` filter is unchanged.
- `WpglobusAdapter` and `WpMultilangAdapter` expose a public `merge_language_variant()` mutation helper used by the options translation service.

## [1.10.0]
### Features
- ACF (Advanced Custom Fields) support: translatable `text`, `textarea`, and `wysiwyg` fields are now detected and translated automatically — no configuration required when ACF is active.
- New filter API for dynamic meta-key control: `slytranslate_meta_keys_translate`, `slytranslate_meta_keys_clear`, and `slytranslate_translate_meta_key` allow third-party code to add or remove meta keys at runtime without touching plugin settings.
- Source and target language codes are now passed to all meta-key filters, enabling language-aware resolver callbacks.

## [1.9.0]
### Features
- Added client-side translation workflow abilities (`ai-translate/prepare-client-translation`, `ai-translate/apply-client-translation`, and bulk variants) enabling LLM-driven translation without requiring a server-side AI connector.
- Gated all server-side translation UI (editor sidebar, list-table actions, TranslatePress editor panel) on AI connector availability so MCP-only setups do not display non-functional controls.

### Fixes
- Corrected the `apply-client-translation` and `apply-client-translation-bulk` MCP ability descriptions to accurately reflect that `translations` is an array of `{id, translated}` objects, not an associative array keyed by unit id; also added descriptions to the `prepare-client-translation` output unit properties so LLM clients can use the workflow without calling `get-ability-info`.

## [1.8.0]
### Features
- TranslatePress frontend editor pages now include a SlyTranslate sidebar panel with target-language, model, overwrite, progress, and cancel controls for translating the current page without leaving the visual editor.
- TranslatePress Multilingual support: SlyTranslate detects TranslatePress and writes translations into its string-pair DB tables using positional HTML-segment matching.

### Changes
- Internal WP Multilang maintenance guidance now includes dedicated workflow, smoke-test, and adapter-validation instructions.
- MCP ability descriptions now spell out single-entry versus multi-post semantics, source-language pinning, overwrite guidance, and the external execute-wrapper troubleshooting boundary for LLM clients.
- Short segments (≤ 40 characters) now receive adjacent-segment context hints in the translation prompt, reducing empty-translation failures for sentence fragments split around inline HTML elements.
- Empty translation results (`invalid_translation_empty`) are no longer stored as source-language fallback text; the segment is left empty so the adapter's language-fallback mechanism handles display rather than silently inserting untranslated content.
- Timing logs now include `content_string_batch_detail` with batch count, max encoded input length, and the batch char limit, and `job_end` includes `string_batch_item_retries`, `string_batch_validation_retries`, and `string_batch_split_retries` for direct diagnosis of retry costs.
- Mixed `core/list` blocks now batch only flat list items and recurse only nested items, preserving structure while still collapsing most list-item calls into one request.
- Single-block recursive inner-block fast paths now cover additional wrapper block types with inner blocks, reducing avoidable `group_structure_drift` fallback rounds.
- Title and excerpt are now only deferred into the meta batch when at least two batch-eligible candidates exist, avoiding unnecessary deferred fallbacks when batching is impossible.
- Timing diagnostics now report tiny-call and batch hit/candidate counters at job end, making remaining request-amplification hotspots directly measurable.
- Content grouping now applies minimum-size rebalancing, wrapper pre-consolidation, and tiny-series coalescing before translation, enabling more micro-batch hits and reducing one-block call fan-out.
- Micro-batching now adaptively allows 2-block groups for small pending payloads while preserving per-item validation and fallback safety.
- Job-end diagnostics now include skip-reason aggregates plus KPI ratios (`tiny_call_ratio`, `micro_batch_hit_rate`, `avg_chars_per_ai_call`, `single_block_group_ratio`) with explicit target corridor values.

### Fixes
- Bulk translation now preserves explicit `source_language` overrides for single-entry adapters such as WPGlobus and WP Multilang.
- WPGlobus editor status now keeps the selected post language when the block editor opens via a language-specific context, so the sidebar no longer falls back to English as the source language.
- WPGlobus editor translations now submit the detected source language with the sidebar request, so German to English runs no longer fail with a false same-language error.
- WPGlobus status and translation actions now respect the currently selected edit language instead of always treating the post as the default source language.
- WPGlobus language detection now uses internal sanitized overrides plus explicit read-only WPCS annotations for dynamic editor hints and builder cookies, without changing source-language resolution.
- Mistral-hosted chat/completions requests now strip unsupported `chat_template_kwargs`, so Ministral and other Mistral models no longer fail when the shared connector injection path is active.
- Hosted Mistral connector requests now apply the final request-body mutation at a later hook priority, so models like `mistral-medium` no longer reintroduce unsupported `chat_template_kwargs` after SlyTranslate strips them.
- Hosted Mistral API model IDs now disable SlyTranslate's default `enable_thinking=false` kwargs at profile-build time as well, fixing `mistral-medium` requests that were still sending unsupported kwargs through the connector's native payload path.
- Admin translation UIs now discard stale browser-stored model slugs when those models are no longer available, so sidebar and list-table runs fall back to the current configured default instead of retrying dead endpoints.

## [1.7.0]
### Features
- WPGlobus support: SlyTranslate now detects WPGlobus and translates content stored in the `{:lang}text{:}` single-post format.

### Fixes
- WPGlobus adapter now uses `enabled_languages` (WPGlobus 3.x) and the correct curly-brace tag format `{:lang}text{:}` instead of the previously documented square-bracket format.
- Validator no longer incorrectly flags code-block-heavy segments (e.g. URL endpoint labels) as untranslated when the model preserves them unchanged.

## [1.6.2]
### Changes
- Installation: WordPress Plugin Directory installation is now the recommended primary method, with manual installation documented as an alternative.
- Documentation: added `Plugin URI` pointing to the WordPress.org plugin page.
- Translation reliability: all models without an explicit profile now send `enable_thinking=false` by default, preventing 30-second timeouts on unknown reasoning/thinking models (e.g. Granite 4.1); servers that reject the field automatically retry without it.
- Model recognition: added IBM Granite 4.x and 3.x to the known context-window table (131072 tokens) for correct chunk-size calculation.
- Translation accuracy: `core/embed` blocks (embedded media/URLs) are now skipped instead of translated, preventing false passthrough-validation failures on embed-only content.
- Model profiles: added a dedicated Granite 4.x/3.x profile with 650-char chunk cap (`tower_conservative` strategy) to prevent HTTP timeouts on homelab hardware with slow inference speeds.

## [1.6.1]
### Fixes
- Security: `set-post-language` now enforces linked-post `edit_post` permissions in its `permission_callback` before a relink request reaches execution.
- Translation quality: Ministral 8B now retries EN→DE passthrough failures with smaller chunks so the post-1109 smoke test can recover instead of leaving English segments behind.

### Changes
- WordPress.org compliance: plugin metadata and documentation now consistently use `slytranslate` as the plugin slug and text domain.

## [1.6.0]
### Changes
- WordPress.org compliance: renamed PHP namespace from `AI_Translate` to `SlyTranslate` and all `ai_translate_*` option/filter/transient names to `slytranslate_*`; a one-time automatic migration copies existing settings to the new names.
- Security: DNS lookup in the SSRF guard no longer silences PHP warnings via the `@` error-suppression operator.
- Security: learned context-window cap is now consistent at 4,000,000 tokens across all code paths.
- Code quality: background-bar task rendering now uses the DOM API (`createElement`/`DocumentFragment`) instead of `innerHTML` string concatenation, eliminating a class of potential XSS footguns in future extensions.
- Code quality: return types narrowed from `mixed` to precise union types (`string|\WP_Error`, `array|\WP_Error`) on the core translation entry points.
- Code quality: unified ABSPATH direct-access guards across all plugin files to the idiomatic `defined( 'ABSPATH' ) || exit;` form.
- Code quality: removed unused `$previous_chunk_count` parameter and unused `$completed_unit_count` variable from the chunk-translation path.
### Features
- WP Multilang: major new integration support for the WP Multilang plugin alongside the existing Polylang integration.

### Changes
- MCP: all ability output schemas now include field-level descriptions and enum values so LLMs can call and interpret every endpoint correctly on the first attempt.
- Performance: post title and excerpt are now translated in the same batched AI call as SEO meta fields, saving up to 2 API requests per post.
- Architecture: introduced a central model-profile registry (`slytranslate_model_profiles`) driving prompt style, chunk strategy, and retry behavior per model family.
- Profiles: added dedicated profiles for major local model families including Ministral, Tower, Qwen, GLM, Gemma 4, Phi-4, Nemotron, EuroLLM, and Llama 3.1/Sauerkraut.
- Performance: SEO meta values (Yoast/Slim SEO title & description) are now translated in a single batched AI call instead of one per key.
- UI: list-table translation now includes an explicit overwrite option with a confirmation warning.
- Performance: background progress polling now stops automatically when no translation is running and pauses when the browser tab is hidden, reducing unnecessary RAM and CPU use in long-lived admin tabs.
- Transport: chat-capable model families now use the WordPress AI Client connector as the standard translation path.
- Admin: list-table dialog and background task bar scripts are now loaded through enqueued assets with localized bootstrap data instead of inline admin JavaScript.
- Admin: list-table dialog markup styles are now loaded from an enqueued stylesheet instead of inline style attributes.
- Compatibility: plugin header and plugin readme metadata now declare WordPress 6.9 as minimum and tested version format.
- Prompting: tone/formality rules now come solely from `additional_prompt`; hardcoded DE formality rule removed.
- API: content-translation abilities now accept an optional source language for stricter WP Multilang requests.
- MCP: `get-translation-status` now publicly advertises `single_entry_mode`, and `translate-content` guidance now documents the safer source-language call order.

### Fixes
- Security: admin translation dialog now renders result messages as text and only appends same-origin edit links.
- Security: direct API capability and model probes no longer follow redirects to other hosts.
- UI: pressing Escape now closes the list-table translation picker on post and page overview screens.
- i18n: added the missing German translation for the list-table overwrite confirmation warning.
- Reliability: reasoning-aware models now inject thinking-related `chat_template_kwargs` more safely, reducing empty connector outputs.
- Reliability: remote reasoning models (e.g. OpenRouter GLM-5.1) that return output in `reasoning` or `reasoning_content` instead of `content` are now handled transparently — the reasoning text is promoted to the content field before the WP AI Client parses the response, preventing the "No text content found in first candidate" error.
- Validation: collapsed output guard now rejects a single-word translation of any multi-sentence source, regardless of target language; previously the check was restricted to German-target only, allowing a 202-char paragraph to be saved as just "The" when Nemotron Free returned a collapsed response.
- Validation: prompt-echo detection now catches responses where the model echoes the system prompt verbatim (e.g. "We need to translate from German to English..."); previously the retry attempt slipped through as runaway_output because the echoed base prompt lacked the CRITICAL extension added during retry, causing German source blocks to be kept silently.
- Reliability: when a model echoes the system prompt on both the initial attempt and the retry (both fail as `invalid_translation_assistant_reply`), a third recovery attempt now uses a plain user-only prompt without a system role; this unblocks Nemotron-family models that enter thinking mode on every system-prompted request.
- Reliability: the plain-prompt recovery now uses a quoted-arrow format (`"{text}" →`) instead of language-labelled or instruction-style prompts; this eliminates remaining echo failures and prevents Nemotron from producing empty responses (which previously caused a HTTP 500 for the whole translation job).
- Reliability: transport errors during plain-prompt recovery (e.g. empty model response) are now treated as soft validator failures, keeping the block in the source language instead of aborting the entire translation with HTTP 500.
- Reliability: repeated source-language passthrough now also triggers the third user-only plain-prompt recovery attempt, helping Nemotron-family models recover English output instead of leaving German blocks unchanged.
- Reliability: Nemotron-family models now retry failed paragraph translations with much smaller chunks, improving stubborn German source blocks that previously stayed untranslated after repeated prompt-echo failures.
- Reliability: OpenRouter Nemotron requests now forward reasoning-disable and provider-parameter requirements through the WP AI Client connector, making unsupported provider paths fail fast instead of silently ignoring the requested thinking controls.
- Validation: passthrough detection now also catches German carry-over in English-target translations, including outputs that wrap unchanged source text in extra headings or summary prose.
- Validation: English-target translations now also reject obvious German rewrites that paraphrase the source instead of translating it, preventing wrong-language content from being saved as a successful English result.
- Validation: short German titles and headings are now rejected when an English-target translation returns them unchanged, and batched title/meta results are revalidated before reuse.
- Validation: title passthrough failures now retry once without the title-specific hint, and passthrough errors now describe the requested target language instead of always saying German.
- Polylang: translation creation no longer fails when the new target draft already has the requested language.
- Security: single and bulk translation admin notices now require a verified notice nonce before result parameters are read.
- Security: `ai_translate_learned_context_windows` now sanitizes and bounds learned model context-window values via the Settings API callback.
- Validation: `gemma-4` context window corrected to 131,072 tokens (was 8,192), fixing excessive over-chunking.
- Validation: added passthrough detection for English carry-over in German-target translations.
- Reliability: connector timeout errors now trigger an automatic smaller-chunk retry instead of failing the whole translation immediately.
- WP Multilang: list-table translations now return a dedicated source-language mismatch error when the selected source is not the active language.
- WP Multilang: `source_language` can now explicitly select the source variant in MCP and bulk ability calls instead of being locked to the active language.
- Gutenberg: recursive list-wrapper reconstruction now preserves valid block comment names to prevent malformed list blocks.
- Stability: translated posts now clear inherited `_oembed_*` cache meta so corrupted embed cache values can no longer crash the editor preload.


## [1.5.6]
- MCP: sharpened public ability descriptions so discovery now hints at the intended read-only preparation flow before mutating translation calls.
- MCP: `ai-translate/translate-content-bulk` now documents its real source-selection contract more explicitly and exposes the already-supported `additional_prompt` input in the public ability schema.
- MCP: `ai-translate/configure` now documents the empty-object read pattern and clearer field guidance for persistent site-wide settings such as meta key strings and context-window overrides.
- Docs: README, plugin readme, and workflow guidance now include clearer MCP call-order hints and canonical payload examples for common LLM-driven translation flows.
- Tests: ability contract coverage now protects the sharper MCP schema details, and bulk translation validation now asserts the missing post-selection error path.
- Translation quality: source-aware symbol preservation now keeps Unicode arrows and similar math symbols from being rewritten as LaTeX notation, with a matching validation guard and no extra model round-trip in the success path.

## [1.5.5]
- Diagnostics: `ai-translate/configure` now returns `last_transport_diagnostics`, exposing the last runtime transport, requested/effective model slug, fallback flag, and the last captured error code/message for connector or direct-API failures.
- Logging: post-translation `job_start` now uses the same requested model slug as the runtime transport path, preventing misleading model mismatches in debug logs when a per-request override is active.
- Connector diagnostics: `wp_ai_client` and strict direct-API failure paths now retain structured error details in runtime diagnostics instead of only logging them to `debug.log`.
- UI: the global background-task bridge now renders on every eligible wp-admin screen, so the first explicit **Continue in background** click works even before the user has any previously recorded recent translation job.
- Reliability: list-table translations now send their long-running translation requests with browser `keepalive`, so switching to another wp-admin area no longer aborts the translation after the background handoff starts.

## [1.5.4]
- i18n: added missing translators comments for placeholder-based list-table status strings.
- Security: legacy bulk-action admin notices now carry and verify a dedicated notice nonce before reading result counters.
- Dev: replaced mt_rand() jitter with wp_rand(), documented intentional debug-only logging/time-limit calls for PHPCS, prefixed uninstall variables, and kept composer.json in the distributed plugin ZIP.
- Cleanup: removed unreleased Polylang auto-translate legacy hooks and bridge code.

## [1.5.3]
- i18n: added German translation for "The source language is managed by your language plugin." hint text.
- UI: translation status heading and list in the editor sidebar panel now have explicit left-align styles on both elements so WordPress panel CSS cannot override alignment.
- UI: source/target language labels in the list-table picker now have margin:0 and padding:0 to prevent WordPress admin CSS from adding vertical spacing between label and select.
- UI: select elements in the list-table picker now have max-width:none to prevent WordPress admin's default max-width from capping their width in the flex/grid layout.
- UI: dashicons in the swap and refresh buttons in the list-table picker are now centered via margin-based block layout (display:block;margin:auto) instead of display:inline-flex, which WordPress admin .button CSS overrides.
- UI: refresh button in the list-table model picker row now has explicit height:36px and the select matches at height:36px so both flex items are the same height and align-items:center works correctly.
- UI: source language in the sidebar panel now shows the full language name (e.g. "English") instead of the raw code, with a hint that the source language is managed by the language plugin.
- UI: additional instructions (optional) field moved to below the AI model selector and above the "Translate now" button in the sidebar panel.
- UI: LLM model selector and refresh button now fill the full available width in the editor sidebar.
- UI: language-switch icon in the inline/block/page translation dialogs is now vertically centred in its grid cell.
- UI: source-language label in the inline/block/page translation dialogs no longer creates extra vertical space due to the hidden placeholder text wrapping.
- Fix: restored the plugin-owned `ai-translate/v1` admin REST bridge for editor and list-table translation flows.
- UI: inline selected-text and block translation dialogs now reuse the sidebar's active LLM selection and consistent side-by-side source/target picker layout.
- Dev: replaced the Brain Monkey and Patchwork-based test mocking layer with lightweight local WordPress function stubs.


## [1.5.2]
- Security: SSRF allowlist for direct API URL with slytranslate_allow_internal_direct_api filter (1.1)
- Security: error_log calls guarded by WP_DEBUG (1.2)
- Security: additional_prompt capability-gated to edit_others_posts (1.4)
- Security: set_time_limit capped via slytranslate_max_request_seconds filter, no longer disabled entirely (1.5)
- Security: Direct API error body snippet logged only under WP_DEBUG, stripped and capped at 120 chars (1.6)
- Security: wp_unslash applied to $_GET reads in single-translate handler (1.7)
- Security: Default prompt template moved to private const with slytranslate_default_prompt_template filter (1.8)
- Performance: parse_blocks() called only once per post translation (2.1)
- Performance: get_post_meta() called only once per post translation (2.2)
- Performance: Polling backoff in foreground dialog and background bar (2.3)
- Performance: Background task bar only rendered when active/recent jobs exist (2.4)
- Performance: PSR-4 autoloader via Composer, replaces 18 synchronous require_once calls (2.5)
- Legacy: Inline JS for list-table dialog and background bar extracted to dedicated asset files (1.3)
- Legacy: Test-only wrapper methods removed from AI_Translate; tests now call service classes directly (3.1)
- Legacy: Duplicate /translate-post REST alias removed (3.2)
- Legacy: Version, REST namespace and editor script handle consolidated in Plugin::class constants (3.3)
- Legacy: LegacyPolylangBridge hooks registered conditionally when auto-translate-new is enabled (3.4)
- Legacy: Legacy ai_translate_to_<lang> bulk action gated behind slytranslate_legacy_bulk_actions_enabled filter (3.5)
- Legacy: enqueue_editor_plugin wrapper stub removed from AI_Translate (3.6)

## [1.5.1]
- Architecture: removed custom `EditorRestController` and all `ai-translate/v1/` REST routes; all endpoints are now served through the WordPress Abilities API (`wp/v2/abilities/`).
- Architecture: added 5 new abilities — `ai-translate/translate-blocks`, `ai-translate/get-progress`, `ai-translate/cancel-translation`, `ai-translate/get-available-models`, `ai-translate/save-additional-prompt`.
- Architecture: plugin bootstrap is now guarded by `plugins_loaded` and requires `wp_ai_client_prompt` to be available before registering hooks.
- Settings: all plugin options are now registered via the WordPress Settings API (`admin_init` + `register_setting()`), enabling sanitization callbacks and REST exposure.
- Settings: all `update_option()` calls now pass `autoload = false` to avoid loading all options on every page request.
- Settings: added `ai_translate_force_direct_api` option (opt-in flag). The direct API is now only activated automatically for TranslateGemma models or when this flag is explicitly set to `1`. Previously, any non-empty `direct_api_url` + `model_slug` combination triggered direct-API mode.
- Architecture: `slytranslate/uninstall.php` added; cleans up all plugin options, user meta, and transients on plugin deletion.
- Architecture: activation hook (`register_activation_hook`) migrates existing options to `autoload = false`.
- Internals: `EditorBootstrap::get_editor_rest_base_path()` returns `/wp/v2/abilities/`; hard-coded `delete_transient('aipf_llamacpp_model_ids')` replaced by `do_action('slytranslate_refresh_provider_caches')`.

## [1.5.0]
- UI: list-table row action and bulk action collapsed to a single "Translate" entry each; a unified picker dialog lets the user choose source/target language (with swap button), AI model, and additional instructions before starting.
- UI: editor sidebar panel renamed "Translate (SlyTranslate)"; title translation is now always on (toggle removed); translation-status list simplified ("Not translated yet" / "Open" link).
- UI: model-selector refresh button added to the editor sidebar (same cache-busting behaviour as the list-table picker).
- UI: inline and block-level translation modals now include a source↔target swap button.
- UI: background-task bar overhauled — compact/collapsible, per-post-title labels, strictly monotonic progress, auto-dismisses finished tasks after 5 s, full content width, "Clear finished" action.
- UI: progress bar now advances proportionally to translated character volume instead of step count; chunk counter label removed.
- Performance: `core/list` blocks skip the outer group-translation attempt and go directly to the recursive inner-block path, removing one wasted model call per list wrapper.
- Performance: block translation is 5–20× faster on small instruct models — short plain-text hint for paragraph fast-path, skip redundant group-fallback calls, fix trailing-whitespace block-comment mismatch.
- Performance: chunk size ceiling raised from 24 000 → 48 000 chars; max output tokens ceiling from 4 096 → 8 192 (both tunable via new filters). Simple-wrapper blocks now send only inner HTML to the model (single call instead of two).
- Feature: context-window size is now discovered dynamically from the direct API's `/v1/models` response (`context_window`, `context_length`, `meta.n_ctx_train`/`meta.n_ctx`) and cached per model; no plugin update needed for new endpoints.
- Fix: HTTP 429 rate-limit responses handled transparently on both transports with a parse-pause-retry loop (up to 3 attempts, `Retry-After` / inline hint parsed, 500 ms jitter).
- Fix: direct-API timeout raised to 120 s; transport errors fall back to the WP AI Client for that chunk and resume the direct path on the next.
- Fix: direct API is now skipped entirely when no explicit model slug is in scope; model-slug resolution falls back to the WP AI Client registry (`findModelsMetadataForSupport()`).
- Fix: validator failures (`invalid_translation_*`) no longer abort the entire job — the offending block is kept in the source language and the rest of the post is translated normally.
- Fix: runaway output (>3× source length for inputs >220 chars) rejected with `invalid_translation_runaway_output`; max output-token budget enforced per chunk on both transports.
- Fix: short-input length-drift guard checks raw (un-normalised) text and adds a 6× ratio hard ceiling, catching numbered-list hallucinations that previously bypassed the markdown regex.
- Fix: markdown code fences flagged by `contains_markdown_structure()`; structural tripwire rejects plain-source → structured-output expansions ≥ 3× regardless of absolute floor.
- Fix: pseudo-XML single-tag outputs (e.g. `<responsible>`) unwrapped to plain text before validation.
- Fix: tag-only fragments (image-only blocks, empty block-comment shells) no longer fail `invalid_translation_plain_text_missing`.
- Fix: simple-wrapper fast path verifies inline-formatting tag counts (em/strong/code/a/…) and retries if any tag is dropped; also detects and recovers corrupted wrapper boundaries (missing opening tag, stray markdown).
- Fix: translated content is no longer passed through `wp_kses_post()` before saving (prevented SVG attribute case, stripped custom-block attributes, broke Gutenberg block validation).
- Fix: HTML→Markdown inline-formatting regression (e.g. `<strong>` → `**`) detected and triggers retry/fallback.
- Fix: progress transient cleared on job completion; cancel endpoint also resets progress to zero; parallel translations keyed by `(user_id, post_id)`.
- Fix: inline/block replacement in the editor applied synchronously to avoid stale closure references on re-mount; source-language dropdown defaults to the post's actual language.
- Debug: `ai_validation_failed` event now includes 240-char excerpts of source and output; `direct_api_error_body` logs non-2xx response bodies; full per-job wall-clock timeline emitted when `WP_DEBUG=true`; bg-bar respects `window.SLY_TRANSLATE_DEBUG`.
- i18n: German translations updated for all new strings; `slytranslate-de_DE.mo` recompiled.
- Fix: the "Refresh model list" button in the post/page list-table translation dialog now actually returns a fresh model list when the user switched the configured AI connector (e.g. from a local llama.cpp server to Groq). Previously only the SlyTranslate-side 5-minute transient (`ai_translate_available_models`) was cleared, but the WordPress AI Client's own per-provider `ModelMetadataDirectory` cache (default TTL: 24 hours, persisted via the PSR-16 cache configured through `AiClient::setCache()`) kept serving the model list from the previously active connector. The refresh path now additionally calls `invalidateCaches()` on every registered provider's `modelMetadataDirectory()` and clears the `aipf_llamacpp_model_ids` transient used by `ai-provider-for-llamacpp`, so connector changes take effect on the next refresh click without waiting 24 hours.
- i18n: German translations added for the new model-picker dialog strings ("AI model", "Start translation", "Refresh model list", "Loading available models...", "Connector default", bulk-translation title / progress / completion messages, …) and recompiled `slytranslate-de_DE.mo`.
- UI: the post/page list-table translation flow now opens a model-picker dialog before translation starts. The dialog lists every model registered by the active AI Connector (queried live via the new `ai-translate/available-models` REST route, with a refresh button to bypass the 5-minute model cache) and remembers the last selection per browser. Bulk translations show one dialog for the whole selection and then process the items as background tasks via the existing bg-bar, so each post still gets its own progress / cancel UI. The previous behaviour silently reused a stale `aiTranslateModelSlug` value from the editor sidebar, which made the list-table action send the wrong model after switching connectors.
- Internal: `EditorBootstrap::get_available_models()` now accepts an optional `$force_refresh` flag to bypass the `ai_translate_available_models` transient. The new REST endpoint `ai-translate/v1/ai-translate/available-models` exposes this to the admin UI so users can pick up newly configured connectors immediately.
- Fix: selected-text translation in the block editor no longer confuses the additional prompt with the content to translate. The additional prompt is now clearly prefixed as style instructions in the system message so models do not treat it as translatable content.
- Fix: when the configured direct API endpoint is unreachable (connection refused, timeout), the error is now returned immediately with a clear message including the endpoint URL, instead of silently falling back to the WordPress AI Client (which would fail with the same infrastructure).
- Fix: translation of posts with dense Gutenberg block structure (e.g. privacy policy pages) no longer fails with a "lost required structure" error. When grouped block translation drops placeholders even after retry, the plugin now falls back to translating blocks individually instead of aborting.
- Fix: translation of posts with dense Gutenberg block structure (e.g. privacy policy pages) no longer fails with a "lost required structure" error. The closing block comment of each translated chunk was silently dropped by translation models because it became a trailing HTML comment with nothing after it; a sentinel marker is now appended before sending to the model and stripped afterward, so all placeholders are preserved through translation.
- Fix: translation of posts containing links where the visible anchor text is a URL (e.g. `<a href="https://…">https://…</a>`) no longer triggers a false "URL lost" structural-drift error when the model correctly replaces the visible URL with descriptive text. The URL integrity check now counts only URLs in `href`/`src`/`action` attributes rather than all URL occurrences in the text.
- Editor: added "Translate → [Language]" row-action links to the post/page list tables; links appear only for languages that do not yet have a translation of that post.
- Editor: added "Translate with AI → [Language]" entries to the bulk-action dropdown on all post/page list-table screens; results (created, skipped, errors) are reported via an admin notice after processing.

## [1.4.1]
- Refactoring: Extracted TranslationProgressTracker, TranslationRuntime, DirectApiTranslationClient, ContentTranslator, MetaTranslationService, PostTranslationService, EditorRestController, LegacyPolylangBridge, and TranslationQueryService from the monolithic AI_Translate class to improve maintainability. All public APIs and test contracts remain stable.
- Refactoring: extracted text-splitting and translation output validation into dedicated helper classes while keeping the public AI_Translate API and test contracts stable.
- Guardrails: direct API translations now pass through the same output validation and retry logic as the WordPress AI Client path, so invalid assistant-style or structure-breaking responses are rejected consistently.
- Security: editor REST routes now require structured input payloads, translation abilities reject malformed required inputs with explicit errors, and translation-status details are hidden when the current user cannot access the target post.
- SEO: runtime SEO meta resolution now merges the active SEO profile with supported source-post meta keys, so legacy Genesis `_genesis_title` and `_genesis_description` fields are translated even when another SEO plugin is currently active.
- TranslateGemma: in direct API kwargs mode, translation requests no longer send the system prompt, preventing llama.cpp templates from echoing prompt or style-guidance text at the start of translated chunks.
- Editor: moved the "Refresh translation status" button below the translation-status list in the block editor sidebar.
- Translation: block-aware chunking now groups complete Gutenberg blocks into size-bounded chunks instead of splitting serialized content at character boundaries, preventing structural-drift validation errors on posts with complex blocks (e.g. `kevinbatdorf/code-block-pro`).
- Translation: Gutenberg block comments (`<!-- wp:… -->`) are replaced with neutral placeholders before being sent to the translation model and restored afterward, preventing small models (e.g. TranslateGemma 4B) from dropping inner block structure markers such as `<!-- wp:list-item -->`.
- Translation: blocks without translatable text content (e.g. `core/image` with empty alt text, `core/separator`) are now passed through unchanged instead of being sent to the model, eliminating spurious URL-loss validation errors.
- Guardrails: the structure-drift validator skips the HTML tag count check when the source content contains block-comment placeholders (`<!--SLYWPC…-->`), since block structure is verified externally via placeholder restoration; URL and code-fence integrity checks remain active.

## [1.4.0]
- Editor: added a real-time translation progress bar to the AI Translate sidebar panel, including phase labels and content chunk tracking.
- Editor: the main translation button now toggles to **Cancel translation** while a translation is running, replacing the separate cancel button.
- API: added server-side translation progress tracking via WordPress transients and a polling REST endpoint for the editor sidebar.
- TranslateGemma: fail closed when no `direct_api_url` is configured, when `chat_template_kwargs` support cannot be confirmed, or when the direct API request fails — no more silent fallback to the generic AI Client path.
- Diagnostics: `ai-translate/configure` now exposes the last kwargs probe timestamp plus a TranslateGemma runtime readiness/status indicator.
- Guardrails: validates translated output before saving and rejects empty/chat-style responses, implausibly long short-text outputs, and structure loss in Gutenberg/HTML content.

## [1.3.3]
- Editor: shortened TranslateGemma warning text on the Additional instructions field — removed the specific model name examples ("Gemma 3 IT or Qwen2.5 Instruct").
- Editor: moved the TranslateGemma warning from below the Additional instructions textarea to below the AI model dropdown, so it appears directly next to the relevant control.
- i18n: added German translation for the TranslateGemma warning string in `slytranslate-de_DE.po` and registered the msgid in `slytranslate.pot`.

## [1.3.2]
- Bug fix: in TranslateGemma plain mode (no `chat_template_kwargs`), the system message is no longer prepended to the user turn — this prevented the model from echoing back translation instructions as output text instead of translating the content.
- Improvement: in TranslateGemma kwargs mode, an optional style guidance hint derived from the `additional_prompt` / `prompt_addon` is now appended after the native "Please translate…" sentence (`Style guidance: …`). Effectiveness is limited by design — TranslateGemma is not an instruction-following model.
- Editor: the **Additional instructions** field in the AI Translate sidebar panel and the selected-text translation modal now shows a warning when the active model slug contains `translategemma`, explaining that style guidelines are not reliably supported and suggesting Instruct-LLMs (e.g. Gemma 3 IT, Qwen2.5 Instruct) as alternatives.

## [1.3.1]
- Security: sanitized AI-generated content before saving to the database — post title is now passed through `sanitize_text_field()`, post content and excerpt through `wp_kses_post()`, and translated meta values through `sanitize_text_field()` in `PolylangAdapter`. Prevents stored XSS if an AI provider returns malicious markup.
- Security: capped `additional_prompt` to 2000 characters across all three entry points (`translate-text`, `translate-content`, and the user-preference endpoint) to reduce prompt injection attack surface.
- Build: downgraded PHPUnit requirement from `^11.0` to `^10.5` so the test suite runs on PHP 8.1 (the minimum supported version); updated `composer.lock` accordingly.
- Build: rebuilt `slytranslate-de_DE.mo` from the current `slytranslate-de_DE.po` to bring the tracked binary translation file back in sync.

## [1.3.0]
- Security hardening: sanitized `additional_prompt` inputs, blocked internal WordPress meta keys from being copied during translation, validated direct API URLs to http(s) only, capped `context_window_tokens`, and hardened Polylang language mapping.
- Bug fixes: synchronized version metadata, aligned the `auto_translate_new` default, and cleaned up translation content handling.
- Performance: cached AI model discovery in the editor bootstrap, reused the direct API URL from runtime context, and reduced direct API probe blocking during configuration saves.
- Refactoring: removed unused parsed-block translators, deduplicated meta-key normalization, extracted model override and translation-meta helpers, and simplified bulk/content execution flow.
- Architecture: split editor bootstrap and configuration persistence into dedicated module classes and moved ability registration behind a dedicated registrar.

## [1.2.0]
- **Direct API support**: new `direct_api_url` setting on `ai-translate/configure` — connect directly to any OpenAI-compatible endpoint (llama.cpp, vLLM, Ollama, LM Studio, LocalAI) without the WordPress AI Client in the request path; automatic fallback to the standard AI Client when the direct call fails
- **TranslateGemma `chat_template_kwargs` auto-detection**: when a Direct API URL is configured, the plugin probes the server for `chat_template_kwargs` support (sends "cat" en → de, checks for "Katze"); when detected, every translation request includes `source_lang_code` / `target_lang_code` for models like TranslateGemma that use Jinja-based language routing
- **Per-request `model_slug`**: the `translate-text`, `translate-content`, and `translate-content-bulk` abilities now accept an optional `model_slug` field to override the site-wide default on a per-call basis
- **Block editor model selector**: new model dropdown in the AI Translate sidebar panel and the selected-text translation modal; lists all models registered with the WordPress AI Client, persists the selection in `localStorage`, and shows the effective default as "Auto" label
- Added TranslateGemma to the known model context-window table (8 192 tokens)
- Added newer models to context-window detection: o4-mini, o3, gpt-4.5, gpt-4.1, Sonar, Grok
- Slim SEO: translate only the `title` and `description` fields inside the serialised `slim_seo` meta value instead of overwriting the full array
- `ai-translate/configure` output now includes effective runtime values: `effective_meta_keys_translate`, `effective_meta_keys_clear`, `effective_context_window_tokens`, `effective_chunk_chars`, `learned_context_window_tokens`, `direct_api_kwargs_supported`

## [1.1.1]
- Block editor: added **Cancel translation** button that appears while a translation is in progress, allowing the request to be aborted without leaving the editor
- Added `model_slug` setting to `ai-translate/configure` ability — explicitly select which model the AI connector should use for translations (e.g. `gemma3:27b`); leave empty to use the connector default
- Removed dependency on the third-party AI Services plugin for model detection; model selection is now handled entirely via the `model_slug` setting and the WordPress AI Client

## [1.1.0]
- Added site-wide `prompt_addon` field to `ai-translate/configure` ability — a global addition always appended after the prompt template
- Added optional `additional_prompt` field to `ai-translate/translate-text` and `ai-translate/translate-content` abilities for per-request style instructions
- Block editor: new **Additional instructions** textarea in the AI Translate panel (Sidebar) and the selected-text modal (Toolbar), pre-filled with the last used value per user
- Last used additional prompt is stored in user meta and passed as bootstrap data to the editor, so it persists across posts and page reloads
- New REST endpoint `ai-translate/user-preference` for saving the user-specific additional prompt

## [1.0.1]
- Fixed block editor sidebar translations ignoring the active connector model selection by passing the detected runtime model as AI Client preference

## [1.0.0]
- Complete rewrite for WordPress 7.0 Abilities API, based on AI Translate For Polylang by jamesdlow (https://de.wordpress.org/plugins/ai-translate-for-polylang/)
- LLM integration via WordPress AI Client (no more direct API key management)
- 7 abilities registered: get-languages, get-translation-status, get-untranslated, translate-text, translate-content, translate-content-bulk, configure
- Adapter architecture: TranslationPluginAdapter interface with PolylangAdapter implementation
- Bulk translation support for posts, pages, and custom post types (max 50 items)
- Automatic SEO plugin integration for common title and description meta fields
- Block editor AI Translate panel for in-editor translation workflows
- Bundled German translation for ability labels and editor UI
- All abilities exposed via REST API (show_in_rest)
- Settings menu removed — configuration via ai-translate/configure ability
- Requires WordPress 7.0+, PHP 8.1+
