# Slurm 레퍼런스

클러스터가 잡을 **배정하고, 줄 세우고, 선점하는 방식**을 [Slurm 기초](../start/slurm-basics.md)보다 자세히 정리한 참고 문서입니다.
구체적인 값(QoS 이름, 한도, 가중치)은 클러스터마다 다르고 바뀔 수 있으니, 아래 명령으로 **직접 확인**하세요.

## 명령어 전체

| 명령 | 용도 |
|---|---|
| `sbatch` | 배치 스크립트 제출 |
| `srun` | 즉시 실행, 잡 스텝 실행, 인터랙티브 |
| `salloc` | 자원만 먼저 할당받기(셸은 접속한 서버에 그대로) |
| `squeue` | 대기, 실행 중인 잡 조회 |
| `scancel` | 잡 취소 |
| `sinfo` | 노드, 파티션 상태 |
| `scontrol` | 잡, 노드, 파티션 상세 조회와 수정(`show job`, `show node`) |
| `sacct` | **끝난 잡을 포함한** 이력 조회 |
| `sstat` | 실행 중인 잡의 실시간 자원 사용량 |
| `sprio` | 대기 중인 잡의 우선순위 구성 |
| `sshare` | Fairshare 점수 조회 |
| `sacctmgr` | 계정, 사용자, QoS, association 조회 |
| `sreport` | 기간별 사용량 리포트(GPU 시간 등) |

클러스터가 따로 제공하는 명령도 있습니다.

<!-- BEGIN GENERATED: commands:table -->
| 명령 | 내용 |
|---|---|
| `qos` | 쓸 수 있는 QoS와 사용자당 한도 |
| `sq` | 큐, 사용자별 사용 자원, 파티션별 남은 자원 |
| `usage` | 모든 규칙과 한도별 내 현황 |
| `usage gpu` | 실행 중이거나 종료된 잡의 GPU 사용률, SM 활동, 메모리, 전력 |
| `usage storage` | 내 사용량과 파일 수, 경고 수준과 한도 |
| `usage io` | 공유 스토리지 I/O 점유율, 내 잡과 로그인 노드 세션의 I/O, 과다 점유 여부 |
| `usage submit` | 실행 자원 한도, 제출 잡 한도, 새 잡 거부 여부와 이유 |
| `usage login-node` | 이 로그인 노드의 내 CPU, 메모리, 프로세스 수, /tmp 사용량과 사용자별 한도 |
| `usage actions` | 최근 규칙이 내게 한 자동 조치 |
<!-- END GENERATED: commands:table -->

`sq`는 접속한 서버를, `sq -a`는 모든 서버를 보여 줍니다. 옵션은 각 명령의 `--help`가 늘 최신입니다.

### 클러스터 명령의 옵션

클러스터 명령별 옵션입니다. 명령의 정의에서 만들어 `--help`와 같습니다.

<!-- BEGIN GENERATED: options:all -->
#### `qos`의 옵션

| 옵션 | 설명 |
|---|---|
| `-m`, `--me` | only the QoS you may submit against |
| `-a`, `--all` | include QoS held by no user |
| `-u`, `--user` `NAME` | answer for someone else instead of you |
| `--usage` | the live usage figures (--no-usage skips the job list) |
| `--json` | the model as JSON, for scripts (ignores $QOS_OPTIONS) |
| `--theme` `FLAVOUR` | catppuccin flavour: mocha (default), macchiato, frappe, latte. $CLUSTER_THEME sets it for every cluster command |
| `--themes` | list the flavours with a swatch |
| `--color` `WHEN`, `--colour` `WHEN` | always, never or auto (default; $NO_COLOR is honoured) |
| `--no-color`, `--no-colour` | the same as --color never |
| `--ascii` | ASCII glyphs for terminals without UTF-8 |
| `--wide` | every column at full width, whatever the terminal fits |

#### `sq`의 옵션

