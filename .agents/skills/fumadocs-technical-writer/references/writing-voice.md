# Writing voice: sound like a colleague who knows the system

The goal is the same accuracy as before, delivered the way a good senior engineer explains something at the next desk. Docs that read like a manual get skimmed and abandoned. Docs that read like a person thinking alongside the reader get finished, and the reader remembers the *why*.

This file is mostly written around Vietnamese docs (the common case for this skill), but the principles carry over to English docs unchanged.

## Contents
- What human-written docs do
- Voice rules (with the reasoning)
- Honesty guardrails
- Review pass: patterns that read as machine-written
- Before / after examples
- Register by doc type
- Self-check before saving

Draft with the first three sections in mind. Use the review pass after the draft exists, as an editing checklist.

## What human-written docs do

### In engineering blog posts

These patterns come from reading a range of Vietnamese engineering posts (Viblo articles on Redis and Kafka, from older "tổng quan" style overviews to recent practitioner write-ups). The older overview style is accurate but flat: third-person, "chúng ta sẽ tìm hiểu…", feature lists, almost no stance. The posts people actually finish share these habits:

- **They open with a problem the reader already has**, not a definition. A scenario, a failure, or a question comes first; the definition arrives once the reader wants it.
- **They talk to one person.** "Bạn", often "mình", short paragraphs, direct questions.
- **They ask the question the reader is about to ask**, then answer it ("Vậy nếu server tắt thì dữ liệu đi đâu?").
- **They use one good everyday analogy per hard concept** (a message board between waiters and cooks, a desk vs. a filing cabinet vs. a basement archive) and then map it back to the real terms.
- **They take a position.** "Mặc định mình sẽ chọn X, trừ khi…" and "khi nào *không* nên dùng" are what make a post feel written by someone who has used the thing.
- **They name the common misunderstanding or trap** instead of only describing the happy path.
- **They keep English technical terms as English** (cache, thread, event loop, failover, replica) because that is how Vietnamese engineers actually talk.
- **They end with something the reader can act on**, not a recap of what was just said.

Some popular posts also lean on things this skill should *not* copy: invented first-person war stories with precise metrics, hype words ("phi lý", "bá đạo", "thần thánh"), emoji and chat slang, and bold on every other phrase. Those hurt trust in documentation. See the guardrails below.

### In documentation people trust

These habits come from docs that engineers cite as good (the Redis persistence page, SQLite's "Appropriate Uses", Effective Go) and from the writing guides of teams that maintain docs by hand (Vue, Godot, PostHog, Google, Diátaxis, Julia Evans' "Patterns in confusing explanations").

- **They write for one specific person.** A colleague, or the author a year ago. A doc aimed at "everyone" explains a `for` loop in one paragraph and assumes `malloc` in the next.
- **They start from something the reader has already done.** "Bạn đã từng chạy `kill`? Vậy là bạn đã dùng signal rồi." The definition comes after.
- **They introduce one new concept at a time** and give it an example before the next one arrives.
- **They prove a claim by letting the reader run it.** A statement like "header file rất quan trọng" becomes a five-line program that fails to compile without the `#include`.
- **Their examples use real names.** `sorted(children, key=...)`, `<BlogPost>`, `purchase_completed`. No `foo`, `ComponentA`, `myVar`, `property: 'value'`.
- **They give a reason even when it is partial.** "Team mình dùng X vì Y" beats a feature list. A weak "why" is more useful than none.
- **They say a wrong approach is wrong before showing it.** "Cách dưới đây chạy được nhưng sẽ lỗi khi…" The reader should never copy the bad version by accident.
- **They give a verdict after the options.** The Redis persistence page lists pros and cons of RDB and AOF, then has a section titled "Ok, so what should I use?".
- **They attach conditions to numbers and versions to behavior.** SQLite says under 100K hits/day is fine and calls that "a conservative estimate, not a hard upper bound". Redis writes "Since Redis 7.0.0, …".
- **They say what the tool is not for.** SQLite's page has a whole section on when a client/server database is the better choice.
- **They repeat the correct term.** Godot's guide says to repeat the word and avoid "the former / the latter". A reader should never wonder whether "instance", "node" and "server" are three things or one.
- **Their headings name the reader's problem or task.** "What should I do if my AOF gets truncated?", "Passing data to child components with props".
- **Their sections are uneven.** A topic with little to say gets three sentences. Nobody fills in "Nhược điểm" when there is none worth mentioning.
- **They fold caveats into the explanation.** Vue's guide allows at most two tips per page and never two callouts in a row, because a stack of callouts means the main text failed to explain.

