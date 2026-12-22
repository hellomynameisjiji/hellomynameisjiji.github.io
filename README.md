# 홈페이지 시작하기

1. GitHub에서 hellomynameisjiji.github.io 이름으로 공개 저장소를 만드세요. 이미 같은 저장소가 있다면 기존 파일을 먼저 백업하세요.
2. 압축을 풀고 Upload files 화면에 index.html, _config.yml, _layouts, _posts, README.md를 함께 끌어놓고 main에 커밋하세요. index.html이 최상위에 있어야 합니다.
3. Settings → Pages → Deploy from a branch → main → / (root) → Save. Actions에서 배포 결과를 확인하세요.

## 글 쓰기

Add file → Create new file에서 파일명을 _posts/YYYY-MM-DD-short-title.md 형식으로 지정하세요. 실제 날짜와 글마다 다른 영문 주소를 사용하세요. 아래 내용을 복사해 제목과 본문을 바꾼 후 커밋하면 최신 글부터 표시됩니다.

```markdown
---
title: "첫 번째 글"
lang: ko
---

오늘 떠오른 생각을 적습니다.

## 작은 제목

**강조**하거나 [링크](https://github.com)를 넣을 수 있습니다.
```

영문 글에는 lang을 en으로 바꾸세요. 예시 글은 published: false 줄을 지우면 게시됩니다. 공개 저장소에서는 숨긴 글도 소스와 커밋 기록에 남으므로 비공개 초안은 개인 기기에 보관하세요.

소개와 연구 내용은 index.html, 색상과 글꼴은 _layouts/default.html에서 수정하세요.


## News와 Publications

GitHub에서 _data/news.yml 또는 _data/publications.yml 파일을 열고 연필 버튼을 누르세요. 첫 안내 줄은 그대로 두고 예시 줄의 맨 앞에서 #과 공백 한 칸만 지우세요. 들여쓰기를 유지하고 실제 내용으로 바꾼 뒤 Commit changes를 누르세요. 다음 항목은 하이픈부터 한 묶음씩 복사해 추가합니다.

News 날짜는 "YYYY-MM-DD"로, 논문 연도는 숫자로 입력하면 최신순으로 표시됩니다. url, paper, code에는 전체 주소를 넣고 링크가 없으면 ""로 두세요. 이전 버전에서 업데이트할 때는 index.html, _layouts/default.html, _data 폴더만 반영하면 됩니다.

## Monthly Picks

_data/picks.yml 파일의 []를 지우고 아래 예시를 붙여 넣은 뒤 작품과 감상을 수정하세요. month는 '연도-두 자리 월' 형식으로 유지하세요. url에 전체 주소를 입력하면 제목이 링크가 됩니다. 감상과 링크는 빈 문자열로 남겨도 됩니다.

```yaml
- month: 2026-12
  items:
  - type: Album
    title: Blue
    creator: Joni Mitchell
    note: For the quiet stretch between dinner and the last train home.
    url: ''
  - type: Film
    title: Perfect Days
    creator: Wim Wenders
    note: A film that made me look up at the trees on my walk home.
    url: ''
  - type: Book
    title: The Summer Book
    creator: Tove Jansson
    note: A small island, a grandmother and a child who asks wonderfully difficult questions.
    url: ''
```

다음 달에는 기존 내용을 두고 아래에 - month부터 한 묶음을 추가하세요. 최신 월만 펼쳐지고 이전 월은 클릭해서 볼 수 있습니다. 미래 날짜도 즉시 표시됩니다. 한 작품만 소개할 때는 나머지 작품의 - type부터 url까지 지우세요. 기존 사이트에는 index.html, _layouts/default.html, _data/picks.yml만 반영하세요.

## 프로필 사진
기존 Monthly 버전에서는 index.html, _layouts/default.html, assets/jihyeon.jpg 파일을 반영하세요. 사진을 바꾸려면 같은 경로와 형식으로 교체하세요.
