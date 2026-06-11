# Unreal Engine Low Latency Packet Analysis

> Unreal Engine multiplayer 환경에서 플레이어 행동, 오브젝트 상호작용, 발사체 복제가 네트워크 패킷과 지연율에 어떤 영향을 주는지 분석한 프로젝트입니다.

🎥 **Demo Video**
https://youtu.be/Jcogrbha-co?si=fni4qyeMhVFrMowC

---

## 1. Overview

이 프로젝트는 Unreal Engine 멀티플레이 환경에서 **Low Latency**를 유지하기 위해 어떤 요소가 네트워크 부하를 증가시키는지 분석하는 것을 목표로 한다.

처음에는 단순히 `Get Ping in Milliseconds`를 이용해 실시간 Ping 값을 HUD에 표시하는 기능에서 출발했다. 이후 Wireshark의 CLI 도구인 **TShark**를 사용하여 실제 UDP 패킷을 캡처하고, 행동별 패킷 수, 전체 전송량, 패킷 크기 변화를 비교하였다.

최종적으로 다음 흐름으로 실험을 진행했다.

```text
Ping HUD 구현
→ TShark UDP 패킷 캡처
→ 박스 상호작용 실험
→ 박스 개수만으로는 뚜렷한 패킷 증가가 발생하지 않음을 확인
→ Shooting 기능 구현
→ Idle / Movement / Shooting 비교
→ Projectile Movement Replication 최적화
→ Before / After 최적화 검증
```

---

## 2. Problem

멀티플레이 게임에서 Low Latency는 사용자 입력이 빠르게 반영되고, 다른 플레이어와의 상태 동기화가 자연스럽게 이루어지는 데 중요한 요소이다.

처음 가정은 단순했다.

> 상호작용 가능한 오브젝트 수가 많아지면 네트워크 패킷 수와 지연율도 크게 증가할 것이다.

하지만 실제 실험 결과, 단순히 오브젝트 수가 많아지는 것만으로는 패킷량이 항상 뚜렷하게 증가하지 않았다.

이 결과를 바탕으로 문제를 다시 정의했다.

> 네트워크 부하는 단순히 오브젝트의 개수보다, 실제로 상태 변화가 발생하고 그 상태가 얼마나 자주 동기화되는지에 더 큰 영향을 받을 수 있다.

---

## 3. Technical Background

### 3.1 Ping Measurement

Unreal Engine의 `Get Ping in Milliseconds` 노드를 사용하여 PlayerState 기준의 Ping 값을 HUD에 표시하였다. 해당 노드는 가능한 경우 정확한 Ping 값을 반환하고, 그렇지 않은 경우 복제된 압축 Ping 값을 millisecond 단위로 변환하여 반환한다. 단, 관련 PlayerState의 Ping 복제가 비활성화된 경우 stale value나 0이 반환될 수 있으므로, 이 값은 네트워크 상태를 관찰하기 위한 지표로 사용하였다. [1]

초기 구현은 `Event Tick`을 통해 매 프레임 Ping 값을 갱신하는 방식이었다. 이후 불필요한 UI 업데이트를 줄이기 위해 Timer 방식으로 수정하였다.

```text
Event Construct
→ Set Timer by Event
→ 0.2초마다 UpdatePingText 실행
```

이를 통해 매 프레임 갱신으로 인한 UI 부담을 줄이고, Ping 값 표시도 더 안정적으로 만들었다.

---

### 3.2 Packet Capture with TShark

TShark는 Wireshark의 command-line packet analyzer이다. 본 프로젝트에서는 Unreal Engine 멀티플레이 세션에서 발생하는 UDP 트래픽을 캡처하기 위해 사용하였다. TShark의 `-f` 옵션은 capture filter를 지정하는 데 사용되며, `-w` 옵션은 캡처 결과를 파일로 저장하는 데 사용된다. [5]

테스트 환경에서 Unreal 멀티플레이 트래픽은 다음 포트에서 확인되었다.

```text
UDP Port: 17777
```

기본 캡처 명령어는 다음과 같다.

```powershell
& "C:\Program Files\Wireshark\tshark.exe" `
-i 6 `
-f "udp port 17777" `
-a duration:12 `
-w "test.pcapng"
```

캡처한 `.pcapng` 파일은 CSV로 변환하여 Excel에서 분석하였다.