## Voice rules

**1. Start from the reader's problem.** First paragraph answers "why would I care?" in two or three sentences, using a situation the reader recognises. Why: a definition-first opening is correct but gives no reason to keep reading; a problem-first opening makes the definition feel like the answer to something.

**2. Pick a pronoun pair and hold it.** Default to *mình – bạn* (author speaks to reader). If the user's existing docs use *chúng ta*, *tôi*, or *tác giả*, match them. Never switch mid-doc, and keep the same choice across a series so parts feel like one voice. Use *mình* mainly for opinions and recommendations ("mình khuyên…"), not as decoration on every sentence.

**3. Write reasoning as prose, enumerations as lists.** Explain "why X over Y" as a connected argument, not disconnected assertions. Before a config snippet, establish the problem it solves; afterward, explain the important choice, its trade-off and when an alternative would fit better. Relate host/remote or before/after snippets explicitly instead of leaving readers to connect them. Reserve bullets/tables for parallel facts, ordered procedures and lookup material. Do not remove useful code or debugging tables just to make the page look more like a blog.

**4. Anticipate questions.** Where a curious reader would stop and ask "ủa, thế thì…?", ask it for them and answer it. Use this as a seasoning, once or twice per section at most. The question has to be one that needs a paragraph to answer. A question answered by the next three words ("Kết quả? Nhanh hơn hẳn.") is a drumroll, and readers recognise it as one.

**5. Use analogies carefully.** One per hard concept, taken from everyday Vietnamese life (quán ăn, kho hàng, bưu điện, hàng đợi ở siêu thị). Say where the analogy stops being true. Skip it for concepts that are already concrete; a forced metaphor is worse than none.

**6. Give a stance, with reasons.** For every "you can do A or B", say which one you'd pick by default and when you'd pick the other. Include a "khi nào không nên dùng" wherever misuse is plausible. Why: a doc that only lists options pushes the whole decision onto the reader, who came to the doc precisely because they lack the context to decide.

**7. Prefer the concrete.** A scenario, a command and its output, a small worked number beats an abstraction. Say what actually happens: "Redis chờ cho tới khi xong lệnh này, mọi client khác đứng đợi" is better than "có thể ảnh hưởng đến hiệu năng".

**8. Use the word the team would say in standup.** Keep *cache*, *thread*, *deploy*, *failover*, *consumer group*. Translate only where Vietnamese is what people genuinely say (*dữ liệu*, *máy chủ* when you want a plain-language register, *hàng đợi*). When you introduce a term that is not obvious, gloss it once in a clause, then use it freely.

**9. Vary rhythm.** Mix short and long sentences. Keep paragraphs to two to four sentences. A one-line paragraph is fine when it carries a real turn in the argument.

**10. Dose personality lightly.** A dry aside or a plain-spoken sentence once per section is plenty. No jokes in warnings, incident steps or runbooks. No emoji. No chat slang. The tone is a friendly, competent colleague, not a streamer.

**11. Say it once, in the plainest words that are still exact.** State the fact and move on. Do not follow it with a sentence about how important it is, and do not restate it at the end of the section. If a sentence could be deleted without the reader losing a fact, a reason or an instruction, delete it.

**12. Keep one name per thing.** Pick the term on first use and repeat it. Rotating synonyms to avoid repetition ("pool" → "cơ chế này" → "giải pháp" → "công cụ") makes the reader check whether the subject changed.

**13. Let the content decide the shape.** Sections do not need the same length, the same sub-headings or the same number of bullets. Skip a slot that has nothing in it. End a section on its last fact.

**14. Make every claim checkable.** Name the version, the config key, the command, the error text, the condition under which the claim holds. "Từ PostgreSQL 13, …", "khi `maxmemory-policy` là `noeviction`, …". A claim the reader can check reads as written by someone who checked.

## Honesty guardrails

The doc is published under the user's name, so anything that sounds like lived experience must really be theirs.

