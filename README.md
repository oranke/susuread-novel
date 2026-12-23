# susuread-novel

오디오북형 리더 앱 **수수리드(SusuRead)** 에서 다운로드 받을 샘플 작품을 준비하는 저장소입니다.
저작권 보호기간이 끝난 한국 근대소설을 위키문헌의 원문에서 가져와, 앱이 읽기 좋게 장으로 나누고 작품 정보(`info.json`)를 붙였습니다.

앱에 함께 배포되는 두 편(「메밀꽃 필 무렵」 · 「운수 좋은 날」)도 여기 있습니다. 앱은 서재에서 지운 샘플을 다시 넣어 주지 않으므로, 지운 사람이 다시 받을 수 있게 앱에 든 것과 같은 바이트로 둡니다.

작품을 둘러보고 내려받는 페이지: <https://susuread.oranke.workers.dev/novel/>

## 작품

### 단편 — 읽고 교정 완료

| id | 작품 | 작가 | 발표 | 장 | 본문 | 원문 (위키문헌) |
|---|---|---|---|---:|---:|---|
| `bombom` | 봄봄 | 김유정 (1908–1937) | 1935 | 5 | 11,025자 | [판 458652](https://ko.wikisource.org/w/index.php?oldid=458652) |
| `nalgae` | 날개 | 이상 (1910–1937) | 1936 | 7 | 22,135자 | [판 221326](https://ko.wikisource.org/w/index.php?oldid=221326) |
| `dongbaek` | 동백꽃 | 김유정 (1908–1937) | 1936 | 4 | 6,808자 | [판 465103](https://ko.wikisource.org/w/index.php?oldid=465103) |
| `bsagam` | B사감과 러브레터 | 현진건 (1900–1943) | 1925 | 3 | 5,228자 | [판 470248](https://ko.wikisource.org/w/index.php?oldid=470248) |

### 장편 — 교정작업 하지 않음

| id | 작품 | 작가 | 발표 | 장 | 본문 | 원문 (위키문헌) |
|---|---|---|---|---:|---:|---|
| `taepyeong` | 태평천하 | 채만식 (1902–1950) | 1938 | 15 | 160,846자 | [태평천하](https://ko.wikisource.org/wiki/태평천하) 의 하위 문서 15 |
| `sangnoksu` | 상록수 | 심훈 (1901–1936) | 1935–1936 | 17 | 244,088자 | [상록수](https://ko.wikisource.org/wiki/상록수) 의 하위 문서 17 |
| `mujeong` | 무정 | 이광수 (1892–1950) | 1917 | 126 | 319,911자 | [무정](https://ko.wikisource.org/wiki/무정) 의 하위 문서 7 |

### 앱에 포함된 두 편 — 앱의 본문 그대로

| id | 작품 | 작가 | 발표 | 장 | 본문 | 원문 (위키문헌) |
|---|---|---|---|---:|---:|---|
| `memil` | 메밀꽃 필 무렵 | 이효석 (1907–1942) | 1936 | 4 | 8,122자 | [판 426852](https://ko.wikisource.org/w/index.php?oldid=426852) |
| `unsu` | 운수 좋은 날 | 현진건 (1900–1943) | 1924 | 4 | 10,188자 | [판 468924](https://ko.wikisource.org/w/index.php?oldid=468924) |

수수리드가 처음 켤 때 서재에 넣는 두 편입니다. 장 TXT · `info.json` · 표지가 앱에 든 것과 바이트까지 같고, 그래서 zip 도 같습니다. 앱은 장 TXT 의 sha256 으로 책을 가리므로, 한 글자라도 다르면 같은 작품이 다른 책으로 들어가고 읽던 자리가 이어지지 않습니다. **이 저장소에서는 읽고 고치지 않았습니다.**

본문의 글자 수는 빈칸을 넣어 센 것입니다. 장편의 하위 문서마다 고정한 판 번호와 md5 는 [docs/corrections.md](docs/corrections.md) 에 있습니다.

> **「무정」의 괄호.** 위키문헌 판은 여러 판본을 견준 교정본을 옮긴 것이라, 한자 병기가 아닌 괄호가 200곳 있었습니다 — 바탕 글의 틀린 글자를 바로잡은 말, 바탕 글에서 빠진 글, 다른 판본의 낱말, 외국어의 뜻풀이입니다. 그대로 읽어 주면 같은 말을 두 번 듣게 되므로 **한 곳씩 읽고 가렸습니다**: 177곳은 괄호를 없애고(끼움 99 · 바꿈 55 · 뺌 23), 뜻풀이 19곳과 가리지 못한 3곳은 그대로 두었습니다. 사람의 판단이 들어간 편집입니다 — 낱낱이 [docs/corrections.md](docs/corrections.md) 에 「앞 → 뒤」로 적었고, 기준은 [docs/sources.md](docs/sources.md) 에 있습니다.

## 저장소 구조

```
works/<id>/        작품 하나 — 장 TXT(`01. 제목.txt` …) · info.json · cover.webp
docs/sources.md    작품마다 원문의 출처 · 나눈 방식 · 그대로 둔 것 · 알려진 흠 · 표지의 출처 · 권리
docs/corrections.md  원문에서 고친 곳의 표 (도구가 만든다)
tools/novel.py     받기 · 만들기 · 표지 줄이기 · 배포(zip · 썸네일 · index.json) · 페이지
tools/site/        작품 소개 페이지의 글(template.html) · 모양(style.css) · 아이콘 · 공유용 그림
DESIGN.md          페이지의 디자인 — 색 · 글꼴 · 배치의 정본
```

- 장 TXT 는 UTF-8 · BOM 없음 · LF 이고, 문단 사이에 빈 줄이 하나 있습니다. 노래 · 시처럼 줄을 살린 곳은 빈 줄 없이 줄이 이어집니다.
- 장이 100개를 넘는 작품은 파일 번호가 세 자리입니다(`001. 제1회.txt`).
- `info.json` 의 키는 `title` · `author` · `genre` · `description` · `cover` 입니다.
- 받은 위키텍스트(`src/`)와 배포 파일(`dist/`), 만든 페이지(`_site/`)는 git 에 넣지 않습니다. 위키텍스트는 판 번호와 md5 로 다시 받을 수 있고, 배포 파일은 `release` 가 같은 바이트로 다시 만듭니다.

## 원문과 편집

### 단편

본문은 위 표의 위키문헌 판에서 왔습니다. 그 판에 한 일은 다음이 전부입니다.

1. 위키문헌의 머리말 · 라이선스 틀과 장면 구분 표시를 뺐습니다.
2. 줄 끝 공백과 겹친 빈 줄을 정리했습니다.
3. 옮겨 적으며 생긴 것으로 보이는 흠(낱말 가운데 들어간 빈칸, 붙여 쓴 곳, 두 번 들어간 문장 등)을 고쳤습니다.
4. 곧은 따옴표(`"` `'`)를 굽은 따옴표(`“ ”` `‘ ’`)로 바꿨습니다.

고친 곳은 하나도 빠짐없이 [docs/corrections.md](docs/corrections.md) 에 「앞 → 뒤」로 적혀 있습니다. 그 표에 없는 글자는 위키문헌 판 그대로입니다.
옛 어휘 · 방언 · 외래어 표기 · 한자 병기는 원문이라 손대지 않았습니다.

**단편의 장 제목은 원문에 없습니다.** 긴 글을 나누어 듣기 좋게 이 저장소가 붙인 것입니다. 「B사감과 러브레터」는 원문의 장면 구분대로, 나머지는 이야기의 때와 곳이 바뀌는 자리에서 나눴습니다.

### 장편

장편은 분량이 커서 **사람이 처음부터 끝까지 읽고 교정하지 않았습니다.** 도구가 규칙으로 할 수 있는 일을 하고, 기계가 찾아낸 자리만 읽었습니다.

1. 위키문헌의 머리말 · 꼬리말 틀과 장면 가름 표시를 뺐습니다.
2. 문단 안의 줄바꿈은 빈칸으로 이었습니다. `:` 로 들여 쓴 줄(노래 · 시 · 편지)은 줄을 살렸습니다.
3. 겹친 빈칸을 하나로, `―---` 를 `――` 로, 곧은 따옴표를 굽은 따옴표로 바꿨습니다.
4. 기계가 찾아낸 흠 가운데 고칠 길이 분명한 것만 고쳤습니다(빠진 따옴표, 뒤집힌 따옴표, 엮은이의 주, 「상록수」에서 `?` 로 깨진 글자 일곱 등 — 「태평천하」 1곳 · 「상록수」 12곳 · 「무정」 11곳).
5. 「무정」의 한자 병기가 아닌 괄호 200곳을 읽고 177곳을 가렸습니다(위의 알림).

규칙으로 고친 것은 수를, 낱낱이 고친 곳은 「앞 → 뒤」를, 기계가 찾았으나 고치지 못한 곳은 자리를 [docs/corrections.md](docs/corrections.md) 에 적었습니다. **옮겨 적으며 생긴 흠이 더 남아 있을 수 있습니다.**

**장편의 장은 원문의 단위 그대로입니다.** 「태평천하」의 장 제목은 위키문헌 문서에 있는 제목이고, 「상록수」는 그 판에 제목이 없어 「제1장」 … 으로, 「무정」은 신문 연재 126회를 「제1회」 … 로 두었습니다.

### 앱에 포함된 두 편

본문은 위 표의 위키문헌 판에서 왔습니다. 그 판에 한 일은 다음이 전부입니다.

1. 위키문헌의 머리말 · 라이선스 틀과 「바깥 고리」 절, 장면 구분 표시를 뺐습니다.
2. 줄 끝 공백을 정리했습니다.

글자는 고치지 않았습니다. 단편과 달리 문단 안의 줄바꿈도 잇지 않고 그대로 두었습니다(「운수 좋은 날」 한 곳). 따옴표는 그 판에서 이미 굽은 것이었습니다. 고치지 않고 둔 흠은 [docs/sources.md](docs/sources.md) 에 적었습니다.

**장 제목은 원문에 없습니다.** 앱에 넣을 때 붙인 것입니다. 「운수 좋은 날」은 원문의 장면 구분대로, 「메밀꽃 필 무렵」은 이야기가 바뀌는 자리에서 나눴습니다.

본문을 고치려면 앱의 샘플(앱 저장소의 `tool/samples/<id>/`)을 함께 고치고, `WORKS` 표의 `bundled` 에 적힌 sha256 을 바꿔야 합니다.

자세한 것은 [docs/sources.md](docs/sources.md) 에 있습니다.

## 권리

- 일곱 작가는 모두 사망한 지 70년이 넘었고, 대한민국 저작권법이 정한 저작재산권 보호기간이 끝났습니다. 근거는 [docs/sources.md](docs/sources.md) 에 있습니다.
- 위키문헌의 본문이 어느 판본을 옮긴 것인지는 문서에 적혀 있지 않습니다. 「무정」의 판에는 엮은이의 주와 판본을 견준 괄호가 섞여 있었습니다 — 주는 빼고, 괄호는 가렸습니다.
- 다른 나라의 보호기간은 여기서 따지지 않았습니다. 대한민국 밖에서 쓰려면 그 나라의 법을 확인해야 합니다.
- **이 저장소가 더한 것** — 도구(`tools/`), 장을 나눈 자리와 단편의 장 제목, `info.json` 의 소개 글, 문서(`docs/`)는 [MIT 라이선스](LICENSE)입니다. 본문은 보호기간이 끝난 공유 저작물이라 이 라이선스의 대상이 아닙니다.
- 표지는 생성형 AI 로 만든 그림입니다. 그림에 권리가 생기는지, 서비스의 약관이 쓰임을 어떻게 정하는지는 따지지 않았습니다 — [docs/sources.md](docs/sources.md) 의 「표지」 절.
- 법률 자문을 받지 않았습니다.

## 만들기

Python 3.10 이상을 사용합니다. `cover` 와 `release` 에만 Pillow 가 필요합니다.

```
python -I -X utf8 tools/novel.py fetch              # 위키텍스트를 판 번호로 받는다 → src/
python -I -X utf8 tools/novel.py build              # src/ → works/<id>/ · docs/corrections.md
python -I -X utf8 tools/novel.py cover <id> <그림>  # 표지를 너비 720px WebP 로 줄인다
python -I -X utf8 tools/novel.py release            # works/<id>/ → dist/<id>.zip · <id>-thumb.webp · index.json · SHA256SUMS
python -I -X utf8 tools/novel.py site               # dist/ 의 index.json · 썸네일 → _site/ 작품 소개 페이지
python -I -X utf8 tools/novel.py pin <색인 문서>    # 장편을 더할 때 — 하위 문서를 지금 판으로 고정할 줄을 찍는다
```

- `fetch` 는 받은 위키텍스트의 md5 가 도구에 적힌 값과 다르면 멈춥니다. 이미 받아 둔 것은 다시 받지 않습니다.
- `build` 는 장을 이어 붙인 것이 본문과 다르거나, 고칠 곳이 꼭 한 번 나오지 않거나, 따옴표가 닫히지 않으면 멈춥니다. 앱에 포함된 두 편은 만든 장의 sha256 이 `WORKS` 표의 `bundled` 와 다르면 멈춥니다.
- `release` 는 같은 입력에 같은 바이트를 만듭니다. 표지가 없는 작품이 있으면 멈춥니다.
- 작품 · 장을 나누는 자리 · 고친 곳은 모두 `tools/novel.py` 의 `WORKS` 표에 있습니다. 표를 고치고 `build` 를 다시 돌리면 `works/` 와 `docs/corrections.md` 가 함께 바뀝니다.

## 배포

`release` 가 만든 `dist/` 의 파일을 그대로 GitHub Releases 에 올립니다. 앱은 `releases/latest/download/index.json` 을 받아 목록을 그리고, 고른 작품의 zip 을 같은 자리에서 받습니다.

| 파일 | 무엇 |
|---|---|
| `index.json` | 작품 목록 — 아래 참고 |
| `<id>.zip` | 작품 하나 — 장 TXT · `info.json` · `cover.webp` |
| `<id>-thumb.webp` | 목록용 썸네일 — 표지를 너비 360px 로 줄인 것 |
| `SHA256SUMS` | zip 의 sha256 (사람이 보는 용도 — 같은 값이 `index.json` 에도 있습니다) |

`index.json` 은 앱이 요청 한 번으로 목록을 그릴 수 있게 작품마다 다음을 담습니다. 파일 이름은 `index.json` 과 같은 자리의 상대 이름이라, `latest` 와 고정 태그에서 같은 `index.json` 을 씁니다.

```json
{
  "format": 1,
  "works": [
    {
      "id": "bombom",
      "title": "봄봄",
      "author": "김유정",
      "genre": ["단편", "근대 소설", "해학 소설"],
      "description": "점순이 키가 자라면 …",
      "chapters": 5,
      "chars": 11025,
      "thumb": "bombom-thumb.webp",
      "zip": "bombom.zip",
      "bytes": 158377,
      "sha256": "4c2733a2…",
      "source": "https://ko.wikisource.org/w/index.php?oldid=458652",
      "bundled": false
    }
  ]
}
```

- `format` 은 `index.json` 의 판입니다. 필드를 더할 때는 올리지 않고, 필드의 뜻이 바뀔 때만 올립니다.
- `chapters` · `chars` · `bytes` 는 받기 전에 분량을 보여 주기 위한 것입니다. `chars` 는 위 표와 같은 수입니다.
- `sha256` 은 받은 zip 을 검증하는 값이자, 작품이 바뀌었는지 가리는 판입니다. zip 은 같은 입력에 같은 바이트이므로 본문이 그대로면 릴리스를 다시 해도 값이 같습니다.
- `source` 는 본문의 출처입니다 — 단편은 고정한 위키문헌 판, 장편은 색인 문서.
- `bundled` 는 앱에 함께 배포되는 작품인지입니다. `true` 인 두 편은 zip 이 앱에 든 것과 같습니다. 목록을 그리는 쪽은 이 값으로 처음부터 서재에 있는 작품을 가릴 수 있습니다.

### 작품 소개 페이지

<https://susuread.oranke.workers.dev/novel/> 은 GitHub Actions([pages.yml](.github/workflows/pages.yml))가 최신 릴리스의 `index.json` 과 썸네일로 만들어 올립니다. zip 은 올리지 않고 릴리스로 연결합니다.

- 릴리스를 내면 작품 목록이 바뀝니다. `main` 에서 `tools/site/` 나 `tools/novel.py` 를 고치면 페이지를 다시 만듭니다. Actions 화면에서 손으로 돌릴 수도 있습니다.
- 페이지의 글은 `tools/site/template.html` 에 있습니다. 작품의 소개 글은 `WORKS` 표의 것이라, 고치면 릴리스를 다시 내야 페이지에 나옵니다.
- 색 · 글꼴 · 배치는 [DESIGN.md](DESIGN.md) 를 먼저 고치고 `tools/site/style.css` 에 옮깁니다.
- 작품의 발표 연도는 `index.json` 에 없어 `WORKS` 표의 `year` 에서 가져옵니다.
- `index.json` 의 `bundled` 가 `true` 인 작품은 단편 · 장편과 따로 「앱에 포함된 작품」 구역에 놓습니다. 릴리스에 그런 작품이 없으면 그 구역은 만들지 않습니다.
- 페이지는 설명서 저장소(`oranke/susuread-manual`)의 `public/novel/` 에 넣어 위 주소로 게시합니다. 이 단계는 저장소의 Actions 비밀값 `MANUAL_TOKEN` 이 있을 때만 돕니다. 같은 페이지가 GitHub Pages(<https://oranke.github.io/susuread-novel/>)에도 올라가며, 대표 주소는 설명서 사이트 쪽입니다.
- 공유용 그림 `tools/site/og.jpg` 는 손으로 만든 것입니다. 거기 나온 표지(단편 넷)를 바꾸면 함께 바꿔야 합니다.

---

## English summary

Sample works for **SusuRead** (수수리드), an audiobook-style reader app: Korean fiction from the 1910s–1930s whose copyright term has expired in the Republic of Korea — six short stories and three novels.

- The text comes from Korean Wikisource, pinned by revision id (see the tables above and [docs/corrections.md](docs/corrections.md)).
- Each work is split into chapter files (`works/<id>/NN. title.txt`, UTF-8, LF) with an `info.json`. For the short stories the chapter titles are ours, not the authors'. For the novels the chapters follow the source (subpages or serial instalments).
- Four of the short stories were proofread; every character changed from the Wikisource revision is listed in [docs/corrections.md](docs/corrections.md). **The novels were not proofread end to end by a human** — only rule-based clean-up and machine-detected fixes were applied, and transcription errors may remain. The Wikisource text of *Mujeong* is a transcription of a collated edition with 200 non-hanja parentheticals (corrections of the base text, passages missing from it, variant wordings, glosses); each was read and 177 were resolved into the running text by editorial judgement — without consulting the original editions — and every one is listed in [docs/corrections.md](docs/corrections.md).
- Two of the short stories (`memil`, `unsu`) are the ones bundled with the app. Their files are kept byte-identical to the app's copies so that a reader who deleted them can get the same books back; for that reason they were **not proofread here**, and the build stops if a chapter's sha256 differs from the app's.
- The copyright statement covers the Republic of Korea only. Other jurisdictions were not assessed. No legal advice was sought.
- What this repository adds — the tool, the chapter division and the short stories' chapter titles, the blurbs in `info.json`, and the docs — is under the [MIT License](LICENSE). The texts themselves are in the public domain and not covered by it. The covers are AI-generated images; whether any rights subsist in them, or what the generating service's terms allow, was not assessed.
