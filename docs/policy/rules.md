# 클러스터 사용 규정

여러 사람이 서버를 함께 편하게 쓰기 위한 약속입니다. 모든 사용자와 AI 에이전트에게 똑같이 적용됩니다.
지금 적용되는 규정은 모두 이 페이지에 있습니다.

!!! info "처음이라면 한 번 읽어 주세요"
    아래 핵심 요약부터 읽어 보시고, 궁금한 점은 편하게 문의해 주세요. -> [도움 받기](../help.md)

## 핵심 요약

1. **GPU를 오래 쓸 때는 Slurm 잡으로 받으세요.** 잡으로 받은 GPU는 다른 사람과 겹치지 않습니다.
2. **SSH 키를 반드시 등록**하세요. 비밀번호를 여러 번 틀리면 접속 IP가 차단됩니다.
3. **AI 에이전트(Claude Code, Codex CLI 등)는 쓸 수 있지만, 그 에이전트에 [AI 에이전트 규칙](ai-agents.md)을 반드시 넣어야 합니다.** 에이전트가 한 일의 책임은 그 에이전트를 실행한 사용자에게 있습니다.

## 잡 제출 규칙

--8<-- "job-rules.md"

### QoS와 선점 { #qos }

--8<-- "qos-rules.md"

### <!-- BEGIN GENERATED: rule:running-limits:title -->실행 자원 한도<!-- END GENERATED: rule:running-limits:title --> { #running }

<!-- BEGIN GENERATED: rule:running-limits -->
한 사람이 동시에 실행하는 잡 수와 자원에는 한도가 없습니다.
<!-- END GENERATED: rule:running-limits -->

내가 쓰고 있는 자원은 <!-- BEGIN GENERATED: rule:running-limits:check -->`usage submit`<!-- END GENERATED: rule:running-limits:check -->으로 확인합니다.

### 제출 잡 한도 { #submit }

<!-- BEGIN GENERATED: rule:queued-jobs -->
제출할 수 있는 잡 수에는 한도가 없습니다.
<!-- END GENERATED: rule:queued-jobs -->
내 잡 수는 <!-- BEGIN GENERATED: rule:queued-jobs:check -->`usage submit`<!-- END GENERATED: rule:queued-jobs:check -->으로 봅니다.

### <!-- BEGIN GENERATED: rule:unrunnable-job:title -->실행 불가 잡<!-- END GENERATED: rule:unrunnable-job:title --> { #unrunnable-job }

<!-- BEGIN GENERATED: rule:unrunnable-job -->
Slurm이 요청을 받아들일 노드가 없다고 판정한 잡(대기 사유 `BadConstraints`)은 실행되지 않습니다. 클러스터 구성이 바뀌어 요청한 GPU 타입이나 노드가 없어지면 이렇게 됩니다. CPU 잡이 쓸 수 있는 CPU 수가 요청보다 적어졌을 때도 같습니다. 이런 잡은 **1시간** 뒤 자동으로 취소합니다. 제출한 뒤에 클러스터 설정이 바뀌어 실행할 수 없게 된 잡은 먼저 실행할 수 있는 다른 파티션으로 옮기고, 그런 파티션이 없으면 취소한 뒤 DM으로 알려 드립니다. 요청을 바꿔 다시 제출하세요.
<!-- END GENERATED: rule:unrunnable-job -->

## GPU 사용

### GPU 유휴 잡 { #gpu-idle }

--8<-- "gpu-idle.md"

내 잡의 GPU 사용률은 <!-- BEGIN GENERATED: rule:gpu-idle:check -->`usage gpu`<!-- END GENERATED: rule:gpu-idle:check -->로 확인합니다. GPU를 다 쓰면 `exit` 또는 `scancel <JOBID>`로 바로 반납하세요.

!!! note "인터랙티브 잡은 선점되면 취소됩니다"
    `srun --pty`, `salloc` 잡은 선점되면 취소되고 다시 실행되지 않습니다. 잃으면 곤란한 작업은 배치 잡으로 돌리세요.

