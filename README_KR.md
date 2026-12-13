# Mossland DAO

<!-- opendevs-badges:start -->
[![Website: agora.moss.land](https://img.shields.io/badge/Website-agora.moss.land-2563eb?style=flat)](https://agora.moss.land/)
<!-- opendevs-badges:end -->

> *[English Version](README.md)*

## 모스랜드 비전

모스랜드는 현실과 가상 세계를 잇는 초연결 세상을 구축하고 있습니다. 블록체인과 메타버스에서 출발하여 Physical AI와 에이전틱 시스템으로 확장하고 있으며, 핵심 가치와 미션을 통해 초연결 기술을 실현하고 인류 사회에 공헌하는 것을 목표로 합니다.

## Mossland DAO란?

Mossland DAO는 모스랜드 프로젝트의 생태계, 기금, 전략적 방향을 관리하는 커뮤니티 주도의 탈중앙화 거버넌스 프레임워크입니다. MOC(모스코인) 보유자는 DAO의 멤버로서 제안, 토론, 가스리스 투표에 참여하여 모스랜드의 미래를 함께 만들어 갑니다.

- [Mossland DAO Governance v1.0](governance/Mossland_DAO_Governance_v1_KR.md)

## 거버넌스 플랫폼: Agora

**Agora**는 Mossland DAO의 공개 의사결정 플랫폼으로, 2025년 1월에 공식 런칭되었습니다. 커뮤니티 참여와 투명성을 극대화하기 위해 구축되었습니다.

- **가스리스 오프체인 투표** — MOC 보유자는 지갑에서 EIP-712 서명 한 번으로 찬성/반대/기권을 제출합니다(트랜잭션·가스 없음). 투표는 이더리움에 트랜잭션으로 기록되는 대신, 암호학적으로 서명되어 공개 검증이 가능합니다.
- **MOC 스냅샷 가중** — 각 투표의 가중치는 스냅샷 블록 시점의 **위임된 MOC 투표권**으로 산정됩니다 (1 MOC = 1 vote). 한 번도 위임하지 않은 보유자는 잔액이 그대로 반영됩니다(raw-balance fallback)
- **구속력 있는 의사결정 기록** — 별도 명시가 없는 한, Mossland DAO는 승인된 제안의 결과를 구속력 있는 의사결정으로 인정합니다
- **제안 제출** — MOC 보유자라면 누구나 Agora를 통해 제안 제출 가능
- **커뮤니티 토론** — 투표 전 숙의를 위한 오픈 포럼
- **내장 AI 지원** — AI 제안 초안 작성과 거버넌스 브리프. 종료된 MAIT 툴킷의 기능을 이어받음 (아래 참고)
- **고급 검색 및 필터** — 상태, 카테고리, 날짜별 제안 검색; 분석을 위한 CSV 내보내기
- **모바일 최적화** — 어떤 기기에서든 참여 가능한 반응형 디자인

| | |
|---|---|
| 플랫폼 | [agora.moss.land](https://agora.moss.land/) |
| 소스코드 | [github.com/MosslandOpenDevs/Agora](https://github.com/MosslandOpenDevs/Agora) |

## AI 증강 거버넌스

Agora에는 내장 AI 레이어가 있습니다. 이는 종료된 **MAIT(Mossland DAO AI Toolkit)**의 기능을 Agora 안으로 이관한 것으로, 독립 MAIT 서비스는 종료되었습니다(`mait.moss.land`는 Agora로 리다이렉트됩니다).

- **AI 제안 초안 작성** — 작성 중 제안·토픽 초안 생성 (Google Gemini 기반)
- **AI 거버넌스 브리프** — 제안 내용을 중립적으로 요약하며, 각 제안의 콘텐츠 해시에 바인딩 (Claude 기반)

> 별도의 MAIT 앱이나 로그인은 없습니다. 위 기능은 [agora.moss.land](https://agora.moss.land/) 안에서 제공됩니다.

## Mossland Passport (Beta)

**Mossland Passport**는 MOC 홀더를 위한 셀프커스터디(self-custody) 지갑 활성화 프로그램으로, 현재 **베타** 단계입니다. 홀더는 개인키나 시드 구문을 노출하지 않고, 가스비 없이 셀프커스터디 지갑에서 직접 MOC 보유를 증명하고 거버넌스에 참여할 수 있습니다.

- **가스리스 서명 인증** — 메시지 서명만으로 MOC 보유 증명; 온체인 트랜잭션이나 수수료 불필요
- **거버넌스 위임 및 시그널 투표** — 투표권 위임과 커뮤니티 시그널 투표 참여
- **월간 체크인 스탬프** — 매월 온레코드 체크인으로 지속 참여 기록
- **출금 수수료 보상** — 거래소에서 셀프커스터디로 MOC 이전 시 지원
- **Founding 2026 스탬프** — 초기 참여자를 위한 기념 스탬프
- **투명성 기반 설계** — 서명 기록과 활동 내역을 공개적으로 공시

> 🔒 Mossland Passport는 개인키·시드 구문을 절대 요구하지 않습니다.
>
> 📋 Passport의 **시그널 투표**는 비구속적 여론 신호로, Agora의 공식 MOC 가중 투표를 대체하지 않습니다.
>
> 🗳️ 다만 **위임(delegation)** 은 공식 Agora 투표에 **반영**됩니다: Agora는 스냅샷 블록 시점의 **위임된 MOC 투표권**으로 각 표를 가중합니다. 누군가에게 위임하면 그 사람이 당신의 MOC 가중치로 투표하고, 한 번도 위임하지 않았다면 당신의 MOC가 그대로 집계됩니다(잔액 fallback). 자기 자신에게 위임하면 본인 투표권을 유지합니다.

| | |
|---|---|
| 플랫폼 | [passport.moss.land](https://passport.moss.land/) |
| 상태 | Beta (소프트 런칭) |

## 실험적 프로젝트

> 아래는 **실험(Experimental)** 단계의 AI 시스템(모스랜드 "Labs")입니다. 공식 제품이 아니며 거버넌스 효력이 없습니다 — 구속력을 갖는 것은 Agora에서의 사람 MOC 보유자 투표뿐입니다. 기능과 가용성이 변경될 수 있습니다.

- **Algora** — 아카이브된 다중 에이전트 거버넌스 연구 플랫폼. 정기 보고서 생성은 2026년 9월 2일 종료되었으며, 발행된 보고서는 기록으로 보존됩니다 ([algora.moss.land](https://algora.moss.land/) · [GitHub](https://github.com/MosslandOpenDevs/Algora))
- **AO (Agentic Orchestrator)** — AI 에이전트 스웜을 발산 → 수렴 → 계획 사이클로 구동해, 라이브 시그널로부터 소프트웨어를 제안·구축하는 멀티에이전트 오케스트레이션 엔진. 유료 모델 생성은 2026년 12월 6일 중지되었으며, 토론은 로컬 모델로만 이어지고 새 계획은 승격되지 않습니다 ([ao.moss.land](https://ao.moss.land/) · [GitHub](https://github.com/MosslandOpenDevs/agentic-orchestrator))

## MOC 토큰 및 멤버십

**MOC(모스코인)**은 이더리움 ERC-20 토큰입니다. 루니버스(Luniverse)에서 이더리움으로의 네트워크 전환은 Agora에서의 DAO 투표를 거쳐 2025년에 완료되었습니다.

- MOC 보유 = Mossland DAO 멤버십
- 1 MOC = 1 vote
- Agora에서 지갑(예: MetaMask)을 연결하여 참여

**상장 거래소**: Upbit, Bithumb, Coinone, GOPAX

## MIP (Mossland Improvement Proposal)

MIP는 모스랜드 생태계의 변경을 제안하는 공식 메커니즘입니다. 프로세스는 다음 단계를 따릅니다:

1. **제안 제출** — Agora를 통해 제출
2. **커뮤니티 토론** — Agora 포럼에서 오픈 토론
3. **검토** — 모더레이터/관리자 리뷰
4. **투표** — 가스리스 EIP-712 서명, MOC 스냅샷 가중 (1 MOC = 1 vote)
5. **결의** — 과반수 찬성 = 승인
6. **실행**

- [MIP 템플릿](proposals/MIP_Template_KR.md)
- [MIP 샘플 (MIP-1)](proposals/MIP_Sample_KR.md)
- [Governance v1.0 문서](governance/Mossland_DAO_Governance_v1_KR.md) — 전체 프로세스 상세

## 링크 모음

| 리소스 | URL |
|--------|-----|
| 모스랜드 웹사이트 | [moss.land](https://www.moss.land/) |
| 공시 | [disclosure.moss.land](https://disclosure.moss.land/) |
| Agora (거버넌스) | [agora.moss.land](https://agora.moss.land/) |
| Passport (베타) | [passport.moss.land](https://passport.moss.land/) |
| GitHub (Mossland) | [github.com/mossland](https://github.com/mossland) |
| GitHub (MosslandOpenDevs) | [github.com/MosslandOpenDevs](https://github.com/MosslandOpenDevs) |
| X (Twitter) | [@theMossland](https://twitter.com/theMossland) |

## 아카이브

이전 거버넌스 모델(v0.3, 2022)은 Discourse와 Snapshot 기반이었으며, [`archive/v0.3_Governance_2022/`](archive/v0.3_Governance_2022/)에 보존되어 있습니다.

## 변경 이력

거버넌스 업데이트 이력은 [CHANGELOG_KR.md](CHANGELOG_KR.md)를 참조하세요.

---

작성 방식: **AI 보조 · 사람 검토** (2026년 12월 MOSS.AO 소개 수정분) · [AI 생성 콘텐츠 표시 정책 v1.0](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-09-16_ai-content-labelling-policy.md)