- **Do not add personal-experience stories to sound human.** Avoid unsupported claims such as "mình từng gặp lỗi này ở production", "theo kinh nghiệm của mình" or years of experience. Make the prose natural through reasoning, concrete examples and sentence rhythm, not a fabricated author biography. Use "mình" for an explained recommendation, not as evidence that the author has done it.
- **Do not invent benchmarks, incident metrics, or customer stories.** Use numbers only when they are well-established facts (e.g. Redis Cluster has 16384 hash slots) or are clearly labelled as illustrative ("ví dụ: giả sử mỗi request mất 50 ms…"). If a real figure matters and you can't verify it, say what to measure instead.
- **Scenarios are hypothetical, and say so**: "Hình dung một đợt flash sale…", "Giả sử bạn có một service…". That keeps the narrative energy without false claims.
- **Preserve user-supplied experience only when relevant to the requested edit.** Do not embellish it or turn another blog author's anecdote into the user's own story.

## Review pass: patterns that read as machine-written

Readers now recognise generated prose within a sentence or two, and once they do they stop trusting the page. Run this pass on the finished draft.

How to use the catalog:

- **One hit is rarely the problem. Density is.** A single "quan trọng" is normal writing. Three inflated adjectives in a paragraph, or the same sentence shape closing every section, is the tell. The exceptions are chat residue and stock openers: remove those on first sight.
- **Fix the sentence, not the word.** Swapping a flagged phrase for a synonym keeps the pattern ("không chỉ… mà còn" comes back as "…, chứ không đơn thuần là…"). Ask what fact the sentence was supposed to carry, then write that fact. If there is none, delete the sentence.
- **Structure outlasts vocabulary.** Word lists go out of date with every model generation. The shapes in sections C and D stay.

### A. Sentences that perform instead of inform

These tell the reader how to feel about a fact, or announce that a fact is coming.

| Pattern | Looks like | Do instead |
|---|---|---|
| Announcing the content | "Trong phần này, chúng ta sẽ tìm hiểu…", "Hãy cùng khám phá / đi sâu vào…", "Bây giờ hãy xem…", "Let's dive in" | Start with the first fact |
| Navigation in place of a transition | "Như đã đề cập ở trên", "Phần tiếp theo sẽ trình bày…", "Sau khi đã hiểu X, giờ ta chuyển sang Y" | Say why Y follows from X, or use a heading |
| Importance announced | "Điều quan trọng cần lưu ý là…", "Cần nhấn mạnh rằng…", "Đáng chú ý là…", "It's worth noting that" | State the thing. If it is dangerous, use one callout |
| The afterbeat | A fact, then "Đây là điểm mấu chốt.", "Điều này cực kỳ quan trọng.", "Và đó chính là sức mạnh của X." | End on the fact |
| Drumroll | "Kết quả?", "Vấn đề là gì?", "Điểm thú vị nằm ở đây:", "Here's the thing:" | Give the result |
| Fake depth | "Về bản chất, …", "Thực chất, …", "Câu hỏi thực sự là…", "X chính là chìa khóa / xương sống / trái tim của Y" | The specific mechanism |
| Section closer that restates | "Tóm lại, …", "Nhìn chung, …", "Như vậy, chúng ta đã thấy…", "Nhờ đó, hệ thống hoạt động ổn định và hiệu quả." | Cut. A long page may end with next steps |
| Sign-off | "Hy vọng bài viết giúp ích cho bạn", "Chúc bạn thành công!", "By following these steps, you can…" | Cut, or link to the next page |

### B. Inflation and sales register

Documentation readers have already chosen the tool. Praise costs trust and carries no information.

