# 🌲 TreeMenu

TreeMenu는 부트스트랩(Bootstrap 5) 스타일을 기반으로 한 가볍고 직관적인 트리 메뉴 라이브러리입니다.

  
### 🪄 cdn 태그 (Bootstrap, Bootstrap icon 필요)
`<script src="https://cdn.jsdelivr.net/gh/minibcake/TreeMenu@latest/js/treeMenu.min.js"></script>`


### Demo
라이브러리의 실제 동작은 아래 데모 페이지에서 확인하실 수 있습니다.  
[데모 페이지 바로가기](https://minibcake.github.io/treeMenu/index.html)


### Prerequisites (의존성)
이 라이브러리는 원활한 디자인과 아이콘 표시를 위해 아래의 라이브러리들을 필요로 합니다.
- **Bootstrap** (권장 버전 : 5.0.2)
- **Bootstrap-icons** (권장 버전 : 1.11.3)

  
### 주요 기능 (Key Features)
저장소에 포함된 예제 파일들을 통해 다음과 같은 기능을 확인하실 수 있습니다.
- **Bootstrap 기반 UI**: 친숙하고 깔끔한 부트스트랩 스타일의 메뉴 구성.
- **JSON 기반 트리 생성**: `jsonTree.html`을 통해 JSON 데이터를 활용한 트리 구조 형성을 지원합니다.
- **지연 로딩(Lazy Loading)**: `lazyLoading.html`을 통해 데이터의 효율적인 로딩 기능을 제공합니다.

  
### 주요 파일 및 폴더 구조
해당 라이브러리는 다음과 같은 구조로 이루어져 있습니다.

* `js/`: 라이브러리의 로직이 담긴 자바스크립트 폴더.
* `datas/`: 트리에 사용되는 데이터 파일들이 포함된 폴더.
* `index.html`: 프로젝트의 메인 데모 및 사용 예시.
* `jsonTree.html`: JSON 데이터를 활용한 트리 예제.
* `lazyLoading.html`: 지연 로딩 구현 예제.

  
### 변경 내역 (Changelog)

#### v1.6.0
**새 기능**
- `checkOnLabelClick` 옵션 (기본 `true`): `false`면 라벨을 눌러도 선택되지 않고, 체크박스·라디오를 직접 눌러야 선택됩니다.
- `scrollBlock` 옵션 (기본 `'center'`): `openPath`로 스크롤할 때 노드를 맞출 위치 (`'start' | 'center' | 'end' | 'nearest'`). `'start'`는 트리 자신의 스크롤 영역만 움직여 모달 같은 상위 컨테이너가 함께 밀리지 않습니다.
- `setCheckById(rawId, isChecked)`: 원본 ID가 같은 노드를 한꺼번에 체크·해제합니다. 같은 사람이 여러 부서에 있어도 한 번에 처리됩니다.
- `clearChecks()`: 모든 체크·중간 상태를 풀고 `onCheckChange`를 한 번 호출합니다.
- `clearFocus()`: 포커스 강조만 지웁니다 (체크·펼침 상태는 유지).
- `openPath(path, { check, scroll })`: 마지막 노드를 체크하거나 스크롤하는 옵션이 생겼습니다.

**동작 변경**
- `openPath`가 `Promise<boolean>`을 돌려줍니다 (전체 경로를 찾으면 `true`). 중간에 못 찾으면 바로 `false`를 돌려주고 포커스를 옮기지 않습니다. 빈 경로 조각(`a//b`, 앞뒤 `/`)은 무시합니다.
- `extraItems`(예: 부서원)가 `children`(하위 부서)보다 먼저 표시됩니다.
- `getSelectedFiles()`의 중복 제거에서 ID가 없는 노드는 서로 다른 노드로 취급합니다 (전에는 하나로 합쳐질 수 있었습니다).

**기타**
- `treeMenu.min.js`를 최신 소스로 다시 만들었습니다.
- 예제: 경로 열기, ID로 선택 해제, 포커스 해제, 체크 초기화, `checkOnLabelClick: false` 사용 예를 넣었습니다.