| 옵션 | 설명 |
|---|---|
| `-m`, `--me` | only your jobs |
| `-u`, `--user` `USER` | only these users (comma list; * and ? match) |
| `-p`, `--partition` `PART` | only these partitions |
| `-w`, `--nodelist` `NODES` | only these nodes (a hostlist like gpu[1-3,8], or globs) |
| `-t`, `--states` `STATES`, `--state` `STATES` | only these job states (R,PD or running,pending; all includes finished) |
| `-j`, `--jobs` `IDS` | only these job IDs |
| `-A`, `--account` `ACCOUNTS` | only these accounts |
| `-q`, `--qos` `QOS` | only these QoS |
| `-n`, `--name` `NAMES` | only these job names |
| `--queue` `WHICH` | the job list: mine (a job filter shows what it selects), all, or none (기본: `all`) |
| `-a`, `--all` | everything: everyone's jobs (--queue all), USERS, every pool's nodes, and after this cluster each other one its accounting database serves |
| `--no-queue` | no job list (--queue none) |
| `-U`, `--users` | who holds what (each GPU type under a high QoS and a low one), each user's share of the GPUs (기본: 끔) |
| `--teams` | with USERS, each user's team and each team's high QoS quota in use (기본: 켬) |
| `-W`, `--why` | why jobs wait: reason families, then Slurm's codes and its words for each |
| `--resources` | the CPU / memory / GPU table |
| `-d`, `--detail` | full node states and reasons, and who is behind each pending reason |
| `--group` | pending jobs above running ones, each by pool; then by node and QoS, or the pending by priority (--no-group: job ID order) |
| `--start` | only the pending jobs, with when Slurm expects each to start (empty: not worked out yet), the first to start first |
| `-S`, `--sort` `COLUMNS` | the job list by these columns, a - before one for the largest first, as --sort=-prio (id, name, user, state, partition, qos, nodes, cpu, gres, time, limit, prio, start) |
| `-r`, `--array` | each waiting task of a job array on a line of its own |
| `--split` | break each pool into the partitions it is split across |
| `--cpu-nodes` | the nodes of pools without GPUs, not only their totals (기본: 켬) |
| `--pool-order` `BY` | the pools without GPUs, then the others by their GPUs (gpus: the oldest generation first) or by their nodes' numbers (nodes) (기본: `gpus`) |
| `--view` `WHICH` | the resource table: grouped (pools, their nodes), partitions, nodes or gpus (기본: `gpus`) |
| `-P`, `--partitions` | pool totals only (--view partitions) |
| `-N`, `--nodes`, `--show-nodes` | a flat node list, as in sinfo -N (--view nodes) |
| `-G`, `--gpus` | each GPU of each node: its type, who holds it and for how long, and from the monitoring stack what it does now and who uses it outside Slurm (--view gpus) |
| `--gres` `NAME` | the generic resource to count (default: the one most nodes have) |
| `-i`, `--interval` `SEC`, `--iterate` `SEC` | redraw in place every SEC seconds (at least 2): arrows and PgUp/PgDn move, q stops; while Slurm fails or does not answer, the wait doubles, up to 60s or SEC if longer |
| `--json` | the model as JSON, for scripts (ignores $SQ_OPTIONS) |
| `--theme` `FLAVOUR` | catppuccin flavour: mocha (default), macchiato, frappe, latte. $CLUSTER_THEME sets it for every cluster command |
| `--themes` | list the flavours with a swatch |
| `--color` `WHEN`, `--colour` `WHEN` | always, never or auto (default; $NO_COLOR is honoured) |
| `--no-color`, `--no-colour` | the same as --color never |
| `--ascii` | ASCII glyphs for terminals without UTF-8 |
| `--wide` | every column at full width, whatever the terminal fits |

#### `usage`의 옵션

