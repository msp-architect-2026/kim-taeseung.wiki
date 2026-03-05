# ⚡ Performance Improvement (성능 개선 기록)

부하 테스트를 통해 발견된 성능 병목을 분석하고, 실제 개선을 적용한 과정과 결과를 기록합니다.

> 각 개선 항목은 **문제 → 원인 → 해결 → 결과** 구조로 작성되었습니다.
> 부하 테스트 전체 과정은 [[📈 Scenario & Testing]](https://github.com/msp-architect-2026/kim-taeseung/wiki/Scenario-and-Testing#부하-테스트-load-testing) 페이지를 참고하세요.

---

## 🔧 개선 #1. DB 커넥션 풀(Connection Pool) 도입

### 🔴 문제

Phase 2 부하 테스트(5차, `/api/login`, 500 VU) 결과, p90 응답시간이 **802ms**로 측정되었습니다.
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

> 성능 병목은 인프라가 아닌 **애플리케이션 레벨의 DB 연결 방식**에 있었습니다.
> 성능 문제 발생 시 인프라 확장보다 **애플리케이션 레벨을 먼저 점검**해야 한다는 것을 실제 부하 테스트를 통해 검증했습니다.

---

## 📋 개선 이력 요약

| # | 문제 | 원인 | 해결 | p90 개선 |
| :---: | :--- | :--- | :--- | :---: |
| 1 | DB 응답 지연 (p90 802ms) | 매 요청마다 커넥션 생성 | DBUtils 커넥션 풀 도입 | 802ms → 403ms (-50%) |
