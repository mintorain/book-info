# book-info

두온교육 도서정보 작성 스킬(코덱스, Claude Code). PDF 원고를 읽어 국립중앙도서관 ISBN 신청 입력값과 온라인 서점 판매정보를 한 문서로 만들고, 신청서에 올릴 표지·판권지 이미지를 준비합니다.

## 설치

| AI | 명령 |
|---|---|
| 코덱스 | `git clone https://github.com/mintorain/book-info ~/.agents/skills/book-info` |
| Claude Code | `git clone https://github.com/mintorain/book-info ~/.claude/skills/book-info` |

- 비공개 저장소라 권한이 있는 GitHub 계정으로 로그인해야 받을 수 있습니다.
- 파이썬 3.9 이상과 PyMuPDF(`pip install pymupdf`)가 필요합니다.
- 신청 담당자 정보는 저장소에 없습니다. `references/publisher.example.json` 을 `~/.duon/publisher.json` 으로 복사해 PC마다 한 번 채웁니다.
- 코덱스 목록에 안 보이면 코덱스를 다시 시작합니다.

## 사용법

PDF 원고가 있는 폴더에서 코덱스는 `$book-info`, Claude Code 는 `/book-info` 로 부르거나 「도서정보 만들어줘」라고 말합니다. 결과는 `도서정보_{도서명}_{날짜}.md` 와 `ISBN/` 폴더의 이미지입니다.

원고 작성은 [duon-author-writer](https://github.com/mintorain/duon-author-writer), 책 조판은 [duon-a5-book](https://github.com/mintorain/duon-a5-book) 이 맡습니다.
