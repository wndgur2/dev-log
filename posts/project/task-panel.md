---
category: Project
title: TaskPanel
description: 큰 작업들의 현재 단계·D-day·긴급도를 화면 우상단에 늘 띄워 두는 macOS 플로팅 작업 패널이다.
date_started: 2026.12.04
date_finished:
head_count: 1
role: macOS app · CLI
tags: swift, swiftui, macos, cli, openai, i18n
thumbnail: /images/task-panel.jpeg
---

> 임시 게시글: GitHub 기록을 바탕으로 작성한 초안이며, 이후 다듬을 예정이다.

## 개요

여러 일을 동시에 굴리다 보면 각 일이 "지금 어느 단계까지 왔는지"가 흐려지고, 그래서 마무리가 미뤄진다. TaskPanel은 진행 중인 큰 작업들의 **현재 단계 · D-day · 긴급도**를 화면 우상단에 늘 띄워 두어서, 무엇을 먼저 마무리할지 한눈에 판단하게 해 주는 macOS 앱이다.

<p align="center">
  <img src="/images/posts/task-panel/panel.png" width="232" alt="TaskPanel 패널">
  &nbsp;&nbsp;
  <img src="/images/posts/task-panel/editor.png" width="460" alt="작업 편집 창">
</p>

*그림. 왼쪽은 플로팅 패널, 오른쪽은 단계와 예상 시간을 적는 작업 창.*

## 사용 기술

| 영역 | 기술 |
|---|---|
| 앱 | Swift, SwiftUI, AppKit (Xcode 없이 `swiftc`로 빌드) |
| CLI | 앱 바이너리가 곧 `taskpanel` CLI |
| AI (선택) | OpenAI API (단계 초안, 인라인 자동완성) |
| 다국어 | 8개 언어 (한국어, English, 日本語, 简体中文, 繁體中文, Español, Français, Deutsch) |
| 배포 | GitHub Releases, GitHub Pages 소개 페이지 |

## 주요 기능

### 있는 듯 없는 듯한 패널

패널은 항상 위에 떠 있지만 평소에는 반투명하고, 포인터를 올리면 불투명해지며 버튼이 나타난다. 어디든 끌어서 옮길 수 있고, 닫은 뒤에는 화면 우상단 핫 코너로 다시 연다. 행마다 작업명, 현재 단계, D-day, 긴급도 색 점만 보인다.

### 긴급도

남은 단계의 예상 시간 합을 마감까지 남은 평일 수로 나눠 하루에 필요한 시간을 구하고, 기본값으로 2시간 이하는 초록, 4시간 이하는 노랑, 그 위나 기한 초과는 빨강으로 칠한다. 사용자가 "하루 투입 시간" 같은 값을 따로 입력하지 않아도 되도록 한 설계다. 패널은 기본으로 D-day 순으로 스스로 정렬한다.

### 키보드만으로

전역 단축키 ⌥⌘T로 패널에 들어가 Tab·화살표로 작업과 단계를 오가고, ⌘Return으로 완료한 뒤 Esc로 원래 앱에 돌아온다. 마우스를 한 번도 쓰지 않는 것이 목표였다. 실행 취소·다시 실행도 지원한다.

### CLI와 에이전트

앱 바이너리가 그대로 `taskpanel` CLI다. CLI로 바꾼 내용은 열려 있는 패널에 1초 안에 반영되고, `--json` 출력과 설정에서 복사할 수 있는 에이전트 스킬(SKILL.md) 덕분에 채팅 에이전트가 작업을 만들고 완료할 수 있다.

```bash
taskpanel add "API 문서 갱신" --due fri --step "코드 예제 갱신=2" --step "리뷰 반영=1"
taskpanel done 1
```

### 덜어내는 UI

화면에 무언가를 더하기 전에 뺄 수 있는지부터 본다는 원칙을 `CLAUDE.md`에 적어 두고 지켰다. 진행 줄은 숫자 하나("남은 13시간")만 보이고, 의미 없는 값은 "0"으로 보이지 않고 아예 숨긴다.

## 현재 상태

2026.12.04 v0.1.0, 12.09 v0.2.0을 냈다. v0.2.0에서 설정 창, 실행 취소, D-day 정렬, 8개 언어가 들어갔다. macOS 15 이상, Apple Silicon에서 동작한다.

## 링크

- Repo: [wndgur2/task-panel](https://github.com/wndgur2/task-panel)
- Website: [wndgur2.github.io/task-panel](https://wndgur2.github.io/task-panel/)
