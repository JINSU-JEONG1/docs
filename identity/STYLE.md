# Document identity

Status: Draft. This file defines the shared identity of user-facing documents produced from this repository. Undecided values must not be inferred or presented as established preferences.

## Application

Apply this guide when creating a new user-facing document or intentionally redesigning an existing one.

Do not apply it to extraction, conversion, merging, analysis, or a minor edit that should preserve an existing document's style.

Precedence:

1. Explicit instructions for the current task
2. An approved project or format template
3. The established style of an existing document when redesign was not requested
4. This guide
5. Neutral, restrained defaults for any remaining undecided details

## Identity statement

| Decision | Direction |
|---|---|
| Core impression | Clear, structured, calm, and comfortable to read |
| Distinctive traits | Technical-document structure with a restrained grayscale and lavender visual system |
| Intended audiences | Readers of technical materials, internal reports, meeting notes, and explanatory documents |
| Qualities to avoid | Dense pages, ornamental or artistic presentation, generic corporate styling, excessive formality, navy-and-brass palettes |

## Voice and writing

| Decision | Direction |
|---|---|
| Tone | Conclusion-first Korean writing using polite `~습니다/~입니다` endings; direct and neutral rather than deferential or bureaucratic |
| Information density | Balanced: normally use about 65–75% of the available area for content and leave 25–35% as breathing room |
| Sentence and paragraph style | One judgment or action per sentence; one idea per paragraph; normally 2–4 sentences per paragraph |
| Reading flow | Lead the reader through a connected path: conclusion → reason → action → exception. Use narrative continuity without literary or decorative prose. |
| Terminology and naming | Prefer familiar, broadly understood words; use technical terms only when they improve precision and define them on first use when needed |
| Korean and English usage | Write explanations in Korean; preserve standard product names, identifiers, commands, code, and technical terms when translation would reduce precision |

### Writing rules

- Present the conclusion, recommendation, decision, or required action before supporting detail.
- Structure detail as conclusion → primary reasons → supporting evidence → references.
- Distinguish confirmed facts, analysis, recommendations, decisions, and unresolved items.
- Use polite `~습니다/~입니다` endings throughout, for explanation and procedures alike. Avoid heavier deferential forms such as `~드립니다` or `~바랍니다`, and avoid bureaucratic stiffness — keep the tone direct and neutral rather than formal for its own sake.
- Prefer short, ordinary words over bureaucratic expressions and abstract noun phrases.
- Place conditions and exceptions beside the statement they qualify.
- Organize substantial explanations around the reader's questions and actions: what it is, why it matters, when to use it, how to use it, what can go wrong, and how to respond.
- Move from known information to new information. Reuse the previous sentence's main term as the next sentence's starting point when that makes the relationship easier to follow.
- State causal, conditional, and contrasting relationships clearly. Join related statements into a short paragraph instead of presenting them as disconnected facts. Getting the polite ending right is not enough — a paragraph where every sentence is grammatically correct but reads as a flat list of facts ("뚝뚝 끊기는" prose) still fails this rule. Use connective words when sentences are actually related: `그래서`/`그러므로` for a result, `이렇게 ~때문에`/`~므로` to fold a cause into the next sentence, `다만`/`그 덕분에` for a contrast or benefit. When a paragraph turns out to really be a flat set of parallel facts (e.g. one license per version), do not force it into one run-on sentence — pull it into a small table instead (see the table rule below). A standalone caution that does not connect to its neighbors usually reads better lifted into a `> **주의:**` callout than left as a bare paragraph line.
- Use prose for reasoning, context, tradeoffs, and exceptions. Use lists for independent items, genuine sequences, checks, and quick reference.
- Within a list item, connect the rule, reason, and required action when the reason helps the reader make the right decision.
- Do not imitate fiction with suspense, metaphor, decorative description, or delayed conclusions. The useful narrative quality is continuity, not drama.
- Make dates, quantities, units, owners, deadlines, and action items explicit.
- Ensure that titles and headings alone reveal the document's purpose and reasoning path.

## Visual system

