# THE FINE PRINT – STAGE 01

계약서 특약을 읽고 협상하는 웹 게임입니다.

## 스테이지

| 스테이지 | 주제 | 난이도 요소 |
|---|---|---|
| 01 FIRST INDEPENDENCE | 첫 독립 | 특약 6개(위험 4), 인내심 5 |
| 02 TOO GOOD TO BE TRUE | 말과 문서가 다른 친절한 집주인 | 특약 9개(위험 5, 겉보기만 센 정상 조항 포함), 인내심 4, 말로 때우는 `구두 약속` 함정 |
| 03 SIGN TODAY | 오늘 서명하라고 재촉하는 중개사 | 특약 10개(위험 6), 인내심 3, 제한 시간 4분(협상 중엔 정지) |

새 스테이지는 `index.html` 안의 `STAGES.push({DATA, TALK, PICS})` 형식으로 추가합니다. (D2/T2, D3/T3 를 복사해서 수정하세요.)

## 폴더 구조

```
index.html
assets/
  wallpaper.jpg    벽지 사진
sounds/
  pen.mp3          볼펜
  highlighter.mp3  형광펜
  stamp.mp3        도장
  vibrate.mp3      휴대폰 알림
```

## 실행

`index.html`을 브라우저로 열면 됩니다.

## GitHub Pages로 공개하기

1. 저장소에 `index.html`, `assets` 폴더, `sounds` 폴더를 그대로 올립니다.
2. Settings → Pages → Branch를 `main` / `/ (root)`로 지정합니다.
3. 잠시 후 `https://아이디.github.io/저장소이름/` 주소로 접속할 수 있습니다.
