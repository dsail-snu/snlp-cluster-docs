# 도움 받기

## 직접 확인할 수 있는 것 { #self-check }

아래 내용은 서버에서 바로 확인할 수 있습니다.

| 알고 싶은 것 | 확인 방법 |
|---|---|
| 모든 서버의 GPU 현황 | `sq -a` |
| 잡이 시작되지 않는 이유 | `squeue --me` -> [대기 사유별 대처](guide/troubleshooting.md#pending) |
| 잡이 취소되거나 실패한 이유 | `sacct` -> [취소된 이유](guide/troubleshooting.md#cancelled) |
| 새 잡 제출 가능 여부, 내 계정 종료일 | `usage submit` |
| 규칙별 내 현황 | `usage` |
| 스토리지 사용량 | `usage storage` |
| 내가 쓸 수 있는 QoS | `qos -m` |
| 설치된 소프트웨어 | `module spider <이름>` -> [직접 설치하는 소프트웨어](guide/modules.md#직접-설치하는-소프트웨어) |
| 비밀번호 변경 | `passwd` -> [비밀번호 바꾸기](start/connect.md#password) |

## 문의 안내

<!-- BEGIN GENERATED: chat:channels -->
| Slack 채널 | 용도 |
|---|---|
| `#infra-status-snlp` | 클러스터 상태: Daily GPU usage, Daily storage usage, Weekly GPU usage, Monthly GPU usage |
<!-- END GENERATED: chat:channels -->

궁금한 점이나 문제, 요청할 일이 있으면 관리자에게 알려 주세요. 연락 방법은 계정을 발급할 때 알려 드립니다.

문의하기 전에 [자주 묻는 질문과 문제 해결](guide/troubleshooting.md)에 같은 증상이 있는지 확인해 주세요.

<!-- BEGIN GENERATED: bot:section -->
## 봇으로 하는 신청

아래 항목은 Slack의 클러스터 봇으로 신청하세요.
명령은 어느 채널에서 입력해도 됩니다.

| 명령 | 역할 |
|---|---|
| `/snlp-cluster join` | 클러스터 계정 신청 |
| `/snlp-cluster leave` | 계정 정리 신청 (졸업 등), 계정과 파일 삭제 신청 |
| `/snlp-cluster unban` | 로그인 실패로 차단된 IP 주소 해제 신청 |
| `/snlp-cluster usage` | 규칙별 내 현황 (로그인 노드의 `usage`와 같은 내용) |
| `/snlp-cluster help` | 명령 목록 |

관리자가 승인하면 봇이 DM으로 알려 드립니다. 봇의 홈 탭에서 내 신청을 확인할 수 있습니다.
<!-- END GENERATED: bot:section -->

## 문의할 때 적을 내용 { #문의할-때-함께-적을-것 }

- **아이디**, **서버 이름**과 **잡 ID**(`JOBID`)
- **발생 시각**: 잡을 제출한 시각, 문제가 생긴 시각
- **잡 스크립트**: 비밀번호나 토큰은 지우고 첨부
- 관련 **파일 경로**와 **재현 순서**: 실행한 명령, 시도해 본 방법
- **오류 메시지 원문**과 아래 명령의 출력(요약하지 말고 그대로 복사)

```bash
scontrol show job <JOBID>      # 실행 중이거나 방금 끝난 잡
sacct -j <JOBID>               # 끝난 잡
usage                          # 규칙별 내 현황
```
