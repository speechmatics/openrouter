# Speechmatics OpenRouter Provider Feed

The model feed OpenRouter polls to list Speechmatics batch speech-to-text on its [Speech-to-Text API](https://openrouter.ai/docs/guides/overview/multimodal/stt). [`models.json`](models.json) follows OpenRouter's [provider feed format](https://openrouter.ai/docs/guides/community/for-providers) (`schema_version` 2.4).

## Models

| ID | Languages and options |
|---|---|
| `enhanced` | All Speechmatics language packs, plus `auto`. `domain` accepts `bilingual-en` and `medical` |
| `standard` | All Speechmatics language packs, plus `auto`. `domain` accepts `bilingual-en` |
| `melia-1` | `multi` only |
| `oak-1` | `multi` only |

Each model appears once per region, with the same `id` and a different `deployment_region`:

| `deployment_region` | Base URL |
|---|---|
| `EU` | `https://eu1.asr.api.speechmatics.com/v2` |
| `US` | `https://us1.asr.api.speechmatics.com/v2` |
| `AU` | `https://au1.asr.api.speechmatics.com/v2` |

## Before launch

- [ ] Replace every `"cost_usd": "TBD"` with the agreed per-second price. Until then every document fails the schema.
- [ ] Get the `description` text right. OpenRouter only reads it when a model is first staged.
- [ ] Host the file and confirm with OpenRouter the URL they poll. Their docs describe a `/v1/models` endpoint.
- [ ] Pass the **Schema validator** tab in the OpenRouter provider dashboard. OpenRouter drops any document that fails the schema.
- [ ] Confirm with OpenRouter:
  - [ ] that they bill transcription per second. Non-token pricing units can be ignored with an `unsupported_pricing_entry` warning.
  - [ ] the `deployment_region` values, and whether they will route each region to its base URL
  - [ ] that their staff will create the four models. Bare ids aren't created automatically.
  - [ ] how they call our async jobs API within their 60-second upstream timeout
  - [ ] how each `id` maps to `transcription_config.model`
  - [ ] that their `language` parameter, documented as ISO-639-1, passes through our non-ISO-639-1 codes (`cmn`, `yue`, `ar_en`, `cmn_en_ms_ta`, `multi` and the other combined packs)
- [ ] Set `is_ready: true`. Speech-to-text endpoints then stay hidden until OpenRouter staff unhide them.

## Making changes

- **Prices:** `cost_usd` is a numeric string in USD per second of audio. A first price, or a change to an existing price, applies automatically. Adding or removing a price entry waits for OpenRouter review.
- **Pausing or removing a model:** set `is_ready: false`. Deleting the entry won't take a transcription model offline. OpenRouter deletes an endpoint that stays hidden for 30 days.
- **Options:** `passthrough_parameters` lists the only `provider.options` OpenRouter forwards to us, and changes to it are reviewed. OpenRouter doesn't enforce the limits declared there yet, so `additional_vocab` can receive up to the API's 20,000-item limit despite the 1,000 declared.
- **Regions:** add one document per model with the new `deployment_region`, plus a row in the table above. Agree it with OpenRouter first.

## Integration notes

- `domain` maps to `transcription_config.domain`. Spanish & English bilingual is `language: "es"` with `domain: "bilingual-en"`. `domain: "medical"` selects Enhanced Medical, which falls back to Enhanced for languages it doesn't cover.
- Speechmatics rejects jobs that set `output_locale` with `language: auto`.
- OpenRouter accepts `webm` audio, which Speechmatics doesn't list as supported.

## Owners

- Integration: Forward Deployed Engineering
- Pricing: Commercial
- Tracking: [INTEGR8-69](https://speechmatics.atlassian.net/browse/INTEGR8-69)
