# 일일 AI소식 브리핑 모음

AI시대 생존 스터디 세 트랙(① AI 툴 & 에이전트 ② AI 숏폼 제작 ③ AI 트레이딩 자동화)에 맞춰 매일 아침 확인한 소식을 날짜별로 쌓아 둡니다.

- 한 파일 = 하루치 브리핑 (`YYYY-MM-DD.md`) — 폴더명은 `오늘 AI소식 브리핑/`으로 고정하고, 날짜는 파일명으로 구분합니다.
- 트랙별로 새 소식과 원문 링크, 스터디에서 써볼 포인트를 함께 적습니다.
- 모임 회차 기록은 [`../sessions/`](../sessions/)에, 트랙별 실습 자료는 각 트랙 폴더에 정리합니다.

## 브리핑 목록

| 날짜 | Track 1 · AI 툴 & 에이전트 | Track 2 · AI 숏폼 제작 | Track 3 · AI 트레이딩 자동화 |
| --- | --- | --- | --- |
| [2026-12-11](2026-12-11.md) | Claude Code v2.1.345(12/11) — `/workflows`에서 실패·중단 워크플로우를 `p`로 재개(끝난 에이전트는 재실행 안 함), MCP 도구 과대 정의로 인한 'Prompt is too long' 수정·절전 해제 후 로컬 MCP 타임아웃 해결, OpenTelemetry에 `canonical_model`·요청별 비용·컨텍스트 윈도우 전송, 기동 최대 2초 단축 | FLUX 3.1 Video(12/9 BFL, 12/10 Fotomanyagi 등록) — 영상·대사·효과음 동시 생성, 720p 9:16 등 최대 20초, 초당 9크레딧으로 최저가 / Google Pomelli(12/7) — 매장 사진 3~5장으로 9:16 프로모 비디오·하이라이트 릴 자동 제작 | Dukascopy Bank(12/10) — JForex에 자연어로 전략·지표 코드 작성·컴파일·디버깅하는 무료 AI 어시스턴트(데모 계좌 전용), MCP로 Claude·ChatGPT를 데모 계좌에 연결해 조회·주문 |
| [2026-12-10](2026-12-10.md) | Dify 업데이트(12/9) — 사람 승인(Human Input)을 Slack·Teams·Lark에서 바로 처리(현재 값·변경 제안·사유 포함), 공유 연락처·수신자 신원 확인·전달 기록 조회, 중첩 워크플로우 단계별 실행 내역을 외부 모니터링으로 전달, OpenTelemetry 표준 추적·Langfuse v4 호환, KB 업로드 악성코드 스캔·OpenAPI 개인 액세스 토큰·Chatflow 에이전트 도구 실시간 진행 표시 | 4대 영상 모델 공식 프롬프트 가이드 비교(12/8) — 공통 원칙 '1샷·1무빙·1액션', 눈에 보이는 디테일·저해상도 짧은 초안 후 1가지씩 수정, 대사(Veo 따옴표 없이 vs Sora 따옴표 블록)·부정 표현(Veo·Runway 긍정 표현)·멀티샷(Kling Multi-Shot/Custom vs Veo·Sora 클립 분할)은 모델별 상이, 7줄 뼈대(Style/Scene/Subject/Action/Camera/Light/Sound) | Trader.ai(12/9) — ChatGPT 플러그인 노코드 백테스팅, 일상 언어로 진입·청산·손절·포지션 규칙 설명→백테스트·포워드 테스트·표본 외 과최적화 점검·버전 비교·MetaTrader 5 내보내기, 월간 Strategy Leaderboard 옵트인 공개, 투자 자문 아님 |
| [2026-12-09](2026-12-09.md) | n8n 3.6.0 프리릴리스(12/8) — GitHub 임포트용 큐레이션 스킬 카탈로그·Skills API 엔드포인트, 워크플로 `isArchived` 필터·실행 사용량 조회 API, OpenAI Chat Model 기본 모델 `gpt-6.1-terra`로 변경(기존 동작은 모델 명시 고정 필요), HITL 이후 채팅 메모리 미저장 버그 수정·`OTEL_TRACES_SAMPLER` 설정 | 세로 9:16 네이티브 지원 현황(12/8) — Kling 4.0·Seedance 2.5 Flash·Wan 3.0 최대 30초, Hailuo H3·Grok Imagine 1.5·Flow 최대 15초, Runway Gen-4.5는 이미지→영상만 9:16(720×1280·10초), Luma Ray3.2 Reframe 확장, 시작 이미지 세로+피사체 상단 중앙·5~8초 컷 이어붙이기 | AlphaCrafter(AAAI 2027·난징대, 12월) — 에이전트를 절차·실행 제약·검증 담은 하네스로 감싸 편차 축소, 종목 식별자 익명화로 데이터 누수 차단, CSI 300·S&P 500 학습 이후 구간 분리 검증, 코드 공개(NJU-LINK) |
| [2026-12-08](2026-12-08.md) | n8n 'Skill Sync' 프리뷰(12/7) — GitHub 저장소의 `SKILL.md`를 연결해 매시간 변경 확인, 보안 검사 Passed·Warning·Blocked 후 사람 승인 시에만 새 버전 적용, MCP 서버 도구 3종(`list_skill_sources`·`discover_skill_source`·`import_skills_from_source`) 추가 | 숏폼 실사용 4.7만 건 로그(9/7~12/6, 12/7 공개) — 86% 세로형(9:16), 시작은 텍스트 41% vs 시작 이미지 43%, Grok Imagine 58.7%·완료율 98%로 대량 초안 담당·핵심 컷만 상위 모델, Kling·HeyGen은 유료 플랜만 상업 이용 허용 | JASTX Market(12/7) — MIT 오픈소스 AI 퀀트, Rust `NautilusTrader`+`ArcticDB`, 4인 AI 투자위원회·Pine Script v4~v6→Python(Pine Lab)·페이퍼 트레이딩 기본·일일 손실 한도·VIX 연동 현금 하한, 관리형은 월 $999부터 |
| [2026-12-07](2026-12-07.md) | Claude Code v2.1.337 & Codex CLI 0.174.0(12/4) — `/plugin install`에 Git 주소 직접 설치, 스킬 백그라운드 실행(스킬 작성자가 끌 수 있음), MCP 훅 payload `built_in` 플래그 / Codex는 `--cloud`·`resume --cloud`·Agent Command Center·`/status`·플러그인 서명 검증 | AI 자막 도구 14종 비교(12/6) — Submagic 종합 1위(월 $19~·연간 월 $12), 무료 최선은 워터마크 없이 4K·자동 자막되는 인스타그램 `Edits`, CapCut은 11/23 비교표부터 자동 자막이 Pro 전용($19.99) | Fincept Terminal v4.5.3(12/6) — C++20/Qt6+Python 3.11 데스크톱 터미널(★3.44만), FRED·세계은행·Yahoo 무료 피드·50여 화면·백테스트·페이퍼 트레이딩·AI 에이전트 37종(본인 LLM 키), AGPL-3.0이라 상업적 이용은 라이선스 문서 충돌 확인 필요 |
| [2026-12-06](2026-12-06.md) | n8n v3 정식 전환(12/5) — 3.4.1 첫 안정화·Docker `stable`/`latest`는 3.4.4, 2.x는 2027-12-01까지 유지·1.x는 2027-01-31까지, npm deprecated(Docker 권장), Self-healing 워크플로우·Skills over MCP 프리뷰 | 쇼츠 원테이크 비교(12/5 재확인) — 9:16+사운드+30초 단일 테이크는 Kling 4.0·Seedance 2.5·Wan 3.0, 30초 720p 비용 75/210/45크레딧(Kling Plus 월 약 $3.69) | Sandchart(12/5) — MIT/Apache-2.0 오픈소스 데스크톱 차트, `--replay-agent` MCP가 현재 봉 이후 차단·종목·가격 익명화(인덱스 100.0000)로 미래 참조 없는 페이퍼 트레이딩 |
| [2026-12-05](2026-12-05.md) | Dify 1.20.0 출시(12/4) — Slack·Teams 안에서 사람 승인(HITL), OpenTelemetry 트레이스 내보내기, RAG 업로드 악성코드 스캔, OpenAPI 개인 액세스 토큰(PAT) | Google Flow, 12/5부터 Veo 3.1 Fast·Quality 종료 — Flow에는 Veo 3.1 Lite(720p·10크레딧)만, 대안으로 Kling(월 $8.80~)·Runway($15/월) 비교 | 오픈소스 차트·백테스터 Kandle(12/4) — MIT, 지표 36종·무료 시세, `kandle-mcp`로 Claude Code가 28개 툴로 백테스트(주문 실행 차단) |
| [2026-12-04](2026-12-04.md) | Baserow 3.0 MCP 서버 대규모 업그레이드(12/3) — ChatGPT·Claude·Cursor 플러그인으로 워크스페이스 검색·DB 관리·자동화 생성·앱 구축까지, 허용 액션 권한 세밀 제한 | Doubao Work에 Dreamina·단편 드라마 플러그인 통합(11/30 발표, 12/3 보도) — 대본을 샷 단위로 쪼개고 노드로 남겨 한 컷만 재촬영 | Prior Labs 'Autofit' 오픈소스(12/3) — Claude Code용, 교차검증 폴드·지표 잠금과 데이터 누수 차단으로 과최적화 방지 |
| [2026-12-03](2026-12-03.md) | OpenAI 능동형 비서 에이전트 'dots' ChatGPT Plus·전 세계 확대(12/2) — 백그라운드 모니터링·선제 알림, 중요 실행 전 사용자 확인 | Seedance 3.0 AI 브라우저 워크스페이스(12/2) — 텍스트·사진·시작/끝 참조 프레임으로 숏폼, 다중 참조 일관성·비율·길이 사전 조절 | Fin-RSI(12/1) — LLM 금융 에이전트용 MCP/도구 스키마 통합·자기개선 라이브러리, 유효 프로그램 생성률 9.7%→29.2% |
| [2026-12-02](2026-12-02.md) | Zapier 'Agent-Built Zaps' 퍼블릭 베타(12/1) — 에이전트가 MCP로 Zap 생성·자가 복구, 무료 계정 Pro 트라이얼 12/31까지·MCP 호출 1/5까지 무료 | Kling 4.0 네이티브 4K·10비트 HDR(Dolby Vision) 지원, 같은 날 CapCut ChatGPT 영상 플러그인 출시 | 오픈소스 Vibe-Trading(3.9만★) 로컬 검증 — 무료 시세로 백테스트 재현, 0.6B 모델 한계·7B 이상 필요 |
| [2026-12-01](2026-12-01.md) | Anthropic Claude Projects 리디자인 베타(Team·Enterprise, 12/9 Team 기본 활성화), Claude Code 2.1.332 MCP 서버 스킬 로드 | 2026 영상 모델 선택 기준(Seedance 2.5·Kling 4.0·Veo 3.1·Wan 3.0), 480p 드래프트 후 고화질 원칙 | TradeGate — AI 트레이딩 에이전트용 MCP 실행 방화벽(모의투자 전용) |
| [2026-11-30](2026-11-30.md) | Anthropic Claude Apps 베타(아티팩트를 Mac·Windows 앱으로 설치) | Runway 연간 첫해 30% 추가 할인(월 $8.40부터), Kling 4.0 생성 25% 할인(11/30까지) | Moomoo AI 통합·Markdown API 레퍼런스(백테스트·주문 함수 분리) |
| [2026-11-29](2026-11-29.md) | Anthropic Claude Ship 베타, n8n 3.4.0·3.4.1 프리릴리즈 | Kling 4.0 Artificial Analysis 첫 등재(이미지→영상 6위), Google Flow Veo 3.1 12/5 종료 | TradingView 공식 MCP 서버(베타), AI 백테스트 4대 함정 검증법 |
| [2026-11-28](2026-11-28.md) | Anthropic MCP 업데이트(Skills·Tasks·Elicitation), n8n 2.50.3 | Google Veo 3.1 Ingredients-to-Video 세로형·업스케일 | LLM 트레이딩 논문 75편 감사, MetaTrader 5 베타 빌드 6360 |

## 이렇게 씁니다

- 모임 시작 때 그 주 브리핑에서 **한 트랙만 골라** 5분 안에 공유합니다.
- 브리핑의 '스터디 포인트'는 해당 주차 실습 주제와 연결해 둔 것입니다. 커리큘럼은 [`../curriculum/`](../curriculum/)을 참고하세요.
- 소식을 더하면 위 표의 해당 날짜 행과 파일을 함께 추가합니다. (예: `오늘 AI소식 브리핑/2026-11-29.md`)
- 저장소 안에서 이 폴더를 링크할 때는 공백 때문에 `오늘%20AI소식%20브리핑/`처럼 `%20`으로 인코딩해 주세요.