```powershell
& "C:\Program Files\Wireshark\tshark.exe" `
-r "test.pcapng" `
-Y "udp.port == 17777 && frame.time_relative >= 2 && frame.time_relative < 12" `
-T fields `
-E header=y `
-E "separator=," `
-e frame.time_relative `
-e ip.src `
-e udp.srcport `
-e ip.dst `
-e udp.dstport `
-e frame.len `
-e udp.length `
> "test.csv"
```

총 12초 동안 캡처하되, 초기 연결 및 동기화 패킷의 영향을 줄이기 위해 처음 2초는 제외하고 `2초 ~ 12초` 구간, 즉 실제 10초 구간만 분석하였다.

---

## 4. Experiment Design

### 4.1 Metrics

분석 지표는 다음과 같다.

| Metric          | Description         |
| --------------- | ------------------- |
| Packet Count    | 10초 동안 발생한 전체 패킷 수  |
| Packets/sec     | 초당 평균 패킷 수          |
| Total Bytes     | 전체 전송량              |
| Bytes/sec       | 초당 평균 전송량           |
| Avg Packet Size | 평균 패킷 크기            |
| P95 Packet Size | 상위 95% 기준 패킷 크기     |
| Max Packet Size | 순간적으로 가장 크게 튄 패킷 크기 |

Packet Count는 패킷 발생 빈도를 보여주고, Total Bytes는 전체 네트워크 부담을 보여준다. P95와 Max Packet Size는 순간적인 spike를 확인하기 위해 사용하였다.

---

## 5. Experiment 1: Box Interaction Evidence

### 5.1 Hypothesis

초기 가설은 다음과 같았다.

> 상호작용 가능한 박스가 많아지면 패킷 수와 전체 전송량도 크게 증가할 것이다.

실험 조건은 다음과 같다.

| Players | Boxes | Action   |
| ------: | ----: | -------- |
|       2 |     3 | Interact |
|       2 |    18 | Interact |
|       3 |     3 | Interact |
|       3 |    18 | Interact |

박스는 단순 배경 오브젝트가 아니라 플레이어와 상호작용 가능한 오브젝트로 구성하였다.

---

### 5.2 Result

![Box Count vs Packet Count](./docs/graphs/box_count_packet_count.png)

![Box Count vs Total Bytes](./docs/graphs/box_count_total_bytes.png)

![Box Count vs Packet Size Spike](./docs/graphs/box_count_packet_size_spike.png)

측정 결과, 박스 개수를 3개에서 18개로 증가시켰지만 Packet Count와 Total Bytes가 항상 크게 증가하지는 않았다.

예를 들어 Player 3 조건에서는 Box 18의 Packet Count가 Box 3보다 오히려 낮게 측정되었다.

```text
Player 3 / Box 3  : 약 1217 packets
Player 3 / Box 18 : 약 1129 packets
```

반면 Max Packet Size는 일부 조건에서 증가하였다. 특히 Player 3 + Box 18 조건에서 순간적으로 큰 패킷이 발생한 것으로 보인다.

---

### 5.3 Logical Deduction

이 결과는 다음과 같이 해석할 수 있다.

```text
오브젝트가 존재함 ≠ 계속 패킷 발생
오브젝트 상태가 변함 = 패킷 발생 가능
```

즉, 박스가 18개 존재하더라도 모든 박스가 계속 움직이거나 동기화되는 것은 아니다. Unreal Engine의 Actor Replication은 모든 Actor를 무조건 매 순간 복제하는 것이 아니라, dormancy, update frequency, owning connection 등 여러 조건을 고려하여 복제 대상을 결정한다. [2]

따라서 네트워크 부하는 단순한 오브젝트 개수보다 실제로 상태 변화가 발생하고, 그 변화가 네트워크를 통해 동기화되는 정도에 더 크게 영향을 받는다고 볼 수 있다.

---

## 6. Pivot: Why Shooting Was Added

Box Interaction 실험을 통해 다음 사실을 확인했다.

> 박스 개수가 많아진다고 해서 패킷량이 항상 뚜렷하게 증가하지는 않는다.

따라서 더 명확한 네트워크 이벤트를 만들기 위해 Shooting 기능을 구현하였다.

Shooting은 서버에서 발사체 Actor를 생성하고, 이를 클라이언트에 복제하는 방식으로 구현했다. 이 구조는 단순 오브젝트 존재보다 더 명확한 replication event를 발생시킬 수 있다.

---

## 7. Shooting Implementation

Shooting 기능은 다음 구조로 구현하였다.

```text
Client Input
→ Server_Fire RPC
→ Server Spawn BP_Bullet
→ Bullet Actor Replication
→ Client Synchronization
```

`BP_Bullet`의 초기 설정은 다음과 같다.

```text
Replicates = true
Replicate Movement = true
Initial Life Span = 5.0
Projectile Movement Component 사용
```

즉, 총알 Actor가 서버에서 생성되고, 해당 총알의 이동 상태도 클라이언트에 복제된다.

---

## 8. Experiment 2: Action Type Comparison

### 8.1 Design

비교한 행동은 다음과 같다.

| Scenario | Description      |
| -------- | ---------------- |
| Idle     | 가만히 서 있는 상태      |
| Movement | 이동 및 점프 반복       |
| Shooting | 가만히 서서 발사체 반복 발사 |

플레이어 수는 2명과 3명으로 나누어 측정하였다.

Shooting 실험에서는 이동 패킷이 섞이지 않도록 가만히 서서 발사만 수행하였다.

---

### 8.2 Result

![Action Type vs Packet Count](./docs/graphs/action_packet_count.png)

![Action Type vs Total Bytes](./docs/graphs/action_total_bytes.png)

![P2 Packet Size Range](./docs/graphs/p2_packet_size_range.png)

![P3 Packet Size Range](./docs/graphs/p3_packet_size_range.png)

Packet Count 기준으로는 Movement가 가장 높게 나타났다. 이는 플레이어가 이동하고 점프할 때 위치, 회전, 속도, 점프 상태 등이 지속적으로 동기화되기 때문으로 해석할 수 있다.

반면 Shooting은 Packet Count 자체가 가장 높지는 않았지만, Total Bytes와 Packet Size가 크게 증가하였다.

즉, 두 행동의 네트워크 특성은 다음처럼 다르게 나타났다.

```text
Movement = 작은 패킷이 자주 발생하는 상황
Shooting = 패킷 수는 상대적으로 적어도 더 큰 데이터와 복제 비용이 발생하는 상황
```

---

### 8.3 Logical Deduction

Movement는 지속적인 상태 변화가 발생하는 행동이다. 따라서 플레이어의 위치, 회전, 점프 상태가 계속 서버와 클라이언트 사이에서 동기화된다.

Shooting은 이벤트 기반 행동이다. 발사 시점마다 총알 Actor가 생성되고 복제되며, 총알의 이동 상태도 동기화된다. 따라서 Packet Count보다 Total Bytes, P95 Packet Size, Max Packet Size에서 더 큰 차이가 나타날 수 있다.

이 결과는 Low Latency 분석에서 단순히 Packet Count만 보면 안 된다는 점을 보여준다.

---

## 9. Problem Found in Shooting

Shooting 실험에서 다음 문제가 확인되었다.

```text
Packet Count는 압도적으로 높지 않음
하지만 Total Bytes, P95 Packet Size, Max Packet Size가 크게 증가
실제 플레이 중 렉 현상도 관찰됨
```

이는 발사체 Actor의 movement replication이 네트워크에 부담을 주었을 가능성을 보여준다.

따라서 최적화 방향은 다음과 같이 설정하였다.

> 총알 Actor의 이동 상태를 계속 복제하지 말고, 필요한 생성 이벤트 중심으로 동기화한다.

---

## 10. Experiment 3: Shooting Optimization

### 10.1 Before Optimization

최적화 전 설정은 다음과 같다.

```text
BP_Bullet
Replicates = true
Replicate Movement = true
```

이 설정에서는 총알 Actor가 생성된 이후에도 총알의 이동 상태가 계속 복제된다.

---

### 10.2 After Optimization

최적화 후 설정은 다음과 같다.

```text
BP_Bullet
Replicates = true
Replicate Movement = false
Initial Life Span = 2.0 ~ 3.0
```

즉, 총알 Actor 생성 자체는 복제하지만, 총알의 movement replication은 비활성화하였다.

이 방식은 모든 총알 이동 정보를 계속 네트워크로 보내는 것이 아니라, 총알 생성 이벤트 중심으로 동기화를 줄이는 방향이다.

---

### 10.3 Optimization Result

![Shooting Optimization - Packet Count](./docs/graphs/shooting_optimization_packet_count.png)

![Shooting Optimization - Total Bytes](./docs/graphs/shooting_optimization_total_bytes.png)

![Shooting Optimization - P95 Packet Size](./docs/graphs/shooting_optimization_p95.png)

![Shooting Optimization - Max Packet Size](./docs/graphs/shooting_optimization_max.png)

대표 결과는 다음과 같다.

| Players | Metric          |  Before |  After |
| ------: | --------------- | ------: | -----: |
|       2 | Packet Count    |    1095 |   1119 |
|       2 | Total Bytes     | 106,398 | 66,559 |
|       2 | Avg Packet Size |   97.17 |  59.48 |
|       2 | P95 Packet Size |     158 |     79 |
|       2 | Max Packet Size |     203 |     99 |
|       3 | Packet Count    |     920 |    925 |
|       3 | Total Bytes     | 104,549 | 60,150 |
|       3 | Avg Packet Size |  113.64 |  65.03 |
|       3 | P95 Packet Size |     185 |     89 |
|       3 | Max Packet Size |     230 |    101 |

---

### 10.4 Interpretation

최적화 후 Packet Count는 크게 감소하지 않았다. 일부 조건에서는 오히려 약간 증가하였다.

하지만 이것은 최적화 실패가 아니다. 총알 발사 이벤트 자체는 여전히 발생하기 때문에 패킷 개수는 크게 줄지 않을 수 있다.

중요한 변화는 다음 지표에서 나타났다.

```text
Total Bytes 감소
Avg Packet Size 감소
P95 Packet Size 감소
Max Packet Size 감소
```

이는 최적화 후 각 패킷에 담기는 데이터량이 줄고, 순간적으로 크게 튀는 패킷도 감소했음을 의미한다.

따라서 이번 최적화는 패킷 개수 자체를 줄인 것이 아니라, 패킷 크기와 전체 전송량을 줄이는 데 효과가 있었다.

---

## 11. Solution

본 프로젝트에서 도출한 Low Latency 최적화 방향은 다음과 같다.

### 11.1 Replicate Only Necessary State Changes

모든 Actor를 항상 복제하는 것이 아니라, 실제로 상태 변화가 필요한 경우에만 동기화한다.

```text
좋지 않은 방향:
모든 오브젝트를 항상 replicate

