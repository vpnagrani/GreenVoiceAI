# GreenVoiceAI

**Status: concept — no implementation in this repository yet.**

An idea for ESG signal detection from social media: collect posts about
companies and ESG topics, classify them for ESG themes and sentiment with an
LLM, and surface the results in a dashboard for sustainability teams.

## Intended design

1. **Ingest** — scheduled collection of posts matching company/topic queries,
   landed raw with source metadata.
2. **Classify** — LLM labelling for ESG theme (environmental / social /
   governance), sentiment and relevance, with an evaluation set so label
   quality is measured, not assumed.
3. **Serve** — aggregated trends by company and theme in a dashboard, with
   drill-through to the underlying posts.

## Open questions before building

- Data access: platform API terms and rate limits decide feasibility.
- Evaluation: hand-labelled sample to score theme/sentiment accuracy.
- Bias: social-media volume is not public opinion; results would need
  that caveat on every view.

Kept public as a design note. If built, it would follow the same rules as my
other projects: real data, measured quality, explicit limits.