| 옵션 | 설명 |
|---|---|
| `-u`, `--user` `NAME` | someone else's figures instead of yours |
| `-a`, `--all` | every rule on a line of its own, those with nothing of yours too |
| `--json` | one object, schema 1 (below) |
| `--theme` `FLAVOUR` | catppuccin flavour: mocha (default), macchiato, frappe, latte. $CLUSTER_THEME sets it for every cluster command |
| `--themes` | list the flavours with a swatch |
| `--color` `WHEN`, `--colour` `WHEN` | always, never or auto (default; $NO_COLOR is honoured) |
| `--no-color`, `--no-colour` | the same as --color never |
| `--ascii` | ASCII glyphs for terminals without UTF-8 |
| `--wide` | every column at full width, whatever the terminal fits |

#### `usage gpu`의 옵션

| 옵션 | 설명 |
|---|---|
| `-u`, `--user` `NAME` | someone else's jobs instead of yours |
| `--source` `WHERE` | auto (default: Slurm's figures where the job has them, else Prometheus'), slurm or prometheus |
| `--json` | one object, schema 1 (below): jobs, one report each; skipped, jobs not in the accounting yet |
| `--theme` `FLAVOUR` | catppuccin flavour: mocha (default), macchiato, frappe, latte. $CLUSTER_THEME sets it for every cluster command |
| `--themes` | list the flavours with a swatch |
| `--color` `WHEN`, `--colour` `WHEN` | always, never or auto (default; $NO_COLOR is honoured) |
| `--no-color`, `--no-colour` | the same as --color never |
| `--ascii` | ASCII glyphs for terminals without UTF-8 |
| `--wide` | every column at full width, whatever the terminal fits |

#### `usage storage`의 옵션

| 옵션 | 설명 |
|---|---|
| `-u`, `--user` `NAME` | someone else's figures instead of yours |
| `--top` `N` | rows per table of folders (default 10) |
| `--json` | one object, schema 1 (below): space, folders, sizes, scans |
| `--theme` `FLAVOUR` | catppuccin flavour: mocha (default), macchiato, frappe, latte. $CLUSTER_THEME sets it for every cluster command |
| `--themes` | list the flavours with a swatch |
| `--color` `WHEN`, `--colour` `WHEN` | always, never or auto (default; $NO_COLOR is honoured) |
| `--no-color`, `--no-colour` | the same as --color never |
| `--ascii` | ASCII glyphs for terminals without UTF-8 |
| `--wide` | every column at full width, whatever the terminal fits |

#### `usage io`의 옵션

| 옵션 | 설명 |
|---|---|
| `-u`, `--user` `NAME` | someone else's figures instead of yours |
| `--hours` `N` | the I/O window, in hours (default 24) |
| `--top` `N` | rows per table (default 10) |
| `--json` | one object, schema 1 (below): jobs, logins, nodes, disks |
| `--theme` `FLAVOUR` | catppuccin flavour: mocha (default), macchiato, frappe, latte. $CLUSTER_THEME sets it for every cluster command |
| `--themes` | list the flavours with a swatch |
| `--color` `WHEN`, `--colour` `WHEN` | always, never or auto (default; $NO_COLOR is honoured) |
| `--no-color`, `--no-colour` | the same as --color never |
| `--ascii` | ASCII glyphs for terminals without UTF-8 |
| `--wide` | every column at full width, whatever the terminal fits |

#### `usage submit`의 옵션

| 옵션 | 설명 |
|---|---|
| `-u`, `--user` `NAME` | someone else's figures instead of yours |
| `--json` | one object, schema 1 (below) |
| `--theme` `FLAVOUR` | catppuccin flavour: mocha (default), macchiato, frappe, latte. $CLUSTER_THEME sets it for every cluster command |
| `--themes` | list the flavours with a swatch |
| `--color` `WHEN`, `--colour` `WHEN` | always, never or auto (default; $NO_COLOR is honoured) |
| `--no-color`, `--no-colour` | the same as --color never |
| `--ascii` | ASCII glyphs for terminals without UTF-8 |
| `--wide` | every column at full width, whatever the terminal fits |

