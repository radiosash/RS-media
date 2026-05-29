# Page Blueprint

Use this blueprint to reproduce the user's established Notion page format for a finished personality unpacking document. The source exemplar was provided by the user: `https://www.notion.so/33c7eb32fba680859ee4e185613c3fa3`.

Do not copy the exemplar's client-specific content. Copy the structure, density, tone, table design, and editorial logic.

## Canonical Structure

1. Page title
   - `Распаковка личности {Имя Фамилия}`
   - If the client is known publicly under a shorter name, use the name the user gives.

2. Opening quote
   - One blockquote.
   - 1-2 sentences.
   - Capture the central human meaning of the unpacking, not a generic slogan.

3. `## Кто ты сейчас`
   - 2-4 paragraphs.
   - Name the client's current stage, transition, inner shift, or public-brand moment.
   - Avoid biography summary; interpret the present position.

4. `## Твое ядро`
   - 2-3 paragraphs.
   - Name the leading archetypal/expert line.
   - Connect the person's expertise, public role, values, and desired cultural shift.
   - Bold 1-3 key formulas.

5. `## Твой внутренний конфликт`
   - 3-5 paragraphs.
   - Define the main tension in precise language.
   - Use direct quotes or recognizable phrases from the source material.
   - End with a practical growth vector, not drama.

6. `## Твои сильные стороны`
   - Use an HTML table, no header row.
   - Prefer 3 columns.
   - Use 2-3 rows, usually 6-9 total cells.
   - Each cell:
     - bold quality name;
     - blank line or `<br><br>`;
     - evidence-based explanation in 3-6 sentences.
   - Good quality names are concrete: `Справедливая`, `Сильная разговорная харизма`, `Глубокая и умеешь рефлексировать`, not generic labels like `Хороший человек`.

7. `## Твои барьеры`
   - Use an HTML table, no header row.
   - Prefer 4 columns and 1 row, or 2 rows if text is too dense.
   - Each cell:
     - bold barrier name;
     - blank line or `<br><br>`;
     - how it appears;
     - why it matters for public expression or brand growth;
     - a non-shaming reframe.

8. Mission and distinction
   - Two short bold-led paragraphs:
     - `**Твоя миссия** — ...`
     - `**Твоё отличие** — ...`
   - Add 1-2 bridging sentences if needed.

9. Spacing block
   - Leave visual breathing room before the next major section. Use blank lines or Notion-compatible empty blocks after checking the enhanced Markdown spec.

10. `## Как перенести личность в блог`
    - Use a table with a header row.
    - Columns, exactly in this order:
      - `Качество личности`
      - `Цитаты из созвона / материалов`
      - `Как перенести в блог`
      - `Экспертная тема`
      - `Лайфстайл тема`
    - Use 8-12 rows.
    - Each row should transform one personality quality into content behavior.
    - The "Цитаты" column should contain direct quotes when available. If quotes are absent, use precise material-based fragments and avoid inventing quotation marks.
    - The "Как перенести в блог" column should explain the public expression principle.
    - Expert themes should be useful, specific, and aligned with the client's offer.
    - Lifestyle themes should reveal the person without oversharing.

11. `## Две главные зоны роста`
    - Numbered list with 2 items.
    - Each item starts with a bold transformation formula.
    - Add concrete implications after each formula.
    - Keep the tone supportive: growth zones are strategic next steps, not criticism.

12. Closing and CTA
    - 1 warm sentence about usefulness of the unpacking.
    - Thank the client for trust.
    - Add a soft transition to the next service/product using `cta-and-client-types.md`.
    - Adapt the CTA to the client's type and likely next step.
    - Skip the service CTA only if the user explicitly says not to include it.

## HTML Table Patterns

Use HTML tables when line breaks inside cells matter. Keep the markup simple because Notion handles presentation.

Strengths table:

```html
<table>
<tr>
<td>**Качество 1**<br><br>Доказательное описание качества, проявления и значения для бренда.</td>
<td>**Качество 2**<br><br>Доказательное описание качества, проявления и значения для бренда.</td>
<td>**Качество 3**<br><br>Доказательное описание качества, проявления и значения для бренда.</td>
</tr>
<tr>
<td>**Качество 4**<br><br>...</td>
<td>**Качество 5**<br><br>...</td>
<td>**Качество 6**<br><br>...</td>
</tr>
</table>
```

Blog-transfer table:

```html
<table header-row="true">
<tr>
<td>Качество личности</td>
<td>Цитаты из созвона / материалов</td>
<td>Как перенести в блог</td>
<td>Экспертная тема</td>
<td>Лайфстайл тема</td>
</tr>
<tr>
<td>**Качество / паттерн**</td>
<td>"Дословная цитата"; "вторая цитата"</td>
<td>Принцип переноса личности в публичное проявление.</td>
<td>"Конкретная экспертная тема"</td>
<td>"Конкретная лайфстайл тема"</td>
</tr>
</table>
```

## Editorial Standards

Address the client directly as `ты`.

Prefer strong exact formulations:

- `Ты не просто..., ты...`
- `Твоя ведущая линия — ...`
- `Твое главное напряжение не в том, что..., а в том, что...`
- `Это не слабость. Это защита. Но она может ограничивать рост.`

Avoid weak generic language:

- `у тебя много сильных сторон`;
- `ты эксперт своего дела`;
- `тебе нужно больше проявляться`;
- `важно развивать личный бренд`.

Every major interpretation should have at least one source anchor: a quote, repeated behavior, client value, career fact, content pattern, or explicit wording from the material.

Keep the document polished enough to send to the client immediately. Remove process notes, bracketed reminders, internal reasoning, and source labels unless the user explicitly wants them.

## Client-Type Fit

Before writing the final page, identify the dominant client type: doctor, expert, psychologist, entrepreneur, blogger, or a blend. Then apply `cta-and-client-types.md` to adjust:

- the mission and distinction;
- examples in `Как перенести личность в блог`;
- balance between expert and lifestyle topics;
- risk-sensitive wording;
- final CTA.
