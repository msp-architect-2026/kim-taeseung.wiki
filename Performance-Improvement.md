# ⚡ Performance Improvement (성능 개선 기록)

시나리오 테스트를 통해 발견된 성능 병목을 분석하고, 실제 개선을 적용한 과정과 결과를 기록합니다.

> 각 개선 항목은 **문제 → 원인 → 해결 → 결과** 구조로 작성되었습니다.
> 시나리오 테스트 전체 과정은 [[📈 Scenario & Testing]](https://github.com/msp-architect-2026/kim-taeseung/wiki/Scenario-and-Testing) 페이지를 참고하세요.

---

## 🔧 개선 #1. DB 커넥션 풀(Connection Pool) 도입

### 🔴 문제

부하 테스트(Phase 2: 5차, `/api/login`, 500 VU) 결과, p90 응답시간이 **802ms**로 측정되었습니다.
동일 조건 대비 기대 응답시간을 크게 초과하는 수치였습니다.

---

### 🔍 원인

기존 `app.py`의 `get_db()` 함수는 **매 요청마다 MySQL 커넥션을 새로 생성하고 종료**하는 구조였습니다.

```python
# 변경 전 — 매 요청마다 새 커넥션 생성
def get_db():
    """매 요청마다 새 커넥션을 반환한다 (커넥션 풀 없이 단순하게)."""
    return pymysql.connect(
        host=DB_HOST,
        port=DB_PORT,
        user=DB_USER,
        password=DB_PASSWORD,
        database=DB_NAME,
        charset="utf8mb4",
        cursorclass=pymysql.cursors.DictCursor,
        autocommit=True,
    )
```

동시 접속자가 500명으로 증가하자, 매 요청마다 발생하는 **커넥션 생성 비용이 누적**되어 DB 커넥션 경합이 발생했습니다.

| 요청 흐름 | 문제 |
| :--- | :--- |
| 요청 수신 → DB 커넥션 생성 → 쿼리 실행 → 커넥션 종료 | 커넥션 생성/종료 비용이 매 요청마다 반복 |
| 500명 동시 요청 시 | 최대 500개의 커넥션이 동시에 생성 시도 → 경합 발생 |

---

### 🛠️ 해결

`DBUtils` 라이브러리의 `PooledDB`를 적용하여 커넥션을 미리 생성하고 **재사용**하는 커넥션 풀 구조로 전환했습니다.

**① `backend/requirements.txt`에 추가**

```
DBUtils>=2.0
```

**② `backend/app.py` 수정**

```python
# import 추가
from dbutils.pooled_db import PooledDB

# 커넥션 풀 초기화 (환경변수 선언 블록 아래에 추가)
_db_pool = PooledDB(
    creator=pymysql,
    maxconnections=20,   # 최대 커넥션 수
    mincached=2,         # 시작 시 미리 생성할 커넥션 수
    maxcached=5,         # 유휴 상태로 유지할 최대 커넥션 수
    blocking=True,       # 풀이 꽉 찼을 때 대기 (에러 대신)
    host=DB_HOST,
    port=DB_PORT,
    user=DB_USER,
    password=DB_PASSWORD,
    database=DB_NAME,
    charset="utf8mb4",
    cursorclass=pymysql.cursors.DictCursor,
    autocommit=True,
)

# get_db() 교체 — 풀에서 커넥션 재사용
def get_db():
    """커넥션 풀에서 커넥션을 가져온다 (재사용)."""
    return _db_pool.connection()
```

---

### 📊 결과

동일 조건(POST /api/login, 200명 → 500명)으로 6차 부하 테스트를 재실행하여 개선 효과를 정량적으로 검증했습니다.

| 지표 | 개선 전 (5차) | 개선 후 (6차) | 개선율 |
| :---: | :---: | :---: | :---: |
| 최대 VU | 500명 | 500명 | - |
| TPS | 932 req/s | **1,817 req/s** | **+95% ↑** |
| 평균 응답시간 | 246ms | **126ms** | **-49% ↓** |
| p90 응답시간 | 802ms | **403ms** | **-50% ↓** |
| 최대 응답시간 | 1.64s | 737ms | -55% ↓ |
| 총 요청 수 | 65,221건 | **127,196건** | **+95% ↑** |
| 에러율 | 0.00% | 0.00% | - |

#### ✅ 핵심 개선 포인트

* **TPS 95% 향상:** 932 → 1,817 req/s. 동일 부하에서 처리량이 2배 가까이 증가했습니다.
* **p90 응답시간 50% 감소:** 802ms → 403ms. 상위 10% 느린 요청의 응답시간이 절반으로 줄었습니다.
* **코드 레벨 수정만으로 달성:** `app.py`와 `requirements.txt` 수정만으로 인프라 변경 없이 성능을 2배 가까이 끌어올렸습니다.

#### 💡 교훈

> 단순히 서버를 증설(Scale-out)하기 전에, 애플리케이션 코드를 먼저 의심해야 한다는 점을 깨달았습니다. 인프라의 한계라고 생각했던 성능 병목이, 사실은 매 요청마다 DB 커넥션을 맺고 끊는 비효율적인 로직에 숨어 있었습니다. 성능 최적화의 첫 단추는 언제나 '애플리케이션 레벨의 구조적 점검'임을 실제 부하 테스트 데이터를 통해 증명해 낸 값진 경험이었습니다.

---

## 🔧 개선 #2. StatefulSet 재배치 지연 자동화

### 🔴 문제

HA 검증 #4(워커 노드 셧다운) 테스트에서 `argocd-application-controller-0`가 노드 장애 시 약 **20분간 Terminating 상태에서 멈추는** 현상이 발생했습니다. 이 파드가 복구되기 전까지 ArgoCD가 정상 동작하지 않아 서비스 응답이 000을 유지했습니다.

---

### 🔍 원인

`argocd-application-controller-0`는 Deployment가 아닌 **StatefulSet**으로 관리됩니다. StatefulSet은 파드 순서와 이름이 고정되어 있어 K8s가 노드 장애를 완전히 확인하기 전까지 재배치를 보류하는 특성이 있습니다. Deployment 파드들이 약 20초 만에 자동 재배치된 것과 달리, StatefulSet 파드는 수동으로 강제 삭제해야만 재배치가 시작됩니다.
```
# 문제 발생 당시 상태
argocd-application-controller-0   1/1   Terminating   3   20m   k8s-worker1  ← 20분째 멈춤
```

---

### 🛠️ 해결

VM 재부팅 후 복구를 자동화하는 기존 Ansible Playbook(`k8s-node-recovery.yml`)에 `argocd-application-controller-0` 강제 삭제 태스크(10번)를 추가했습니다.
```yaml
    - name: 10. Force delete argocd-application-controller (fix StatefulSet stuck Terminating after node failure)
      command: kubectl delete pod argocd-application-controller-0 -n argocd --force --grace-period=0
      delegate_to: 192.168.64.10
      run_once: true
      become: no
      ignore_errors: yes
      environment:
        KUBECONFIG: /home/ubuntu/.kube/config
```

---

### 📊 결과

Playbook 실행 후 `argocd-application-controller-0`가 강제 삭제되고 약 **56초** 만에 새 파드가 `Running` 상태로 재생성되었음을 확인했습니다.

| 항목 | 개선 전 | 개선 후 |
| :--- | :---: | :---: |
| 복구 방법 | 수동 강제 삭제 필요 | Playbook 실행으로 자동 처리 |
| 복구 소요 시간 | 약 20분 (수동 개입 시점까지) | 약 56초 |
| 운영 부담 | 매번 수동 개입 필요 | 제거 |

#### ✅ 핵심 개선 포인트

* **운영 자동화:** VM 재부팅 또는 노드 장애 발생 시 `ansible-playbook -i hosts.ini k8s-node-recovery.yml` 한 번 실행만으로 Terminating 지연 문제가 자동으로 해결됩니다.
* **기존 구조 재활용:** 신규 도구 도입 없이 기존 Ansible Playbook에 태스크 한 줄을 추가하는 것만으로 개선을 완료했습니다.

#### 💡 교훈

> 쿠버네티스가 모든 파드를 알아서 살려줄 것이라는 맹신은 위험하다는 것을 깨달았습니다. 노드 장애 상황을 직접 유발해 보니, 상태를 유지하는 StatefulSet은 데이터 스플릿 브레인(Split-Brain)을 막기 위해 K8s가 자동 재배치를 극도로 보수적으로 처리한다는 사실을 마주했습니다. Stateful 리소스만큼은 K8s에만 의존할 것이 아니라, 운영자의 개입을 대체할 수 있는 명시적인 자동화(IaC) 복구 시나리오가 반드시 뒷받침되어야 함을 시나리오 테스트를 통해 체득할 수 있었습니다.

---

## 🔧 개선 #3. MetalLB 도입 — /etc/hosts 고정 설정 한계 해소

### 🔴 문제

HA 검증 #4(워커 노드 셧다운) 테스트에서 `kube-fortune.local`이 특정 노드 IP(`192.168.64.12`)로 고정되어 있어, 해당 노드 장애 시 클라이언트 측 `/etc/hosts`를 수동으로 변경해야만 서비스에 접근할 수 있는 구조적 한계가 확인되었습니다.
```
# 문제 발생 당시 /etc/hosts
192.168.64.12 kube-fortune.local  ← worker2 IP 고정

# ingress-nginx-controller (NodePort)
NAME                       TYPE       EXTERNAL-IP   PORT(S)
ingress-nginx-controller   NodePort   <none>        80:30768/TCP
```

---

### 🔍 원인

NodePort 방식은 특정 노드 IP:포트로 직접 접근하는 구조입니다. 해당 노드가 다운되면 파드 재배치가 정상적으로 이루어져도 클라이언트는 다운된 노드 IP로 계속 요청을 보내게 됩니다. 온프레미스 환경에서는 클라우드의 LoadBalancer처럼 노드 장애를 감지하여 자동으로 정상 노드로 라우팅해주는 진입점이 없었습니다.

---

### 🛠️ 해결

**MetalLB**를 도입하여 온프레미스 환경에서 LoadBalancer 타입 Service를 사용할 수 있도록 하고, `ingress-nginx-controller`에 가상 IP(VIP)를 할당했습니다.

**① MetalLB 설치**
```bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.14.9/config/manifests/metallb-native.yaml
```

**② IP 풀 설정** (노드 IP 192.168.64.10~12와 겹치지 않는 대역)
```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: kube-fortune-pool
  namespace: metallb-system
spec:
  addresses:
  - 192.168.64.100-192.168.64.110
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: kube-fortune-l2
  namespace: metallb-system
spec:
  ipAddressPools:
  - kube-fortune-pool
```

**③ ingress-nginx-controller NodePort → LoadBalancer 변경**
```bash
kubectl patch svc ingress-nginx-controller -n ingress-nginx \
  -p '{"spec": {"type": "LoadBalancer"}}'
```

**④ /etc/hosts 변경**
```bash
# 변경 전
192.168.64.12 kube-fortune.local

# 변경 후
192.168.64.100 kube-fortune.local
```

---

### 📊 결과

| 항목 | 개선 전 | 개선 후 |
| :--- | :---: | :---: |
| ingress-nginx 타입 | NodePort | LoadBalancer |
| EXTERNAL-IP | 없음 | 192.168.64.100 (VIP) |
| /etc/hosts | 192.168.64.12 (worker2 고정) | 192.168.64.100 (VIP) |
| 서비스 접근 포트 | :30768 | :80 |
| 노드 장애 시 대응 | /etc/hosts 수동 변경 필요 | VIP 유지로 자동 라우팅 |

#### ✅ 핵심 개선 포인트

* **노드 장애 대응 자동화:** 특정 워커 노드가 다운되어도 VIP(192.168.64.100)는 유지되어 정상 노드로 자동 라우팅됩니다. `/etc/hosts`를 수동으로 변경해야 했던 운영 부담이 제거되었습니다.
* **서비스 접근 방식 정리:** NodePort의 `:30768` 포트 없이 `:80` 표준 포트로 접근 가능해져 URL이 단순해졌습니다.

#### 💡 교훈

> 로컬 환경에서 직접 로드밸런싱을 구현해 보며 클라우드의 편리함을 다시금 깨달았습니다. 하지만 더 큰 수확은 K8s의 구조적 유연성을 확인한 것입니다. MetalLB를 도입할 때 매니페스트 구조를 갈아엎을 필요 없이 Service 타입만 'LoadBalancer'로 선언해 주면 끝난다는 사실을 직접 확인하며, 선언적 인프라가 실무에서 왜 강력한지 확실하게 이해할 수 있었습니다.

---

## 🔧 개선 #4. 사주풀이 프롬프트 전면 고도화 (명리학 전문성 · 형식 · 개인화)

### 🔴 문제
초기 프롬프트는 AI에게 역할만 부여하고 실제 명리학 분석 기준이 없는 구조였습니다. 그 결과 아래와 같은 품질 한계가 존재했습니다.

* **근거 없는 별점:** 운세 별점(⭐)이 명리학적 근거 없이 랜덤하게 생성되어 신뢰도가 낮았습니다.
* **직군 무관 풀이:** `role` 파라미터가 프롬프트에 단순 삽입만 될 뿐, 직군별 맞춤 해석이 실질적으로 이루어지지 않았습니다.
* **형식 일관성 부족:** 섹션별 분석 근거가 없어 매 생성마다 구조와 깊이가 달라지는 문제가 있었습니다.

---

### 🔍 원인
`build_prompt()` 함수가 AI에게 "명리학 전문가처럼 써달라"는 역할만 부여했을 뿐, **무엇을 어떻게 분석할지에 대한 구체적인 명리학 지침이 없었습니다.** AI는 지침이 없으면 일반적인 수준의 운세 문장을 생성하는 방향으로 수렴합니다.

---

### 🛠️ 해결

세 가지 방향을 동시에 개선했습니다.

**① 명리학 전문성 강화 — 분석 지침 명시**

프롬프트에 명리학 분석 지침 블록(`[명리학 분석 지침]`)을 신설하여 AI가 구체적인 명리학 프레임워크를 따르도록 강제했습니다.

```
[명리학 분석 지침]
1. 일주(日柱) 분석: 생년월일로 일간을 추론하여 타고난 기질 파악
2. 십신(十神) 적용: 오늘 사주에서 강하게 작용하는 십신 1~2개 선정 후 해석 근거로 사용
3. 오늘 일진(日辰) 반영: 당일 일진 오행과 용신의 상생/상극 관계로 길흉 방향 결정
4. 별점 산정 근거: 일진과 용신의 관계를 바탕으로 근거 있는 별점 부여 (임의 부여 금지)
```

**② 형식 고도화 — 섹션별 근거 태그 추가**

각 섹션에 `적용 십신`, `취약 오행`, `명리 근거` 태그를 추가하여 출력 구조를 고정하고 매 생성마다 일관된 형식을 유지하도록 했습니다.

```markdown
# 변경 전
### 💰 오늘의 재물운 & 금전 흐름
(이곳에 오늘 하루의 재물운 내용을 작성...)

# 변경 후
### 💰 재물운 & 금전 흐름
**적용 십신:** (편재/정재 중 해당)
(오늘의 재물 흐름을 명리학적으로 분석...)
```

**③ 개인화 강화 — 직군별 맞춤 컨텍스트 자동 적용**

`role` 값에 따라 직군별 컨텍스트 딕셔너리(`role_context_map`)를 룩업하여 직군 특유의 스트레스 요인, 핵심 가치, 럭키 명령어를 프롬프트에 자동 주입했습니다.

```python
role_context_map = {
    "프론트엔드": {
        "desc":       "UI/UX 설계, React/Vue/CSS 등 클라이언트 사이드를 담당",
        "keyword":    "사용자 경험과 시각적 완성도",
        "stress":     "픽셀 단위 디버깅, 브라우저 호환성, 디자이너와의 협업 스트레스",
        "lucky_cmd":  "npm run build (오류 없이 빌드 성공하는 날)",
    },
    "백엔드":     { ... },
    "풀스택":     { ... },
    "DevOps":     { ... },
    "데이터":     { ... },
}
```

또한 `datetime.now()`로 오늘 날짜를 주입하여 **오늘 날짜 기반 일진(日辰) 분석**이 가능하도록 했습니다.

---

### 📊 결과

정량 지표보다 **정성적 품질 향상**이 핵심입니다.

| 항목 | 개선 전 | 개선 후 |
| :--- | :--- | :--- |
| 별점 산정 방식 | 랜덤 생성 | 일진·용신 관계 기반 근거 명시 |
| 직군 반영 수준 | 단순 텍스트 삽입 | 직군별 스트레스·가치·명령어 맞춤 주입 |
| 섹션 구조 일관성 | 매 생성마다 상이 | 근거 태그로 형식 고정 |
| 명리학 분석 깊이 | 일반 운세 수준 | 십신·일주·일진 프레임워크 적용 |
| 날짜 반영 | ❌ | ✅ 오늘 날짜 기반 일진 분석 |

#### 💡 교훈
> 단순히 '너는 명리학자야'라는 역할 부여만으로는 AI의 환각(Hallucination)과 출력 품질 저하를 막을 수 없음을 깨달았습니다. 프롬프트는 단순한 텍스트 지시문이 아니라 '시스템의 분석 알고리즘'처럼 설계되어야 합니다. '무엇'을 쓸지가 아니라 '어떤 프레임워크로 어떻게 분석할지'를 명시적으로 주입했을 때 비로소 안정적인 AI 응답을 통제할 수 있었습니다.

---

## 🔧 개선 #5. 태어난 시간 입력 방식 변경 — 드롭다운 → 직접 입력(HH:MM)

### 🔴 문제
기존 태어난 시간 입력은 `00시 ~ 23시` 24개 항목의 **드롭다운(select)** 방식이었습니다. 이 방식은 아래와 같은 한계를 가지고 있었습니다.

* **정밀도 부족:** 사주명리학에서 시주(時柱)는 분(分) 단위까지 영향을 미칩니다. 시(時) 단위만 선택 가능한 드롭다운은 정보 손실이 발생합니다.
* **UX 불편:** 24개 항목 스크롤 선택은 직관적이지 않고, 특히 모바일 환경에서 오선택이 빈번했습니다.

---

### 🔍 원인
초기 구현 시 사용자 편의를 위해 드롭다운을 선택했으나, 사주 풀이의 정확도보다 입력 편의성을 우선한 설계였습니다. 실제 사용자는 출생 시간을 `14:30`처럼 시·분 단위로 정확히 알고 있는 경우가 많아 드롭다운이 오히려 정보를 손실시키는 구조였습니다.

---

### 🛠️ 해결

`App.jsx`에서 `<select>` 드롭다운을 `<input type="text">`로 교체하고, 실시간 유효성 검사 로직을 추가했습니다.

**① HOURS 배열 제거 → isValidTime 정규식으로 대체**

```javascript
// 변경 전 — 24개 항목 배열
const HOURS = Array.from({ length: 24 }, (_, i) =>
  String(i).padStart(2, "0") + "시"
);

// 변경 후 — HH:MM 정규식 유효성 검사
const isValidTime = (val) => /^([01]\d|2[0-3]):([0-5]\d)$/.test(val);
```

**② select → text input 교체 및 실시간 유효성 검사**

```javascript
// 변경 전
<select name="birth_time" value={form.birth_time} onChange={handleChange}>
  <option value="">-- 태어난 시간 선택 --</option>
  {HOURS.map((h) => <option key={h} value={h}>{h}</option>)}
</select>

// 변경 후
<input
  type="text"
  name="birth_time"
  value={form.birth_time}
  onChange={handleChange}
  placeholder="예) 14:30"
  maxLength={5}
  className={timeError ? "border-red-500" : "border-gray-600"}
/>
{timeError && <p className="text-xs text-red-400">⚠ {timeError}</p>}
```

**③ handleChange에 실시간 유효성 검사 추가**

```javascript
const handleChange = (e) => {
  const { name, value } = e.target;
  setForm((prev) => ({ ...prev, [name]: value }));
  if (name === "birth_time") {
    if (value && !isValidTime(value)) {
      setTimeError("00:00 ~ 23:59 형식으로 입력해 주세요.");
    } else {
      setTimeError("");
    }
  }
};
```

**④ 폼 제출 시 최종 유효성 검사 추가**

```javascript
if (!timeUnknown && form.birth_time && !isValidTime(form.birth_time)) {
  setError("태어난 시간을 올바른 형식(HH:MM)으로 입력해 주세요.");
  return;
}
```

---

### 📊 결과

| 항목 | 변경 전 | 변경 후 |
| :--- | :--- | :--- |
| 입력 방식 | 드롭다운 (시 단위) | 텍스트 직접 입력 (분 단위) |
| 정밀도 | 시(時) 단위 — 24단계 | 분(分) 단위 — 1,440단계 |
| 유효성 검사 | ❌ | ✅ 실시간 + 제출 시 이중 검사 |
| 오입력 피드백 | ❌ | ✅ 빨간 테두리 + 에러 메시지 |
| 코드 복잡도 | HOURS 배열 + select | isValidTime 함수 + input |

#### ✅ 핵심 개선 포인트
* **정밀도 60배 향상:** 시 단위(24단계) → 분 단위(1,440단계)로 입력 가능한 시간 정보의 세분화.
* **이중 유효성 검사:** 입력 중 실시간 검사 + 제출 시 최종 검사로 잘못된 데이터가 백엔드로 전달되는 것을 원천 차단.

#### 💡 교훈
> 모든 입력은 드롭다운이 편하다'는 개발자 중심의 편견을 깰 수 있었습니다. 사주팔자처럼 사용자가 자신의 데이터(생년월일시)를 이미 명확히 인지하고 있는 도메인에서는, 마우스를 여러 번 클릭하는 것보다 키보드 직접 입력이 압도적으로 빠르고 정확한 UX임을 깨달았습니다. 겉보기에 화려한 UI보다, '입력되는 데이터의 특성'을 가장 먼저 이해하고 인터페이스를 설계해야 함을 배웠습니다.

---

## 🔧 개선 #6. 사주팔자 계산 고정화 — AI 즉흥 추론 제거 및 백엔드 수학적 계산 주입

### 🔴 문제
프롬프트 고도화(개선 #4) 이후에도 동일한 생년월일로 반복 요청 시 **연주·월주·일주·시주(사주팔자 8글자)가 매번 달라지는 현상**이 확인되었습니다.

* **일주 불일치:** 동일한 생년월일(예: 2001-03-02)로 두 번 요청했을 때 일주가 甲戌로 나왔다가 다른 간지로 바뀌는 등 명리학적 신뢰성이 훼손되었습니다.
* **근본적 구조 문제:** AI가 사주를 "추론"하는 구조 자체가 문제였습니다. 사주팔자는 수학적으로 정해지는 고정값임에도 불구하고, 매 요청마다 LLM이 즉흥적으로 계산을 시도하여 오류가 발생했습니다.

---

### 🔍 원인
`build_prompt()`가 생년월일을 텍스트로만 전달하고, 실제 연주·월주·일주·시주 계산은 **AI에게 일임**하고 있었습니다. LLM은 명리학 계산 전문 엔진이 아니므로, 특히 절기 기준 월주 계산이나 입춘 전후 연도 처리 같은 엣지 케이스에서 오류가 빈번하게 발생합니다.

---

### 🛠️ 해결

백엔드에서 사주팔자를 수학적으로 계산하여 고정값으로 프롬프트에 주입하는 방식으로 구조를 변경했습니다. **AI는 계산을 하지 않고 해석만 담당**합니다.

**① `calc_saju()` 모듈 구현 — JDN 기반 60갑자 순환 계산**

```python
_BASE_DATE  = date(1900, 1, 1)
_BASE_INDEX = 20  # 1900-01-01 = 甲申 검증 기준값

def calc_saju(b_year, b_month, b_day, birth_hour=None):
    # 일주 — JDN diff 기반 60갑자 고정 계산
    diff    = (date(b_year, b_month, b_day) - _BASE_DATE).days
    day_idx = (_BASE_INDEX + diff) % 60

    # 연주 — 입춘(2/4) 이전이면 전년도 사주 연도 적용
    sy = b_year - 1 if (b_month, b_day) < (2, 4) else b_year

    # 월주 — 절기 기준 월지 + 연간 기반 월간 계산
    # 시주 — 생시 기준 시지 + 일간 기반 시간 계산
    ...
```

**② `today_iljin()` 함수 구현**

```python
def today_iljin():
    """오늘 날짜의 일진을 자동 계산하여 반환한다."""
    diff = (date.today() - _BASE_DATE).days
    idx  = (_BASE_INDEX + diff) % 60
    ...
```

**③ 프롬프트에 `[사주팔자 확정값]` 블록 주입**

```
[사주팔자 확정값] ⚠️ 아래 값은 수학적으로 계산된 고정값입니다.
절대 변경하거나 재계산하지 말고, 이 값 그대로 해석에 사용하세요.
- 연주(年柱): 辛巳(신사, 金)
- 월주(月柱): 庚寅(경인, 金)
- 일주(日柱): 甲戌(갑술, 木)  ← 일간(日干): 甲(갑, 木)
- 시주(時柱): 戊辰(무진, 土)
- 오늘 일진: 乙未(을미, 木)
```

**④ `/api/fortune` 라우트 흐름 변경**

```python
# 변경 전
prompt = build_prompt(name, birthday, role, birth_time)

# 변경 후
saju   = calc_saju(b_year, b_month, b_day, birth_hour=b_hour)
prompt = build_prompt(name, birthday, role, birth_time, saju=saju)
```

---

### 📊 결과

| 항목 | 개선 전 | 개선 후 |
| :--- | :--- | :--- |
| 사주팔자 계산 주체 | AI (LLM 즉흥 추론) | 백엔드 (`calc_saju()` 수학적 계산) |
| 동일 생년월일 재요청 시 | 일주 등 간지가 달라질 수 있음 | 항상 동일한 8글자 보장 |
| 절기·입춘 엣지 케이스 처리 | AI 추론에 의존 → 오류 빈번 | 알고리즘으로 정확 처리 |
| 오늘 일진 반영 | AI가 날짜를 보고 추론 | `today_iljin()`으로 고정 계산 후 주입 |
| AI 역할 | 계산 + 해석 | 해석만 담당 |

**검증 결과 (2001-03-02 08:11)**

| 주 | 계산 결과 |
| :---: | :---: |
| 연주 | 辛巳 (신사) |
| 월주 | 庚寅 (경인) |
| 일주 | **甲戌 (갑술)** |
| 시주 | 戊辰 (무진) |

동일 입력값으로 반복 호출 시 매번 동일한 결과 반환 확인 ✅

#### 💡 교훈
> AI에게 "알아서 계산해"라고 맡겨서는 안 되는 영역이 있다는 것을 체득했습니다. 수학적으로 단일 정답이 존재하는 계산(사주팔자 간지, 날짜 연산 등)은 백엔드 코드로 고정하고, AI는 그 결과를 바탕으로 해석하는 역할에만 집중시켜야 합니다. LLM의 강점은 창의적 언어 생성이지, 정밀 연산이 아닙니다. AI와 코드의 역할 분담을 명확히 할수록 시스템의 신뢰성이 높아진다는 원칙을 이번 개선을 통해 확인했습니다.

---

## 📋 개선 이력 요약
| # | 문제 | 원인 | 해결 | 개선 효과 |
| :---: | :--- | :--- | :--- | :---: |
| 1 | DB 응답 지연 (p90 802ms) | 매 요청마다 커넥션 생성 | DBUtils 커넥션 풀 도입 | p90 802ms → 403ms (-50%) |
| 2 | StatefulSet 재배치 지연 (약 20분) | StatefulSet 자동 재배치 미지원 | Ansible Playbook 태스크 추가 | 수동 개입 → 자동화 (56초) |
| 3 | 노드 장애 시 수동 DNS 변경 필요 | NodePort 고정 IP 구조 | MetalLB 도입 및 VIP 할당 | 수동 개입 → VIP 자동 라우팅 |
| 4 | 사주풀이 품질 한계 (근거 없는 별점, 직군 무관 풀이) | 명리학 분석 기준 없는 프롬프트 구조 | 십신·일주·일진 기반 분석 지침 및 직군별 맞춤 컨텍스트 주입 | 랜덤 생성 → 명리학 근거 기반 풀이 |
| 5 | 태어난 시간 정밀도 부족 (시 단위) | 드롭다운 방식의 구조적 한계 | HH:MM 텍스트 직접 입력 + 실시간 유효성 검사 | 24단계 → 1,440단계 (+60배 정밀도) |
| 6 | 사주팔자 8글자가 요청마다 달라짐 | AI에게 간지 계산을 일임하는 구조 | 백엔드 `calc_saju()` 수학적 계산 후 프롬프트 고정 주입 | AI 즉흥 추론 → 동일 입력 시 항상 동일한 결과 보장 |


---
### 🔗 바로가기
[← 📋 Scenario & Testing (시스템 시나리오 및 검증)](https://github.com/msp-architect-2026/kim-taeseung/wiki/Scenario-and-Testing) | [목록](Home) | [🔥 Troubleshooting (문제 해결 및 회고) →](https://github.com/msp-architect-2026/kim-taeseung/wiki/Troubleshooting)