### Slurm 잡 밖 GPU 프로세스 { #gpu-outside-job }

<!-- BEGIN GENERATED: rule:gpu-outside-job -->
Slurm 잡 밖에서 GPU를 쓰는 것은 **금지**입니다. 발견하는 즉시 프로세스를 자동으로 종료하고, Docker 컨테이너는 볼륨을 남기고 삭제합니다. 이런 일이 생기면 본인과 관리자에게 알립니다.
<!-- END GENERATED: rule:gpu-outside-job -->

잡 밖에서 쓰는 GPU는 Slurm이 모르므로 같은 GPU를 다른 사람의 잡에 주게 됩니다. 짧은 테스트도 `srun`으로 GPU를 받아 실행하세요.
GPU가 필요 없는 프로그램과 컨테이너는 셸에서 바로 실행해도 됩니다.

### 실행 중인 잡 안으로 들어가야 할 때

작업 현황을 보거나 디버깅하려고 실행 중인 잡 안에 셸을 열려면 아래 명령을 쓰세요.

```bash
srun --jobid=<JOBID> --overlap --pty bash -i
```

## 접속 보안

**모든 서버에 방화벽**이 켜져 있고, **무차별 대입 공격을 늘 막습니다**.

- 일정 기간 안에 **비밀번호를 여러 번 틀리면 접속 IP가 차단**됩니다. 차단 기준은 공개하지 않습니다.
- 차단됐다면 <!-- BEGIN GENERATED: bot:unban -->`/snlp-cluster unban`으로 해제를 신청하세요.<!-- END GENERATED: bot:unban --> -> [도움 받기](../help.md)
- **반드시 SSH 키를 등록**해 비밀번호 없이 접속하세요. -> [SSH 키 등록 방법](../start/connect.md)
- 접속 주소와 포트는 계정을 발급할 때 관리자가 알려 줍니다 (`<로그인 주소>`, `<SSH 포트>`).

### SSH 접속 빈도 { #ssh-rate }

명령 하나마다 SSH 접속을 새로 열면 그 서버의 모든 사용자가 느려집니다. 여러 명령은 한 접속에서 실행하고, 같은 서버에 자주 접속해야 하면 연결을 다시 쓰세요(`ControlMaster`). -> [접속하기](../start/connect.md)

<!-- BEGIN GENERATED: rule:ssh-rate -->
한 사람이 새 SSH 접속을 **10분에 100번** 넘게 열면 **10분 동안 새 접속이 차단**됩니다. 24시간 안에 다시 차단되면 차단 시간이 2배씩 늘어나 최대 24시간까지 길어집니다. 차단된 동안 계속 시도해도 늘어납니다. 이미 열어 둔 접속은 끊기지 않습니다.
<!-- END GENERATED: rule:ssh-rate -->
내 접속 수는 <!-- BEGIN GENERATED: rule:ssh-rate:check -->`usage`<!-- END GENERATED: rule:ssh-rate:check -->로 봅니다.

### 외부 새 접속 빈도 { #outbound-connections }

서버에서 밖의 서버로 새 접속을 짧은 시간에 여러 번 열지 마세요. 여러 명령은 한 접속에서 실행하고, 같은 서버에 자주 접속해야 하면 연결을 다시 쓰세요(SSH는 `ControlMaster`).

<!-- BEGIN GENERATED: rule:outbound-connections -->
한 사람이 클러스터에서 외부의 같은 주소로 새 접속을 **1분에 20번** 넘게 열면 초과한 접속은 거부하고 DM으로 알려 드립니다. SSH를 포함해 웹(HTTP, HTTPS)이 아닌 모든 접속에 적용됩니다. 외부의 TCP 25번 포트로는 접속할 수 없습니다.
<!-- END GENERATED: rule:outbound-connections -->

### 터널 프로그램 { #tunnel }

