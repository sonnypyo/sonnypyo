# sonnypyo · 오픈소스 개발 도구

[English](README.md)

AI 도구의 응답과 비용, 배포 파일, XR 세션을 검증하는 도구를 만듭니다. 아래 데모는 모두 로그인 없이 실행할 수 있습니다.

**먼저 해보기** · [공개 릴리스 검사기](https://sonnypyo.github.io/release-rehearsal/)에 GitHub 주소를 붙여 넣어 보세요. 받은 파일의 SHA-256을 브라우저에서 바로 대조할 수 있습니다.

## [Release Rehearsal](https://github.com/sonnypyo/release-rehearsal)

[v0.1.2 검사 화면](https://sonnypyo.github.io/release-rehearsal/#release=sonnypyo/release-rehearsal@v0.1.2)에서 공개 파일 목록을 확인하고 **Copy Markdown**으로 내 릴리스에 맞는 링크를 만들 수 있습니다. CLI는 npm과 Python 패키지를 격리된 환경에 설치하고 첫 실행을 검사합니다.

[**데모 열기**](https://sonnypyo.github.io/release-rehearsal/) · [설치](https://github.com/sonnypyo/release-rehearsal#check-a-release) · [Aflah210님의 체크섬 처리 개선](https://github.com/sonnypyo/release-rehearsal/pull/2) · [한국어 안내](https://github.com/sonnypyo/release-rehearsal/blob/main/README.ko.md)

## [MCP Inspector Kit](https://github.com/sonnypyo/mcp-inspector-kit)

JSON으로 기대하는 동작을 적고 저장된 응답을 검사합니다. 같은 검사 파일을 로컬 MCP 서버에도 쓸 수 있습니다.

[**데모 열기**](https://sonnypyo.github.io/mcp-inspector-kit/) · [설치](https://github.com/sonnypyo/mcp-inspector-kit#install) · [검사 번호 맞추기](https://github.com/sonnypyo/mcp-inspector-kit/issues/1) · [한국어 안내](https://github.com/sonnypyo/mcp-inspector-kit/blob/main/README.ko.md)

## [Can I Glass?](https://github.com/sonnypyo/caniglass)

**Live captions**를 골라 디스플레이와 마이크 API가 있는 스마트 글래스를 찾습니다. 제조사 근거와 실기기 검증이 필요한 항목을 구분합니다.

[**데모 열기**](https://sonnypyo.github.io/caniglass/lab/) · [설치](https://github.com/sonnypyo/caniglass#sdk-and-mcp-server) · [출처와 기기 확인](https://github.com/sonnypyo/caniglass/blob/main/CONTRIBUTING.md#focused-first-tasks) · [한국어 안내](https://github.com/sonnypyo/caniglass/blob/main/README.ko.md)

## [Agent Cost Replay](https://github.com/sonnypyo/agent-cost-replay)

같은 사용량에 두 요금표를 적용합니다. Codex 예제에서 대안의 **Cache read** 단가를 2.00으로 바꾸면 어느 쪽이 저렴한지 뒤집힙니다. 사용량과 가격은 가상 예시입니다.

[**데모 열기**](https://sonnypyo.github.io/agent-cost-replay/) · [설치](https://github.com/sonnypyo/agent-cost-replay#install) · [항목별 비용 차이 표시](https://github.com/sonnypyo/agent-cost-replay/issues/1) · [한국어 안내](https://github.com/sonnypyo/agent-cost-replay/blob/main/README.ko.md)

## [XR Session Lab](https://github.com/sonnypyo/xr-session-lab)

이전 XR 세션의 콜백이 늦게 도착한 상황을 **Reproduce bug**로 재현하고 **Run with guard**로 비교합니다. 브라우저 시뮬레이션입니다.

[**데모 열기**](https://sonnypyo.github.io/xr-session-lab/) · [설치](https://github.com/sonnypyo/xr-session-lab#use-with-playwright) · [WebGL을 쓸 수 없는 경우 검사](https://github.com/sonnypyo/xr-session-lab/issues/1) · [한국어 안내](https://github.com/sonnypyo/xr-session-lab/blob/main/README.ko.md)

## 함께 사용한 예제

[caniglass 공개 설치 검사](https://github.com/sonnypyo/caniglass/actions/workflows/rehearse.yml)는 [고정된 배포 파일](https://github.com/sonnypyo/caniglass/blob/main/releases/rehearsal.json)을 npm과 Python 환경에서 실행하고 별도 작업에서 [MCP 응답 7건](https://github.com/sonnypyo/caniglass/tree/main/releases/mcp)을 확인합니다.

공개 참조 도구와의 호환성은 [Everything MCP 서버](https://github.com/sonnypyo/mcp-inspector-kit/blob/main/examples/everything.json)와 [Gemini CLI 통계 모듈](https://github.com/sonnypyo/agent-cost-replay/blob/main/checks/gemini-core.mjs)을 사용해 직접 검증했습니다.
