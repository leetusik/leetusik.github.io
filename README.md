# 이투식 블로그

<https://leetusik.github.io> · Hugo + PaperMod · `main`에 push하면 GitHub Actions가 배포한다.

## 카테고리 (폴더 = 카테고리)

| 폴더 | 카테고리 |
|---|---|
| `content/pension/` | 연금과 자산배분 |
| `content/ai/` | 금융 AI 실전 |
| `content/invest/` | 투자 일지 (투자 권유가 아니라는 문구가 템플릿에 들어 있다) |
| `content/retro/` | 회고와 생각 |

월간 순서: 1주 연금 → 2주 AI → 3주 투자 일지 → 4주 회고. 5주차는 자유.

## 글 쓰기

```sh
hugo new content pension/default-option-irp.md       # 글 하나
hugo new content ai/eval-set-200/index.md            # 이미지가 있는 글: 같은 폴더에 이미지를 두고 ![설명](chart.png)
```

- 파일 이름이 주소가 된다: `content/pension/default-option-irp.md` → `/pension/default-option-irp/`. 영문 소문자와 `-`만 쓴다.
- 제목은 front matter의 `title`에 한국어로 쓴다.

## 미리 보기

```sh
hugo server -D        # http://localhost:1313, 초안(draft)까지 보인다
```

## 발행

1. front matter의 `draft = true`를 `draft = false`로 바꾼다.
2. `git add -A && git commit -m "post: 제목" && git push`
3. 1~2분 뒤 사이트에 반영된다 (Actions 탭에서 확인).

## 주의

- 이 repo는 공개다. 초안도 push하면 GitHub에서 원문이 보인다. 공개하기 싫은 초안은 push하지 않는다.
- 회사 이야기는 대표의 허락을 받고, 내부 데이터는 일반화해서 쓴다.
- 테마는 `themes/PaperMod`(v8.0 고정)를 고치지 말고, 바꿀 것이 있으면 `layouts/`에 덮어쓴다.
- 처음 clone할 때: `git clone --recurse-submodules https://github.com/leetusik/leetusik.github.io.git`
