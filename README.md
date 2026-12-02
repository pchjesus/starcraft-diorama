# StarCraft Diorama — Factory After Hours

**StarCraft: Brood War**에서 영감을 받은 비상업적 팬 디오라마. 평화로운 밤의 테란 군수공장에서 탱크가 천천히 나오면 마린이 깜짝 놀라고, 전차는 포탑으로 마린을 슥 본 뒤 머쓱하게 후진한다. SCV는 완성되지 않는 시설을 끝없이 공사한다.

## 현재 버전: v2.0 — Brood War Night Shift (2.5D)

**실행:** [StarCraft Diorama](https://pchjesus.github.io/starcraft-diorama/) · [단일 HTML 직접 열기](https://pchjesus.github.io/starcraft-diorama/diorama.html)

- 사용자 제공 완성본 `diorama.html`을 바이트 단위로 보존하여 기본 실행 화면으로 등록했다.
- 야간 정글 배경, 통합 multiply 라이트맵, 35초 시즈탱크 개그 및 18초 SCV 용접, 환풍기, 연기, 무음 연출을 유지한다.
- 건물 외곽·접지 그림자, 배치와 연기, 마린/SCV 무게감, 탱크 궤도와 먼지를 개선한 단일 파일이다.
- 원본 Base64 이미지 데이터는 변경하지 않았다. 외부 이미지·라이브러리 요청 없이 실행하는 구성이다.
- `index.html`은 새 `diorama.html`로 연결한다. 기존 [v1.4.1 3D](./3d.html), [v0.3 Canvas](./canvas-v0.3.html), [로컬 그래픽 로더](./original.html)는 별도로 보존한다.
- 현재 개발 기준은 `diorama.html`이다.

## 이전 3D 버전: v1.4.1 — 선명한 클래식 RTS 디오라마

**실행:** [StarCraft Diorama 클래식 RTS](https://pchjesus.github.io/starcraft-diorama/3d.html)

- 스타크래프트 1 / 브루드워 유닛·건물의 **실루엣을 참고해 직접 만든 WebGL2 지오메트리**를 기본 화면으로 사용한다. 원본 스프라이트·텍스처를 GitHub에 포함하지 않는다.
- 낮과 전투 대신 조용한 숲속 테란 군수공장의 밤. 35초마다 팩토리에서 시즈탱크 출고 → 마린 움찔 → 포탑 회전 → 머쓱한 후진 → 반복.
- 시즈탱크 1대, CMC 마린 2명, SCV 1기, 팩토리·머신샵·아머리·서플라이 디폿과 완성되지 않는 벙커. 환풍기·연기·반딧불, 재생·일시정지 지원. 음악·효과음 없음.
- **v1.4.1:** 원작 스타1 리마스터처럼 **선명한 전체 해상도와 안티앨리어싱**을 유지하면서 클래식 RTS의 투박한 명암·색감만 적용한다. v1.4의 강제 해상도 축소·픽셀 확대·체크무늬 디더링·거친 색상 계단은 철회했다. [기존 연속 명암 비교](https://pchjesus.github.io/starcraft-diorama/3d.html?style=clean)도 유지한다. [수정 기록](docs/V1_4_CLASSIC_RTS_RENDER.md).
- **v1.3:** 마린·SCV·탱크의 상대 크기를 재조정하고, 차체가 넓어진 탱크에 맞춰 팩토리 출입문 내부 간격을 미세 조정했다. 기존 짧은 쌍포신과 모든 35초/18초 애니메이션을 유지했다. [v1.3 비례·간섭 검증 기록](docs/V1_3_UNIT_SCALE.md).
- **v1.2:** 사용자 제공 스타1 유닛 이미지와 비교해 아크라이트 시즈탱크의 쌍포신을 **43% 짧고 더 두껍게** 재구성했다. CMC 마린의 호박색 바이저·가우스 소총을 강조하고 SCV 조종석·붉은 작업팔·발 분리 및 색상 대비를 보완했다. [유닛 외형 비교·검증 문서](docs/V1_2_UNIT_SILHOUETTES.md).
- v1.1: 마린/SCV/탱크의 크기 위계, 팩토리 대비 아머리·서플라이 디폿·미완성 벙커의 면적, 팩토리 경고색과 모바일 HUD 가독성을 정돈했다. SCV는 이제 벙커 바깥 3개 위치에서 작업하고 용접 광점도 따라 움직인다.
- **실제 WebGL2 데스크톱 13개 시점 + 모바일 세로/가로 2개**, 재생·일시정지 및 모바일 터치, 유닛/건물 비례 7개 기준, SCV 공사 위치·18초 반복 확인이 모두 PASS했다. [v1.1 검증 실행](https://github.com/pchjesus/starcraft-diorama/actions/runs/42173058356) · [외형·비례 정합성 보고서](docs/V1_1_DESIGN_PROPORTIONS.md).
- 이전 v1.0-D 건물 모델링 기록: [모델링 보고서](docs/V1_0_D_BUILDING_PASS.md).
- 별도 보존된 이전 실험: [v0.9 로컬 스프라이트](./original.html), [v0.3 Canvas 안정판](./canvas-v0.3.html). **3D 계열의 보존 기준 파일은 `3d.html`**이다.

## 이전 실험 기록: v0.9 — 여러 프레임 지원


- 로컬의 번호가 붙은 PNG (`marine_0000.png`, `marine_0001.png`…)를 모두 그룹화해 읽는다.
- 클래식 `.grp` 파일에서 최대 **192개 프레임(기본값)**까지 추출해 PNG 시퀀스와 매니페스트를 만든다. `--max-frames`로 한도를 변경할 수 있다.
- 매니페스트에 **행동별 프레임 순서**(`idle`, `move`, `look`, `react`, `work`)와 FPS를 지정하면 장면 동작과 맞춰 재생된다. 일시정지 시 프레임도 멈춘다.
- 마린 2명, 탱크 등장·후진·포탑 회전, SCV 무한 공사 및 주변 자연환경은 기존과 동일하게 유지한다.
- 그래픽팩에 없는 오브젝트는 자동으로 기존 3D 모델을 보여준다.

**주의:** `.grp`의 17방향 회전 프레임을 단순히 순환하면 캐릭터가 제자리에서 회전하는 것처럼 보인다. 게임의 정확한 애니메이션 흐름에는 `iscript.bin`과 오버레이 데이터가 필요하다. v0.9는 자동 복원기가 아니라 **행동별 프레임 선택·재생 기능**까지 구현한 단계다. 기본 상태는 첫 묶음의 8번 방향(가능한 경우)을 유지한다.

## v0.9 실험 전용: 내 게임 파일을 준비하는 방법

1. 스스로 보유한 스타1 설치 데이터에서 `.grp`와 팔레트 파일을 추출하거나 PNG/APNG로 변환한다. 게임 아카이브 자체의 추출 도구는 포함하지 않는다.
2. 저장소 최상위에서 실행:

   ```bash
   python tools/prepare_original_assets.py original_sources --out local_assets
   python -m http.server 8000
   ```

3. 브라우저에서 `http://localhost:8000/original.html`을 연다. `local_assets/manifest.json`이 자동으로 로드된다. 또는 `original.html`의 **원본 스프라이트 선택** 버튼으로 이미지 폴더를 지정한다.
4. 수동으로 행동별 프레임을 정하려면 [애니메이션 설정 예시](docs/ANIMATION_MANIFEST.md)를 참고한다.

그래픽 팩을 GitHub에 커밋하지 않도록 `local_assets/`·`original_sources/` 등이 `.gitignore`에 지정되어 있다.

## 이전 v0.9 검증

- `python tests/test_v09.py`: 합성 클래식 GRP 17방향 변환·출력 개수 제한·PNG 시퀀스·기존 정적 PNG 호환.
- `python tests/browser_v09.py`: Chromium에서 PNG 시퀀스 불러오기·행동별 프레임 선택·로우폴리 전환·오류 시 복귀.
- `node --check`: 페이지 JavaScript 문법.
- v0.9 시점의 GPU 렌더링 미검증 기록이다. **v1.0의 별도 실제 WebGL2 검증은 위 링크에서 확인**할 수 있다.

## 저작권

StarCraft와 관련 이미지·그래픽은 Blizzard Entertainment의 저작물이다. 이 프로젝트는 비공식·비상업 팬 프로젝트이며 Blizzard Entertainment와 제휴하지 않는다. v2.0의 사용자 제공 HTML에는 스타크래프트 원작 이미지 데이터가 내장되어 있다. 저작권은 각 권리자에게 있으며 이 저장소는 원작 이미지에 대한 별도의 재사용 허가를 부여하지 않는다. 음악 및 효과음은 포함하지 않는다.