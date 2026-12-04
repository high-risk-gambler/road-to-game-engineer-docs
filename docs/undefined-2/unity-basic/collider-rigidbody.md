---
description: Collider는 몸의 모양, Rigidbody는 물리 엔진에 '나 움직여요'라고 등록하는 것
---

# 🧱 Unity Collider & Rigidbody 기초

{% hint style="info" %}
**한 줄 요약:** Collider는 몸의 모양, Rigidbody는 물리 엔진에 "나 움직여요"라고 등록하는 것.
{% endhint %}

## 1. Collider와 Rigidbody의 역할

| 컴포넌트      | 역할                        | 비유            |
| --------- | ------------------------- | ------------- |
| Collider  | 충돌 범위(모양). 화면에 보이는 메시와 별개 | 몸의 윤곽선        |
| Rigidbody | 중력·힘·충돌을 물리 엔진이 계산하게 함    | 심판에게 낸 선수 등록서 |

![물리 엔진은 Rigidbody가 있는 오브젝트만 지켜본다](../../.gitbook/assets/unity-physics-referee.svg)

물리 엔진은 Rigidbody가 있는 오브젝트를 "선수"로 보고 계속 지켜본다. Collider만 있는 오브젝트는 벽·바닥 같은 **배경**으로 취급한다.

## 2. 충돌이 일어나는 조건

* 두 오브젝트 **모두 Collider**가 있어야 한다.
* 둘 중 **최소 하나에 Rigidbody**가 있어야 충돌 이벤트가 발생한다.
* 이유: 엔진은 "움직이는 선수(Rigidbody)가 무언가에 닿았는지"만 검사한다. 벽과 바닥처럼 둘 다 배경이면 검사하지 않는다.

{% hint style="warning" %}
3D와 2D 물리는 별개 시스템이다. `BoxCollider`와 `BoxCollider2D`는 서로 충돌하지 않는다.
{% endhint %}

## 3. Rigidbody 추가하기

1. Hierarchy에서 오브젝트 선택
2. Inspector 맨 아래 **Add Component** 클릭
3. `Rigidbody` 검색 후 선택 (2D 게임이면 **Rigidbody 2D**)

코드로는 `gameObject.AddComponent<Rigidbody>();`

![Inspector의 Rigidbody 주요 설정 (설명용 예시 그림)](../../.gitbook/assets/unity-inspector-rigidbody.svg)

| 설정                  | 의미                              |
| ------------------- | ------------------------------- |
| Use Gravity         | 켜면 중력으로 떨어진다                    |
| Is Kinematic        | 켜면 힘·중력을 무시하고 스크립트로 직접 움직인다     |
| Collision Detection | 빠른 물체가 벽을 뚫으면 `Continuous`로 바꾼다 |

## 4. Rigidbody는 어디에 붙이나

| 오브젝트                      | 필요한 것                                           |
| ------------------------- | ----------------------------------------------- |
| 벽, 바닥, 코인, 체크포인트 (가만히 있음) | Collider만                                       |
| 플레이어 캐릭터                  | Rigidbody **또는** Character Controller (둘 중 하나만) |
| 밀리거나 튕기는 물체 (상자, 공)       | Rigidbody                                       |
| 스크립트로 움직이는 발판, 문          | **Kinematic** Rigidbody                         |
| 총알, 투사체                   | Rigidbody + Collision Detection `Continuous`    |

* **Kinematic Rigidbody** = "나는 움직이는 물체지만 중력·힘은 적용하지 마, 내가 직접 움직일게." Collider만 있는 오브젝트를 Transform으로 옮기면 엔진은 순간이동으로 처리해서 판정이 어긋나고 성능도 나빠진다.
* **Character Controller + Rigidbody를 같이 쓰면 안 되는 이유**: 운전자 두 명이 핸들 하나를 잡은 꼴. 서로 다른 위치로 끌고 가서 캐릭터가 떨리거나 튕긴다.

## 5. Collision과 Trigger

![Collision vs Trigger](../../.gitbook/assets/unity-collision-vs-trigger.svg)

|     | Collision (Is Trigger 꺼짐)        | Trigger (Is Trigger 켜짐)        |
| --- | -------------------------------- | ------------------------------ |
| 동작  | 실제로 부딪히고 막힌다                     | 통과하고, 겹친 사실만 알린다               |
| 이벤트 | `OnCollisionEnter / Stay / Exit` | `OnTriggerEnter / Stay / Exit` |
| 예   | 벽, 적과 부딪힘                        | 아이템 획득, 데미지 구역, 문 앞 감지         |

### 왜 Is Trigger를 켜면 통과할까?

물리 엔진의 충돌 처리는 두 단계로 나뉜다.

1. **감지**: 두 Collider가 겹쳤는지 확인한다.
2. **반응**: 겹친 만큼 밀어내고, 멈추거나 튕기게 한다.

Is Trigger를 켜면 엔진은 **1단계(감지)만 하고 2단계(반응)를 건너뛴다.** 밀어내는 계산이 없으니 플레이어가 그대로 통과하고, 대신 "들어왔다"는 신호(`OnTriggerEnter`)만 보낸다. 벽이 아니라 **자동문 센서나 적외선 센서**가 되는 것이다.

막히면서 감지도 하고 싶다면:

* Is Trigger를 끄고 `OnCollisionEnter`로 감지한다.
* 또는 Collider를 두 개 쓴다. 막는 용도의 일반 Collider 하나, 감지용으로 조금 더 큰 Trigger Collider 하나(자식 오브젝트에 두면 관리가 쉽다).

```csharp
void OnCollisionEnter(Collision collision)   // 부딪혔을 때
{
    if (collision.gameObject.CompareTag("Enemy"))
        Debug.Log("적과 충돌!");
}

void OnTriggerEnter(Collider other)          // 트리거 영역에 들어왔을 때
{
    if (other.CompareTag("Coin"))
        Destroy(other.gameObject);
}
```

2D는 이름 끝에 `2D`가 붙는다. 예: `OnTriggerEnter2D(Collider2D other)`

## 6. 충돌이 안 될 때 체크리스트

* [ ] 두 오브젝트 모두 Collider가 있는가?
* [ ] 둘 중 하나에 Rigidbody가 있는가?
* [ ] 2D와 3D를 섞어 쓰지 않았는가?
* [ ] 함수 이름에 오타가 없는가? (`OnCollisionEnter`, `OnTriggerEnter2D` 등)
* [ ] Project Settings > Physics의 Layer Collision Matrix에서 해당 레이어 충돌이 꺼져 있지 않은가?
* [ ] Character Controller를 쓴다면 `OnControllerColliderHit`를 써야 하는 건 아닌가?

## 공식 문서

* [Unity Manual: Trigger collider 사용하기](https://docs.unity3d.com/Manual/collider-interactions-ontrigger.html)
* [Unity Manual: Rigidbody component reference (Unity 6)](https://docs.unity.com/en-us/engine/6000.7/manual/physics-section/physics-overview/rigidbody/class-rigidbody)
* [Scripting API: Collider.OnTriggerEnter (한국어, Unity 6)](https://docs.unity3d.com/kr/6000.0/ScriptReference/Collider.OnTriggerEnter.html)
* [Scripting API: Rigidbody.isKinematic](https://docs.unity3d.com/ScriptReference/Rigidbody-isKinematic)
