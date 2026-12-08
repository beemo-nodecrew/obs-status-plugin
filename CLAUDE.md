# OBS Status Overlay (obs-status-plugin)

OBS 녹화 상태(녹화 중·일시정지·정지)와 마이크 음소거 상태를 실제 모니터 위에 표시하고 녹화본에는 찍히지 않는 Windows용 OBS 플러그인(C++17, Qt6, obs-plugintemplate). 결과물은 GitHub Actions가 만드는 Windows 설치 zip이고, 지금은 0.2.0까지 나와 마일스톤 M0~M6 코드가 끝나고 실기·실사용 확인을 기다리는 단계다.

## 먼저 읽을 파일

| 작업 | 파일 |
| --- | --- |
| 세션 시작: 지금 어디까지 했는지 | `README.md` 「진행 상황」 |
| 목적·범위·구현 설계·마일스톤·테스트 체크리스트·작업 방식 | `docs/PLAN.md` |
| 기능 설계(녹화 화면·마이크 이름 표시) | `docs/superpowers/specs/2026-11-20-capture-target-display-design.md` |
| 빌드·설치·사용법 | `README.md` |
| 소스 | `src/` |
| 빌드 설정 | `CMakePresets.json`, `buildspec.json`(의존성·버전) |
| CI(형식 검사·빌드) | `.github/workflows/push.yaml`, `check-format.yaml`, `build-project.yaml` |
| 커밋·push·이력·되돌리기, 버전 올리기 | `.claude/git-workflow.md` |

## 점검

- 고치는 동안: `src/`의 C/C++ 파일을 바꿨으면 `uvx --from clang-format==19.1.1 clang-format -i <파일>`로 정리한다.
- 마치기 전: 로컬에는 빌드 도구가 없어 자동 점검이 없다. 빌드는 `main` push 뒤 GitHub Actions(`Check Formatting`, `Build Project`) 결과로 확인한다. 로컬에 Visual Studio 2022·CMake가 있으면 `cmake --preset windows-x64` → `cmake --build --preset windows-x64`.

## 규칙

- 응답 언어와 진행 방식은 `docs/PLAN.md` 「작업 방식」을 따른다.
- 끝난 계획 문서(구현 계획, 실행 계획, 체크리스트)는 `docs/archive/`로 옮긴다(`git mv`, 내용은 고치지 않음). 옮긴 뒤 그 문서를 가리키던 링크를 고친다.
- 커밋·push·이력 조회·되돌리기는 `beemo:git-workflow` 스킬과 `.claude/git-workflow.md`를 따른다. 작업을 마칠 때 커밋하지 않은 변경이 있으면 커밋을 제안한다.
