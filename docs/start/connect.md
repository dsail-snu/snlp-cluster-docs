# 접속하기

클러스터 계정을 처음 받으면 할 일입니다. 순서대로 따라 해 주세요.
<!-- BEGIN GENERATED: bot:join -->아직 계정이 없다면 Slack에서 `/snlp-cluster join`으로 신청하세요.<!-- END GENERATED: bot:join -->

!!! warning "AI 에이전트를 쓴다면"
    AI 에이전트로 접속하거나 전송하려면 그 에이전트에 [AI 에이전트 규칙](../policy/ai-agents.md)을 반드시 넣어야 합니다.

## 접속 정보

계정을 발급할 때 관리자가 아래 정보를 알려 줍니다. 이 문서에서는 자리표시자로 씁니다.

| 항목 | 자리표시자 | 설명 |
|------|-----------|------|
| 서버 주소 | `<로그인 주소>` | SSH로 접속할 서버. 서버마다 주소가 다릅니다 |
| SSH 포트 | `<SSH 포트>` | SSH로 접속할 포트 |
| 아이디 | `<아이디>` | 클러스터에서 쓰는 내 아이디 |

클러스터는 GPU 서버 여러 대로 되어 있고, 관리자가 서버마다 주소를 알려 줍니다. 쓸 서버에 SSH로 바로 접속하세요.

- 서버마다 Slurm이 따로 있습니다. 접속한 서버에서 제출한 잡은 **그 서버의 GPU**에서 실행됩니다.
- 모든 서버의 GPU 현황은 어느 서버에서든 `sq -a`로 봅니다. 빈 GPU가 있는 서버에 접속해 잡을 제출하세요.
- 홈(`/home`)과 데이터 디스크는 **서버마다 따로** 있습니다. 한 서버에 둔 파일은 다른 서버에서 보이지 않습니다. -> [스토리지와 데이터](../guide/storage.md)

## SSH 키 등록

가장 먼저 해 주세요.

!!! warning "SSH 키가 꼭 필요한 이유"
    서버는 무차별 대입 공격을 늘 막고 있어, **비밀번호를 여러 번 틀리면 접속한 IP가 차단됩니다.**
    SSH 키로 비밀번호 없이 접속하세요.

### 1. 내 PC에서 SSH 키 만들기

이미 키가 있으면 건너뛰세요.

```bash
# 본인 PC(노트북, 데스크톱)의 터미널에서 실행
ssh-keygen -t rsa -b 4096 -C "you@example.com"
# 엔터를 몇 번 누르면 ~/.ssh/id_rsa(개인키)와 id_rsa.pub(공개키)가 생깁니다
```

### 2. 공개키를 서버에 등록

홈이 서버마다 따로 있으니, 공개키는 **쓸 서버마다** 등록하세요.

처음 받은 비밀번호는 본인만 아는 비밀번호로 바꿔야 쓸 수 있습니다. 먼저 터미널에서 `ssh`로 한 번 접속하세요.

```bash
ssh -p <SSH 포트> <아이디>@<로그인 주소>
```

받은 비밀번호를 한 번 더 묻고, 이어서 새 비밀번호를 두 번 묻습니다. 바꾸고 나면 접속이 끊깁니다. 그 전에는 `ssh-copy-id`, `scp`, VS Code 접속이 모두 거부됩니다.

이제 새 비밀번호로 공개키를 등록하세요.

```bash
ssh-copy-id -p <SSH 포트> <아이디>@<로그인 주소>
```

`ssh-copy-id`가 없거나 안 되면 공개키(`~/.ssh/id_rsa.pub`) 내용을 그 서버의 `~/.ssh/authorized_keys`에 직접 추가하세요.

### 3. 접속

```bash
ssh -p <SSH 포트> <아이디>@<로그인 주소>
```

### 4. `~/.ssh/config` 설정

꼭 해 두시길 권합니다. 내 PC의 `~/.ssh/config`에 서버마다 아래 블록을 하나씩 넣어 두면 `ssh <이름>` 한 줄로 접속됩니다.
`<이름>`은 그 서버를 부를 이름으로, 직접 정합니다.

```sshconfig
Host <이름>
    HostName <로그인 주소>
    User <아이디>
    Port <SSH 포트>
    IdentityFile ~/.ssh/id_rsa
    IdentitiesOnly yes
    ServerAliveInterval 60
    ControlMaster auto
    ControlPath ~/.ssh/cm-%C
    ControlPersist 10m
```

`IdentityFile`에는 등록한 키의 개인키 파일을 적으세요(예: 전에 만든 키가 `id_ed25519`이면 `~/.ssh/id_ed25519`). `IdentitiesOnly yes`는 그 키만 보냅니다.
SSH 에이전트에 키가 많으면 맞는 키를 보내기 전에 접속이 끊기고, 그 접속은 로그인 실패로 셉니다.

