# Slurm 기초

Slurm을 **한 번도 써 보지 않은 사람**을 위한 문서입니다. 개념부터 첫 GPU 잡 실행까지 차근차근 안내합니다.

## Slurm의 역할

여러 사람이 GPU 서버 여러 대를 나눠 씁니다. 각자 서버에서 GPU를 골라 코드를 실행하면 이런 일이 생깁니다.

- 누가 어떤 GPU를 쓰는지 알 수 없습니다.
- 두 사람이 같은 GPU를 동시에 쓰다가 메모리가 부족해(OOM) 둘 다 죽습니다.
- 자원이 비어도 누가 먼저 쓸지 정할 수 없습니다.

**Slurm**은 이 문제를 푸는 **작업 스케줄러**입니다.
"GPU 2장으로 이 명령을 실행해 주세요"라고 **작업을 제출**하면 Slurm이 아래 일을 합니다.

1. 조건에 맞는 빈 GPU를 찾습니다.
2. 그 자원을 나에게만 쓰도록 **할당**합니다.
3. 명령을 실행합니다.
4. 끝나면 자원을 회수합니다.

이 클러스터에서는 **서버마다 Slurm이 따로** 있습니다. 잡은 제출한 서버의 GPU에서만 실행됩니다.

!!! tip "비유"
    Slurm은 **식당의 웨이터**입니다. 빈자리(GPU)를 직접 찾아 앉는 게 아니라, 웨이터에게 "몇 명이요" 하고 줄을 서면 자리가 나는 대로 안내해 줍니다.

## 꼭 알아야 할 용어

