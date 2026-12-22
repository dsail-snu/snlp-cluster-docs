# SNLP 클러스터 사용 가이드

<!-- BEGIN GENERATED: name:title_ko -->SNLP 클러스터<!-- END GENERATED: name:title_ko -->를 처음 쓰는 사람도 따라 할 수 있게 만든 안내 문서입니다. GPU 서버 여러 대를 연구실 사람들이 나눠 씁니다.
서버마다 [Slurm](https://slurm.schedmd.com/)이 따로 돌고 있어서, 서버에 SSH로 접속한 뒤 **그 서버의 GPU를 Slurm 잡으로 받아 쓰면** 서로 겹치지 않게 나눠 쓸 수 있습니다.

!!! info "먼저 읽어 주세요"
    클러스터를 쓰기 전에 [사용 규정](policy/rules.md)을 한 번 읽어 주세요.

## 클러스터를 한 문장으로

**쓸 서버에 SSH로 접속 -> 코드와 데이터 준비 -> 그 서버의 Slurm에 작업 제출(또는 직접 실행) -> Slurm이 빈 GPU를 할당해 실행**

```text
  나 --SSH-->  서버 (여러 대, 서버마다 따로 접속)
                 - 코드 편집, 작업 실행, 잡 제출 (sbatch / srun)
                 - 그 서버의 GPU와 디스크
                      |
                      |  sbatch / srun (작업 제출)
                      v
               [ 그 서버의 Slurm ]  --할당-->  그 서버의 빈 GPU

  서버끼리는 디스크를 나눠 쓰지 않습니다. 홈과 데이터는 서버마다 따로입니다.
```

| 구분 | 역할 | 접속 방법 |
|------|---------|-----------|
| **서버** | 접속해서 코드를 짜고, 잡을 제출하고, GPU 연산을 실행하는 곳. 서버마다 로그인 노드이자 컴퓨팅 노드입니다 | SSH로 직접 접속 |
| **Slurm** | 서버마다 하나씩. 그 서버의 GPU를 잡에 나눠 줍니다 | 서버에서 `sbatch`, `srun` |
| **웹 대시보드** | 모든 서버의 GPU, 잡, 디스크 상태를 그래프로 보는 곳 | 브라우저 -> [웹 대시보드](guide/monitoring.md#웹-대시보드) |

모든 서버의 GPU 현황은 어느 서버에서든 `sq -a`로 볼 수 있습니다. 스토리지 구성과 무엇을 어디에 둘지는 [스토리지와 데이터](guide/storage.md)에 있습니다.

## 처음이라면

아래 순서대로 읽어 주세요.

<!-- BEGIN GENERATED: section:start -->
- [접속하기](start/connect.md): 클러스터 계정을 처음 받으면 할 일입니다.
- [첫 GPU 잡 실행](start/first-job.md): 5분 만에 첫 GPU 잡을 실행해 봅니다.
- [Slurm 기초](start/slurm-basics.md): Slurm을 한 번도 써 보지 않은 사람을 위한 문서입니다.
<!-- END GENERATED: section:start -->

그다음은 [잡 레시피](guide/job-recipes.md)와 [Slurm 레퍼런스](reference/slurm.md)를 보세요.

## 꼭 기억할 세 가지

1. **GPU를 오래 쓸 때는 Slurm 잡으로 받으세요.** `--gres=gpu:<GPU 타입>:<개수>`처럼 씁니다. `<GPU 타입>`은 `sq`로 확인합니다. 잡으로 받은 GPU는 다른 사람과 겹치지 않습니다.
2. **잡의 우선순위는 QoS로 정합니다.** `low`, `medium`, `high`가 있고, `high` 잡은 `low`와 `medium` 잡을 선점할 수 있습니다. -> [QoS와 선점](policy/rules.md#qos)
3. **GPU를 다 쓰면 바로 반납하세요.** 셸이나 노트북이 점유한 GPU도 쓰지 않을 때는 `exit` 또는 `scancel <JOBID>`로 돌려주세요.

## 도움이 필요하면

- 규정: [클러스터 사용 규정](policy/rules.md)
- 막혔을 때: [문제 해결](guide/troubleshooting.md)
- 질문과 문의: [도움 받기](help.md)

## 외부 참고 자료

- Slurm 공식 문서: <https://slurm.schedmd.com/documentation.html>
- Slurm 명령어 요약표: <https://slurm.schedmd.com/pdfs/summary.pdf>
