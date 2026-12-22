# book-info

두온교육 도서정보 작성 AI 스킬 (코덱스, Claude Code)

> **© 2026 두온교육(주). All rights reserved.**
> **수정·변경 금지, 상업적 이용 금지.** 오픈소스가 아닙니다. 자세한 조건은 [저작권 및 이용 조건](#저작권-및-이용-조건)을 확인하세요.

완성된 PDF 도서 원고를 읽어 아래 자료를 한 번에 만듭니다.

| 결과물 | 내용 |
|---|---|
| ISBN 신청 입력값 | 국립중앙도서관 ISBN 통보서 신청 화면 순서대로 정리한 종이책·전자책 입력값 |
| 서점 판매정보 | 책소개, 목차, 저자소개, 키워드, 본문 인용, 출판사서평 |
| 신청용 이미지 | 표지와 판권지 JPG (5MB 이하) |

## 준비물

- 코덱스 또는 Claude Code
- 파이썬 3.9 이상, PyMuPDF (`pip install pymupdf`)

## 설치

| AI | 명령 |
|---|---|
| 코덱스 | `git clone https://github.com/mintorain/book-info ~/.agents/skills/book-info` |
| Claude Code | `git clone https://github.com/mintorain/book-info ~/.claude/skills/book-info` |

1. 위 명령 가운데 하나를 실행합니다.
2. `references/publisher.example.json` 을 `~/.duon/publisher.json` 으로 복사하고 신청 담당자 정보를 채웁니다. 이 파일은 자기 PC에만 두고 저장소에 올리지 않습니다.
3. AI 를 다시 시작합니다.

## 사용법

PDF 원고가 있는 폴더에서 AI 를 열고 요청합니다.

| 하고 싶은 일 | 이렇게 말합니다 |
|---|---|
| 도서정보 만들기 | 코덱스 `$book-info`, Claude Code `/book-info`, 또는 「도서정보 만들어줘」 |
| 특정 파일 지정 | `$book-info 원고.pdf` |
| ISBN 신청 자료 | 「ISBN 신청 자료 만들어줘」 |

결과는 `도서정보_{도서명}_{날짜}.md` 와 `ISBN/` 폴더에 저장됩니다. 가격, 발행일, ISBN 처럼 출판사가 정할 값은 `[확정 필요]` 로 남으므로 신청 전에 직접 확인합니다.

## 폴더 구성

| 경로 | 내용 |
|---|---|
| `SKILL.md` | AI 가 읽는 작업 절차와 표준 양식 |
| `agents/openai.yaml` | 코덱스 표시 이름과 호출 설정 |
| `references/publisher.example.json` | 신청 담당자 정보 입력 틀 |
| `LICENSE` | 저작권 및 이용 조건 전문 |

## 함께 쓰는 스킬

- 원고 작성: [duon-author-writer](https://github.com/mintorain/duon-author-writer)
- 책 조판: [duon-a5-book](https://github.com/mintorain/duon-a5-book)

## 저작권 및 이용 조건

**© 2026 두온교육(주). All rights reserved.** 이 저장소의 모든 파일의 저작권은 두온교육(주)에 있습니다.

| 구분 | 가능 여부 |
|---|---|
| 개인 학습·비상업적 목적으로 원본 그대로 사용 | 가능 |
| 내용 수정·변경, 2차적 저작물 제작 | **불가** |
| 판매, 유료 강의·유료 서비스·영리 업무 등 상업적 이용 | **불가** |
| 저작권 표시 삭제·변경 | **불가** |

금지된 이용이 필요하면 두온교육(주)의 사전 서면 허락을 받아야 합니다. 전문은 [LICENSE](LICENSE)에 있습니다.

문의: 두온교육(주) 070-5089-5960