#### `usage login-node`의 옵션

| 옵션 | 설명 |
|---|---|
| `-u`, `--user` `NAME` | someone else's figures instead of yours |
| `--json` | one object, schema 1 (below) |
| `--theme` `FLAVOUR` | catppuccin flavour: mocha (default), macchiato, frappe, latte. $CLUSTER_THEME sets it for every cluster command |
| `--themes` | list the flavours with a swatch |
| `--color` `WHEN`, `--colour` `WHEN` | always, never or auto (default; $NO_COLOR is honoured) |
| `--no-color`, `--no-colour` | the same as --color never |
| `--ascii` | ASCII glyphs for terminals without UTF-8 |
| `--wide` | every column at full width, whatever the terminal fits |

#### `usage actions`의 옵션

| 옵션 | 설명 |
|---|---|
| `-u`, `--user` `NAME` | someone else's instead of yours |
| `--brief` | the rules that acted alone, nothing when none did or Prometheus is slow: the lines a login prints |
| `--json` | one object, schema 1 (below), with window_days and actions: rule, title, count, last, check |
| `--theme` `FLAVOUR` | catppuccin flavour: mocha (default), macchiato, frappe, latte. $CLUSTER_THEME sets it for every cluster command |
| `--themes` | list the flavours with a swatch |
| `--color` `WHEN`, `--colour` `WHEN` | always, never or auto (default; $NO_COLOR is honoured) |
| `--no-color`, `--no-colour` | the same as --color never |
| `--ascii` | ASCII glyphs for terminals without UTF-8 |
| `--wide` | every column at full width, whatever the terminal fits |
<!-- END GENERATED: options:all -->

## QoS

QoS(Quality of Service)는 잡의 **우선순위와 선점 관계**를 정하는 등급입니다.

--8<-- "qos-rules.md"

내가 쓸 수 있는 QoS와 선점 관계는 **`qos`로 확인하세요.**

```bash
qos                  # 제출 가능한 QoS 전체. 우선순위와 선점 관계 포함
qos -m               # 내가 쓸 수 있는 QoS만
qos --help           # 전체 옵션 (항상 최신)
```

원본 데이터는 아래 명령으로 봅니다.

```bash
sacctmgr show assoc user=$USER format=Account,User,QOS%50,DefaultQOS
sacctmgr show qos format=Name,Priority,Preempt%40,MaxWall
```

```bash
sbatch --qos=high job.sbatch    # --qos 생략 시 low
```

## 우선순위

대기 중인 잡의 순서는 여러 요소를 합친 **우선순위 점수**(multifactor)로 정해집니다. 주요 요소는 둘입니다.

| 요소 | 의미 |
|---|---|
| **QoS** | `high`, `medium`, `low` 순서로 앞섭니다 |
| **Fairshare** | 같은 QoS 안에서는 최근에 적게 쓴 사람이 앞섭니다. 많이 쓸수록 점수가 내려가고, 시간이 지나면 서서히 회복됩니다 |

요소별 가중치와 회복 속도(반감기)는 클러스터 설정이며, 아래 명령으로 확인합니다.

```bash
scontrol show config | grep -i '^Priority'
```

### Backfill

스케줄러는 **Backfill** 방식입니다. 앞에 선 잡이 자원을 기다리는 동안, 그 잡의 시작을 늦추지 않는 작은 잡이나 짧은 잡을 먼저 실행합니다.
**`--time`을 필요한 만큼만 적으면 backfill로 더 빨리 시작**될 수 있습니다.

### 내 위치 확인

```bash
sprio -j <JOBID> -l      # 대기 중인 잡 하나의 우선순위 구성
sprio -l                 # 대기 중인 잡 전체
```

### Fairshare와 과금

여기서 과금은 돈이 아니라 **Fairshare 계산에 쓰는 사용량 점수**입니다. 자원마다 얼마나 무겁게 셀지는 파티션 설정 `TRESBillingWeights`가 정합니다. GPU만 세고, 타입과 관계없이 한 장을 똑같이 셉니다.