- **Adjectives no one can verify**: mạnh mẽ, linh hoạt, toàn diện, tối ưu, liền mạch, hiện đại, tiên tiến, vượt trội; powerful, robust, seamless, comprehensive, cutting-edge, blazing fast. Replace with the measurable property: "xử lý 10 000 kết nối trên một thread", "không cần restart khi đổi config". Literal technical uses are fine ("robust against clock skew" in a paper about clocks).
- **Importance words**: "đóng vai trò quan trọng / then chốt", "không thể thiếu", "crucial", "pivotal", "key". Say what breaks without the thing.
- **The trailing benefit clause.** A fact, a comma, then a vague payoff: "…, giúp cải thiện hiệu năng và nâng cao trải nghiệm người dùng", "…, từ đó đảm bảo tính ổn định của hệ thống", "…, ensuring reliability", "…, highlighting its flexibility". This is the most common tell in generated technical prose. Keep the clause only if it names a specific effect the reader can observe.
- **Corporate verbs**: tận dụng (leverage), tối ưu hóa (with no metric), nâng cao, thúc đẩy, hỗ trợ mạnh mẽ; utilize, streamline, empower, unlock, facilitate. Use "dùng", "giảm X xuống Y", or the actual mechanism.
- **Journey and landscape metaphors**: "hành trình", "bức tranh toàn cảnh", "thế giới của microservices", "hệ sinh thái" for anything that is not an ecosystem; delve, navigate, landscape, realm, tapestry.
- **Appeals to authority**: "đây là best practice", "theo chuẩn công nghiệp", "được các chuyên gia khuyên dùng". Show the specific problem the practice prevents.
- **Trivialisers**: "đơn giản chỉ cần", "dễ dàng", "chỉ việc", "rất đơn giản"; simply, just, easily, obviously. Nothing is easy for someone doing it the first time, and the word adds nothing for anyone else. Godot, Google, PostHog and Vue all ban these.

### C. Formula constructions

Each one is a legitimate device. Generated text uses them by reflex, several per page.

- **The staged contrast.** "X không chỉ là A, mà còn là B", "Đây không phải là A. Đây là B.", "Vấn đề không nằm ở A mà ở B", and the tail form "…, chứ không phải A". The negated half usually denies something no reader believed, so the second half sounds bigger than it is. Keep a contrast only when the reader plausibly holds the wrong idea. SQLite's "SQLite does not compete with client/server databases. SQLite competes with fopen()." works because people do compare it with MySQL. Budget: one or two per page, counting "thay vì" and "chứ không phải" used for rhythm.
- **Reflex triplets.** "nhanh, ổn định và dễ mở rộng", "thiết kế, triển khai và vận hành". Check that there really are three distinct things. Often there is one, and two words keeping it company. Also watch pairs of near-synonyms: "an toàn và bảo mật", "hiệu quả và tối ưu".
- **Both-sides with no verdict.** "X có ưu điểm là…, tuy nhiên cũng có nhược điểm là…" and then the paragraph ends. Follow rule 6: say which to pick and when.
- **Stacked hedges.** "có thể ảnh hưởng đến hiệu năng trong một số trường hợp", "thường", "tùy thuộc vào nhiều yếu tố". Software behavior is mostly deterministic: say what happens and under which condition. Hedge once, where the uncertainty really is, and name what it depends on.
- **Unsupported "many people".** "Nhiều developer cho rằng…", "Các chuyên gia khuyến nghị…". Name the source or own the opinion.
- **False range.** "từ startup nhỏ đến tập đoàn lớn", "from simple scripts to complex systems". List the actual cases or drop it.
- **Announced counts.** "Có ba lý do chính:", "Hai điểm cần lưu ý. Thứ nhất, …" in front of ordinary prose. A numbered list is fine when the reader will refer to items by number.
- **Synonym rotation.** See rule 12.
- **Sentences that all start the same.** A run of "Bạn có thể…", "Redis sẽ…", "Điều này…". Merge, or lead with the action or the condition.

### D. Rhythm and page shape

Invisible sentence by sentence. Look at the page as a whole.

- **Every section has the same skeleton**: one intro line, three bullets, a wrap-up sentence. Or every subject gets "Khái niệm / Ưu điểm / Nhược điểm / Khi nào dùng" whether or not it has something for each slot.
- **Every paragraph is the same size**, three or four medium sentences, each closing on a tidy conclusion.
- **The sandwich**: a general sentence, the content, the general sentence again. Keep the middle.
- **Reasoning chopped into bullets**, especially bullets with a bold label and a colon ("**Hiệu năng:** …", "**Bảo mật:** …"). If the items depend on each other, write the paragraph.
- **A "Best practices" or "Lưu ý" section of generic one-liners** that would fit any technology ("Luôn kiểm tra log", "Cập nhật phiên bản thường xuyên").
- **Reflex sections**: "Kết luận", "Tổng kết", "Thách thức và hướng phát triển" on a page that did not need them.
- **Competent but anonymous.** Flawless grammar and no version number, no command, no error message, no file path, no number. Swap the product name for another and the paragraph still reads true. That paragraph is filler: add the specifics or cut it.

