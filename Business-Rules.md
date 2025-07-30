# Business Rules

## 📦 LOT (로트 관리)

### Core Business Rules

- 로트는 추적 가능한 육류의 최소 단위로, 모든 육류는 반드시 로트 번호를 가져야 한다.
- 로트 번호는 **YYMMDDxxxx** 형식으로 자동 생성되며, 하루에 최대 9999개까지 생성 가능하다.
- **IMPORT** 타입 로트는 수입 주문으로부터 생성되며, **PROCESSED** 타입 로트는 가공 과정에서 생성된다.
- 모든 로트는 현재 수량(`current_quantity`)과 예약 수량(`reserved_quantity`)으로 관리된다.
- 로트의 가용 수량은 **현재 수량 - 예약 수량**으로 계산된다.
- 로트 상태가 **DEPLETED**가 되면 더 이상 판매나 가공에 사용할 수 없다.

### State Transitions

```
INCOMING → QUARANTINE → AVAILABLE → RESERVED/PROCESSING → DEPLETED
```

##

## 🚢 IMPORT (수입 관리)

### Core Business Rules

- 모든 수입 육류는 공급업체로부터 주문을 통해 들어오며, 하나의 수입 주문은 여러 품목을 포함할 수 있다.
- 수입 주문이 도착하면 각 품목별로 고유한 로트가 생성되며, 로트 번호는 도착일 기준으로 생성된다.
- 각 로트는 **원산지, 공급업체, 패커, 생산일자** 등의 정보를 반드시 포함해야 한다.
- 수입된 육류는 검역 과정을 거쳐야 하며, 검역 통과 전까지는 **QUARANTINE** 상태로 관리된다.
- 검역 통과 후 로트 상태는 **AVAILABLE**로 변경되어 판매 가능한 상태가 된다.
- 하나의 수입 주문은 다음 순서로 상태가 변경된다:

### Import Order Status Flow

```
DRAFT → CONFIRMED → SHIPPED → ARRIVED → COMPLETED
```

### Validation Rules

- 수입 주문은 최소 1개 이상의 품목을 포함해야 한다
- 컨테이너 번호와 선박 정보는 SHIPPED 상태에서 필수 입력이다
- 검역 미통과 시 해당 로트는 REJECTED 상태로 변경되며 폐기 처리된다

##

## 🏭 PROCESSING (가공 관리)

### Core Business Rules

- 가공은 **하나의 원재료 로트(IMPORT 타입)**를 **여러 개의 가공품 로트(PROCESSED 타입)**로 변환하는 과정이다.
- 가공 시 반드시 **투입량과 산출량을 측정**하여 수율(yield)을 계산해야 한다.
- 가공된 제품은 새로운 로트 번호를 부여받으며, 원재료 로트와의 관계가 `parent_lot_id`로 추적된다.
- 하나의 가공 주문에서 여러 종류의 제품이 생산될 수 있다.
  - 예: 안심 100kg → 스테이크 45kg + 큐브 35kg + 스크랩 15kg
- 가공품 로트는 원재료 로트의 **원산지, 위생증명서** 등의 정보를 상속받는다.
- **수율 = (총 산출량 ÷ 투입량) × 100**으로 자동 계산된다.

### Processing Order Status Flow

```
PLANNED → IN_PROGRESS → COMPLETED
```

### Validation Rules

- 원재료 로트의 가용 수량이 투입 예정량보다 많아야 한다
- 가공 중인 로트는 다른 용도로 사용할 수 없다
- 수율이 비정상적으로 높거나 낮을 경우 경고 알림이 발생한다

##

## 💰 SALES (판매 관리)

### Core Business Rules

- 고객 주문 시 필요한 수량만큼 특정 로트에서 **할당(allocate)**되며, 이는 재고를 예약하는 개념이다.
- 하나의 판매 주문 항목은 **여러 로트에서 수량을 할당**받을 수 있다 (재고 분산).
- 판매 시 **FIFO(선입선출)** 또는 **FEFO(선만료선출)** 원칙에 따라 로트가 자동 선택된다.
- 고객에게 배송되는 모든 제품은 **로트 번호가 표시**되어 추적 가능해야 한다.
- 피킹 수량이 할당 수량보다 적을 경우, **부분 배송**이 가능하다.

### Sales Order Status Flow

```
DRAFT → CONFIRMED → PICKING → PACKED → SHIPPED → DELIVERED
```

### Allocation Rules

- FIFO: 입고일이 가장 오래된 로트부터 할당
- FEFO: 유통기한이 가장 가까운 로트부터 할당
- 수동 할당 시 사유를 기록해야 한다

### Quantity Management

```
allocated_quantity: 주문 확정 시 예약된 수량
picked_quantity: 실제 창고에서 픽업한 수량
shipped_quantity: 최종 배송된 수량
```

##

## 🏢 WAREHOUSE & INVENTORY (창고 및 재고 관리)

### Core Business Rules