```bash
sshare -U                 # 내 fairshare 점수
sshare -a                 # 전체 계정 트리
scontrol show partition | grep -i billing    # 과금 가중치

# 기간별 GPU 사용 시간 리포트
sreport cluster AccountUtilizationByUser start=<YYYY-MM-DD> -t hours
```

서버마다 Slurm이 따로 있으니, 이 명령들은 접속한 서버의 잡과 사용량을 보여 줍니다.

## 선점

### 선점 관계

- **`high`는 `low`와 `medium`을 선점**합니다.
- `medium`은 다른 잡을 선점하지 않고, `high`에 선점될 수 있습니다.
- 같은 등급끼리는 서로 선점하지 않습니다.

QoS마다 선점하는 QoS(`PREEMPTS`)와 선점당하는 QoS(`PREEMPTED BY`)는 **`qos`로 확인하세요.**

### 선점된 잡의 처리

1. <!-- BEGIN GENERATED: slurm:preempt_signal:now -->잡이 선점되면 Slurm이 `--signal`로 지정한 신호를 즉시 보냅니다. 지정하지 않았다면 모든 프로세스에 **SIGTERM**을 보냅니다.<!-- END GENERATED: slurm:preempt_signal:now --> 막 시작한 잡도 선점될 수 있습니다.
2. 유예 시간(`GraceTime`) 동안 잡은 계속 실행될 수 있습니다. 이 클러스터에서는 <!-- BEGIN GENERATED: slurm:preempt_grace_seconds -->120<!-- END GENERATED: slurm:preempt_grace_seconds -->초입니다.
3. 유예가 끝나면 Slurm이 잡을 끝내고, 그래도 남은 프로세스는 `KillWait` 뒤 **SIGKILL**로 종료됩니다. 선점부터 SIGKILL까지 최대 <!-- BEGIN GENERATED: slurm:sigkill_after_seconds -->240<!-- END GENERATED: slurm:sigkill_after_seconds -->초입니다.
4. 배치 잡은 **requeue**됩니다. 큐로 돌아가 다시 실행되고, 체크포인트가 있으면 거기서 이어 갑니다.

유예 시간 안에 체크포인트를 저장하세요. 다시 시작한 잡은 그 체크포인트에서 이어서 실행하면 됩니다.

### 유예 시간에 신호 처리

```bash
trap 'touch "$CKPT_DIR/ckpt.request"' TERM
```

!!! note "`--signal`을 정한 잡"
    <!-- BEGIN GENERATED: slurm:preempt_signal:signal -->Slurm은 `--signal`로 지정한 신호를 시간이 만료되기 전에도, 잡이 선점될 때도 보냅니다. 선점될 때는 `SIGTERM` 대신 이 신호를 즉시 보냅니다.<!-- END GENERATED: slurm:preempt_signal:signal -->
    둘 다 대비하려면 `trap <명령> USR1 TERM`처럼 두 신호를 모두 받으세요.

트랩은 마지막 순간에 쓰는 수단입니다. **체크포인트를 주기적으로 남기고, 다시 시작하면 이어서 실행되게** 짜 두세요. -> [스토리지 가이드](../guide/storage.md), [잡 레시피](../guide/job-recipes.md)

### 인터랙티브 잡: 재시작 없음

`srun --pty`, `salloc`은 requeue할 수 없어 선점되면 **취소**됩니다. 잃으면 곤란한 작업은 배치 잡으로 돌리세요.

!!! tip "갑자기 `PD`로 돌아간 잡"
    실행 중이던 잡이 갑자기 `PD`(pending)로 돌아갔다면 선점됐을 수 있습니다.
    `sacct -D -j <JOBID> --format=JobID,State,Reason,Elapsed`로 확인하면 `PREEMPTED` 뒤에 같은 JobID로 새 시도가 붙어 있습니다.
    `-D`(`--duplicates`)가 없으면 `sacct`는 가장 최근 시도만 보여 줍니다.

