[← 전체 목록](../)

<img src="hero.webp" alt="영상 에이전트 팀 관제실" width="100%">

# 영상 에이전트 팀

Claude Code로 만든 광고·영상 기획용 AI 에이전트 팀이에요. 메인 대화가 총괄 디렉터를 맡고, 전문 에이전트 11개를 필요할 때만 불러 일해요.
**관제실**은 이 팀이 실제로 일한 기록(Claude Code 세션 기록)을 다시 재생해 보는 대시보드예요.

| | |
|---|---|
| 분류 | AI 에이전트 팀 · 대시보드 |
| 만든 때 | 2026-11 (관제실 기록: 11-11 프로젝트 2건, 에이전트 실행 23회) |
| 바로 보기 | **[관제실 열기 ↗](https://jnsnmn98-ops.github.io/agent-ops-dashboard/)** |
| 관제실 저장소 | [agent-ops-dashboard](https://github.com/jnsnmn98-ops/agent-ops-dashboard) (공개) |
| 팀 저장소 | video-agent-team (비공개) |

## 팀 구성

총괄 디렉터 1 + 전문 에이전트 11: 리서치, 마케팅 전략, 광고 기획, 카피, 아트 디렉션, 영상 연출, 영상 편집, 성과 분석, 표현 검수, 포트폴리오, 웹 디자인.
`/team-project <만들 것>`을 입력하면 디렉터가 브리프를 쓰고, 필요한 에이전트와 순서를 보고한 뒤 승인받고 진행해요.

진행한 프로젝트: 고체 탈취제 15초 숏폼(가상 브랜드), 노도르 탈취제 10초 숏폼(개인 제안 시안, 노도르 공식 광고 아님).

## 관제실 화면

| 탭 | 내용 |
|---|---|
| Workflows | 디렉터를 중심으로 지시와 결과가 선을 따라 오가는 연결 그래프 |
| Traces | 에이전트 실행을 작업·검토로 나눈 간트 차트 |
| Usage | 캐시 재사용률, 동시 실행 비율, 에이전트별 토큰, API 정가로 환산한 비용 |
| Protocol | 요청 하나가 지나가는 9단계, 근거 사슬, 교차 검토 짝 |

<p>
  <img src="screen-1-traces.webp" alt="Traces" width="49%">
  <img src="screen-2-usage.webp" alt="Usage" width="49%">
</p>
<p><sub>Traces</sub> · <sub>Usage</sub></p>
<p>
  <img src="screen-3-protocol.webp" alt="Protocol" width="49%">
</p>
<p><sub>Protocol</sub></p>

<sub>비용은 API 정가로 환산한 추정치라 실제 결제 금액과 달라요. '사람이 할 때' 시간은 측정값이 아니라 화면에서 조정하는 가정값이에요.</sub>