| Decision | Direction |
|---|---|
| Primary colors | Cool grayscale: soft white, white, near-black, and neutral gray |
| Supporting and accent colors | A blue-gray lavender family used sparingly; reserve pale lavender for fills and dark lavender for text or high-contrast emphasis |
| Heading typography | Pretendard Bold or SemiBold |
| Body typography | Pretendard Regular |
| Spacing and margins | Balanced and slightly relaxed; preserve roughly 25–35% visual breathing room when the format permits |
| Shapes and recurring motifs | Modestly rounded information containers, orderly grids, and light dividers; avoid turning every section into a card |
| Icons, illustrations, and photography | Use simple linear icons and rich, purposeful visual material; give each visual one primary focal point rather than several competing effects |
| Tables and charts | Unfilled bold table headers with a dark bottom rule, horizontal dividers, and charts that use lavender for the primary message and grayscale for comparison |

### Color roles

| Role | Color | Use |
|---|---|---|
| Page background | `#FAFAFC` | Default background when the format supports it |
| Surface | `#FFFFFF` | Cards, tables, and raised information areas |
| Primary text | `#202026` | Headings and body text |
| Secondary text | `#666672` | Captions, metadata, and supporting information |
| Divider | `#E5E3E9` | Borders, separators, and inactive structure |
| Pale lavender | `#ECE8F6` | Highlight fills and selected areas |
| Lavender | `#8B72BE` | Icons, chart series, key numbers, and small accents |
| Dark lavender | `#60468F` | Links, emphasis text, and accessible accents on light backgrounds |

Keep grayscale at roughly 85–90% of the visual composition and lavender at roughly 10–15%. Do not use pale lavender as body text on a light background.

Semantic colors are exceptions to the grayscale-and-lavender system. Use them only when the status itself carries meaning.

| Status | Foreground | Pale fill |
|---|---|---|
| Success | `#3F7D68` | `#E5F1EC` |
| Warning | `#9A6424` | `#F7EEDB` |
| Error | `#A94F55` | `#F8E6E8` |
| Information | `#60468F` | `#ECE8F6` |

### Typography

- Use Pretendard across headings and body text; create hierarchy through size and weight rather than a second decorative typeface.
- Use Bold for document titles, SemiBold for section headings, and Regular for body and supporting text.
- Use a monospace typeface only for code, commands, paths, and fixed-width technical values.
- When Pretendard is unavailable and cannot be installed or embedded, use `Noto Sans KR`, then `Malgun Gothic`, as fallbacks and disclose the substitution for final artifacts.
- Do not use IBM Plex as a default identity typeface.

### Spacing and shapes

- Keep paragraphs to roughly 3–6 rendered lines when practical; split longer passages by idea rather than by arbitrary length.
- Use about 0.5–1 body-line of space between paragraphs and 1.5–2 body-lines before a section heading.
- Use modest corner radii: approximately 6–10 px for digital surfaces or an equivalent restrained radius in document formats.
- Prefer no shadow. When separation requires one, use a subtle shadow with low contrast.
- Do not combine extensive lavender fills, rounded cards, and shadows across every section; this produces a generic application-dashboard appearance.

### Tables

- Leave table headers unfilled. Set header text in bold `#202026` and separate the header from the body with a single `#202026` bottom rule. Use `#E5E3E9` for body dividers.
- Prefer horizontal dividers and omit vertical grid lines unless they are necessary to follow a dense matrix.
- Keep ordinary body rows white. Use extremely subtle alternating row fills only when a long table is difficult to track horizontally.
- Align text to the left and numeric values to the right. Keep alignment consistent within each column.
- Use `#60468F`, bold weight, or a pale-lavender fill to emphasize important values; avoid stacking all three treatments without a reason.
- Apply modest rounding to an outer table container when the format supports it. Keep the internal grid square and orderly.
- Use semantic colors only for actual status values, warnings, or errors.

### Charts

- Use `#8B72BE` for the primary data series and `#60468F` for a selected or specially emphasized series.
- Use `#A8A6AF` for comparison data and `#D5D3DA` for baselines, historical context, or inactive series.
- When several categories must be distinguished, use a controlled lavender value scale before introducing unrelated colors.
- Reserve semantic colors for data that represents success, warning, error, or another real status.
- Use a white or soft-white background without a decorative frame, gradient, 3D treatment, or shadow.
- Minimize grid lines and axis decoration. Preserve only the structure necessary to read values accurately.
- Prefer direct labels to a separate legend when labels remain legible.
- Show data labels only for values needed to understand the chart's message.
- Give each chart one primary message and make the visual emphasis match that message.

### Icons

