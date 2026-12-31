QoS는 `low`와 `high` 중에서 고릅니다. `--qos`를 적지 않으면 `low`로 실행됩니다. 대기 줄에서는 `high`가 `low`보다 항상 앞섭니다.

<!-- BEGIN GENERATED: qos:kinds -->
| QoS | 최대 실행 시간 | 이 잡이 선점하는 잡 | 이 잡을 선점하는 잡 |
|---|---|---|---|
| `low` (기본값) | 7일 | 없음 | `high` QoS의 잡 |
| `high` | 7일 | `low` QoS의 잡 | 없음 |
<!-- END GENERATED: qos:kinds -->

같은 QoS 안에서는 최근에 자원을 적게 쓴 사람의 잡이 먼저 시작합니다(fairshare). 선점된 잡은 큐로 돌아가 **처음부터** 다시 실행됩니다. 긴 잡은 반드시 체크포인트를 남기세요. -> [선점](../reference/slurm.md#선점)