개선 방향:
상태가 변한 오브젝트만 필요한 빈도로 replicate
```

---

### 11.2 Reduce Movement Replication for Projectiles

발사체처럼 빠르게 움직이고 수명이 짧은 Actor는 movement replication을 그대로 켜두면 Total Bytes와 Packet Size가 증가할 수 있다.

따라서 다음 방식이 더 적절하다.

```text
서버는 발사 이벤트와 충돌 판정 중심으로 처리
시각적인 총알 이동은 클라이언트 로컬에서 처리
```

---

### 11.3 Use Local Visual Effects

총알 궤적, 이펙트, 사운드처럼 게임 결과에 직접 영향을 주지 않는 요소는 네트워크로 계속 복제하기보다 각 클라이언트에서 로컬로 재생하는 것이 효율적이다.

---

### 11.4 Apply Dormancy and Update Frequency Control

Unreal Engine의 Actor Replication Flow는 actor dormancy, update frequency 등을 고려한다. [2] [3]

가만히 있는 오브젝트나 중요도가 낮은 오브젝트는 다음 방식으로 최적화할 수 있다.

```text
Net Update Frequency 낮추기
Dormancy 적용
Replicate Movement 비활성화
거리 기반 relevancy / culling 적용
```

---

## 12. Trade-offs

### 12.1 Replicate Movement Off

`Replicate Movement`를 끄면 네트워크 전송량은 줄어들 수 있다. 하지만 총알 위치가 모든 클라이언트에서 완전히 동일하게 보장되지 않을 수 있다.

| Advantage          | Disadvantage            |
| ------------------ | ----------------------- |
| Total Bytes 감소     | 클라이언트별 시각적 차이 가능        |
| Max Packet Size 감소 | 정확한 위치 동기화 약화           |
| Spike 감소           | 충돌 판정은 서버 기준으로 별도 관리 필요 |

따라서 이 방식은 다음 조건에서 적합하다.

```text
총알이 시각적 표현에 가깝고,
정확한 위치 동기화보다 네트워크 부담 감소가 더 중요할 때
```

반대로 정확한 projectile collision이 중요한 게임에서는 서버 authoritative collision 처리가 필요하다.

---

### 12.2 Packet Count Is Not Enough

Packet Count만 보면 최적화 효과가 잘 보이지 않을 수 있다.

이번 실험에서도 최적화 후 Packet Count는 거의 줄지 않았지만, Total Bytes와 Packet Size는 크게 감소하였다.

따라서 네트워크 분석에서는 다음 지표를 함께 봐야 한다.

```text
Packet Count
Total Bytes
Avg Packet Size
P95 Packet Size
Max Packet Size
Ping
체감 렉
```

---

### 12.3 Object Count Is Not Equal to Network Load

박스 실험에서 확인했듯, 오브젝트 수가 많다고 네트워크 부하가 항상 증가하는 것은 아니다.

네트워크 부하는 다음 요소에 더 크게 영향을 받는다.

```text
상태 변화 빈도
복제 대상 Actor 수
Replicate Movement 여부
Actor update frequency
동기화되는 데이터 크기
```

---

## 13. Final Conclusion

이 프로젝트의 핵심 결론은 다음과 같다.

> Low Latency 최적화의 핵심은 패킷을 무조건 없애는 것이 아니라, 실제 게임 플레이에 필요한 정보만 작고 적절한 빈도로 동기화하는 것이다.

실험을 통해 다음 사실을 확인했다.

1. 박스 개수가 많아져도 패킷량이 항상 증가하지는 않았다.
2. 네트워크 부하는 단순 오브젝트 수보다 실제 상태 변화와 동기화 빈도에 더 크게 영향을 받았다.
3. Movement는 지속적인 위치 및 상태 동기화 때문에 Packet Count가 높게 나타났다.
4. Shooting은 Packet Count보다 Total Bytes와 Packet Size 증가가 더 뚜렷했다.
5. Projectile Movement Replication을 비활성화하자 Total Bytes, P95 Packet Size, Max Packet Size가 크게 감소했다.

결국 Unreal Engine 멀티플레이 환경에서 Low Latency를 유지하기 위해서는 모든 Actor 상태를 그대로 복제하기보다, 필요한 이벤트만 서버를 통해 동기화하고, 시각 효과나 단순 표현은 클라이언트 로컬에서 처리하는 방식이 효과적이다.

---

## 14. Project Structure

```text
unreal_latency_test
├─ 01_BoxCount_Evidence
│  ├─ Raw PCAPNG
│  ├─ CSV Data
│  └─ Charts
│
├─ 02_Shooting_Experiment
│  ├─ Raw PCAPNG
│  ├─ CSV Data
│  └─ Charts
│
├─ 03_Final_Summary
│
└─ 04_Shooting_Optimization
   ├─ Raw PCAPNG
   ├─ CSV Data
   └─ Charts
