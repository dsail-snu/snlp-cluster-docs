# 스토리지와 데이터

파일을 어디에 둘지와 디스크를 느리게 만들지 않는 법을 정리했습니다.

## 서버마다 따로인 디스크

서버끼리는 디스크를 나눠 쓰지 않습니다. 한 서버에 둔 파일은 다른 서버에서 보이지 않으니, 쓸 서버에 데이터를 두세요.

| 공간 | 용도 | 권장 사용 |
|------|------|-----------|
| `/home` | 개인 홈. 서버의 시스템 디스크에 있습니다 | 코드, 스크립트, 설정, 작은 결과 |
| `/media/<폴더>/<아이디>` | 서버에 달린 데이터 디스크(SSD, HDD)마다 있는 본인 폴더 | 데이터셋, 체크포인트, 큰 결과 |
| `/sw` | 공용 소프트웨어 (모듈, CUDA 등) | 읽기 전용. 필요한 소프트웨어는 [요청](../help.md)해 주세요 |

- 그 서버에 어떤 데이터 디스크가 있는지는 `df -h /media/*`로 봅니다.
- 홈의 `.cache`와 `.local`은 그 서버에서 가장 빠른 데이터 디스크의 본인 폴더로 연결되어 있습니다. pip, uv, Hugging Face 같은 도구의 캐시가 시스템 디스크를 채우지 않게 하기 위해서입니다.

잡마다 `/tmp`도 따로 있습니다. 잡이 끝나면 지워지니, 풀어 놓은 실행 환경이나 압축을 푼 데이터셋처럼
한 잡 동안만 쓰는 파일을 두세요.

<!-- BEGIN GENERATED: login:private_dirs -->
로그인 노드의 `/tmp`, `/var/tmp`는 사용자마다 따로 쓰므로 다른 사용자의 파일이 보이지 않습니다.
<!-- END GENERATED: login:private_dirs -->

## 환경 변수

클러스터는 모든 로그인과 잡에 아래 환경 변수를 정해 둡니다. 직접 설정한 값이 있으면 그 값을 씁니다.
잡 안에서 몇몇 값이 다른 것은 작은 파일이 많은 캐시를 잡의 `/tmp`(잡이 끝나면 지워짐)에 두기 때문입니다.

<!-- BEGIN GENERATED: env:table -->
| 변수 | 로그인 | 잡 안 |
|---|---|---|
| `AIDER_READ` | `/etc/ai-agent-rules/AGENTS.md` | 같음 |
| `APPTAINER_CACHEDIR` | 없음 | `/tmp/apptainer-cache` |
| `COPILOT_CUSTOM_INSTRUCTIONS_DIRS` | `/etc/ai-agent-rules` | 같음 |
| `PIP_CACHE_DIR` | 없음 | `/tmp/pip-cache` |
| `UV_CACHE_DIR` | 없음 | `/tmp/uv-cache` |
<!-- END GENERATED: env:table -->

## 공간별 용도

| 무엇 | 어디에 |
|------|--------|
| 코드, 스크립트, `~/.bashrc` (작은 파일, 자주 편집) | `/home` |
| 진행 중인 실험의 작업본, 학습 중 체크포인트 | SSD의 `/media/<폴더>/<아이디>` |
| 보관하는 데이터셋 (묶음 파일), 남길 결과와 최종 체크포인트 | HDD의 `/media/<폴더>/<아이디>` |
| 풀어 놓은 실행 환경, 압축을 푼 데이터셋, 임시 파일 | 잡의 `/tmp` |
| 공용 라이브러리, CUDA 모듈 | `/sw` (읽기만) |
| 보관할 컨테이너 이미지(`.sqsh`, `.sif`) | `/media/<폴더>/<아이디>` |

## 디스크 I/O 줄이기 { #공유-스토리지를-느리게-만들지-않는-법 }

--8<-- "io-rules.md"

## 체크포인트 { #체크포인트-선점-대비 }

