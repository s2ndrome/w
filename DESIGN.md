# s2ndrome 홈페이지 공통 디자인

SEOL GIF · SEOL INSTA(4layout) · ZZUN META(asset)와 같은 무드로 모든 페이지를 맞춥니다.
새 페이지를 만들 때 이 문서와 `index.html`의 `<style>` 맨 위 토큰을 그대로 가져다 씁니다.

## 분위기
흰 종이 + 파스텔 블루그레이, **각진 모서리(border-radius 0)**, 1.5px 얇은 선. 그림자·둥근 모서리·그라디언트는 쓰지 않습니다.

## 색 토큰 (라이트 / 다크)
| 토큰 | 라이트 | 다크 | 용도 |
|---|---|---|---|
| `--bg` / `--paper` | `#ffffff` | `#141a20` / `#19212a` | 바탕 / 상자 |
| `--ice` | `#f3f7fa` | `#1f2933` | 옅은 면, 미리보기 바탕 |
| `--blue` | `#c0d1dc` | `#4d6577` | 선택됨, 주 버튼 |
| `--blue-h` | `#aec3d1` | `#5a7486` | 주 버튼 hover |
| `--blue-d` | `#5f7a8c` | `#a9c2d3` | 제목, 링크, 보조 버튼 글자 |
| `--ink` | `#34495a` | `#e3ebf1` | 본문 |
| `--mid` | `#8d9fad` | `#8a9cab` | 설명, 라벨 |
| `--line` | `#d3e0e9` | `#2c3a46` | 모든 선 |
| `--ph` | `#b3c6dd` | `#5d7183` | placeholder |

다크 모드는 `prefers-color-scheme` + `:root[data-theme]` 둘 다 정의하고, 머리말의 `자동 · 라이트 · 다크` 버튼(`localStorage` 키 `seol-theme`)으로 고릅니다.

## 글꼴
`--round`: 시스템 산세리프(-apple-system, SF Pro Text, Apple SD Gothic Neo, Noto Sans KR, Malgun Gothic…). 코드는 `--mono`.
본문 12px, 라벨 10.5px, 상자 제목 12.5px bold, 브랜드 15.5px bold, 큰 제목(hero) 20px bold `--blue-d`.

## 구성 요소
- **머리말 `.top`**: sticky, 반투명 흰 바탕 + blur, 아래 1.5px 선. 왼쪽 `.brand`(굵은 이름 + 작은 설명), 오른쪽 버튼·테마.
- **배치 `.work`**: `minmax(0,1fr) 390px` 두 칸, 최대 1180px. 왼쪽 미리보기(sticky), 오른쪽 `.panel`. 860px 아래에서 한 칸.
- **상자 `.box`**: `<details>` + `<summary>`(제목 + `<small>` 설명, 오른쪽 ▾/▸).
- **입력 `.f`**: 라벨 안에 입력칸, 2px `--line` 테두리, focus 시 `--blue`.
- **버튼**: `.primary`(파란 면, 굵게) / `.btn`(흰 면 + 선, hover 시 1px 위로) / `.seg`(묶음 토글, 선택 시 파란 면).
- **체크박스**: 각진 18px 상자, 체크 시 파란 면 + ✓.
- **미리보기 액자 `.shot`**: `box-shadow: 0 0 0 10px paper, 0 0 0 11.5px line`.
- **알림 `.msg`**: 1.5px 선 + 옅은 면 (info / warn / err).
- **토스트**: 아래 가운데, 흰 면 + 선.
