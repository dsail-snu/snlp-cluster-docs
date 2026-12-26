# 자주 묻는 질문과 문제 해결

자주 막히는 상황과 해결 방법입니다. 증상으로 찾아보세요.

## 접속과 보안

### 접속이 갑자기 안 되고 비밀번호도 안 통해요

비밀번호를 여러 번 틀리면 접속한 IP가 자동으로 차단됩니다.

- **해결**: <!-- BEGIN GENERATED: bot:unban -->`/snlp-cluster unban`으로 해제를 신청하세요.<!-- END GENERATED: bot:unban --> -> [도움 받기](../help.md)
- **예방**: SSH 키를 등록해 비밀번호 없이 접속하세요. -> [접속하기](../start/connect.md), [접속 보안](../policy/rules.md#접속-보안)

### `Too many authentication failures`

SSH 에이전트에 키가 여러 개 있으면 맞는 키를 보내기 전에 접속이 끊깁니다. 이 접속도 로그인 실패로 세고, 반복되면 IP가 차단됩니다.

- **해결**: 내 PC의 `~/.ssh/config`에서 그 서버의 `Host` 아래에 `IdentityFile`과 `IdentitiesOnly yes`를 넣으세요. -> [접속하기](../start/connect.md)

### 밖에서 접속이 안 돼요

접속에 쓰는 주소와 포트는 서버마다 계정 발급 때 관리자가 알려 줍니다.

```bash
ssh -p <SSH 포트> <아이디>@<로그인 주소>
```

자세한 방법은 [접속하기](../start/connect.md)에 있습니다.

### 서버에 남겨 둔 내 프로세스가 사라졌어요

서버에 남아 있는 프로세스 중 쓰지 않는 것은 자동으로 정리됩니다. 기준은 [규정](../policy/rules.md#login-leftovers)에 있고,
내 프로세스 중 정리 대상이 있는지는 `usage`로 확인합니다. 오래 도는 작업은 Slurm 잡으로 제출하세요. -> [첫 GPU 잡 실행](../start/first-job.md)

## 대기 중인 잡이 시작되지 않을 때 { #pending }

`squeue --me`의 `NODELIST(REASON)` 열이나 `sq`에 대기 사유가 나옵니다.

| 사유 | 뜻 | 대처 |
|------|-----|------|
| `Resources` | 요청한 자원이 아직 비지 않음 | 기다리기. GPU 수나 `--time`을 줄이면 빈틈(backfill)에 먼저 들어갈 수 있음. 다른 서버에 빈 GPU가 있으면 그 서버에 제출 |
| `Priority` | 우선순위가 더 높은 잡이 앞에 있음 | 기다리기. 급하면 `--qos=medium`이나 `--qos=high` 검토 |
| `ReqNodeNotAvail`, `Reserved` | 점검이나 예약으로 노드를 쓸 수 없음 | 점검이 끝날 때까지 기다리기. 점검의 시작과 종료는 Slack 상태 채널에서 알려 드림 |
| `Dependency` | 선행 잡(`--dependency`)을 기다리는 중 | 선행 잡 상태 확인 |
| `DependencyNeverSatisfied` | 선행 잡이 조건을 만족하지 못하고 끝남 | 잡은 자동으로 취소됨. 원인을 고친 뒤 다시 제출 |
| `BeginTime` | `--begin`으로 정한 시각을 기다리는 중 | 정상. 그 시각에 시작됨 |
| `JobHeldUser` | 내가 잡을 보류함(`scontrol hold`) | `scontrol release <JOBID>` |
| `JobHeldAdmin` | 관리자가 잡을 보류함 | 관리자에게 문의 |
| `PartitionTimeLimit`, `BadConstraints` | 요청이 노드나 시간 조건에 맞지 않음 | `--time`, GPU 타입, 개수 점검. `BadConstraints` 잡은 [자동으로 취소](../policy/rules.md#unrunnable-job)됨 |

잡은 제출한 서버의 GPU에서만 실행됩니다. 다른 서버에 빈 GPU가 있으면 `sq -a`로 찾아 그 서버에 접속해 제출하세요.

진단 명령입니다.

```bash
squeue --me --start                                      # 예상 시작 시각 (추정)
scontrol show job <JOBID> | grep -iE 'Reason|JobState|TRES'
sprio -j <JOBID> -l                                      # 우선순위 구성
sq -a                                                    # 모든 서버의 GPU
```

QoS와 우선순위는 [Slurm 레퍼런스](../reference/slurm.md#qos)에 설명이 있습니다.

## 제출이 거부될 때

<!-- BEGIN GENERATED: submit:refusals -->

<!-- END GENERATED: submit:refusals -->

### `Requested node configuration is not available`

서버 한 대가 가진 것보다 많은 자원을 요청했습니다. 예를 들어 그 서버에 달린 GPU보다 많은 GPU를 요청한 경우입니다.
서버의 GPU 수는 `sq` 또는 `sinfo -N -o "%N %G"`로 확인하세요.

### `Invalid qos specification`, `Invalid account`

쓸 수 없는 QoS나 계정을 지정했습니다. QoS는 `low`, `medium`, `high` 중에서 고르세요. 내가 쓸 수 있는 QoS는 `qos -m`으로 확인합니다.

### `Invalid generic resource (gres) specification`

GPU 타입 이름을 확인하세요. 쓸 수 있는 이름은 `sinfo -o "%G"`나 `sq`로 봅니다.

```bash
--gres=gpu:<GPU 타입>:<개수>
```

## 실행 중 문제

### 코드나 컨테이너에서 GPU가 안 보여요

`torch.cuda.is_available()`이 `False`일 때 확인할 것입니다.

- 잡에 `--gres=gpu:<GPU 타입>:<개수>`를 적었는지 확인하세요. 적지 않으면 GPU가 0개입니다.
- 잡 안에서 `echo $CUDA_VISIBLE_DEVICES`, `nvidia-smi`로 할당된 GPU를 확인하세요.
- pip 휠의 CUDA 버전과 드라이버가 맞는지 확인하세요. 잘 모르겠다면 CUDA가 들어 있는 컨테이너를 쓰세요. -> [컨테이너](containers.md)

### 잡이 메모리 부족으로 죽어요 { #oom }

잡이 OOM(`oom-kill`)으로 끝났을 때입니다. 잡은 할당받은 메모리까지만 쓸 수 있습니다.

- 배치 크기나 데이터로더 워커 수를 줄이세요.
- 실제 사용량은 끝난 잡이면 `sacct -j <JOBID> --format=JobID,MaxRSS,ReqMem,State`,
  실행 중인 잡이면 `sstat -j <JOBID> --format=MaxRSS`로 봅니다.
- GPU 잡의 메모리는 GPU 수에, CPU 잡의 메모리는 CPU 수에 비례해 정해집니다. CPU 잡이라면 `--cpus-per-task`를 늘리세요. GPU 잡에서 그래도 모자라면 관리자에게 문의하세요. -> [자원 요청](../reference/slurm.md#자원-요청)

### 잡이 갑자기 다시 큐로 돌아갔어요

잡 기록에 REQUEUE가 남았다면 우선순위가 더 높은 잡에 **선점**됐습니다. `low`와 `medium` 잡은 `high` 잡에 밀릴 수 있습니다.

```bash
sacct -D -j <JOBID> --format=JobID,State,Reason,Elapsed   # PREEMPTED면 선점 (-D: 다시 큐에 들어가기 전 기록까지)
qos                                                     # 내 QoS를 선점하는 QoS
```

- 선점되면 짧은 유예 시간 뒤 종료됩니다. <!-- BEGIN GENERATED: slurm:preempt_signal:now -->잡이 선점되면 Slurm이 `--signal`로 지정한 신호를 즉시 보냅니다. 지정하지 않았다면 모든 프로세스에 **SIGTERM**을 보냅니다.<!-- END GENERATED: slurm:preempt_signal:now --> `trap`으로 그 신호를 받아 그사이에 체크포인트를 남기세요.
  -> [선점](../reference/slurm.md#선점), [체크포인트](storage.md#체크포인트-선점-대비)
- 인터랙티브 잡(`srun --pty`)은 큐로 돌아가지 않고 **취소**됩니다.

### 잡이 갑자기 취소됐어요 { #cancelled }

```bash
sacct -j <JOBID> -X --format=JobID,State%30,ExitCode,Reason%30
```

`State` 열에서 이유를 확인하세요.

- **`TIMEOUT`**: `--time`으로 정한 실행 시간을 초과했습니다.
- **`OUT_OF_MEMORY`**: 할당받은 메모리를 초과했습니다. -> [메모리 부족](#oom)
- **`NODE_FAIL`**: 서버에 문제가 생겼습니다. 잡이 큐로 돌아가지 않았다면 다시 제출하세요.
- **`CANCELLED by 1234`**: 숫자는 잡을 취소한 계정의 번호입니다. `id -u`의 값과 같으면 내 계정에서 취소한 잡입니다.
- 대기 사유가 `BadConstraints`였던 잡은 [실행 불가 잡](../policy/rules.md#unrunnable-job) 규칙에 따라 취소됩니다.
- 인터랙티브 잡(`srun --pty`, `salloc`)은 선점되면 취소됩니다.

### 디스크가 가득 찼다고 나와요

파일을 쓰려던 디스크가 가득 찼습니다(`No space left on device`). 그 서버의 디스크에 남은 공간은 `df -h /media/*`로,
내 사용량은 `usage storage`로 봅니다. 다 쓴 중간 산출물과 오래된 체크포인트를 정리해 주세요. -> [스토리지](storage.md#용량과-정리)

### `module: command not found`, 또는 원하는 CUDA 버전이 없어요

`module avail cuda`로 설치된 버전을 확인하세요. 원하는 버전이 없으면 CUDA가 들어 있는 컨테이너를 쓰거나
관리자에게 요청하세요. -> [모듈](modules.md)

### Ray가 `/tmp/ray` 권한 오류로 시작하지 않아요

Ray는 기본으로 서버의 `/tmp/ray`에 소켓과 로그를 둡니다. 같은 서버에서 다른 사람의 Ray가 이 디렉터리를 먼저
만들었다면 내 Ray는 `Permission denied`로 시작하지 못합니다. 내 Ray 둘이 한 서버에서 돌면 서로의 세션이 섞입니다.
잡마다 따로 쓰도록 스크립트 안에서 경로를 지정하세요.

```bash
export RAY_TMPDIR=/tmp/ray-$SLURM_JOB_ID      # ray.init(), ray start가 이 아래(<경로>/ray)를 씁니다
# 또는: ray start --head --temp-dir=/tmp/ray-$SLURM_JOB_ID
```

- `/tmp` 아래의 짧은 경로를 쓰세요. Ray의 소켓 경로에는 길이 제한(107바이트)이 있어 `/home` 아래의 긴 경로는 실패할 수 있습니다.
- 잡이 끝나면 잡의 `/tmp`는 지워집니다. 로그를 남기려면 잡 안에서 필요한 것만 홈으로 복사하세요.
  -> [자원 격리](../reference/slurm.md#자원-격리)

### 디스크 접근이 느려요

같은 서버를 쓰는 누군가 그 디스크에 큰 부하를 주고 있을 수 있습니다. 내 작업도 데이터가 크거나 작은 파일이 많은 I/O(읽기와 쓰기)라면
SSD의 본인 폴더나 잡의 `/tmp`에서 하세요. -> [스토리지](storage.md#공유-스토리지를-느리게-만들지-않는-법)

## 자원

### 파티션, CPU, 메모리를 꼭 지정해야 하나요?

파티션은 적지 않습니다. 서버마다 하나이고 자동으로 정해집니다. GPU 잡은 GPU 타입과 개수만 적으면 CPU와 메모리가 GPU 수에 맞춰 할당됩니다.
CPU 잡은 CPU 수(`--cpus-per-task`)만 필요한 만큼 적으세요. 어느 잡이든 메모리를 적으면 제출이 거부됩니다. -> [자원 요청](../reference/slurm.md#자원-요청)

### 어떤 GPU 타입을 써야 하나요?

`sq -a`로 모든 서버의 GPU 타입과 남은 양을 보고 고른 뒤, 그 GPU가 있는 서버에 접속해 제출하세요. 큰 모델처럼 GPU 메모리가 많이 필요하면
메모리가 큰 타입을, 그렇지 않으면 여유 있는 타입을 쓰세요. 공정 분배(fairshare) 점수에
세는 가중치는 GPU 타입마다 다를 수 있습니다. -> [Fairshare와 과금](../reference/slurm.md#fairshare와-과금)

### 내가 쓴 자원을 보고 싶어요

```bash
sshare -U                                                            # 내 fairshare
sreport cluster AccountUtilizationByUser start=<시작 날짜> -t hours   # 기간별 사용량
```

서버마다 Slurm이 따로 있으니, 이 명령은 접속한 서버의 사용량을 보여 줍니다.

## 규정에서 자주 헷갈리는 것

### Jupyter, 인터랙티브 셸, 띄워 둔 추론 서버도 규정을 따르나요?

네. 셸, 노트북, 요청을 기다리는 추론 서버도 받은 GPU를 점유합니다. 다 쓰면 바로 종료하세요.
사용률이 0%인 채로 오래 두면 [<!-- BEGIN GENERATED: term:idle_job -->GPU 유휴 잡<!-- END GENERATED: term:idle_job -->](../policy/rules.md#gpu-idle)으로 판정해 자동으로 취소합니다.

### Slurm 잡 밖에서 GPU를 써도 되나요?

아니요. 잡 밖에서 GPU를 쓰는 프로세스는 자동으로 종료됩니다. 짧은 테스트도 `srun`으로 GPU를 받아 실행하세요. -> [Slurm 잡 밖 GPU 프로세스](../policy/rules.md#gpu-outside-job)

### AI 에이전트로 잡 제출이나 SSH를 해도 되나요?

네. 다만 그 에이전트에 [AI 에이전트 규칙](../policy/ai-agents.md)(접속 재시도 제한, 제출 전 현황 확인,
잡 제출 규칙 등)을 반드시 넣어야 합니다.
에이전트가 한 일의 책임은 그 에이전트를 실행한 사용자에게 있습니다.

## 그래도 안 되면

1. `scontrol show job <JOBID>`, `sacct -j <JOBID>` 출력을 확인합니다.
2. 시도한 것과 함께 문의해 주세요. -> [도움 받기](../help.md)

**서버 이름, 잡 ID, 오류 메시지, 실행한 명령**을 함께 알려 주시면 훨씬 빨리 해결됩니다.