```

---

## 15. Tools Used

| Tool                     | Purpose                                      |
| ------------------------ | -------------------------------------------- |
| Unreal Engine            | Multiplayer test environment                 |
| Blueprint                | Ping HUD, shooting, projectile, optimization |
| Get Ping in Milliseconds | Real-time ping display                       |
| TShark                   | UDP packet capture                           |
| Excel                    | CSV analysis and graph visualization         |

---

## 16. Future Improvements

* 자동 발사 기능을 추가하여 Shooting 실험의 발사 횟수를 더 정확히 통제
* Unreal Networking Insights를 사용하여 Actor 단위 replication 분석 추가 [4]
* 실제 LAN 또는 원격 서버 환경에서 추가 측정
* Ping, FPS, Packet Count를 동시에 기록하는 통합 로그 시스템 구현
* Projectile을 actor replication 대신 event-based multicast 또는 local visual effect 방식으로 개선
* Packet Count뿐 아니라 FPS drop, input delay, jitter까지 함께 측정

---

## References

[1] Unreal Engine Documentation — Get Ping in Milliseconds
https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/PlayerState/GetPinginMilliseconds

[2] Unreal Engine Documentation — Detailed Actor Replication Flow
https://dev.epicgames.com/documentation/unreal-engine/detailed-actor-replication-flow-in-unreal-engine

[3] Unreal Engine Documentation — Actor Network Dormancy
https://dev.epicgames.com/documentation/unreal-engine/actor-network-dormancy-in-unreal-engine

[4] Unreal Engine Documentation — Networking Insights
https://dev.epicgames.com/documentation/unreal-engine/networking-insights-in-unreal-engine

[5] Wireshark Documentation — TShark Manual Page
https://www.wireshark.org/docs/man-pages/tshark.html

[6] Wireshark Wiki — Capture Filters
https://wiki.wireshark.org/CaptureFilters