## 자원 요청

서버마다 Slurm이 따로 있습니다. 잡은 접속한 서버의 Slurm에 제출되고, **그 서버의 자원**만 받습니다.
다른 서버의 GPU가 필요하면 그 서버에 접속해 제출하세요. 모든 서버의 GPU 현황은 `sq -a`로 봅니다.

| 자원 | 요청 방법 |
|---|---|
| 파티션 | 서버마다 하나이고 자동으로 정해집니다. **적지 않습니다** |
| GPU | `--gres=gpu:<GPU 타입>:N` (또는 `--gpus=<GPU 타입>:N`). 타입을 **항상 적습니다** |
| CPU | GPU 잡은 GPU 수에 비례해 자동 할당(적어도 무시됩니다). CPU 잡은 `--cpus-per-task`(`-c`)로 필요한 만큼, 적지 않으면 1개 |
| 메모리 | GPU 잡은 GPU 수에, CPU 잡은 CPU 수에 비례해 자동 할당. `--mem`, `--mem-per-cpu`, `--mem-per-gpu`를 적으면 제출이 **거부**됩니다 |

- GPU 타입 이름은 `sq`나 `sinfo -o "%G"`로 확인합니다.
- 한 잡이 요청할 수 있는 GPU 수는 그 서버에 달린 GPU 수까지입니다.
- GPU 한 장에 딸린 CPU와 메모리는 서버마다 다릅니다. CPU 잡에서 메모리가 더 필요하면 CPU를 더 요청하세요.
- GPU 잡의 태스크 수(`--ntasks`)는 GPU 수까지입니다(GPU당 태스크 1개).

실제로 받은 양은 아래 명령으로 확인합니다.

```bash
scontrol show job <JOBID> | grep -i tres
```

#### CPU 수와 코어

Slurm이 세는 **CPU 1개는 하드웨어 스레드 1개**입니다. 코어 하나에 스레드가 2개 있으므로(하이퍼스레딩) CPU 2개가 코어 1개입니다. 예를 들어 `-c 16`은 코어 8개입니다.

- 코어는 **통째로** 할당됩니다. 다른 잡과 코어를 나눠 쓰는 일은 없습니다.
- CPU를 홀수로 요청하면 코어 단위에 맞춰 하나 더 할당됩니다.

### 자원 격리

잡마다 CPU, GPU, 메모리가 cgroup으로 격리됩니다.

- 다른 잡의 GPU는 **보이지 않습니다**. 잡 안의 `nvidia-smi`에는 내게 할당된 GPU만 나옵니다.
- 메모리 한도를 넘으면 그 잡만 OOM으로 종료되고, 서버의 다른 잡은 그대로 실행됩니다.
- 한 자원(GPU, 코어)을 두 잡이 공유하지 않습니다.
- 잡마다 `/tmp`가 따로 생기고, 잡이 끝나면 지워집니다.

## 사용량 조회

```bash
# 끝난 잡 상세 (실패 원인 찾기)
sacct -j <JOBID> --format=JobID,JobName,QOS,State,ExitCode,Elapsed,AllocTRES%50,MaxRSS,Reason

# 기간 지정
sacct -S <YYYY-MM-DD> -E now -X --format=JobID,JobName,State,Elapsed,AllocTRES%40

# 실행 중인 잡의 실시간 사용량 (메모리, CPU)
sstat -j <JOBID> --format=JobID,MaxRSS,AveCPU,NTasks

# 내 association과 한도
sacctmgr show assoc user=$USER format=Account,User,QOS%40,GrpTRES,MaxJobs,MaxSubmit

# QoS 목록과 한도
sacctmgr show qos format=Name,Priority,Flags,MaxWall,MaxTRESPU%30,GrpTRES%30
```

## 자주 쓰는 옵션