- Use simple linear icons with consistent stroke weight, rounded line endings, and restrained geometry.
- Use one approved icon family within a document. Do not mix unrelated outline, filled, duotone, 3D, or hand-drawn styles.
- Use `#202026` or `#666672` by default and reserve `#8B72BE` for meaningful emphasis.
- Use icons to improve navigation, recognition, or explanation. Do not attach an icon to every heading or paragraph as decoration.
- A small set of plain marker emoji (e.g. ⚠️, ✅, 📌) may be used sparingly as section or callout markers when they aid scanning. Avoid novelty symbols, ambiguous metaphors, icons with unnecessary internal detail, and overusing markers to the point of visual clutter.
- Pair unfamiliar icons with a text label. Never rely on icon shape or color alone to communicate critical meaning.

### Images and diagrams

- Use photographs, screenshots, diagrams, and illustrations generously when they improve understanding, orientation, recall, or context.
- Prefer adding a useful visual to adding another explanatory paragraph. Do not merely place a visual beside text that repeats the same information in full.
- Give each visual one primary message and one visual focal point. Use only one distinctive accent, highlight, or stylistic kick within that visual.
- Keep the remaining elements quiet through grayscale, consistent line weight, simple shapes, and restrained lavender.
- Preserve the document's breathing room. A visual-rich document must not become a dense collage.
- Crop screenshots and photographs to the relevant content. Remove or redact private, confidential, and irrelevant information.
- Annotate screenshots with a limited sequence of numbers, arrows, or lavender highlights that follows the reader's task path.
- Build diagrams in a clear left-to-right or top-to-bottom flow. Avoid crossing connectors and place one concept in each node.
- Use lavender for the primary path or focal node and grayscale for supporting nodes and connectors.
- Use natural image treatment without strong filters, dramatic shadows, 3D effects, or multiple competing visual styles.
- Add concise captions, labels, alt text, and source information when they are needed to understand, verify, or access the visual.

## Format conventions

Record only decisions that differ by format or are necessary to preserve the shared identity.

### Markdown

Markdown documents must remain easy to scan as plain text and in a rendered view. Use the repository's established Markdown flavor; otherwise use portable CommonMark with GitHub Flavored Markdown features where they materially improve the document.

#### Structure

- Use one level-one heading for a standalone title and do not skip heading levels.
- Start every standalone Markdown document with the title, a document information or version table, and a table of contents, in that order.
- Write headings that reveal the section's conclusion, subject, or reader task. Avoid vague headings such as `Overview` when a more informative label is available.
- For reports and explanatory documents, place a short conclusion, decision, or summary immediately after the title. Do not force this section into reference pages where readers arrive to look up a specific item.
- Organize for layered reading: title → conclusion or summary → descriptive section headings → supporting detail → references.
- Keep paragraphs to one idea and normally 2–4 sentences. Split a rendered paragraph that grows beyond roughly 3–6 lines when there is a natural idea boundary.
- Use lists for parallel items, steps, decisions, and action items. Prefer 3–7 items in one group and avoid nesting beyond two levels when another structure is clearer.

#### Information elements

- Use blockquotes with a bold plain-language label for portable callouts. The standard labels are `결론`, `결정`, `주의`, and `참고`.
- Write callouts in the portable form `> **레이블:** 내용`. Do not depend on GitHub alerts, Confluence panels, Jira status elements, or other platform-specific syntax.
- Keep a callout focused on one message and normally within 1–3 sentences. Use it for information that deserves interruption or immediate recognition, not for routine paragraphs.
- Use Markdown tables for comparisons and repeated fields, not for page layout. Split or restructure a table when its width makes ordinary reading difficult.
- Keep table labels short, align numeric columns consistently, and place the most important columns first.
- Use fenced code blocks with a language identifier. Separate commands, output, and explanatory text rather than mixing them in one block.
- Use inline code for commands, paths, identifiers, field names, and literal values—not for ordinary emphasis.
- Use descriptive link text. Prefer relative links for repository-local files and avoid bare URLs in prose when a meaningful label is available.
- Add images with useful alt text and a short caption or source line when context is not already clear. Store repository-owned visuals in an appropriate project or shared asset directory and link them relatively.

#### Visual identity and portability

