# Architecture, Topology & ER Layout Blueprints

Source: **[GouTu AI (构图AI)](https://draw.lzkz.top)** — [Architecture Skill](https://draw.lzkz.top/skills/architecture) | [Examples](https://draw.lzkz.top/examples).

## 1. Layered Web / Microservices Architecture Template

Use a `960 × 680` canvas with 3 stacked tier bands (render group boxes **before** inner nodes):

| Tier | Y Range | Container Fill | Node Fill | Node Stroke |
| --- | --- | --- | --- | --- |
| Access / Edge Layer | `y: 80..220` | `#f1f5f9` (dashed) | `#a5d8ff` | `#1971c2` |
| Application / Domain Services | `y: 260..440` | `#f4fce3` (dashed) | `#b2f2bb` | `#2f9e44` |
| Data / Infrastructure Layer | `y: 480..620` | `#fff9db` (dashed) | `#ffec99` | `#f08c00` |

- Keep each tier container `x: 60`, `width: 840`.
- Place 3–4 nodes per tier at `width: 160`, `height: 70`, spaced `40–60 px` apart.
- If a tier has 5–6 services, split it into **2 rows of 3** inside a taller tier box (`height: 220`).
- Connect tiers with vertical or orthogonal polyline arrows, placing short protocol labels (`REST`, `gRPC`, `SQL`, `Pub/Sub`) beside the midpoint.

## 2. Entity-Relationship (ER) Grid Template

- Canvas grid: 2 columns × 2–3 rows, card size `220 × 150 px`, horizontal gap `120 px`, vertical gap `90 px`.
- Inside each entity box, format text with newline-separated lines:
  ```text
  orders
  ──────────
  PK id (uuid)
  FK user_id
  status (enum)
  total_cents
  ```
- Place central join/aggregate entities (`users`, `orders`) in the inner columns to minimize arrow crossings.
- Label cardinality (`1:N`, `N:M`, `1:1`) with standalone `fontSize: 14` text near arrow midpoints.

## 3. Data Pipeline / ETL Stage Template

- 4 vertical stage columns (`x: 60`, `300`, `540`, `780`, each `width: 200`, `height: 360`), representing **Ingest → Stream/Transform → Storage → Analytics**.
- Use `ellipse` for external apps/SDKs and BI dashboards, `rectangle` for Kafka/Flink/Warehouse services, and `diamond` for validation/routing steps.
- Always annotate data formats (`JSON`, `Protobuf`, `Parquet`, `SQL`) on inter-stage arrows.

## 4. Common Pitfalls Caught by `goutu validate`

- Putting 6+ services in a single horizontal strip (hard to read in docs/slides).
- Drawing group boxes *after* inner nodes in the JSON array (covers up inner boxes when fill is non-transparent).
- Missing `boundElements` on container rectangles when `containerId` is set on text (invisible labels in Excalidraw).
