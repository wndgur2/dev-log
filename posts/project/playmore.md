---
category: Project
title: Playmore
description: 한 공간에 모인 8~12명이 각자 폰으로 접속해 라이어 게임·신뢰 베팅·눈치정렬·마피아를 이어서 하는 오프라인 파티게임 웹앱이다.
date_started: 2026.10.10
date_finished:
head_count: 1
role: Full-stack · Game design
tags: react, typescript, socket.io, phaser, zustand, zod, pnpm-monorepo, fly.io
thumbnail: /images/playmore.jpeg
---

> 임시 게시글: GitHub 기록을 바탕으로 작성한 초안이며, 이후 다듬을 예정이다.

## 개요

같은 공간에 모인 8~12명이 각자 폰으로 방에 들어가 미니게임 여러 개를 한 판으로 이어서 하는 모바일 웹 파티게임이다. **사회자 없이 앱이 진행과 비밀 정보를 맡고**, 대화·추리·눈치 싸움은 오프라인에서 한다.

![Playmore 대표 이미지](/images/posts/playmore/og.jpg)

- **게임**: 라이어 게임 · 신뢰 베팅 · 눈치정렬 · 마피아
- **모드**: 개인전 / 팀전, 공용 디스플레이(TV·노트북, 선택)
- **입장**: 설치·로그인 없이 4자리 방 코드 또는 QR

## 사용 기술

| 영역 | 기술 |
|---|---|
| 공통 | TypeScript, pnpm workspaces, zod |
| 클라이언트 | React, Vite, Zustand, Phaser (연출·미니게임 캔버스) |
| 서버 | Node, Socket.IO |
| 아트·사운드 | [PolyGraphics](https://github.com/wndgur2/PolyGraphics) `apps/playmore` |
| 테스트 | Vitest, socket.io-client 봇 시뮬레이션 |
| 배포 | Fly.io 단일 컨테이너 (도쿄), GitHub Actions |

## 설계

### 서버 권위와 비밀

파티게임에서 제일 중요한 것은 **누가 무엇을 알고 있는가**다. 그래서 원칙을 다섯 개로 정했다.

1. **서버 권위.** 모든 상태는 서버 메모리에 있다. 클라이언트는 의도(intent)만 보내고, 자기에게 보여도 되는 뷰만 받는다.
2. **게임 로직은 순수 함수.** `(state, input, ctx) → state`. 시간과 난수도 `ctx`로 주입해서 모든 규칙을 소켓 없이 테스트한다.
3. **비밀은 한 곳에서만 걸러진다.** 플레이어에게 나가는 데이터는 오직 `viewFor()`를 지난다.
4. **콘텐츠도 비밀이다.** 신뢰 베팅의 정답, 카드의 숨은 값은 클라이언트 번들에 들어가면 안 된다. 웹 패키지가 서버 전용 패키지를 import하면 eslint가 실패한다.
5. **세션은 게임을 모른다.** 게임 큐·라운드·점수 환산은 `GameModule` 인터페이스만 본다.

```
apps/web        React 클라이언트 (플레이어 · 방장 · 디스플레이)
apps/server     Node + Socket.IO. 방 = RoomActor
packages/
  protocol      공유: 이벤트, intent/view 타입, zod 스키마
  engine        서버 전용: 방·세션 reducer, 점수 환산, 난수
  games         서버 전용: liar / bet / sort / mafia 순수 모듈 + 봇
  content       서버 전용: 단어·카드·질문 JSON
  ui            공통 React 컴포넌트
  stage         Phaser 호스트와 씬, 캔버스 아바타
```

Colyseus도 검토했지만, 상태를 자동으로 동기화하는 방식보다 `viewFor`로 명시적으로 투영하는 쪽이 비밀 관리에 더 안전해서 Socket.IO를 골랐다.

### RoomActor

방마다 입력 큐가 하나 있다. intent와 타이머 만료를 **같은 큐**에 넣고 도착 순서대로 처리하므로, 눈치정렬처럼 여러 명이 동시에 탭하는 순간도 서버 도착 순서로 깔끔하게 직렬화된다. 타이머는 상태에 저장된 deadline 중 가장 이른 하나에만 건다. 12명 규모라 diff 없이 전체 뷰 스냅샷을 보내고, `version`으로 순서가 뒤바뀐 스냅샷을 버린다.

### 입장과 재접속

첫 입장 때 서버가 `playerId`와 `secret`을 발급해 localStorage에 둔다. 연결이 끊겨도 자리는 유지되고, 다시 붙으면 같은 플레이어로 이어진다. 방장이 30초 넘게 끊기면 가장 오래 있던 사람에게 넘어간다.

## 게임

- **라이어 게임**: 제시어를 모르는 라이어 찾기. 바보 모드, 한 바퀴 더, 재투표, 라이어의 정답 맞히기와 이의 제기까지 상태 머신으로 구현했다.
- **신뢰 베팅**: 두 답변자 중 누구의 숫자가 정답에 가까운지 칩을 건다. 같은 방에서 나온 질문은 다시 나오지 않는다.
- **눈치정렬**: 말없이 손에 든 카드를 작은 순서로 내는 게임. 덱 샘플링 시 카드 간 최소 간격을 보장한다.
- **마피아**: 밤에는 **모든 사람이 같은 미니게임 화면**을 보고, 특수 역할은 그 위에 행동 패널이 겹친다. 탭 패턴만으로 역할이 드러나지 않게 하는 장치다.

## 테스트

- 게임별 고정 seed 시나리오와 **모든 phase·모든 viewer의 뷰에 비밀 문자열이 없는지** 검사하는 누출 테스트
- 봇 8명·12명이 4게임 한 판을 끝까지 하는 시뮬레이션 (개인전·팀전)
- 12명 입장, 재접속, 토큰 위조, 동시 탭, 강퇴를 다루는 소켓 통합 테스트

## 현재 상태

2026.10.10 하루에 기획·설계 문서를 쓰고 마일스톤 M0~M6(인프라 → 게임 넷 → 아트·사운드·시상대)의 1차 구현을 올린 뒤, 이틀 동안 실제 화면을 보며 다듬었다(마피아 밤 화면, 시상대 동점자 처리 등). 혼자 테스트할 수 있도록 개발 모드에서는 봇을 붙이는 `/dev` 화면이 있다.

## 링크

- Play: [playmore.fly.dev](https://playmore.fly.dev)