- Do not use raw HTML, repeated inline styling, Unicode decoration, badges, or emoji merely to simulate the visual identity.
- Apply Pretendard, the grayscale-and-lavender palette, spacing, and callout appearance through an approved renderer, stylesheet, or export template when one exists.
- Keep the source readable without that renderer. Meaning must not depend on color, font, or visual placement alone.
- Add YAML frontmatter only when the documentation system requires it or the user requests it.
- Preserve UTF-8 and use LF or the repository's established line endings consistently.

#### Review

- Confirm that the title, opening summary, and section headings communicate the document's purpose and conclusion during a short scan.
- Check heading hierarchy, list numbering, table structure, code fences, image paths, and repository-local links.
- Re-read each prose paragraph on its own: if adjacent sentences read as independent facts rather than a connected explanation, add the connector or restructure per the reading-flow rule above before moving on.
- Preview the rendered result when a renderer is available, but also inspect the raw Markdown for maintainability.

### Word

기준 샘플은 2026-11-06에 선택했습니다.

- **문서 모양:** [Microsoft Professional Business Report](https://word.cloud.microsoft/create/en/business-templates/)의 레이아웃과 제목·본문 구분을 참고합니다.
- **기술 문서 구성:** [Smartsheet Software Technical Specification](https://www.smartsheet.com/free-technical-specification-templates)의 다음 구성을 기본으로 삼습니다. 문서 목적에 필요한 항목만 사용합니다.
  1. 개요 — 목적, 독자, 범위, 참고 자료
  2. 전체 설명 — 배경, 주요 기능, 운영 환경, 제약과 가정
  3. 시스템 기능
  4. 외부 인터페이스
  5. 비기능 요구사항 — 성능, 안전, 보안, 품질
  6. 부록

원본 파일은 `templates/word/reference/`에 보관합니다. 한글 문서에 적용할 세부 서식은 두 샘플을 결합한 초안을 보고 정합니다.

### PowerPoint

Undecided.

### Excel

기준 시안은 2026-11-21에 선택했습니다(`templates/excel/[draft]design-option-a-input-1.png`). 공통 표 규칙을 따르는 미니멀 라인 방식이고, 사람이 적는 입력칸만 연한 테두리로 구분합니다.

- **시트 여백:** 격자선을 끄고 A열(너비 2)과 1행을 빈 여백으로 둡니다. 제목은 B2, 부제는 B3에 둡니다.
- **글자:** 제목은 16pt Bold, 부제는 10pt `#666672`, 헤더와 본문은 10pt를 씁니다.
- **헤더:** 채움 없이 Bold 글씨와 아래쪽 `#202026` 선 하나로 구분합니다. 행 높이는 28pt입니다.
- **본문:** 흰 바탕에 행 높이 22pt, 행 사이에는 `#E5E3E9` 가로선만 둡니다.
- **정렬:** 글자는 왼쪽(들여쓰기 1), 숫자는 오른쪽, Y/N과 코드 값은 가운데입니다. 헤더도 같은 열의 데이터 정렬을 따릅니다.
- **입력칸과 계산칸:** 입력칸은 `#E5E3E9` 얇은 사각 테두리로 감쌉니다. 수식으로 채워지는 칸은 테두리 없이 `#666672` 글씨로 두어 고치지 않는 칸임을 드러냅니다.
- **강조:** 셀 값에 배경색이나 글자색을 입히지 않습니다. 상태 색은 실제 오류나 경고를 알릴 때만 씁니다.
- **사용 편의:** 헤더 아래 틀 고정과 자동 필터를 기본으로 켭니다. 선택지가 정해진 칸은 드롭다운으로 제한합니다.
- **작성용 양식:** 남에게 작성을 맡기는 파일은 첫 시트에 작성 안내(시트 용도, 작성 순서, 입력 규칙, 예시)를 둡니다.

기본 양식은 `templates/excel/`에 둡니다.

### PDF

Undecided.

## Templates and assets

- Approved templates live in `../templates/<format>/`.
- Shared fonts, logos, icons, and images live in `../assets/`.
- Record the purpose and preferred use of each approved template or asset here when it is added.
- Do not substitute an unavailable brand asset without making the substitution explicit.

## Identity review

Before delivering a document governed by this guide, confirm that it:

- follows every decided identity rule relevant to its format
- uses an approved template when one applies
- remains consistent across headings, body text, tables, charts, and supporting visuals
- avoids qualities explicitly listed under `Qualities to avoid`
- does not invent a preference for any item still marked `Undecided`
