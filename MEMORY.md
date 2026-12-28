# rustyfiles Memory

## 현재 상태
```yaml
status: active
last_agent: antigravity
last_branch: main
last_session: 2026-12-28T09:21+09:00
session_count: 1
```

## 프로젝트 개요
Rust + GPUI 기반 Windows/macOS/Linux 고속 파일 관리자 `rustyfiles` (`gelenmedya/rustyfiles` 포크, 현재 `1.3.5-beta.2`).

## 기술 스택
- Rust (Edition 2024, `rustc 1.95.0`)
- GPUI (`rf-gpui` 포크)
- `windows-rs`
- Velopack (설치 및 자동 업데이트)

## 아키텍처 결정
- 자동 업데이트 및 간편 제거 지원을 위해 로컬 소스 빌드 대신 공식 GitHub Releases(`rustyfiles-win-Setup.exe`) 설치를 사용함.
- 기존 Windows 탐색기를 유지하는 기본 모드로 설치하며, 기본 파일 관리자·열기/저장 대화상자 교체·Dock·Shell Mode 등 탐색기 연동 스위치는 필요 시에만 개별 활성화함.

## 코드 컨벤션
- 표준 에이전트 ID: claude-code / claude-desktop / claude-web / claude-mobile / gemini-cli / antigravity / opencode / other.

## 알려진 제약사항
- SignPath 코드 서명 미완료 상태로 SmartScreen 경고 및 Microsoft Defender 오탐(`Trojan:Win32/Wacatac.B!ml` 등)이 발생할 수 있음.
- Windows 11 Smart App Control 강제(On) 환경에서는 미서명 `rustyfiles_dialog.dll`이 차단되어 타 앱의 열기/저장 대화상자 및 브라우저 다운로드가 막힐 수 있음(#4165).
- 백신이 파일을 임의로 격리/삭제하면 기본 파일 관리자 및 열기/저장 대화상자 레지스트리(`HKCU\Software\Classes`) 연결이 끊길 수 있음.
- 커뮤니티 애드온(`addons.json`)은 서드파티·미서명 바이너리이며, 일부 애드온은 추가 권한(예: 커널 드라이버/관리자 권한) 또는 외부 네트워크를 사용함.

## 하지 말 것
- 사칭 사이트(`rustyfiles.org` 등)에서 다운로드하지 말 것: 암호화폐 채굴기 포함 악성코드 유포 사례(#1204)가 있음. 반드시 공식 GitHub Releases, `rustyfiles.com`, 공식 Scoop 버킷, 공식 SourceForge 미러만 이용할 것.
- 메인 PC에서 실험적 Shell Mode(Explorer 완전 대체)를 켜지 말 것.
- 이 레포지토리에서 `cargo fmt`를 실행하거나 변경하지 않은 줄을 리포맷팅하지 말 것.

## 세션 로그
| session_end | agent | branch | status | summary |
|---|---|---|---|---|
| 2026-12-28T09:21+09:00 | antigravity | main | active | MEMORY.md 초기화; rustyfiles 레포 및 Windows 보안/운영 이슈 검토, 공식 릴리스 설치 완료 |