| 용어 | 뜻 |
|------|-----|
| **잡** | 내가 제출하는 작업 하나. 잡마다 고유 번호(JOBID)가 붙습니다. |
| **파티션** | 노드의 묶음(큐). 이 클러스터에서는 Slurm이 알아서 고르므로 **사용자가 직접 적지 않습니다.** |
| **GRES** | "Generic RESource". GPU 같은 특수 자원. `--gres=gpu:<GPU 타입>:2` = "그 타입 GPU 2장". |
| **QoS** | "Quality of Service". 잡의 우선순위와 선점 관계를 정하는 등급. `low`(기본), `medium`, `high`가 있습니다. -> [QoS](../reference/slurm.md#qos) |
| **선점** | `high` 잡이 `low`나 `medium` 잡의 자원을 가져가는 것. 선점된 잡은 큐로 돌아가 처음부터 다시 실행됩니다. -> [선점](../reference/slurm.md#선점) |
| **할당** | Slurm이 나에게 할당한 자원 한 묶음. 그 안에서 여러 명령(step)을 실행할 수 있습니다. |

## 가장 많이 쓰는 명령

| 명령 | 한 줄 설명 |
|------|-----------|
| `srun` | **지금 바로 실행** (대화형, 즉시). 자원을 잡고 명령을 바로 돌립니다. |
| `sbatch` | **스크립트를 큐에 제출** (배치). 가장 일반적인 실전 방식. |
| `squeue` | 큐에 있는 잡 보기. |
| `scancel` | 잡 취소. |

여기에 자원 현황을 보는 `sinfo`, 끝난 잡 기록을 보는 `sacct`까지 알면 일상 사용은 충분합니다.

## 실습 1: 자원 현황 보기

`sinfo`와 `squeue`로 접속한 서버의 Slurm을 봅니다.

```bash
sinfo                                    # 파티션별 노드 상태 요약
sinfo -N -l                              # 노드별 상세 (CPU, 메모리, 상태)
sinfo -o "%P %.6D %.10c %.10m %.20G %t"  # 파티션/노드 수/CPU/메모리/GRES/상태
```

`sq`는 노드 상태(STATE)를 다섯 낱말(`idle`, `mix`, `alloc`, `drain`, `down`)로 보여 줍니다. 뜻은
[자원 현황 한눈에 보기](../guide/monitoring.md#자원-현황-한눈에-보기-sq)에 있습니다. 모든 서버의 GPU는 `sq -a`로 봅니다.

```bash
squeue            # 전체 큐
squeue --me       # 내 잡만
```

`squeue`의 ST(state) 열: `R`(Running, 실행 중), `PD`(Pending, 대기 중), `CG`(Completing, 마무리 중).
대기 중이면 NODELIST(REASON) 열에 **대기 이유**가 나옵니다(예: `Resources`, `Priority`). -> [문제 해결](../guide/troubleshooting.md)

!!! tip
    자원 현황을 컬러 표로 보여 주는 `sq` 명령도 있습니다(노드별 CPU, 메모리, GPU 사용량). -> [모니터링](../guide/monitoring.md)

## 실습 2: 인터랙티브 GPU 셸

테스트와 디버깅에 좋은 방식입니다. `srun`으로 GPU를 받아 **바로 셸**로 들어갑니다.

```bash
# GPU 1장으로 대화형 셸. GPU 타입은 반드시 명시합니다.
srun --time=01:00:00 \
     --gres=gpu:<GPU 타입>:1 --pty bash -i
```

`<GPU 타입>`은 `sq` 또는 `sinfo -o "%G"`로 확인합니다.

셸이 뜨면 할당된 GPU가 보입니다.

```bash
nvidia-smi                     # 할당된 GPU 확인
echo $CUDA_VISIBLE_DEVICES     # 나에게 보이는 GPU 인덱스
python -c "import torch; print(torch.cuda.get_device_name(0))"
exit                           # 끝나면 반드시 나가서 자원 반납
```

- `--pty bash -i`: 대화형 셸을 엽니다.
- **파티션은 적지 않습니다.** CPU 수와 메모리는 필요한 만큼 `--cpus-per-task`, `--mem`으로 적습니다. -> [자원 요청](../reference/slurm.md#자원-요청)

!!! warning "인터랙티브 셸은 GPU를 계속 점유합니다"
    빠져나오기 전까지 GPU를 점유합니다. 다 쓰면 즉시 빠져나오세요.
    인터랙티브 셸은 선점되면 다시 실행되지 않고 취소됩니다. -> [GPU 사용](../policy/rules.md#gpu-사용)

## 실습 3: 배치 잡 제출

실제 학습은 보통 `sbatch`로 **배치 스크립트**를 제출해 돌립니다. 제출하면 큐에 들어가고, 차례가 되면 알아서 실행되고, 출력은 파일로 저장됩니다. 셸을 켜 두지 않아도 됩니다.

`train.sbatch` 파일:

```bash
#!/bin/bash
#SBATCH --job-name=resnet            # 잡 이름
#SBATCH --gres=gpu:<GPU 타입>:1       # GPU 타입:개수 (필수 명시)
#SBATCH --time=04:00:00              # 최대 실행 시간 (필요한 만큼만)
#SBATCH --output=logs/%x-%j.out      # 표준 출력 로그 (%x=잡 이름, %j=JOBID)
#SBATCH --error=logs/%x-%j.err       # 표준 오류 로그

echo "Host: $(hostname)  |  Job: $SLURM_JOB_ID"
nvidia-smi

# 필요하면 모듈 준비, uv 프로젝트 환경으로 실행
# module load <모듈 이름>
uv run python train.py --epochs 50
```

제출하고 확인합니다.

```bash
mkdir -p logs
sbatch train.sbatch              # -> Submitted batch job <JOBID>
squeue --me                      # 상태 보기 (PD -> R -> 사라지면 완료)
tail -f logs/resnet-<JOBID>.out  # 로그 실시간 보기
```

**`#SBATCH` 줄이 핵심입니다.** `#`로 시작하지만 주석이 아니라 Slurm 지시문입니다. 스크립트 맨 위, 실제 명령보다 먼저 와야 합니다. 자주 쓰는 지시문입니다.

| 지시문 | 의미 |
|--------|------|
| `--job-name=NAME` | 잡 이름 (`squeue`에 표시) |
| `--gres=gpu:<GPU 타입>:N` | GPU 타입과 개수. **항상 명시** |
| `--output=` / `--error=` | 로그 파일. `%x`=잡 이름, `%j`=JOBID, `%N`=노드 이름 |
| `--time=D-HH:MM:SS` | 최대 실행 시간. 필요한 만큼만 (짧을수록 빨리 시작). 안 적으면 <!-- BEGIN GENERATED: slurm:default_time_seconds:span -->12시간<!-- END GENERATED: slurm:default_time_seconds:span -->, 최대 <!-- BEGIN GENERATED: slurm:max_time_seconds:span -->7일<!-- END GENERATED: slurm:max_time_seconds:span --> |
| `--qos=NAME` | QoS. 생략하면 `low`(선점될 수 있음). 내가 쓸 수 있는 QoS는 `qos -m`으로 확인 |
| `--cpus-per-task=N`, `--mem=` | CPU 수와 메모리. 필요한 만큼 |
| `--array=0-9` | 배열 잡(같은 스크립트를 여러 번). -> [잡 레시피](../guide/job-recipes.md) |

바로 복사해 쓰는 템플릿은 [잡 레시피](../guide/job-recipes.md)에 있습니다.

## 잡 취소, 상태, 기록

```bash
scancel <JOBID>              # 특정 잡 취소
scancel --me                 # 내 모든 잡 취소
scancel --me --state=PD      # 내 대기 중 잡만 취소

scontrol show job <JOBID>    # 잡 상세 (요청 자원, 할당 노드, 상태 이유 등)

# 끝난 잡의 기록(과거 이력) 보기
sacct -j <JOBID> --format=JobID,JobName,State,Elapsed,AllocTRES%40
sacct --starttime=today      # 오늘 내 잡들
```

`sacct`는 **이미 끝난 잡**도 보여 줍니다(`squeue`는 진행 중인 것만). 실패 원인, 사용한 자원, 걸린 시간을 볼 때 씁니다.
서버마다 Slurm이 따로 있으니, 잡은 그 잡을 제출한 서버에서 조회하세요.

## `srun`과 `sbatch`: 언제 무엇을 쓰나

| | `srun` (대화형) | `sbatch` (배치) |
|---|----------------|-----------------|
| 언제 | 빠른 테스트, 디버깅, 셸 작업 | 실제 학습, 오래 걸리는 작업 |
| 동작 | 자원을 잡고 **즉시 실행, 터미널 점유** | 스크립트를 큐에 넣고 **백그라운드 실행** |
| 셸을 꺼도 되나 | 아니오 (끊기면 잡도 끝날 수 있음) | 예 (제출 후 로그아웃해도 계속) |
| 출력 | 화면에 바로 | 파일(`--output`)로 |

!!! tip
    학습은 `sbatch`로 제출하고, 실행 중인 그 잡 안을 보고 싶으면
    `srun --jobid=<JOBID> --overlap --pty bash -i`로 셸을 여세요. -> [실행 중인 내 잡 안으로 들어가기](connect.md#running-job)

## 특히 기억할 점

1. **GPU 타입을 항상 적으세요.** `--gres=gpu:<GPU 타입>:N`처럼 씁니다.
2. **잡은 접속한 서버의 GPU에서 실행됩니다.** 빈 GPU가 있는 서버는 `sq -a`로 찾으세요.
3. **파티션은 적지 마세요.** CPU 수와 메모리는 `--cpus-per-task`, `--mem`으로 필요한 만큼 적습니다. -> [자원 요청](../reference/slurm.md#자원-요청)
4. **GPU를 점유하는 세션**(인터랙티브 셸, 노트북, 대기 중인 추론 서버 등)은 다 쓰면 즉시 반납하세요. -> [GPU 사용](../policy/rules.md#gpu-사용)
5. **GPU를 오래 쓰는 작업은 Slurm 잡으로 제출하세요.** 잡 밖에서 쓰는 GPU는 Slurm이 모르므로 다른 사람의 잡과 겹칠 수 있습니다. -> [Slurm 잡 밖 GPU 프로세스](../policy/rules.md#gpu-outside-job)

## 다음 단계

- 복사해서 쓰는 스크립트 모음 -> [잡 레시피](../guide/job-recipes.md)
- 옵션, QoS, 선점, 우선순위 -> [Slurm 레퍼런스](../reference/slurm.md)
- 소프트웨어 환경 -> [소프트웨어 모듈](../guide/modules.md), [컨테이너](../guide/containers.md)
