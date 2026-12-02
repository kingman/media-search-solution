<!--
 Copyright 2026 Google, LLC

 Licensed under the Apache License, Version 2.0 (the "License");
 you may not use this file except in compliance with the License.
 You may obtain a copy of the License at

     https://www.apache.org/licenses/LICENSE-2.0

 Unless required by applicable law or agreed to in writing, software
 distributed under the License is distributed on an "AS IS" BASIS,
 WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 See the License for the specific language governing permissions and
 limitations under the License.
-->

# Evaluation: Agentic Video Understanding for Media Analysis

This page records an evaluation of Gemini's agentic video understanding (`MediaProcessing=AGENTIC`) as an alternative to the solution's current analysis strategy: static processing of fixed-length video chunks selected with [clipping intervals](https://cloud.google.com/vertex-ai/generative-ai/docs/multimodal/video-understanding). The evaluation was run in December 2026 to decide what the release after 1.1.0 should use.

**Decision:** keep chunked static processing for media ingestion. Agentic processing is not offered as an ingestion option, for the cost, latency and reliability reasons below. It is a candidate for targeted, query-time use cases in a future release.

## Setup

| Item | Value |
| :--- | :--- |
| Model | `gemini-3.8-flash` (Vertex AI, `global` endpoint) |
| SDK | `google.golang.org/genai` v1.79.1 |
| Static strategy | The solution's current approach: 300-second chunks (`CHUNK_LENGTH_SEC`) via `VideoMetadata` start/end offsets |
| Agentic strategy | One request over the full video with `Part.MediaProcessing = genai.MediaProcessingAgentic` |
| Task | Split the video into contiguous segments at every scene, subject or location change, describe each segment, and return a short summary as JSON with a fixed response schema (temperature 0.2) |
| Long-form test video | 41 min 56 s stock-footage compilation, 640×360, ~100 scene changes (one every ~25 s) |
| Short test video | 2 min film trailer |

## Results: long-form video (41:56)

| Run | Strategy | Outcome | Total tokens | Tool-use tokens (video) | Latency | Segments |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: |
| 1 | Static, 9 × 300 s chunks | 9/9 chunks succeeded | 243,610 | 0 | ~30 s per chunk | 106 |
| 2 | Static, 9 × 300 s chunks | 9/9 chunks succeeded | 246,773 | 0 | ~34 s per chunk | 106 |
| 3 | Agentic, single request | Truncated/empty JSON | — | — | 3 min 5 s | — |
| 4 | Agentic, single request | Truncated/empty JSON | — | — | 2 min 49 s | — |
| 5 | Agentic, single request | Succeeded | 938,736 | 914,425 (848,100) | 5 min 9 s | 100 |
| 6 | Agentic, single request (`max_output_tokens=65535`) | Succeeded | 2,282,508 | 2,257,806 (2,095,434) | 6 min 37 s | 100 |

The pipeline analyzes chunks concurrently, so the static strategy's end-to-end latency is about one chunk's latency, not the sum. All successful responses in both strategies produced contiguous timestamps starting at 0 and ending at the video length.

## Results: short video (2:00)

| Strategy | Total tokens | Latency |
| :--- | ---: | ---: |
| Static, full video | 8,662 | 8.8 s |
| Agentic | 4,851 | 12.0 s |

## Findings

1. **Cost on exhaustive indexing.** On the long-form video, agentic processing used **3.8× to 9.3× more tokens** than chunked static processing, and the same request varied by 2.4× between runs. Almost all of it is tool-use video tokens: describing *every* scene requires dense coverage of the entire timeline, and the tool loop re-watches footage to achieve it.
2. **Reliability.** Two of four long-form agentic requests returned unusable JSON. All 18 static chunk requests succeeded.
3. **Latency.** A single agentic request took 5–7 minutes, compared with roughly 30–35 seconds end-to-end for the concurrent chunked pipeline.
4. **Short content.** On the 2-minute trailer, agentic processing used 44% fewer tokens. This matches the intended use of agentic video understanding: it saves tokens when the model can *skip* footage, as with targeted questions over long videos, rather than when a task needs full coverage.

## Recommendation

- **Ingestion (this release):** keep chunked static processing.
- **Future work:** evaluate agentic processing for targeted, query-time tasks over a single indexed asset (for example, "find the moment where…", or refining a search hit), where the model doesn't need to watch the whole video.

## Limitations

This is a small sample: one long-form and one short video, with 2–4 runs per strategy, in a single-user test project. Token counts come from the API's usage metadata and are exact for each request; latency and failure rates don't represent production quota, regional load or concurrency. A stock-footage compilation with a scene change roughly every 25 seconds is close to a worst case for agentic indexing, and other content types (trailers, sports, news) may behave differently. Re-run the evaluation on representative content before revisiting the decision.