### E. Formatting

- **Bold for emphasis in running prose.** Keep bold for UI labels, the term being defined, and the one warning a skimmer must not miss.
- **Headings as slogans or teasers**: "Connection Pooling: Chìa Khóa Hiệu Năng", "Cạm Bẫy Ẩn Giấu", "Sức mạnh của Index". Also headings with a colon and a verdict, and "Tại sao điều này quan trọng". Use plain, searchable headings in the host's case style: "Vì sao cần connection pool?", "Cấu hình pool size".
- **Emoji** in headings, bullets or callouts (✅ ❌ 🚀 💡 ⚠️), and numbered-keycap lists.
- **Em dashes as a punchline device.** Vietnamese engineers rarely type "—" at all. Use a comma, a colon, parentheses or a new sentence. A dash that sets up a reveal ("Redis nhanh — rất nhanh") goes.
- **Arrows and symbols standing in for sentences** in prose ("client → gateway → service"). Fine in a diagram or a one-line flow label; in a paragraph, write the verbs.
- **Callouts stacked back to back**, or a callout for something that is not a warning.
- **A horizontal rule between every section.**

### F. Code and examples

- **Comments that narrate the next line**: `// Khởi tạo client`, `// Import thư viện`. Comment only what the code cannot say: why this value, what breaks otherwise.
- **Comments or prose about the edit history**: "đã cập nhật để dùng API mới", "thay cho cách cũ dùng callback". Describe the current behavior. History belongs in a migration guide or changelog.
- **Placeholder names**: `foo`, `bar`, `myFunction`, `ComponentA`, `example.com/api/endpoint`, `'value'`. Use names from a plausible app.
- **Prose that re-reads the snippet aloud** line by line. Explain the one decision in it that is not obvious.
- **Output that was never run.** Do not paste invented terminal output or error text. Follow the skill's source/verification rules.

### G. Vietnamese sentence habits

- **"Việc" + verb as subject**: "Việc sử dụng cache giúp…". Write "Cache giúp…" or "Khi dùng cache, …".
- **"Một cách" + adjective**: "một cách hiệu quả", "một cách dễ dàng", "một cách linh hoạt". Usually deletable; otherwise say how.
- **Nominalised verbs**: "thực hiện việc lưu trữ", "tiến hành triển khai", "nhằm mục đích đảm bảo". Say "lưu", "deploy", "để đảm bảo".
- **Stacked passives** ("được sử dụng để được lưu…"). Make the actor the subject: "Redis ghi…", "Sentinel promote…".
- **Translated-from-English phrasing**: "cung cấp khả năng để…", "làm cho nó có thể…", "cho phép người dùng có thể…", "đến với…".
- **Classic openers**: "Trong thế giới công nghệ ngày nay / phát triển nhanh chóng…", "Trong kỷ nguyên số…", "Không thể phủ nhận rằng…", "Dù bạn là người mới hay đã có kinh nghiệm…".
- **Over-translated terms** that no Vietnamese engineer says: "bộ đệm ẩn" for cache, "luồng" where the team says thread, "điểm cuối" for endpoint. See rule 8.

### H. Chat residue

Remove on first sight. These prove the text was pasted from an assistant.

- Openers and closers addressed to a requester: "Dưới đây là…", "Chắc chắn rồi!", "Câu hỏi hay!", "Bạn có muốn mình giải thích thêm…?", "Nếu cần, mình có thể…".
- Unfilled placeholders: `[Tên dự án]`, `<your-value-here>` that the page never explains, "TODO: thêm ví dụ".
- Statements about missing information dressed as content: "Thông tin chi tiết chưa được công bố rộng rãi", "dựa trên các nguồn hiện có".
- Citation tokens and tracking parameters: `oaicite`, `contentReference`, `turn0search0`, `[cite: 1]`, `utm_source=` in URLs.
- Markdown that will not render in the target file, or a heading that repeats the page title already supplied by frontmatter.

### Do not over-correct

The goal is a page a careful engineer could have written, so some things stay:

