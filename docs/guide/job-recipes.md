# 잡 레시피

복사해서 바로 쓰는 `sbatch`/`srun` 스크립트 모음입니다. `<GPU 타입>` 같은
자리표시자만 내 값으로 바꾸세요.

!!! warning "모든 잡에 공통"
    - 모든 잡은 [잡 제출 규칙](../policy/rules.md#잡-제출-규칙)을 따릅니다.
    - 잡은 접속한 서버의 Slurm에 제출되고, **그 서버의 GPU**에서 실행됩니다.
    - GPU 잡은 **GPU 타입과 개수만** 적습니다. 파티션, CPU, 메모리는 적지 않습니다.
    - CPU 잡은 CPU 수(`--cpus-per-task`)만 필요한 만큼 적습니다. 메모리는 CPU 수에 비례해 자동으로 할당됩니다. ([자원 요청](../reference/slurm.md#자원-요청))

| 확인할 값 | 명령 |
|---|---|
| 쓸 수 있는 `<GPU 타입>` | `sq` 또는 `sinfo -o "%G"` |
| 모든 서버의 빈 GPU | `sq -a` |
| 내가 쓸 수 있는 QoS | `qos -m` |

목차는 [단일 GPU](#단일-gpu-배치), [멀티 GPU](#단일-노드-멀티-gpu-ddp),
[CPU 전용](#cpu-전용-잡), [디버그 인터랙티브](#디버그-인터랙티브), [Jupyter](#원격-jupyter-노트북),
[배열 잡](#배열-잡), [의존성](#잡-의존성), [체크포인트와 재시작](#체크포인트와-재시작),
[컨테이너](#컨테이너-잡), [서버형 잡](#서버형-잡-vllm-등), [환경 준비](#실행-환경-준비)입니다.

## 단일 GPU 배치

가장 흔한 형태입니다.

```bash
#!/bin/bash
#SBATCH --job-name=train
#SBATCH --gres=gpu:<GPU 타입>:1     # CPU와 메모리는 GPU 수에 맞춰 자동 할당
#SBATCH --time=04:00:00             # 필요한 만큼만. 짧을수록 backfill로 빨리 시작됩니다
#SBATCH --output=logs/%x-%j.out
#SBATCH --error=logs/%x-%j.err

set -euo pipefail
echo "Node: $(hostname) | Job: $SLURM_JOB_ID | GPUs: $CUDA_VISIBLE_DEVICES"
nvidia-smi

python train.py --epochs 50
```

```bash
mkdir -p logs && sbatch train.sbatch
```

!!! tip "`--time`은 적는 것이 좋습니다"
    생략하면 실행 시간이 <!-- BEGIN GENERATED: slurm:default_time_seconds:span -->12시간<!-- END GENERATED: slurm:default_time_seconds:span -->으로 정해지고, 적으면 최대
    <!-- BEGIN GENERATED: slurm:max_time_seconds:span -->7일<!-- END GENERATED: slurm:max_time_seconds:span -->까지 됩니다. 필요한 만큼 적으면 backfill로 더 빨리 시작될 수 있습니다.

## 멀티 GPU { #단일-노드-멀티-gpu-ddp }

같은 서버의 GPU 여러 장을 `torchrun`으로 씁니다.

```bash
#!/bin/bash
#SBATCH --job-name=ddp
#SBATCH --gres=gpu:<GPU 타입>:4     # GPU 4장. CPU와 메모리는 자동 할당
#SBATCH --time=08:00:00
#SBATCH --output=logs/%x-%j.out

set -euo pipefail
export PYTHONUNBUFFERED=1           # print 출력이 로그에 바로 찍히게
# OMP_NUM_THREADS 같은 스레드 수는 클러스터가 받은 CPU 수에 맞춰 정해 둡니다 (아래 "CPU 스레드 수와 빌드 병렬 수")
nvidia-smi

torchrun --standalone --nproc_per_node="$SLURM_GPUS_ON_NODE" train_ddp.py
# 또는: python -m torch.distributed.run --standalone --nproc_per_node="$SLURM_GPUS_ON_NODE" train_ddp.py
```

- 한 잡에 요청할 수 있는 GPU 수는 그 서버에 달린 GPU 수까지입니다. `sq`나 `sinfo -o "%N %G"`로 확인하세요.
- 서버마다 Slurm이 따로 있어서, 한 잡은 서버 한 대의 GPU만 씁니다.

## CPU 전용 잡

GPU가 필요 없는 전처리, 분석 등에 씁니다. **GPU 옵션을 빼면** CPU 잡이 됩니다.

<!-- BEGIN GENERATED: policy:cpu_jobs_on_gpu_nodes -->
GPU를 요청하지 않은 잡(CPU 잡)은 GPU 노드에서 GPU 잡의 몫을 뺀 나머지 CPU를 함께 씁니다. 지금 비어 있는 수는 `sq` 자원 표의 맨 오른쪽 `CPU` 열에 나옵니다. 쓸 수 있는 수보다 많이 요청하면 제출이 거부되고, 그 노드에서 요청할 수 있는 수가 화면에 표시됩니다.
<!-- END GENERATED: policy:cpu_jobs_on_gpu_nodes -->

```bash
#!/bin/bash
#SBATCH --job-name=preprocess
#SBATCH --cpus-per-task=4           # 필요한 만큼. 메모리는 CPU 수에 비례해 자동 할당
#SBATCH --time=02:00:00
#SBATCH --output=logs/%x-%j.out

set -euo pipefail
echo "Allocated CPUs: $SLURM_CPUS_PER_TASK on $(hostname)"
python preprocess.py --workers "$SLURM_CPUS_PER_TASK"
```

## 디버그 인터랙티브

GPU를 점유하는 인터랙티브 셸은 다 쓰면 즉시 빠져나오세요.
인터랙티브 셸은 선점되면 다시 실행되지 않고 취소됩니다. ([GPU 사용](../policy/rules.md#gpu-사용))

```bash
srun --time=04:00:00 \
     --gres=gpu:<GPU 타입>:1 --pty bash -i
```

셸 안에서 확인합니다.

```bash
nvidia-smi
python -c "import torch; print(torch.cuda.is_available(), torch.cuda.get_device_name(0))"
exit          # 끝나면 반드시 빠져나와 GPU를 반납합니다
```

### 짧은 실행 반복

짧게 여러 번 실행하려면 GPU를 **한 번만** 할당받고 그 안에서 반복하세요. 디버깅하며 짧은 잡을 `--qos=high`로 계속 새로 내면
낼 때마다 다른 사람의 `low`, `medium` 잡을 선점할 수 있습니다. 선점된 잡은 처음부터 다시 실행됩니다.

```bash
salloc --gres=gpu:<GPU 타입>:1 --time=02:00:00   # 이 터미널은 닫지 않음
# 같은 서버의 다른 터미널에서 할당 안의 명령을 반복 실행
srun --jobid=<JOBID> --overlap python train.py --epochs 1
```

잡은 접속한 서버에서 실행되니, 셸에서 고친 코드가 잡에서도 바로 보입니다.
할당은 아무것도 실행하지 않을 때도 GPU를 점유합니다. **끝나면 바로** `exit`(salloc 터미널) 또는
`scancel <JOBID>`로 반납하세요.

### 실행 중인 내 잡 안으로 들어가기 { #이미-돌고-있는-내-잡의-노드에-들어가기 }

```bash
squeue --me
srun --jobid=<JOBID> --overlap --pty bash -i   # 그 잡 안에서 셸
htop; nvidia-smi; nvtop                         # 상태 확인
```

자원을 새로 할당받지 않고 실행 중인 잡 안으로 들어갑니다.
자세한 모니터링 방법은 [모니터링](monitoring.md)에 있습니다.

## 원격 Jupyter 노트북

Jupyter도 **GPU를 점유하는 세션**입니다. 다 쓰면 바로 종료하세요.
서버에서 노트북을 잡으로 띄우고 SSH 포트 포워딩으로 접속합니다.

```bash
#!/bin/bash
#SBATCH --job-name=jupyter
#SBATCH --time=04:00:00             # 필요한 만큼만
#SBATCH --gres=gpu:<GPU 타입>:1
#SBATCH --output=logs/jupyter-%j.out

set -euo pipefail
umask 077                           # 토큰이 기록되는 로그를 나만 읽도록
PORT=8888
echo "==> 내 PC에서 아래 터널을 직접 여세요:"
echo "    ssh -N -L ${PORT}:127.0.0.1:${PORT} -p <SSH 포트> <아이디>@<로그인 주소>"
jupyter lab --no-browser --ip=127.0.0.1 --port=${PORT}
```

제출한 뒤 로그(`logs/jupyter-<JOBID>.out`)에 찍힌 토큰 URL과 터널 명령을 확인하고,
**내 PC에서** 터널을 연 뒤 브라우저로 `http://localhost:8888`에 접속하세요.
`<로그인 주소>`는 잡을 제출한 서버의 주소입니다. 주소와 `<SSH 포트>`는 [접속하기](../start/connect.md)에 있습니다.

- **`--ip=127.0.0.1`을 바꾸지 마세요.** 다른 주소로 열면 클러스터의 다른 사용자도 접속할 수 있습니다. -> [외부 접속](../policy/rules.md#exposed-port)
- **토큰이나 비밀번호 인증을 끄지 마세요.** `127.0.0.1` 포트에는 같은 서버의 다른 사용자도 접속할 수 있어서,
  인증이 없으면 노트북이 그대로 노출됩니다. 토큰이 포함된 주소도 다른 사람에게 보내지 마세요.

!!! note
    같은 서버에서 다른 사람이 같은 포트를 쓰면 Jupyter가 다른 포트로 뜹니다.
    로그에 찍힌 실제 포트로 터널을 여세요.

## 배열 잡

같은 스크립트를 인자만 바꿔 여러 번 돌릴 때(하이퍼파라미터 스윕 등) 씁니다.
태스크마다 따로 자원을 할당받아 실행됩니다.

```bash
#!/bin/bash
#SBATCH --job-name=sweep
#SBATCH --gres=gpu:<GPU 타입>:1
#SBATCH --array=0-7%4               # 0~7번 태스크, 동시에 최대 4개만
#SBATCH --time=02:00:00             # 태스크 하나당 상한
#SBATCH --output=logs/%x-%A_%a.out  # %A=배열 잡 ID, %a=태스크 인덱스

set -euo pipefail
LRS=(0.001 0.003 0.01 0.03 0.1 0.3 1.0 3.0)
LR=${LRS[$SLURM_ARRAY_TASK_ID]}
echo "Task $SLURM_ARRAY_TASK_ID -> lr=$LR"
python train.py --lr "$LR"
```

!!! tip
    `%4`처럼 **동시 실행 수를 제한**해 주세요. 그래야 다른 사람이 쓸 GPU가 남습니다.

## 잡 의존성

앞 잡이 끝난 뒤 다음 잡이 시작되게 묶습니다. 전처리 -> 학습 -> 평가 같은 파이프라인에 씁니다.

```bash
PRE=$(sbatch --parsable preprocess.sbatch)
TRAIN=$(sbatch --parsable --dependency=afterok:$PRE train.sbatch)
sbatch --dependency=afterok:$TRAIN eval.sbatch
```

| 조건 | 의미 |
|---|---|
| `afterok:<JOBID>` | 앞 잡이 성공(종료 코드 0)하면 시작 |
| `afternotok:<JOBID>` | 앞 잡이 실패하면 시작 |
| `afterany:<JOBID>` | 성공, 실패와 상관없이 끝나면 시작 |
| `after:<JOBID>` | 앞 잡이 시작되면 시작 |
| `singleton` | 같은 이름의 내 잡이 한 번에 하나씩만 실행 |

- 여러 잡을 기다리려면 `afterok:<JOBID1>:<JOBID2>`처럼 콜론으로 잇습니다.
- 의존성은 같은 서버에 제출한 잡끼리만 걸 수 있습니다.
- 앞 잡이 실패해 조건을 만족할 수 없게 되면 뒤 잡은 자동으로 취소됩니다. 원인을 고친 뒤 두 잡을
  다시 제출하세요.

## 체크포인트와 재시작

`low`와 `medium` 잡은 `high` 잡에 [선점](../reference/slurm.md#선점)될 수 있고, 긴 학습은 실행 시간 한도에
걸릴 수 있습니다. 두 경우에 잡이 받는 신호가 다릅니다.

| 상황 | 받는 신호 | 다시 큐로 |
|---|---|---|
| 선점 | <!-- BEGIN GENERATED: slurm:preempt_signal:cell -->`--signal`로 지정한 신호(없으면 `SIGTERM`) 즉시 전달, 유예 시간 뒤 종료<!-- END GENERATED: slurm:preempt_signal:cell --> (아래 값) | `--requeue`면 Slurm이 자동으로 |
| 시간 만료 직전 | `--signal`로 지정한 신호 (아래는 `USR1`) | 스크립트가 직접 `scontrol requeue` |

주기적으로 체크포인트를 저장하고 시작할 때 마지막 체크포인트에서
이어 가게 해 두면, 다시 큐에 들어가도 잃는 것이 적습니다.

```bash
#!/bin/bash
#SBATCH --job-name=long-train
#SBATCH --gres=gpu:<GPU 타입>:1
#SBATCH --time=12:00:00
#SBATCH --requeue                   # 선점되거나 노드 장애 시 다시 큐로
#SBATCH --open-mode=append          # 재시작해도 로그를 이어 씀
#SBATCH --signal=B:USR1@300         # 종료 300초 전에 배치 셸로 USR1 전송
#SBATCH --output=logs/%x-%j.out

set -euo pipefail
CKPT_DIR=/media/<폴더>/$USER/checkpoints/$SLURM_JOB_NAME   # SSD의 본인 폴더
mkdir -p "$CKPT_DIR"

# --signal의 USR1: 학습 프로세스에 저장 신호를 보내고 다시 큐에 넣음
# (선점 중이면 Slurm이 이미 넣고 있으므로 requeue가 실패해도 괜찮음)
on_usr1() {
    echo "USR1 received, saving and requeueing"
    kill -USR1 "$PID" 2>/dev/null || true
    wait "$PID" || true
    scontrol requeue "$SLURM_JOB_ID" || true
}
# SIGTERM: 학습 프로세스도 같이 받으므로 저장이 끝나길 기다림 (재큐는 Slurm이 함)
on_term() {
    echo "TERM received (preempted), waiting for checkpoint"
    wait "$PID" || true
}
trap on_usr1 USR1
trap on_term TERM

echo "Restart count: ${SLURM_RESTART_COUNT:-0}"
python train.py --ckpt-dir "$CKPT_DIR" --resume auto &
PID=$!
wait "$PID"
```

학습 코드에서 할 일입니다.

- 일정 스텝마다 `$CKPT_DIR`에 저장합니다. 임시 파일에 쓴 뒤 이름을 바꾸면 저장 도중
  끊겨도 마지막 체크포인트가 깨지지 않습니다.
- 학습 중의 체크포인트는 SSD의 본인 폴더에 두고, **계속 보관할 체크포인트(최종 모델 등)는 HDD의 본인 폴더로
  옮기세요.** ([스토리지](storage.md#공간별-용도))
- 시작할 때 `$CKPT_DIR`에 체크포인트가 있으면 불러와 이어 갑니다.
- `SIGUSR1`이나 `SIGTERM`을 받으면 바로 체크포인트를 저장하고 종료합니다. 선점 유예 시간
  (<!-- BEGIN GENERATED: slurm:preempt_grace_seconds -->120<!-- END GENERATED: slurm:preempt_grace_seconds -->초) 안에 저장이 끝나야 합니다.
- 막 시작한 잡도 선점될 수 있으니 첫 체크포인트는 일찍 저장하세요.

!!! note
    `trap`이 동작하려면 학습 프로세스를 `&`로 띄우고 `wait`해야 합니다. 그래야 배치 셸이
    신호를 받아 처리할 수 있습니다. <!-- BEGIN GENERATED: slurm:preempt_signal:signal -->Slurm은 `--signal`로 지정한 신호를 시간이 만료되기 전에도, 잡이 선점될 때도 보냅니다. 선점될 때는 `SIGTERM` 대신 이 신호를 즉시 보냅니다.<!-- END GENERATED: slurm:preempt_signal:signal -->
    체크포인트 저장 위치는 [스토리지](storage.md#체크포인트-선점-대비)에 있습니다.

## 컨테이너 잡

Docker/NGC 이미지를 Slurm 잡에서 바로 실행합니다. 자세한 내용은 [컨테이너](containers.md)에 있습니다.

```bash
# 인터랙티브 컨테이너 셸 (GPU를 점유하므로 다 쓰면 바로 exit)
srun --time=04:00:00 \
     --gres=gpu:<GPU 타입>:1 \
     --container-image=nvcr.io#nvidia/pytorch:<태그> \
     --container-mounts=$HOME:$HOME --container-workdir=$HOME \
     --pty bash
```

```bash
#!/bin/bash
#SBATCH --job-name=ctr-train
#SBATCH --gres=gpu:<GPU 타입>:2
#SBATCH --time=08:00:00
#SBATCH --output=logs/%x-%j.out

srun --container-image=nvcr.io#nvidia/pytorch:<태그> \
     --container-mounts=$HOME:$HOME,/media/<폴더>/<아이디>:/media/<폴더>/<아이디> \
     --container-workdir=$PWD \
     python train.py
```

## 서버형 잡 { #서버형-잡-vllm-등 }

vLLM 같은 추론 서버를 잡으로 띄우는 방법입니다.

!!! warning "요청을 기다리는 서버도 GPU를 점유하는 세션"
    대기 중인 vLLM 서버는 요청이 없어도 GPU를 점유합니다. 다 쓰면 바로 종료하세요.

```bash
#!/bin/bash
#SBATCH --job-name=vllm
#SBATCH --time=04:00:00             # 필요한 만큼만
#SBATCH --gres=gpu:<GPU 타입>:1     # 큰 모델이면 VRAM이 큰 GPU 타입으로
#SBATCH --output=logs/vllm-%j.out

set -euo pipefail
PORT=8000
echo "Serving on 127.0.0.1:${PORT}. 내 PC에서 SSH 포트 포워딩으로 접속하세요."
vllm serve <모델> --host 127.0.0.1 --port ${PORT}
```

요청을 처리한 뒤 **스스로 자원을 반납**하는 자동화 파이프라인이라면 일반 잡으로
제출해도 됩니다.

## 실행 환경 준비

배치 스크립트 안에서 환경을 활성화하는 방법입니다. 셸에서 활성화한 환경에 기대지 말고
**항상 스크립트 안에서** 준비하세요.

```bash
# (A) uv 프로젝트 (권장): 활성화 없이 프로젝트 환경으로 실행
cd ~/myproject
uv run python train.py

# (B) CUDA 모듈 (module avail cuda로 설치된 버전 확인)
module load cuda/<버전>
```

- 잡 안에서는 uv와 pip의 패키지 캐시(`UV_CACHE_DIR`, `PIP_CACHE_DIR`)가 잡의 `/tmp`를 가리킵니다.
  -> [환경 변수](storage.md#환경-변수)

자세한 내용은 [소프트웨어 모듈](modules.md)에 있습니다.

<!-- BEGIN GENERATED: threads:section -->
## CPU 스레드 수와 빌드 병렬 수

라이브러리와 빌드 도구는 할당받은 CPU 수와 관계없이 대개 노드 전체의 CPU 수만큼 스레드나 병렬 작업을 실행합니다. 할당받은 CPU 수보다 많이 실행하면 오히려 느려지므로, 클러스터가 아래 변수를 할당받은 CPU 수에 맞춰 설정해 둡니다.

- **계산 스레드**: 로그인 노드에서는 쓸 수 있는 CPU 수, 잡에서는 태스크당 CPU 수(`--cpus-per-task`)에 맞춥니다. `--cpus-per-task`를 지정하지 않은 잡에서는 그 노드에서 할당받은 CPU 수를 태스크 수나 GPU 수로 나눈 값을 씁니다.
- **빌드 병렬 수**: 로그인 노드에서는 쓸 수 있는 CPU 수, 잡에서는 그 노드에서 할당받은 CPU 수에 맞춥니다.

변수를 직접 설정하거나 명령줄에 `make -j`를 쓰면 그 값이 우선합니다. 값은 줄이고 싶을 때만 직접 설정하세요(예: `export OMP_NUM_THREADS=4`). 늘리면 할당받은 CPU 수를 초과해 느려집니다.

| 변수 | 종류 | 값 |
|---|---|---|
| `OMP_NUM_THREADS` | 계산 스레드 | CPU 수 |
| `MKL_NUM_THREADS` | 계산 스레드 | CPU 수 |
| `OPENBLAS_NUM_THREADS` | 계산 스레드 | CPU 수 |
| `BLIS_NUM_THREADS` | 계산 스레드 | CPU 수 |
| `NUMEXPR_NUM_THREADS` | 계산 스레드 | CPU 수 |
| `NUMEXPR_MAX_THREADS` | 계산 스레드 | CPU 수 |
| `NUMBA_NUM_THREADS` | 계산 스레드 | CPU 수 |
| `RAYON_NUM_THREADS` | 계산 스레드 | CPU 수 |
| `POLARS_MAX_THREADS` | 계산 스레드 | CPU 수 |
| `TF_NUM_INTRAOP_THREADS` | 계산 스레드 | CPU 수 |
| `GOMAXPROCS` | 계산 스레드 | CPU 수 |
| `PYTHON_CPU_COUNT` | 계산 스레드 | CPU 수 |
| `MAX_JOBS` | 빌드 병렬 수 | CPU 수 |
| `NVCC_THREADS` | 빌드 병렬 수 | `1` |
| `CMAKE_BUILD_PARALLEL_LEVEL` | 빌드 병렬 수 | CPU 수 |
| `CARGO_BUILD_JOBS` | 빌드 병렬 수 | CPU 수 |
| `UV_CONCURRENT_BUILDS` | 빌드 병렬 수 | CPU 수 |
| `MAKEFLAGS` | 빌드 병렬 수 | `-j` + CPU 수 |
<!-- END GENERATED: threads:section -->

## 자주 쓰는 `#SBATCH` 옵션

| 옵션 | 의미 | 권장 |
|---|---|---|
| `--gres=gpu:<GPU 타입>:N` | GPU 타입, 개수 | GPU 잡은 **항상 명시** |
| `--job-name=` | 잡 이름 | 알아보기 쉬운 이름 |
| `--qos=` | QoS | 생략하면 `low`. 먼저 실행해야 할 때 `medium`이나 `high` |
| `--time=D-HH:MM:SS` | 최대 실행 시간 | 필요한 만큼만. 최대 <!-- BEGIN GENERATED: slurm:max_time_seconds:span -->7일<!-- END GENERATED: slurm:max_time_seconds:span --> |
| `--cpus-per-task=` | 태스크당 CPU | CPU 잡만 필요한 만큼. GPU 잡은 **생략** |
| `--mem=` | 메모리 | **생략**. 적으면 제출이 거부됩니다 |
| `--output=` / `--error=` | 로그 파일 | `logs/%x-%j.out` 패턴 |
| `--array=A-B%C` | 배열 잡(동시 C개) | 스윕 |
| `--dependency=` | 잡 의존성 | 파이프라인 |
| `--requeue`, `--signal=` | 재시작, 종료 전 신호 | 긴 잡, 선점 대비 |
| `--partition=` | 파티션 | **생략**. 자동으로 정해짐 |

전체 옵션과 환경 변수는 [Slurm 레퍼런스](../reference/slurm.md#자주-쓰는-옵션)에 있습니다.
잡이 시작되지 않거나 실패하면 [문제 해결](troubleshooting.md)을 보세요.
