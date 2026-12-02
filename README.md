# Speechmatics OpenRouter Provider Feed

The model feed OpenRouter polls to list Speechmatics batch speech-to-text on its [Speech-to-Text API](https://openrouter.ai/docs/guides/overview/multimodal/stt). [`models.json`](models.json) follows OpenRouter's [provider feed format](https://openrouter.ai/docs/guides/community/for-providers) (`schema_version` 2.4).

## Models

| ID | Languages and options |
|---|---|
| `melia-1` | `multi` only. `output_locale` passthrough |
| `oak-1` | `multi` only. `output_locale` passthrough |

Each model appears once per region, with the same `id` and a different `deployment_region`:

| `deployment_region` | Base URL |
|---|---|
| `EU` | `https://eu1.asr.api.speechmatics.com/v2` |
| `US` | `https://us1.asr.api.speechmatics.com/v2` |
| `AU` | `https://au1.asr.api.speechmatics.com/v2` |

## Before launch

- [ ] Get Commercial to sign off the prices. `cost_usd` is set to the batch base rates from speechmatics.com/pricing (2026-12-01), divided by 3,600 to give a per-second rate.
- [ ] Get the `description` text right. OpenRouter only reads it when a model is first staged.
- [ ] Host the file and confirm with OpenRouter the URL they poll. Their docs describe a `/v1/models` endpoint.
- [ ] Pass the **Schema validator** tab in the OpenRouter provider dashboard. OpenRouter drops any document that fails the schema.
- [ ] Confirm with OpenRouter:
  - [ ] that they bill transcription per second. Non-token pricing units can be ignored with an `unsupported_pricing_entry` warning.
  - [ ] the `deployment_region` values, and whether they will route each region to its base URL
  - [ ] that their staff will create the two models. Bare ids aren't created automatically.
  - [ ] how they call our async jobs API within their 60-second upstream timeout
  - [ ] how each `id` maps to `transcription_config.model`
  - [ ] how their `language` parameter, documented as ISO-639-1, maps to `multi`. Both models accept only `multi`, so a request with `en` or `auto` needs mapping, not passing through.
- [ ] Set `is_ready: true`. Speech-to-text endpoints then stay hidden until OpenRouter staff unhide them.

## Making changes

- **Prices:** `cost_usd` is a numeric string in USD per second of audio. A first price, or a change to an existing price, applies automatically. Adding or removing a price entry waits for OpenRouter review.
- **Pausing or removing a model:** set `is_ready: false`. Deleting the entry won't take a transcription model offline. OpenRouter deletes an endpoint that stays hidden for 30 days.
- **Options:** `passthrough_parameters` lists the only `provider.options` OpenRouter forwards to us, and changes to it are reviewed.
- **Regions:** add one document per model with the new `deployment_region`, plus a row in the table above. Agree it with OpenRouter first.

## Integration notes

- Melia 1 and Oak 1 reject `language: "auto"`. Always send `"multi"`.
- Neither model supports `additional_vocab` (custom dictionary) yet, so OpenRouter's `keyterms` has nothing to map to.
- OpenRouter accepts `webm` audio, which Speechmatics doesn't list as supported.