- Tables, steps, parameter lists and code are how reference material is supposed to look. Do not turn them into paragraphs.
- A hedge that reflects real uncertainty, a caveat that prevents data loss, a contrast that corrects a real misconception.
- A question the reader would actually ask (rule 4) and an analogy that does its job (rule 5).
- Do not add typos, slang, filler words or invented anecdotes to seem human. See the guardrails.
- Do not flatten everything into short declarative sentences. Uniformly choppy prose is its own tell; rule 9 still applies.
- Leave quoted material, product names, API names and UI strings exactly as they are, even when they contain a flagged word.

## Before / after examples

**Opening**

Before:
> Redis persistence là cơ chế cho phép lưu trữ dữ liệu từ bộ nhớ xuống đĩa cứng nhằm đảm bảo tính toàn vẹn dữ liệu khi xảy ra sự cố. Redis hỗ trợ hai phương thức là RDB và AOF.

After:
> Redis giữ dữ liệu trong RAM, mà RAM thì mất điện là mất sạch. Vậy nếu server restart lúc 3 giờ sáng, dữ liệu của bạn đi đâu? Câu trả lời là persistence: Redis ghi dữ liệu xuống đĩa theo hai cách, RDB và AOF. Bài này giúp bạn chọn cách phù hợp với hệ thống của mình.

**Trade-off**

Before:
> AOF có ưu điểm là độ bền dữ liệu cao. Nhược điểm là kích thước file lớn và tốc độ khôi phục chậm hơn RDB.

After:
> AOF an toàn hơn vì ghi lại từng lệnh write, nhưng đổi lại file phình dần theo thời gian và restart lâu hơn do Redis phải "phát lại" toàn bộ. Nếu mất vài giây dữ liệu là không chấp nhận được (ví dụ đơn hàng), mình chọn AOF. Nếu Redis chỉ làm cache thì RDB là đủ, và nhẹ hơn nhiều.

**Disconnected config notes → a reasoned choice**

Before:
> Shell dùng BrowserRouter. Vue dùng createMemoryHistory. Đồng bộ bằng onNavigate và updateLocation.

After:
> Nếu cả React Router và Vue Router đều ghi browser history, một lần chuyển trang có thể bị hai bên xử lý khác nhau. Vì vậy, ví dụ để shell giữ URL trên thanh địa chỉ, còn Vue dùng `createMemoryHistory()` cho các route bên trong. Khi người dùng bấm link trong Vue, remote gọi `onNavigate` để nhờ shell đổi URL; shell truyền location mới xuống qua `updateLocation`. Chạy Vue độc lập thì dùng `createWebHistory()`, vì lúc đó không có shell điều phối.

**Warning**

Before:
> Lưu ý: Không nên sử dụng lệnh KEYS trong môi trường production.

After:
> Đừng chạy `KEYS *` trên production. Lệnh này duyệt toàn bộ key trong khi Redis chỉ có một thread xử lý lệnh, nên mọi client khác phải đứng chờ. Dùng `SCAN` để thay thế.

**Transition between sections**

Before:
> Phần tiếp theo sẽ trình bày về replication.

After:
> Persistence cứu được dữ liệu khi Redis restart. Nhưng nếu cả con server hỏng ổ đĩa, file RDB và AOF cũng mất theo. Replication giữ thêm một bản trên máy khác.

**Trailing benefit clause**

Before:
> Redis lưu dữ liệu trong RAM, giúp tăng tốc độ truy xuất và nâng cao trải nghiệm người dùng.

After:
> Redis lưu dữ liệu trong RAM, nên một lệnh `GET` không phải chờ đĩa: Redis đọc thẳng từ bộ nhớ rồi trả về.

**Staged contrast and inflation**

Before:
> Index không chỉ là một cấu trúc dữ liệu, mà còn là chìa khóa để tối ưu hiệu năng truy vấn.

After:
> Index là một B-tree lưu giá trị của cột kèm vị trí row. Nhờ nó, PostgreSQL tìm một `user_id` bằng vài lần đọc page, không phải quét cả bảng.

**Labelled benefit bullets → the mechanism**

Before:
> Connection pool mang lại nhiều lợi ích:
> - **Hiệu năng:** Giảm chi phí tạo kết nối.
> - **Ổn định:** Giới hạn số kết nối đồng thời.
> - **Linh hoạt:** Dễ dàng cấu hình theo nhu cầu.

