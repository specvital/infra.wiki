# test_status 필드 설계 의사결정 문서

## 📋 개요

`test_status`는 모든 언어/프레임워크에서 테스트 실행 동작을 나타내는 핵심 필드입니다. 이 문서는 5개의 ENUM 값과 modifier 필드로 구성된 최종 설계안의 의사결정 배경과 근거를 기록합니다.

## 🎯 설계 목표

- **범용성**: JavaScript, Python, Go, Ruby 등 모든 테스트 프레임워크 지원
- **영속성**: DB 마이그레이션 비용 최소화 (히스토리 데이터 누적 시 변경 어려움)
- **확장성**: 새로운 프레임워크 추가 시 스키마 변경 없이 대응
- **명확성**: 실행 동작에 영향을 주는 상태만 포함

## 🔍 설계 원칙

### Status vs Attribute 구분

| 구분 | 정의 | 예시 |
|------|------|------|
| **Status** | 테스트 실행 동작에 직접 영향 | active, skipped, xfail |
| **Attribute** | 분류를 위한 메타데이터 | slow, flaky, smoke, integration |

**원칙**: `test_status` 필드는 실행 동작에 영향을 주는 것만 포함

### First Principles 기반 분류

모든 테스트 프레임워크에 적용 가능한 근본적 질문:

1. **이 테스트가 실행되는가?** → YES / NO
2. **실행 시 예상 결과는?** → 성공 / 실패
3. **미실행 시 이유는?** → 의도적 제외 / 미구현

## ✅ 최종 설계: 5가지 ENUM 값

| Status | 실행 여부 | 예상 결과 | CI 동작 | 설명 |
|--------|----------|----------|---------|------|
| `active` | ✅ 실행 | 성공 | 실패 시 빌드 실패 | 정상 테스트 |
| `skipped` | ⛔ 미실행 | - | 카운트만 집계 | 의도적으로 제외된 테스트 |
| `todo` | ⛔ 미실행 | - | 카운트만 집계 | 아직 구현되지 않음 |
| `focused` | ✅ 실행 | 성공 | ⚠️ 경고 발생 | 디버깅용 .only |
| `xfail` | ✅ 실행 | 실패 | 성공 시 XPASS 경고 | 알려진 버그/예상된 실패 |

### 의미 분류 체계

```
┌─────────────────────────────────────────────────────────┐
│              테스트 실행 동작 (Test Execution)            │
├─────────────────────────────────────────────────────────┤
│  [실행됨]                      [실행 안 됨]                │
│  ├── active (성공 기대)        ├── skipped (의도적 제외)  │
│  ├── focused (디버깅 중)       └── todo (미구현)          │
│  └── xfail (실패 기대)                                    │
└─────────────────────────────────────────────────────────┘
```

## 💡 modifier 필드 추가 이유

| 목적 | 설명 | 예시 |
|------|------|------|
| **원본 보존** | 프레임워크별 원본 표현식 저장 | `test.skip()` → modifier: "skip" |
| **세부 구분** | 같은 status 내 세밀한 분류 | skipped: "fixme" vs "skip" |
| **무한 확장** | ENUM 변경 없이 새로운 마커 지원 | 신규 프레임워크의 "wip" 즉시 지원 |
| **분석 데이터** | "어떤 modifier가 가장 많이 쓰이나?" 통계 | 사용 빈도 분석 가능 |

### 프레임워크 매핑 예시

**JavaScript/TypeScript**:
- `test()`, `it()` → active
- `test.skip()`, `xit()` → skipped, modifier: "skip"
- `test.todo()` → todo, modifier: "todo"
- `test.only()`, `fit()` → focused, modifier: "only"
- `test.failing()` (AVA) → xfail, modifier: "failing"

**Python (pytest)**:
- `def test_*()` → active
- `@pytest.mark.skip` → skipped, modifier: "skip"
- `@pytest.mark.xfail` → xfail, modifier: "xfail"

**Ruby (RSpec)**:
- `it "test"` → active
- `skip`, `xit` → skipped, modifier: "skip"
- `pending` → xfail, modifier: "pending"
- `fit`, `fdescribe` → focused, modifier: "focus"

## 🔄 확장성 검증

### 시나리오: 새로운 프레임워크에서 `wip` 상태 도입

**기존 방식 (ENUM만 사용)**:
1. ❌ DB 마이그레이션 필요
2. ❌ 모든 서비스 재배포 필요
3. ❌ 다운타임 발생 가능

**현재 설계 (status + modifier)**:
```go
case "wip":
    return TestStatusTodo, "wip"
```
- ✅ DB 스키마 변경 불필요
- ✅ 코드 수정만으로 즉시 지원
- ✅ 기존 데이터 영향 없음

### 10년 이상 유효한 설계인 이유

1. **보편적 분류**: 5가지 상태는 모든 테스트의 근본적 실행 동작을 표현
2. **무제한 확장**: modifier 필드로 프레임워크별 특수 케이스 무한 지원
3. **마이그레이션 제로**: 새 프레임워크 추가 시 ENUM 변경 불필요

## ⚠️ 중요 제약사항

- **Status 필드 순수성**: 실행 동작과 무관한 속성(slow, flaky 등)은 별도 필드로 관리
- **히스토리 보존**: 수백만 건의 테스트 실행 이력이 쌓이면 마이그레이션 비용 급증
- **다중 소비자**: Web 대시보드, CLI, IDE 플러그인, GitHub Actions 등 모두 영향받음

## 📝 의사결정 요약

- **선택한 설계**: 5개 ENUM + modifier 필드
- **핵심 근거**: First Principles 기반 분류 + 무한 확장성
- **거부한 대안**: ENUM만 사용 (확장성 부족), 문자열 자유 입력 (일관성 부족)
- **적용 범위**: 모든 언어/프레임워크의 테스트 실행 동작
- **장기 유효성**: 10년 이상 스키마 변경 없이 사용 가능

---

**문서 작성일**: 2025-12-09
**의사결정 주체**: SpecVital 설계팀
**문서 목적**: 기술/비즈니스 의사결정 아카이브