내 PC에서 서버의 서비스에 접속할 때는 터널 프로그램 대신 SSH 포트 포워딩을 쓰세요. -> [잡 레시피](../guide/job-recipes.md)

<!-- BEGIN GENERATED: rule:tunnel -->
cloudflared, ngrok, VS Code Tunnel 같은 터널 프로그램은 **금지**입니다. 접속을 차단하고, 실행된 프로그램은 즉시 자동으로 종료합니다. 이런 일이 생기면 본인과 관리자에게 알립니다. Tailscale은 사용할 수 있습니다.
<!-- END GENERATED: rule:tunnel -->

### 외부 접속 { #exposed-port }

<!-- BEGIN GENERATED: policy:ports -->
클러스터에서 연 포트에는 외부에서 접속할 수 없습니다. 노트북이나 추론 서버에는 **SSH 포트 포워딩**으로 접속하세요. 혼자 쓰는 서버라면 `127.0.0.1`로 여세요. 다른 주소로 열면 클러스터의 다른 사용자도 접속할 수 있습니다.
<!-- END GENERATED: policy:ports -->

### BMC 네트워크 { #bmc }

사용자는 서버에서 BMC 네트워크에 접속할 수 없습니다.

## 서버에서 쓰는 프로세스

<!-- BEGIN GENERATED: login:private_dirs -->
로그인 노드의 `/tmp`, `/var/tmp`는 사용자마다 따로 쓰므로 다른 사용자의 파일이 보이지 않습니다.
<!-- END GENERATED: login:private_dirs -->

### <!-- BEGIN GENERATED: rule:login-leftovers:title -->로그인 노드 잔여 프로세스<!-- END GENERATED: rule:login-leftovers:title --> { #login-leftovers }

<!-- BEGIN GENERATED: rule:login-leftovers -->
로그인 노드에 남아 있는 프로세스 중 쓰지 않는 것만 정리합니다. 아래 프로세스는 그대로 둡니다.

- 접속해서 쓰고 있는 tmux, screen 세션과 그 안의 모든 프로세스
- 잡을 기다리는 `srun`, `salloc`
- 로그인 중인 사용자의 에디터 서버
- 실행 중인 작업

| 정리 대상 | 기준 | 조치 |
|---|---|---|
| tmux, screen, 에디터 서버에 속하지 않은 프로세스 | 사용 없이 **24시간** 경과 | 자동 종료 |
| 에디터나 노트북 서버(VS Code, Cursor, JetBrains, Jupyter 등)와 그 하위 프로세스 | 사용 없이 **12시간** 경과 | 자동 종료 |
| tmux, screen 세션 | 사용 없이 **30일** 경과 | 자동 종료 |
| Ctrl-Z로 멈춘 프로세스(tmux, screen, 에디터 서버 제외) | 멈춘 뒤 **3일** 경과 | 자동 종료 |
| 부모 프로세스가 회수하지 않은 좀비 프로세스 | **1시간** 초과 | 부모 프로세스에 SIGCHLD 신호 전송 |
| 로그인 기간이 끝난 계정의 모든 프로세스 | - | 자동 종료 |

종료한 뒤 본인에게 DM으로 알립니다. 내 프로세스 중 정리 대상이 있는지는 `usage`로 확인하세요.
<!-- END GENERATED: rule:login-leftovers -->

### <!-- BEGIN GENERATED: rule:login-load:title -->로그인 노드 과부하 프로그램<!-- END GENERATED: rule:login-load:title --> { #login-load }

<!-- BEGIN GENERATED: rule:login-load -->
스케줄러는 모든 사용자가 함께 씁니다. 로그인 노드에서 스케줄러에 큰 부하를 주는 프로그램은 정리합니다.

| 대상 | 기준 | 조치 | 대신 사용할 명령 |
|---|---|---|---|
| Slurm 명령(`squeue`, `sinfo`, `sacct` 등)을 계속 실행하는 프로그램 | 같은 조회를 **2초**에 한 번보다 자주, **10분** 동안 계속 | 자동 종료 | `sq -i <초>` |