```text
# 자원
--gres=gpu:<GPU 타입>:N          GPU 타입과 개수 (항상 적기)
--gpus=<GPU 타입>:N              다른 표기
--gpus-per-node=<GPU 타입>:N     다른 표기
--cpus-per-task=N                태스크당 CPU (CPU 잡만. GPU 잡은 무시 -> 자동)
--cpus-per-gpu=N                 GPU당 CPU (무시 -> 자동)
--mem=NG                         메모리 (거부 -> 자동)
--ntasks=N / --ntasks-per-node=N 태스크 분배

# 메타, 스케줄
--job-name=NAME                  잡 이름
--qos=high                       QoS (생략하면 low)
--time=D-HH:MM:SS                최대 실행 시간 (짧게 적을수록 backfill에 유리)
--dependency=afterok:JOBID       선행 잡이 성공한 뒤 시작
--array=A-B%C                    배열 잡 (동시 C개)
--signal=B:USR1@120              시간 제한 전과 선점될 때 신호 받기

# 입출력, 실행
--output=PATTERN --error=PATTERN %x 잡 이름, %j 잡 ID, %N 노드, %a 배열 인덱스
--chdir=DIR                      작업 디렉터리
--export=ALL|NONE|VAR=<값>         환경 변수 전달
--mail-type=END,FAIL             잡 알림 (Slack DM, 아래)

# 컨테이너
--container-image=  --container-mounts=  --container-workdir=
```

잡 알림: <!-- BEGIN GENERATED: service:job_notices -->잡에 `--mail-type=END,FAIL`(또는 `BEGIN`, `ALL` 등)을 지정하면 잡이 그 상태가 될 때 잡의 소유자에게 DM으로 알려 드립니다. `--mail-user`는 지정하지 않아도 됩니다. 짧은 시간에 알림이 여러 번 생기면 한 메시지로 묶어 보냅니다. 알림은 봇의 홈 탭에서 끌 수 있습니다.<!-- END GENERATED: service:job_notices -->

`--time`이 파티션 상한보다 길면 제출이 거부됩니다(`Requested time limit is invalid`). 상한은 <!-- BEGIN GENERATED: slurm:max_time_seconds:span -->7일<!-- END GENERATED: slurm:max_time_seconds:span -->이고, `scontrol show partition`으로도 확인할 수 있습니다.
컨테이너 옵션은 [컨테이너 가이드](../guide/containers.md)에 있습니다.

전체 옵션은 `man sbatch`, `man srun`, [Slurm 공식 문서](https://slurm.schedmd.com/sbatch.html)에 있습니다.

## 환경 변수

잡 안에서 쓸 수 있는 주요 변수입니다.

| 변수 | 의미 |
|---|---|
| `SLURM_JOB_ID` | 잡 ID |
| `SLURM_JOB_NODELIST` | 할당된 노드 목록 |
| `SLURM_JOB_NUM_NODES` | 노드 수 |
| `SLURM_NTASKS` / `SLURM_NPROCS` | 태스크 수 |
| `SLURM_CPUS_PER_TASK` | 태스크당 CPU |
| `SLURM_GPUS` / `SLURM_GPUS_ON_NODE` | 할당된 GPU 수 |
| `CUDA_VISIBLE_DEVICES` | 내게 보이는 GPU 인덱스(cgroup으로 격리됨) |
| `SLURM_ARRAY_TASK_ID` / `SLURM_ARRAY_JOB_ID` | 배열 잡 인덱스, ID |
| `SLURM_PROCID` / `SLURM_LOCALID` | 분산 실행의 전역, 로컬 랭크 |
| `SLURM_SUBMIT_DIR` | 제출한 디렉터리 |

## 더 읽기

- 컨테이너 -> [컨테이너 가이드](../guide/containers.md)
- 모듈, CUDA -> [소프트웨어 모듈](../guide/modules.md)
- 문제 해결 -> [자주 묻는 질문과 문제 해결](../guide/troubleshooting.md)
