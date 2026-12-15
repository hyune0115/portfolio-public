# kubectl apply 후 imagePullSecrets가 Live 스펙에 잔존해 발생한 이미지 풀 인증 오류

## 1. 배경

### 가. 추진 배경

1) Kubernetes(CRI-O 런타임) 기반 고객사 환경에서 내부 컨테이너 레지스트리(무인증·익명 Pull 허용)를 연동해 다수의 마이크로서비스 파드를 운영
2) 레지스트리 접속 자격증명이 변경되면서, 기존 `imagePullSecrets`(구 자격증명 포함)를 고객사 전체 프로젝트에서 일괄 제거하기로 하고 `kubectl apply`로 재배포하는 과정에서 장애 발생

### 나. 증상

1) 호스트 노드에서 `crictl pull`은 정상 다운로드되나, 파드 생성 시 `ImagePullBackOff` 및 `authentication required` 오류 발생
2) `kubectl apply`는 에러 없이 성공했으나, Live 스펙에는 제거했던 `imagePullSecrets`가 그대로 남아 있음

### 다. 원인 (추정)

1) `apply`(3-Way Merge `PATCH`)가 매니페스트에서 제거한 `imagePullSecrets` 리스트 필드를 Live 스펙에서 삭제하지 못하고 잔존시킨 것으로 추정
2) 잔존한 `imagePullSecrets`의 Secret에는 변경 전 구 자격증명이 들어 있었고, 무인증 레지스트리임에도 kubelet이 이를 실어 풀을 요청해 레지스트리가 거부한 것으로 추정
3) 일괄 제거 과정에서 일부 프로젝트의 제거가 누락되었을 가능성도 있으나 확정하지 못함
4) `last-applied-configuration`까지는 확인하지 못했고, `replace`(`PUT` 전체 교체)로 해결된 점에서 역으로 추정한 원인

## 2. 원인 좁혀가기

| 순서 | 가설 | 검증·조치 | 결과 |
|---|---|---|---|
| 1 | ServiceAccount 또는 MutatingWebhook이 `imagePullSecrets`를 강제 주입 | SA, `mutatingwebhookconfigurations`, kubelet Credential Provider 점검 | 개입 없음 → 클러스터 전역 주입 가설 배제 |
| 2 | CRI-O 설정(`global_auth_file`, `registries.conf`, `policy.json`) 변조 | `crio config` 및 설정 파일 점검 | 인증 관련 설정 없음 → 런타임 설정 변조 가설 배제 |
| 3 | 로컬 이미지 캐시 착시 또는 레지스트리 권한 변경 | 레지스트리 `/v2/` 응답 확인, `crictl pull`·`rmi --prune` 후 재다운로드 교차 테스트 | 노드·레지스트리 문제가 아닌 파드 스펙 쪽 문제로 좁힘 (캐시 정리는 원인 확인용 테스트) |
| 4 | `apply`의 리스트 필드 제거 한계 | `kubectl apply`(`PATCH`)와 `replace`(`PUT`) 동작 비교 | `apply`는 필드 잔존, `replace`는 해결 → 3-Way Merge의 필드 제거 미반영으로 **추정** |

## 3. 기대효과

### 가. 배포 방식별 적용 기준 정립

1) 같은 `imagePullSecrets` 변경이라도 이미지 태그 변경 여부에 따라 적용 방식이 달라야 함을 규명해, 이후 고객사 업데이트 시 동일 장애를 사전에 피할 수 있는 기준 마련

### 나. 롤링 배포 전략 유지

1) ArgoCD `Replace=true` sync 일괄 적용안은 롤링 배포 전략에 위배되어 배제하고, 단절이 불가피한 경우(이미 풀 에러가 발생 중인 고객사)에만 `replace`를 한정 사용

### 다. AS-IS / TO-BE 비교

| 항목 | AS-IS | TO-BE |
|---|---|---|
| imagePullSecrets 제거 반영 | `kubectl apply`만 사용, Live 스펙에 잔존해도 에러 없이 통과 | 이미지 태그 변경 대상은 ArgoCD sync, 태그 변경이 없는 모듈은 `replace` |
| 풀 에러 발생 중인 고객사 | 별도 기준 없음 | 업데이트 전 `replace`로 선처리 (파드 단절 감수) |
| ArgoCD sync 전략 | 기본 sync | 기본 sync 유지 (`Replace=true`는 롤링 배포 위배로 배제) |

## 4. 조치 흐름

```
STEP 1  crictl pull 정상 vs 파드 ImagePullBackOff(authentication required) 현상 포착
  │
  ▼
STEP 2  SA, Webhook, kubelet 옵션, CRI-O 설정 점검으로 외부 개입 배제
  │
  ▼
STEP 3  레지스트리 응답 확인 및 rmi --prune 교차 테스트로 파드 스펙 문제로 좁힘
  │
  ▼
STEP 4  apply(PATCH) vs replace(PUT) 비교, Live 스펙 잔존 필드 확인 후 해당 고객사 replace로 해결
  │
  ▼
STEP 5  타 고객사 동일 이슈 대비 업데이트 방침 수립
        ├── 태그 미변경 커스텀 모듈: replace
        ├── 기존 서비스 모듈: 태그 변경 후 ArgoCD sync
        └── 풀 에러 발생 중인 고객사: 업데이트 전 replace
```

## 5. 성과

1) 해당 고객사는 `replace`로 이미지 풀 인증 오류 해결
2) 동일 이슈가 관측된 다른 고객사를 위해 롤링 배포를 해치지 않는 업데이트 방식 방침 수립 (방침 수립 단계이며 전 고객사 적용 완료는 아님)

### 역할

1) 단독 수행 — 원인 분석, 업데이트 방침 결정, 해당 고객사 조치까지 본인이 진행

---

## 상세 문서

원인 검증에 사용한 점검 명령, 가설별 세부 결과 등 세부 내용을 포함한 상세 문서는
비공개 리포지토리에 별도 보관 중입니다. 필요 시 요청해주시면 공유드리겠습니다.