- 창고는 여러 **온도 구역(FROZEN, FRIDGE, ROOM)**으로 구분되며, 각 구역은 적정 온도를 유지해야 한다.
- 모든 로트는 특정 창고의 특정 구역에 위치하며, **상세 위치(랙, 선반)**까지 관리된다.
- 재고 이동 시 **출발지와 도착지**가 명확히 기록되어야 하며, 이동 사유와 담당자가 기록된다.
- 냉동 제품은 **냉동 구역에만**, 냉장 제품은 **냉장 구역에만** 보관되어야 한다.
- 재고 실사 시 시스템 재고와 실제 재고의 차이는 **조정(adjustment)** 기능으로 처리된다.
- 각 창고 구역은 **최대 수용량**이 설정되어 있으며, 초과 입고를 방지한다.

### Temperature Requirements

| Zone Type | Temperature Range | Products       |
| --------- | ----------------- | -------------- |
| FROZEN    | -18°C 이하        | 냉동육         |
| FRIDGE    | 0°C ~ 4°C         | 냉장육         |
| ROOM      | 상온              | 포장재, 부자재 |

### Movement Types

```
IMPORT: 수입 입고
TRANSFER: 창고 간 이동
SALE: 판매 출고
ADJUSTMENT: 재고 조정
DISPOSAL: 폐기
PROCESSING_IN: 가공 투입
PROCESSING_OUT: 가공 산출
```

##

## 👥 EMPLOYEE (직원 관리)

### Core Business Rules

- 모든 시스템 사용자는 **직원으로 등록**되어야 하며, 부서와 직급이 할당된다.
- 직원의 권한은 **소속 부서와 직급**에 따라 결정되며, 접근 가능한 기능이 제한된다.
- 모든 데이터 생성 및 수정 시 해당 작업을 수행한 **직원 정보가 자동으로 기록**된다.
- 창고 관리자는 **재고 이동 권한**을, 영업 담당자는 **판매 주문 생성 권한**을 갖는다.
- 관리자급 직원은 **모든 이력 조회 및 보고서 생성 권한**을 갖는다.

### Permission Matrix

| Role     | Import | Warehouse | Processing | Sales | Reports |
| -------- | ------ | --------- | ---------- | ----- | ------- |
| 수입담당 | ✅     | ❌        | ❌         | ❌    | ❌      |
| 창고담당 | ❌     | ✅        | ✅         | ❌    | ❌      |
| 가공담당 | ❌     | ❌        | ✅         | ❌    | ❌      |
| 영업담당 | ❌     | ❌        | ❌         | ✅    | ❌      |
| 관리자   | ✅     | ✅        | ✅         | ✅    | ✅      |

##

## 🔍 TRACEABILITY (이력 추적)

### Core Business Rules

- 모든 로트는 고유 번호를 통해 **원산지부터 최종 고객까지** 완전한 추적이 가능하다.
- **역방향 추적(Backward Traceability)**: 고객이 받은 제품의 로트 번호로 원산지, 공급업체, 수입일자를 추적할 수 있다.
- **정방향 추적(Forward Traceability)**: 특정 수입 로트가 어떤 고객들에게 배송되었는지 추적할 수 있다.
- 가공품의 경우 **부모 로트를 통해 원재료 정보를 상속**받아 추적 가능하다.
- 모든 재고 이동은 `inventory_movement` 테이블에 기록되어 **완전한 이동 경로**를 제공한다.
- 식품 안전 사고 발생 시 영향받은 모든 로트와 고객을 **5분 이내**에 파악할 수 있다.

### Traceability Requirements

- 모든 거래는 timestamp와 함께 기록된다
- 수정 불가능한 감사 로그를 유지한다
- 삭제는 논리적 삭제(soft delete)만 허용된다
- 이력 추적 증명서는 정부 규정 양식을 준수한다

### Critical Time Limits

| Action         | Maximum Time |
| -------------- | ------------ |
| 역방향 추적    | 5분          |
| 정방향 추적    | 5분          |
| 리콜 영향 분석 | 10분         |
| 증명서 발행    | 1분          |

##

## 🚨 Exception Handling Rules

### Insufficient Inventory

- 할당 시도 시 가용 재고가 부족하면 오류 메시지와 함께 가용 수량을 표시한다
- 대체 가능한 로트를 자동으로 추천한다
- 부분 배송 옵션을 제공한다

### Temperature Excursion

- 설정 온도를 벗어나면 즉시 알림이 발송된다
- 영향받은 로트는 자동으로 'HOLD' 상태가 된다
- 품질 검사 후 상태를 업데이트한다

### Document Expiry

- 만료 30일 전부터 경고 알림이 발생한다
- 만료된 문서가 있는 로트는 판매가 차단된다
- 갱신된 문서 업로드 시 자동으로 상태가 복구된다

##

## 📋 Data Integrity Rules

### Lot Number Generation

```java
public String generateLotNumber() {
    String datePrefix = DateTimeFormatter.ofPattern("yyMMdd").format(LocalDate.now());
    int sequence = getNextSequence(datePrefix);
    return String.format("%s%04d", datePrefix, sequence);
}
```

### Quantity Validation

- 모든 수량은 0 이상이어야 한다
- 소수점 2자리까지 허용된다
- 예약 수량은 현재 수량을 초과할 수 없다

### Status Transition Validation

- 상태 변경은 정의된 플로우를 따라야 한다
- 역방향 상태 변경은 특별한 권한이 필요하다
- 모든 상태 변경은 로그에 기록된다
