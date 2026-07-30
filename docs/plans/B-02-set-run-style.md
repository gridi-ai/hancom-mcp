# B-02 — `set_run_style` (MVP: run splitting)

## 문제

`set_paragraph_style` 는 단락 전체에 charPrIDRef 를 적용한다. 한 단락 안의
일부 어구만 굵게/기울임 등 문자 단위 서식을 입힐 수 없다. HWPX 는
`<hp:run charPrIDRef="...">` 단위로 서식이 결정되므로, 단일 텍스트 런을
다수 런으로 분할해야 한다.

## MVP 범위

한 PR 분량 유지를 위해 다음으로 자른다:

- **API**: `editor.set_run_style(doc, paragraph_id, start, end, char_pr_id, section_index=None)`
  ─ char_pr_id 정수 직접 수용. 사용자 정의 색상·크기·폰트 정의는 후속
  (`define_char_pr` 가칭).
- **사용 가능한 char_pr_id**: 현재 default 헤더에 등록된 0(일반)·1(굵게).
  추가 charPr 정의는 별도 백로그.
- **저장 경로**: `_build_new_zip` (인메모리 도메인 → 새 HWPX) 만 우선.
  `_build_patched_zip` (변환된 HWPX 의 패치 저장) 에서의 run-splitting 은
  후속.
- **분할 알고리즘**: paragraph.text 를 `[0, start)`, `[start, end)`,
  `[end, len)` 의 세 segment 로 자른 뒤 빈 segment 를 제외한 run 리스트로
  재구성. 같은 char_pr_id 인접 run 은 합치지 않음(단순화).

## 도메인 모델 변경

```python
@dataclass
class Run:
    text: str
    char_pr_id: int = 0

@dataclass
class Paragraph:
    ...
    runs: list[Run] = field(default_factory=list)  # NEW
```

`runs` 가 비어 있으면 legacy 단일 텍스트(`text` + `char_pr_id`) 로 렌더
(기존 동작 보존). `runs` 가 채워지면 `text` 는 `runs` 의 join 결과로
무시된다 (read-only 동기화).

## 인터페이스

```python
def set_run_style(
    doc: HwpxDocument,
    paragraph_id: int,
    start: int,
    end: int,
    char_pr_id: int,
    section_index: int | None = None,
) -> Paragraph
```

오류 케이스:
- `start < 0` 또는 `end > len(text)` → `ValueError`
- `start >= end` → `ValueError`
- paragraph 미발견 → `LookupError`

MCP tool: 동명 `set_run_style`.

## 수용 기준

### 단위
- `test_set_run_style_splits_text_into_three_runs`
- `test_set_run_style_at_start_skips_leading_empty_run`
- `test_set_run_style_at_end_skips_trailing_empty_run`
- `test_set_run_style_full_text_replaces_single_run`
- `test_set_run_style_rejects_invalid_offsets`
- `test_set_run_style_unknown_paragraph_raises`
- `test_set_run_style_idempotent_on_existing_runs` (이미 분할된 단락에 또
  적용 가능)

### Writer
- `test_save_emits_multi_run_for_split_paragraph` — 분할된 단락이 multi-run
  XML 로 출력되며 각 run 의 charPrIDRef 가 정확함.
- `test_save_skips_empty_runs_in_multi_run_paragraph` — 비어있는 segment 는
  XML 에 나오지 않음.

### 회귀
- 기존 41 개 통과.

## 리스크

- `Paragraph.runs` 신설 시 `_set_paragraph_text` (writer 의 patched-save
  경로) 가 단일 hp:t 만 본다. legacy 단락(runs 비어있음) 에는 영향 없음 —
  새 모델은 새 path 만 사용.
- `get_all_text()` 가 단락의 `text` 만 본다. `runs` 가 채워진 단락에 대해
  `text` 를 join 으로 동기화하면 PrvText 등도 그대로 작동.