`ControlMaster` 세 줄은 한 번 연 접속을 다시 쓰고, 마지막 창을 닫은 뒤에도 10분 동안 열어 둡니다. 창을 여러 개 열거나 `scp`를 할 때 새로 로그인하지 않아
빠르고, 서버와 네트워크의 부담도 줄어듭니다.

```bash
ssh <이름>
```

!!! tip "IP가 차단됐을 때"
    <!-- BEGIN GENERATED: bot:unban -->`/snlp-cluster unban`으로 해제를 신청하세요.<!-- END GENERATED: bot:unban --> 풀린 뒤에는 꼭 SSH 키를 등록해 주세요. -> [도움 받기](../help.md)

## 비밀번호 바꾸기 { #password }

아무 서버에서나 `passwd`를 실행하세요. 비밀번호는 모든 서버와 대시보드가 함께 쓰므로, 한 번 바꾸면 모든 곳에 바로 적용됩니다. 새 비밀번호는 **8자 이상**이어야 합니다.

비밀번호, 개인키, 토큰은 메일이나 공유 문서, 채팅에 붙여 넣지 마세요.

## VS Code로 접속

- **VS Code Remote-SSH**는 위의 `~/.ssh/config`를 그대로 읽습니다. VS Code에서 `Remote-SSH: Connect to Host...` -> `<이름>`을 선택하세요.
- **VS Code Tunnel은 금지이며 차단됩니다.** **Remote-SSH**를 쓰세요. -> [터널 프로그램](../policy/rules.md#tunnel)

## 서버에서 실행하는 작업

서버는 접속해서 코드를 편집하는 곳이면서, 잡이 실행되는 곳입니다. GPU가 필요 없는 프로그램은 셸에서 바로 실행해도 됩니다.

**GPU는 Slurm 잡 안에서만 쓸 수 있습니다.** 짧은 테스트도 `srun`이나 `sbatch`로 GPU를 받아 실행하세요. -> [Slurm 기초](slurm-basics.md), [Slurm 잡 밖 GPU 프로세스](../policy/rules.md#gpu-outside-job)

| 셸에서 바로 | Slurm 잡으로 |
|---------|-----------|
| 코드 편집, git, 가벼운 스크립트 | GPU를 쓰는 모든 작업 |
| `sbatch`, `srun`으로 잡 제출 | CPU나 메모리를 많이 쓰는 작업 |
| 가벼운 빌드, 결과 확인 | 끝날 때까지 두고 가는 작업 |

쓰지 않는 채 남아 있는 프로세스는 자동으로 정리됩니다. 기준은 [규정](../policy/rules.md#login-leftovers)에 있습니다.

## 실행 중인 내 잡 안으로 들어가기 { #running-job }

잡은 제출한 서버에서 실행됩니다. 실행 중인 내 잡의 상태를 보려면 그 잡의 ID로 셸을 여세요.
접속한 셸은 그 잡에 속해 그 잡이 받은 CPU, 메모리, GPU를 씁니다.

```bash
squeue --me                                      # 내 잡의 JOBID 확인
srun --jobid=<JOBID> --overlap --pty bash -i     # 그 잡 안에서 셸 열기
# 여기서 nvidia-smi, htop, py-spy 등으로 디버깅
```

## 첫 접속 후 점검

접속했다면 아래 명령을 한 번 실행해 계정과 서버가 정상인지 확인하세요.

```bash
whoami; hostname              # 서버에 내 계정으로 들어왔는지
sinfo                         # 노드 상태가 보이면 이 서버의 Slurm 정상
sq                            # 이 서버의 큐와 GPU
sq -a                         # 모든 서버의 GPU
qos -m                        # 내가 쓸 수 있는 QoS
module avail 2>&1 | head      # 사용 가능한 소프트웨어 모듈
df -h /media/*                # 이 서버의 데이터 디스크
usage storage                 # 내 스토리지 사용량
```

- `qos -m`에 `low`와 `high`가 보이는지 확인하고, 보이지 않으면 관리자에게 문의해 주세요. -> [QoS 설명](../reference/slurm.md#qos)
- 모듈과 CUDA 환경 설정 -> [소프트웨어 모듈](../guide/modules.md)
- 공간(`/home`, `/media/<폴더>/<아이디>`, `/sw`)과 그 쓰임 -> [스토리지와 데이터](../guide/storage.md)

## 다음 단계

- 바로 GPU 잡 실행 -> [첫 GPU 잡 실행](first-job.md)
- Slurm이 처음이라면 -> [Slurm 기초](slurm-basics.md)
- 규칙 확인 -> [클러스터 사용 규정](../policy/rules.md)