`low`와 `medium` QoS로 제출한 잡은 `high` 잡에 **선점**되어 다시 큐로 돌아갈 수 있습니다.
다시 시작된 잡은 **처음부터** 실행되니, 선점에 대비해 코드를 아래처럼 작성하세요.

- **주기적으로 체크포인트를 저장**합니다(예: epoch마다 SSD의 본인 폴더에).
- 시작할 때 **체크포인트가 있으면 이어서 학습**합니다.

선점이 결정되면 잡에 `SIGTERM`이 가고, 짧은 유예 시간 뒤 종료됩니다. 그 유예 시간에 체크포인트를 남기려면 `trap`으로 `SIGTERM`을 받아 처리하세요.

```bash
trap 'touch "$CKPT_DIR/ckpt.request"' TERM
```

<!-- BEGIN GENERATED: slurm:preempt_signal:signal -->Slurm은 `--signal`로 지정한 신호를 시간이 만료되기 전에도, 잡이 선점될 때도 보냅니다. 선점될 때는 `SIGTERM` 대신 이 신호를 즉시 보냅니다.<!-- END GENERATED: slurm:preempt_signal:signal --> 둘 다 대비하려면
`trap '...' USR1 TERM`처럼 두 신호를 모두 받으세요. 막 시작한 잡도 선점될 수 있으니 첫 체크포인트는
일찍 저장하세요. -> [선점](../reference/slurm.md#선점)

## 데이터 옮기기

!!! warning "AI 에이전트로 전송할 때"
    AI 에이전트로 전송하려면 그 에이전트에 [AI 에이전트 규칙](../policy/ai-agents.md)(접속 재시도 횟수와 간격, 전송을 한꺼번에
    띄우지 않기 등)을 반드시 넣어야 합니다.

내 PC와 서버 사이에서 옮기는 명령입니다. `<로그인 주소>`와 `<SSH 포트>`는 계정 발급 때 관리자가 알려 줍니다.

```bash
# 업로드 (rsync 권장: 끊겨도 이어받고, 바뀐 것만 보냄)
rsync -avP -e "ssh -p <SSH 포트>" ./dataset/ <아이디>@<로그인 주소>:/media/<폴더>/<아이디>/dataset/

# 다운로드
rsync -avP -e "ssh -p <SSH 포트>" <아이디>@<로그인 주소>:/media/<폴더>/<아이디>/results/ ./results/
```

- 대용량은 `rsync -avP`가 안전합니다(이어받기, 검증, 진행률).
- 전송은 한 번에 하나씩 하세요. 여러 전송을 동시에 띄우면 서버의 네트워크와 디스크를 다른 사람과 나눠 쓰기 어렵습니다.

## 용량과 정리

<!-- BEGIN GENERATED: quota:section -->
사용자별 스토리지 한도는 없습니다. 사용량은 Slack의 스토리지 사용 현황(매일 09:00)으로 알려 드립니다.
<!-- END GENERATED: quota:section -->

- 내 사용량은 `du`로 직접 세지 말고 <!-- BEGIN GENERATED: command:usage:storage -->`usage storage`<!-- END GENERATED: command:usage:storage -->로 확인하세요: <!-- BEGIN GENERATED: command:usage:storage:what -->내 사용량과 파일 수, 경고 수준과 한도<!-- END GENERATED: command:usage:storage:what -->.
  전체는 Slack의 스토리지 사용 현황(<!-- BEGIN GENERATED: reports:disk -->매일 09:00<!-- END GENERATED: reports:disk -->)으로 봅니다.
- **다 쓴 중간 산출물과 오래된 체크포인트는 정리**해 주세요. 같은 서버를 쓰는 모든 사람이 함께 쓰는 디스크입니다.

## 더 읽기

- 컨테이너 -> [컨테이너](containers.md)
- 선점과 QoS -> [Slurm 레퍼런스](../reference/slurm.md#qos)
