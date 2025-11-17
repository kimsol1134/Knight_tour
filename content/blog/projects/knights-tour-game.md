---
title: 기사의 여행 - 데블스 플랜 퍼즐을 PWA 웹 게임으로 구현하기
date: 2025-11-17
tags: [JavaScript, PWA, Algorithm, HTML, CSS]
excerpt: 워스도프 알고리즘 기반 힌트가 포함된 나이트 투어 PWA 게임
thumbnail: https://picsum.photos/seed/knights-tour/800/600
---

## 프로젝트 개요

TV 프로그램 '데블스 플랜 시즌2'를 시청하며 '기사의 여행(Knight's Tour)' 퍼즐의 매력에 빠졌다. 체스 나이트가 보드의 모든 칸을 정확히 한 번씩만 방문하는 이 고전적인 수학 문제는, 단순해 보이지만 전략적 사고와 패턴 인식을 요구하는 깊이 있는 퍼즐이다.

블로그에 워스도프 규칙(Warnsdorff's Rule)을 소개하는 글을 작성하던 중, 독자들이 직접 이 규칙을 체험할 수 있는 도구가 필요하다는 생각이 들었다. 단순히 이론을 설명하는 것보다 실제로 플레이하며 알고리즘의 효과를 체감하는 것이 학습에 더 효과적이라고 판단했다.

이 프로젝트의 목표는 세 가지였다: 첫째, 다양한 보드 크기에서 기사의 여행을 플레이할 수 있는 인터랙티브 환경 제공. 둘째, 워스도프 규칙 기반 힌트 시스템으로 학습 도구 역할 수행. 셋째, PWA로 구현하여 오프라인에서도 접근 가능한 모바일 친화적 앱 제작.

## 주요 기능

### 1. 가변 보드 크기 지원

5x5부터 8x8까지 네 가지 보드 크기를 제공한다. 5x5는 입문자용으로 적합하고, 8x8은 실제 체스판 크기로 데블스 플랜 결승전 수준의 난이도를 경험할 수 있다. 사용자는 드롭다운 메뉴에서 원하는 크기를 선택하고 즉시 새 게임을 시작할 수 있다.

### 2. 워스도프 규칙 기반 힌트 시스템

게임의 핵심 교육 기능이다. 사용자가 막혔을 때 '힌트 보기' 버튼을 누르면, 워스도프 규칙을 적용한 최적 경로를 계산하여 다음 이동 위치를 빨간색으로 표시한다. 힌트 사용 횟수가 기록되어 자신의 실력 향상을 추적할 수 있다.

### 3. 실시간 타이머와 성과 기록

게임 시작 시 0.01초 단위의 정밀 타이머가 작동한다. 성공 시 걸린 시간, 보드 크기, 힌트 사용 횟수가 모달 창에 표시되며, 카카오톡으로 결과를 공유할 수 있다. 이를 통해 친구들과 기록 경쟁이 가능하다.

### 4. 되돌리기와 탐색 기능

실수했을 때 '뒤로 가기' 버튼으로 이전 상태로 되돌아갈 수 있다. 스택 자료구조를 활용하여 모든 이동 기록을 저장하므로, 다양한 경로를 부담 없이 탐색할 수 있다.

### 5. PWA 오프라인 지원

서비스 워커를 통해 모든 리소스를 캐싱하여 인터넷 연결 없이도 게임을 즐길 수 있다. 스마트폰 홈 화면에 추가하면 네이티브 앱처럼 사용 가능하다.

## 기술 스택

- **프론트엔드**: HTML5, CSS3, Vanilla JavaScript
- **PWA**: Service Worker, Web App Manifest
- **외부 API**: Kakao JavaScript SDK (공유 기능)
- **광고**: 쿠팡 파트너스 API
- **배포**: GitHub Pages

## 아키텍처

```
[사용자] → [UI Layer (HTML/CSS)]
              ↓
         [Game Logic (JavaScript)]
              ├─ Board State Management (2D Array)
              ├─ Move Validation (Knight Movement Rules)
              ├─ Path Finding (Warnsdorff + DFS)
              └─ History Stack (Undo Operations)
              ↓
         [PWA Layer]
              ├─ Service Worker (Caching)
              └─ Manifest (Install Config)
```

단일 HTML 파일에 모든 로직을 통합한 모놀리식 구조를 채택했다. 소규모 프로젝트의 특성상 외부 프레임워크 없이 바닐라 JavaScript로 구현하여 의존성을 최소화하고 로딩 속도를 최적화했다.

## 주요 구현 사항

### 1. 워스도프 규칙을 활용한 경로 탐색 알고리즘

기사의 여행 문제에서 가장 핵심적인 기술적 도전은 힌트 시스템 구현이었다. 단순히 다음 이동 가능한 칸을 보여주는 것이 아니라, 성공 가능한 전체 경로를 계산해야 했다.

워스도프 규칙의 핵심 아이디어는 "다음에 이동할 수 있는 칸들 중, 그 칸에서 다시 이동할 수 있는 칸의 개수가 가장 적은 곳을 선택"하는 것이다. 이를 통해 막다른 골목에 빠지는 상황을 최소화한다.

```javascript
function onwardCnt(x, y, v) {
  return DIRS.filter(({dx, dy}) => {
    const nx = x + dx, ny = y + dy;
    return nx >= 0 && ny >= 0 && nx < N && ny < N && !v[ny][nx];
  }).length;
}

function buildPath() {
  const v = visited.map(r => r.slice());
  const p = stack.slice();

  function dfs(x, y, c) {
    if (c === N * N) return true;
    const m = DIRS.map(({dx, dy}) => ({x: x + dx, y: y + dy}))
      .filter(({x, y}) => x >= 0 && y >= 0 && x < N && y < N && !v[y][x])
      .sort((a, b) => onwardCnt(a.x, a.y, v) - onwardCnt(b.x, b.y, v));

    for (const t of m) {
      v[t.y][t.x] = true;
      p.push(t);
      if (dfs(t.x, t.y, c + 1)) return true;
      p.pop();
      v[t.y][t.x] = false;
    }
    return false;
  }

  return dfs(cur.x, cur.y, stack.length) ? p : null;
}
```

`onwardCnt` 함수는 특정 위치에서 이동 가능한 칸의 개수를 O(1) 시간에 계산한다. `buildPath` 함수는 DFS(깊이 우선 탐색)와 워스도프 휴리스틱을 결합하여 현재 상태에서 성공 가능한 전체 경로를 탐색한다.

워스도프 휴리스틱 없이 순수 DFS만 사용하면 최악의 경우 O(8^(N²)) 시간이 소요된다. 그러나 이동 후보를 `onwardCnt` 기준으로 정렬하는 워스도프 휴리스틱을 적용하면, 대부분의 경우 첫 번째 시도에서 해를 찾아 사실상 O(N²) 수준으로 탐색 효율이 극대화된다. 8x8 보드에서도 밀리초 단위로 경로를 계산한다.

### 2. 스택 기반 상태 관리와 되돌리기

게임의 모든 이동 기록을 스택에 저장하여 되돌리기 기능과 경로 추적을 구현했다.

```javascript
let visited = Array.from({length: N}, () => Array(N).fill(false));
let stack = [{x: 0, y: 0}];

function move(x, y) {
  cur = {x, y};
  visited[y][x] = true;
  stack.push({x, y});
  render();
  highlight();
  updateStatus();
}

function undo() {
  if (stack.length <= 1) return;
  const last = stack.pop();
  visited[last.y][last.x] = false;
  cur = stack[stack.length - 1];
  lockedPath = null;
  render();
  highlight();
  updateStatus();
}
```

`visited` 2차원 배열이 보드 상태를 관리하고, `stack`이 이동 순서를 기록한다. 되돌리기 시 스택에서 마지막 이동을 제거하고 방문 상태를 복원한다. `lockedPath`를 초기화하여 힌트 경로를 다시 계산하도록 한다.

### 3. 반응형 UI와 게임 피드백

CSS Grid를 활용한 동적 보드 레이아웃과 시각적 피드백 시스템을 구현했다.

```javascript
function initBoard(size) {
  N = size;
  boardEl.style.gridTemplateColumns = `repeat(${N}, 90px)`;
  // ...
}

function highlight() {
  document.querySelectorAll('.cell').forEach(c => {
    c.classList.remove('valid', 'hint');
  });
  DIRS.forEach(({dx, dy}) => {
    const nx = cur.x + dx, ny = cur.y + dy;
    if (valid(nx, ny)) {
      const c = document.querySelector(`.cell[data-x="${nx}"][data-y="${ny}"]`);
      if (c) c.classList.add('valid');
    }
  });
}
```

보드 크기가 변경되면 CSS Grid 템플릿이 동적으로 조정된다. `highlight` 함수는 현재 위치에서 이동 가능한 모든 칸을 녹색으로 표시하고, 힌트를 요청하면 최적 칸을 빨간색으로 강조한다.

## 개발 과정

Git 히스토리를 분석하면 2025년 5월 12일 하루 동안 집중적인 개발이 이루어졌음을 알 수 있다.

1. **초기 구현 (v1)**: 기본 HTML 구조와 게임 로직 구현. 5x5 고정 보드에서 기사 이동과 방문 체크 기능 완성.

2. **PWA 전환 (app)**: manifest.json과 서비스 워커 추가. 오프라인 캐싱 구현으로 앱 설치 가능한 PWA로 변환.

3. **모바일 최적화 (mobile, reset)**: 반응형 레이아웃 적용. 터치 인터페이스 최적화와 UI 개선.

4. **핵심 기능 고도화 (final, timer)**: 다양한 보드 크기 지원 추가. 실시간 타이머와 힌트 사용 횟수 추적 기능 구현.

5. **소셜 기능 통합 (kakao, v1.0)**: 카카오톡 SDK 연동으로 결과 공유 기능 추가. 성공 시 모달 창으로 성과 표시.

6. **수익화 (banner)**: 쿠팡 파트너스 광고 배너 통합. 반응형 광고 크기 조정 로직 구현.

### 마주친 문제와 해결

**문제 1: 색상 변경 실패 (color_change → Revert)**

커밋 히스토리에서 `color_change` 후 즉시 `Revert "color_change"`가 이루어진 것을 볼 수 있다. UI 색상을 변경했으나 가독성이나 사용자 경험이 저하되어 원복한 것으로 보인다. 이 경험에서 배운 점은 시각적 변경은 반드시 다양한 환경에서 테스트해야 한다는 것이다.

**문제 2: 리셋과 리팩토링 (reset, reset1)**

`reset` 커밋에서 122줄이 삭제된 것은 초기 구현의 과도한 복잡성을 제거한 것이다. 처음에는 많은 기능을 한꺼번에 구현하려 했으나, 코드가 난잡해지자 과감히 리셋하고 단계별로 재구현하는 전략을 택했다. MVP(Minimum Viable Product)의 중요성을 체감한 순간이었다.

**문제 3: 서비스 워커 캐시 버전 관리**

9번의 버전 업데이트(v2~v1.0) 중 많은 부분이 `sw.js`의 캐시 이름 변경이었다. PWA에서 코드를 수정해도 사용자에게 반영되지 않는 문제를 겪었고, 캐시 버전 문자열을 매번 업데이트하는 방식으로 해결했다. 이를 통해 서비스 워커의 생명주기와 캐시 무효화 전략을 깊이 이해하게 되었다.

커밋 메시지들이 기능 단위로 명확하게 구분되어 있어 체계적인 개발 과정을 확인할 수 있다.

## 성과 및 결과

### 정량적 성과

- **코드 규모**: 단일 HTML 파일 510줄로 완전한 기능 구현
- **외부 의존성**: 최소화 (Kakao SDK, 쿠팡 API만 사용)
- **PWA 점수**: 오프라인 지원, 설치 가능, 반응형 완료
- **개발 기간**: 1일 집중 개발로 MVP 완성

### 정성적 성과

- **알고리즘 학습**: 워스도프 규칙과 DFS를 실제 프로젝트에 적용하며 알고리즘 이해도 향상
- **PWA 경험**: 서비스 워커와 매니페스트 구성을 통한 프로그레시브 웹 앱 개발 역량 습득
- **사용자 경험 설계**: 힌트 시스템, 되돌리기, 타이머 등 학습 도구로서의 UX 고려
- **풀스택 구현**: 프론트엔드부터 PWA 인프라, 소셜 공유, 광고 통합까지 전 영역 경험

## 배운 점

이 프로젝트를 통해 얻은 가장 큰 교훈은 **"작게 시작하고, 빠르게 반복하라"**는 것이다. 하루 만에 26개의 커밋을 통해 아이디어에서 배포 가능한 제품까지 도달할 수 있었던 것은, 처음부터 완벽한 기능을 구현하려 하지 않고 최소 기능을 먼저 완성한 후 점진적으로 확장했기 때문이다.

**기술적으로는** 고전 알고리즘의 실용적 가치를 재확인했다. 200년 전 발견된 워스도프 규칙이 현대 웹 애플리케이션에서도 여전히 유효한 해결책이 된다는 점이 인상적이었다. 복잡한 문제를 해결할 때 최신 기술만 찾기보다, 검증된 알고리즘을 먼저 탐색하는 것이 효율적일 수 있다.

**PWA 개발 측면에서는** 서비스 워커가 양날의 검임을 체험했다. 오프라인 지원이라는 강력한 기능을 제공하지만, 캐시 관리를 소홀히 하면 사용자에게 구버전이 지속적으로 제공되는 문제가 발생한다. 캐시 버저닝 전략을 초기부터 계획하는 것이 중요하다.

**프로젝트 관리 측면에서는** Git을 적극 활용한 것이 큰 도움이 되었다. `Revert` 기능 덕분에 잘못된 변경을 두려움 없이 시도할 수 있었고, 커밋 메시지를 기능 단위로 명확히 작성한 덕분에 개발 과정을 추적하고 문서화하기 수월했다.

## 개선 계획

- **난이도 시스템**: 시작 위치 랜덤 지정, 장애물 칸 추가 등 다양한 난이도 모드 제공
- **통계 대시보드**: 로컬 스토리지를 활용한 개인 기록 저장 및 성장 그래프 표시
- **멀티플레이어**: WebSocket을 활용한 실시간 대전 모드나 타임어택 랭킹 시스템
- **교육 모드**: 워스도프 규칙을 단계별로 학습할 수 있는 튜토리얼 추가
- **접근성 향상**: 키보드 네비게이션, 스크린 리더 지원, 색약 모드 등

## 관련 링크

- [GitHub 저장소](https://github.com/kimsol1134/Knight_tour)
- [라이브 데모](https://kimsol1134.github.io/Knight_tour/)
- [공략 블로그](https://blog.naver.com/kimsol1015/223862326616)