After:
> Mỗi kết nối PostgreSQL mới tốn một lần TCP handshake, một lần xác thực và một process riêng phía server. Pool giữ sẵn một số kết nối để request mượn rồi trả lại, nên chi phí đó chỉ phải trả một lần. Pool cũng chặn trên số kết nối: khi 500 request tới cùng lúc, chúng xếp hàng ở pool, database không phải mở 500 process.

**Hedge on a deterministic fact**

Before:
> Việc sử dụng `SELECT *` có thể ảnh hưởng đến hiệu năng trong một số trường hợp.

After:
> `SELECT *` kéo về cả những cột bạn không dùng. Nếu bảng có cột `TEXT` lớn, PostgreSQL phải đọc thêm TOAST table cho từng row.

**Section ending**

Before:
> …replica sẽ tự đồng bộ lại từ primary. Đây chính là lý do replication đóng vai trò then chốt trong mọi hệ thống production.

After:
> …replica sẽ tự đồng bộ lại từ primary.

**Code comment**

Before:
```ts
// Khởi tạo Redis client
const connection = new Redis(url, { maxRetriesPerRequest: null });
```

After:
```ts
// BullMQ yêu cầu null: worker dùng blocking command, không được bỏ cuộc sau N lần retry
const connection = new Redis(url, { maxRetriesPerRequest: null });
```

## Register by doc type

The voice stays recognisably the same, but how much of it shows depends on what the reader is doing. The sentence forms follow Diátaxis.

- **Explainer / architecture / design doc**: the fullest voice. Problem-first opening, reasoned trade-offs, stance, "khi nào không nên dùng". Opinion and alternatives belong here: "X tốt hơn Y vì…", "một số team chọn Z vì…, cách đó ổn nhưng…". This is where analogies and anticipated questions pay off most.
- **Tutorial / getting started**: warm, and "chúng ta" is natural because author and learner go through it together. Predict where people get stuck ("nếu thấy lỗi `ECONNREFUSED` thì gần như chắc chắn là Redis chưa chạy") and say what success looks like after each step. Encourage by showing a working result early, never by calling a step easy.
- **How-to**: the reader already knows what they want. Conditional imperatives: "Nếu muốn X, làm Y." No teaching and no background; link to the explainer. Skip steps any competent user knows ("bấm Save để lưu").
- **API reference**: lean and neutral. Parameter tables and endpoint blocks stay terse and exact, in consistent sentence forms ("Trả về…", "Nếu `true`, …"). Put the human voice in the intro, the "when to use this", and the gotcha callouts, not in the type tables.
- **Runbook / incident doc**: calm, imperative, short. Someone may be reading this at 3 a.m. under stress. Plain sentences, one action per step, zero humour, the *why* in a brief clause only when it prevents a mistake.

## Self-check before saving

1. Read the first paragraph. Does it start from a situation or question, or from a definition?
2. Read a section containing a technical choice or config. Can the reader tell what problem it solves, why this approach was chosen and when to choose differently? Rewrite isolated bullets/configs into a connected explanation; merely adding "vì" is not enough.
3. Run the review pass. Read every section's last sentence and every sentence after a comma that starts with "giúp", "từ đó", "nhờ đó", "đảm bảo": does each one add a fact? Count staged contrasts ("không chỉ… mà còn", "không phải… mà là", ", chứ không phải") and triplets across the page. Remove chat residue and stock openers outright.
4. Look at the page from a distance: headings, bold, bullets, section lengths. Do all sections share one skeleton? Is anything bold that is not a UI label, a defined term or the one critical warning?
5. Pick two paragraphs and swap the product name for a competitor's. If the paragraph is still true, it says nothing specific: add the version, command, number or condition, or cut it.
6. Trace every personal-experience claim to material supplied by the user. Remove unsupported anecdotes and experience claims; use an explicitly hypothetical example if needed. Remove unverifiable numbers or label genuinely illustrative values.
7. Is the pronoun pair consistent from top to bottom, and does each thing keep one name?
8. Would the last paragraph survive being deleted? If it only repeats the doc, replace it with a concrete next step or cut it.
9. Read one dense section aloud, or mouth it. Rewrite any sentence you would not say to a colleague at the next desk.
