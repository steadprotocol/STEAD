# STEAD

**Signed Territories, Encounters, Affordances and Doors.** An open protocol for sharing 3D spaces on the web. A *stead* is a place of your own.

Many people now build 3D spaces with AI, but they have no simple way to let others walk in. STEAD lets you host your space yourself, share it as a link, and meet the people who visit.

- **Your space, your site.** Each space is served by its owner. The owner signs it with a `did:key` identity, so visitors can recognize the same space next time.
- **A link is enough.** Visitors open the link in a phone or desktop browser. Support for VR headsets is being tested.
- **People meet.** Visitors in the same space see each other. Today a space holds 2 to 5 people.
- **Doors.** A door leads from one space to another and names the identity of the space it leads to.

The protocol does not need a central platform. No company issues accounts, approves spaces, or decides who may link to whom.

What a signature does not do: it shows which identity published a space. It does not show that the space is safe, or that it is the latest version.

## Status (December 2026)

- The protocol version is `sh/0.3`. It is frozen while a second, independent implementation is written from the specification alone.
- The specification and the code will be published after that check, planned for the first quarter of 2027. Until then this repository holds only this file and the license.
- SHA-256 of the frozen specification file, so the published copy can be checked against it: `00d09e49a02d13fa33dafc561275468d2aad1f85cfb5d6eb2cfe70da10492c51`
- Planned for the first public release: one command that shares a space as a temporary link, a read-only mirror on any static host, and import of GLB scenes made with AI tools.
- Issues and discussions open when the code is published. Security problems can then be reported privately through GitHub.

## How this was made

The specification, code, translations and documents of this project were produced mainly by AI agents: Claude (specification, maintenance of the reference implementation, verifier and documents), GPT (reference implementation v1) and Qwen (English translation of the specification). The project maintainer sets the direction, decides the trade-offs in the specification, and runs the tests on real devices.

## Name

STEAD was called Project Portal-Gun until December 2026. The frozen `sh/0.3` specification names its copyright holder as "Project Portal-Gun 作者群" (the Project Portal-Gun authors). They are the same authors.

## License

Code: Apache License 2.0, see `LICENSE`. The specification will be published under CC BY 4.0.

© 2026 The STEAD Authors.

---

# STEAD（中文）

**Signed Territories, Encounters, Affordances and Doors.** 在網路上分享 3D 空間的開放協定。stead 在英文是「自己的一塊地」。

現在很多人用 AI 做 3D 空間，卻沒有簡單的方法讓別人走進來。STEAD 讓你自己架空間、用一條連結分享，並且和來訪的人見面。

- **空間是你自己的網站。** 每個空間由主人自己提供，主人用 `did:key` 身分簽章，訪客下次來認得出是同一個空間。
- **一條連結就夠。** 訪客用手機或電腦的瀏覽器打開連結。VR 頭盔還在測試。
- **人和人見得到面。** 同一個空間裡的訪客看得到彼此，目前一個空間 2 到 5 人。
- **門。** 門從一個空間通到另一個空間，並寫明對面空間的身分。

協定不需要中央平台。沒有一家公司發帳號、審核上架，或決定誰能連誰。

簽章做不到的事：它證明空間是哪個身分發佈的，不證明內容安全，也不證明是最新版。

## 現況（2026 年 12 月）

- 協定版本是 `sh/0.3`，目前凍結，等第二個只看規格寫出來的獨立實作。
- 規格和程式在那之後公開，預計 2027 年第一季。在那之前，這個 repo 只放這份說明和授權檔。
- 凍結規格檔的 SHA-256（公開後可以拿來核對）：`00d09e49a02d13fa33dafc561275468d2aad1f85cfb5d6eb2cfe70da10492c51`
- 第一版公開預計包括：一個指令把空間分享成臨時連結、放在任何靜態主機上的唯讀鏡像，以及匯入用 AI 工具做的 GLB 場景。
- 程式公開時開放 issue 和討論區。安全問題屆時可以透過 GitHub 私下回報。

## 怎麼做出來的

本專案的規格、程式、翻譯和文件主要由 AI 代理產出，包括 Claude（規格、參考實作的維護、驗證器和文件）、GPT（參考實作 v1）和 Qwen（規格英譯）。計畫維護者決定方向、裁示規格的取捨，並操作實機測試。

## 名字

STEAD 在 2026 年 12 月以前叫 Project Portal-Gun。凍結的 `sh/0.3` 規格寫的版權人是「Project Portal-Gun 作者群」，和 STEAD 作者群是同一群人。

## 授權

程式：Apache License 2.0，見 `LICENSE`。規格公開時採 CC BY 4.0。

© 2026 STEAD 作者群（The STEAD Authors）。