종료한 뒤 본인에게 DM으로 알립니다.
<!-- END GENERATED: rule:login-load -->

## 스토리지 한도 { #disk }

<!-- BEGIN GENERATED: quota:section -->
사용자별 스토리지 한도는 없습니다. 사용량은 Slack의 스토리지 사용 현황(매일 09:00)으로 알려 드립니다.
<!-- END GENERATED: quota:section -->

내 사용량은 <!-- BEGIN GENERATED: rule:disk:check -->`usage storage`<!-- END GENERATED: rule:disk:check -->로 봅니다. -> [스토리지와 데이터](../guide/storage.md)

## 계정 종료 { #leave }

계정에 종료일이 있으면 그다음 날부터 새 잡을 제출할 수 없습니다. 실행 중인 잡은 그대로 실행됩니다.
종료일의 <!-- BEGIN GENERATED: policy:leave_grace_days -->14<!-- END GENERATED: policy:leave_grace_days -->일 뒤부터는 로그인할 수 없으니, 그 전에 파일을 옮겨 주세요.
<!-- BEGIN GENERATED: bot:leave -->졸업 등으로 계정을 정리할 때는 `/snlp-cluster leave`로 신청하세요.<!-- END GENERATED: bot:leave -->

## 컨테이너

컨테이너 사용법은 [컨테이너 가이드](../guide/containers.md)를 보세요.

### <!-- BEGIN GENERATED: rule:container-cache:title -->컨테이너 이미지 정리<!-- END GENERATED: rule:container-cache:title --> { #container-cache }

자주 쓰는 이미지는 `.sqsh`나 `.sif` 파일로 저장해 두세요.

<!-- BEGIN GENERATED: rule:container-cache -->
각 노드에 받아 둔 컨테이너 이미지(Enroot, Podman)는 **7일** 동안 쓰지 않으면 자동으로 삭제합니다. 디스크 사용률이 **80%**를 넘으면 오래 쓰지 않은 것부터 삭제합니다. 사용 중인 이미지는 삭제하지 않습니다.
<!-- END GENERATED: rule:container-cache -->

삭제된 이미지는 다시 내려받을 수 있습니다. -> [컨테이너 가이드](../guide/containers.md)

## 대시보드

서버와 GPU 상태 확인은 [모니터링 가이드](../guide/monitoring.md)를 보세요.

## AI 사용 규정

AI 코딩 에이전트(Claude Code, Codex CLI 등)는 쓸 수 있습니다. 다만 에이전트는 사람보다 훨씬 빠르게, 지치지 않고 명령을 반복합니다.
실제로 AI 도구가 SSH 접속을 끝없이 재시도하다가 **기관 네트워크에서 서버의 IP가 차단된** 사고가 있었습니다.

그래서 사용하는 모든 에이전트에 **[AI 에이전트 규칙](ai-agents.md)을 반드시 넣어야** 합니다. 넣는 방법은 그 페이지 첫머리에 있습니다.
에이전트가 규칙을 어겨도 **책임은 그 에이전트를 실행한 사용자**에게 있습니다.

## 위반 시 조치

| 행위 | 결과 |
|---|---|
| 시스템 감시 우회, 비정상 자원 점유 | 엄중 조치 |
| 비밀번호 반복 오류 | 접속 IP 차단 |
| AI 에이전트 규칙 위반 (재시도 루프, 무분별한 제출 등) | 그 잡 종료, 서버 이용 제한 가능 |

## 제출 전 체크리스트

- [ ] GPU 타입을 명시했나요? (`--gres=gpu:<GPU 타입>:N`)
- [ ] 긴 잡이라면 선점에 대비해 체크포인트를 남기나요?
- [ ] AI 에이전트가 제출한다면 그 에이전트에 [AI 에이전트 규칙](ai-agents.md)을 넣었나요?

실제 명령 예시는 [잡 레시피](../guide/job-recipes.md)를 보세요.
