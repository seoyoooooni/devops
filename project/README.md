# 방명록 DevOps 파이프라인 완주 기록

> 202544025 최서윤 
> 코드 PR 하나 → 자동 검사·빌드 → Git으로 배포 → 모니터링

발표자료: [presentation.pptx](presentation.pptx) · 대본: [script.md](script.md)

## 1. 아키텍처

```
코드 ──PR──▶ GitHub (main 브랜치 보호: PR + CI 통과 필수)
               │
               ▼
        GitHub Actions ── 린트 → 테스트 → 빌드 ──▶ ghcr.io/seoyoooooni/guestbook:<커밋7자리>
               │                                            │
     deployment.yaml image 태그 PR                           │ 이미지 pull
               ▼                                            │
        Argo CD (클러스터 안에서 Git 감시, prune + selfHeal) │
               │ 적용                                       │
┌──────────────▼──────────── Kubernetes (minikube) ─────────▼──────────┐
│  [Service: guestbook, NodePort 30081]                                │
│        │ selector: app=guestbook                                     │
│  [Deployment: guestbook, replicas 3] ── Pod Pod Pod ◀── ConfigMap, Secret │
│        │                                                             │
│  [Service: redis, ClusterIP] ── [Deployment: redis] ── Pod           │
└──────────────────────────────────────────────────────────────────────┘
        ▲                                   │
사용자 ─┘ 브라우저                           ▼ kubectl top (metrics-server)
```

![최종 화면](images/05-6-browser-seoyun-design.png)

## 2. 기술 스택

| 영역 | 도구 | 왜 썼나 |
|---|---|---|
| 앱 | Python/Flask, Redis | 방명록 웹 + 글 저장 (Pod가 지워져도 데이터 유지) |
| 실행 환경 패키징 | Docker, Dockerfile | 내 노트북과 서버에서 같은 환경으로 실행 |
| 여러 컨테이너 | Docker Compose, nginx | 웹·Redis·nginx를 파일 하나로 같이 실행 (7주차) |
| 배포·운영 | Kubernetes (minikube) | 개수 유지, 죽으면 다시 만들기, 롤링 업데이트 |
| CI | GitHub Actions, ruff, unittest | 합치기 전에 자동 검사, 통과하면 이미지 빌드 |
| 레지스트리 | ghcr.io | 커밋 해시 태그로 어떤 코드의 이미지인지 추적 |
| CD | Argo CD (GitOps, Pull 방식) | Git을 기준으로 클러스터를 자동으로 맞춤, 기록은 Git에 |
| 모니터링 | metrics-server (`kubectl top`) | CPU·메모리 확인 |

## 3. 실행 방법 (처음 받는 사람 기준)

```bash
# 1. 클러스터 켜기
minikube start --driver=docker

# 2. 받기
gh repo clone seoyoooooni/devops
cd devops/guestbook

# 3. Secret 만들기 (실제 secret.yaml은 Git에 없음)
cp k8s/secret.yaml.example k8s/secret.yaml
nano k8s/secret.yaml            # CHANGE_ME를 원하는 비밀번호로

# 4. 배포
kubectl apply -f k8s

# 5. 확인: guestbook Pod 3개, redis Pod 1개가 READY 1/1
kubectl get pods
kubectl logs deploy/guestbook | grep Redis    # [INFO] Redis 연결 성공: redis:6379

# 6. 접속
minikube service guestbook
```
위 순서를 새로 clone한 폴더로 따라 해서 Pod 4개 Running, `Redis 연결 성공`까지 확인함 (11/28).

GitOps로 운영할 때: Argo CD 설치 후 3번(Secret)만 직접 apply하고 `kubectl apply -f argocd-application.yaml` (Secret은 Git에 없어서 Argo CD가 만들 수 없음)

## 4. 배포 절차

1. 브랜치에서 코드 수정 → PR → CI(린트·테스트·빌드) 초록✓ (실패하면 머지 버튼이 막힘)
2. 머지 → main CI가 `ghcr.io/seoyoooooni/guestbook:<머지 커밋 7자리>` 게시
3. `guestbook/k8s/deployment.yaml`의 image 태그를 바꾸는 PR (올리기 전 `kubectl apply -f guestbook/k8s --dry-run=server`)
4. 머지 → Argo CD가 감지 → 롤링 업데이트 (새 Pod Ready → 옛 Pod 종료, 중단 없음)
5. 되돌리기: 문제 커밋을 `git revert` 하는 PR (`kubectl rollout undo`는 selfHeal이 다시 되돌림)

사람이 하는 일 = PR 리뷰와 머지, 나머지는 자동. `kubectl apply`·`set image`는 쓰지 않음

## 5. 설정

| ConfigMap 키 | 값 | 설명 |
|---|---|---|
| APP_TITLE | 서윤 | 화면 제목 |
| THEME_COLOR | #9a7b4f (베이지) | 제목·배지·버튼 색 |
| REDIS_HOST / REDIS_PORT | redis / 6379 | Redis Service 이름으로 접속 |

| Secret 키 | 관리 |
|---|---|
| REDIS_PASSWORD | `secret.yaml`은 `.gitignore`, 양식만 `secret.yaml.example`로 공유 |

- Secret은 base64 **인코딩**일 뿐 암호화가 아님 (`base64 -d` 한 줄로 읽힘) → Git에 올리면 안 됨
- 환경 변수는 Pod가 시작될 때 읽음 → ConfigMap만 바꾸면 화면은 그대로, Pod가 새로 떠야 반영

## 6. 설정 바꿔 보기

| # | 바꾼 것 | PR | 결과 |
|---|---|---|---|
| ① | APP_TITLE → 서윤 | #21 | ConfigMap만 바뀌고 Pod는 옛 값 → 새 Pod가 뜨자 반영 |
| ② | replicas 2 → 3 | #23 | Pod 3개. 손으로 10개로 늘려도 6초 만에 3개로 (selfHeal) |
| ③ | NodePort 30080 → 30081 | #26 | `80:30081/TCP` |
| ④ | THEME_COLOR 초록 → 베이지 | #21 | 이미지 재빌드 없이 색 변경 |
| ⑤ | liveness 경로 `/healthzz` → 원복 | #27 → #28 | 404 → 재시작 반복 → `git revert`로 복구 |
| ⑥ | 코드 수정 → 새 이미지 | #18 → #22, #24 → #25 | `7d63707` 제목 CI/CD, `0dfe965` 카드 검정·버튼 흰 글자 |

롤링 업데이트 (PR #22)
```
22:40:46 옛(1/1) 옛(1/1) 새(0/1)
22:40:53 옛(1/1) 옛(Terminating) 새(1/1) 새(0/1)
22:40:59 옛(Terminating) 옛(Terminating) 새(1/1) 새(1/1)
```

CI가 잡는 것 (PR #19, 실험 후 닫음)

| 넣은 실수 | 결과 | 잡은 단계 |
|---|---|---|
| `def broken(:` | `invalid-syntax` | 문법 검사 |
| `print(APP_TITL)` | `F821 Undefined name` | 린트 |
| healthz 200 → 500 | `AssertionError: 500 != 200` | 테스트 |

## 7. 트러블슈팅 기록 (증상 → 확인 → 원인 → 조치 → 결과)

### 실패 1. 배포 PR을 머지했는데 새 이미지로 안 바뀜 (PR #12)
- **증상**: "배포: 6087efd" PR을 머지했는데 앱이 그대로
- **확인**: `git show 8831290`
  ```diff
  -apiVersion: apps/v1
  +apiVersion: apps/6087efd
  ```
- **원인**: image 태그를 바꿔야 하는데 apiVersion 줄을 바꿈. 그리고 image는 처음부터 수업 예제 이미지(`makyraen/inhatc-devops-guestbook:v1`)였음
- **조치**: PR #13
- **결과**: PR #12는 **CI 초록✓**이었음 → CI는 파이썬만 검사하고 k8s YAML은 안 봄

![pr12](images/00-4-pr12-diff.png)

### 실패 2. Argo CD는 Synced/Healthy인데 서비스 접속 불가 (PR #13)
- **증상**: Argo CD 전부 초록, 그런데 브라우저 접속 안 됨
- **확인**
  ```
  $ kubectl get deploy        → redis만 있음, guestbook 없음
  $ kubectl describe svc guestbook | grep Endpoints   → 비어 있음
  $ kubectl apply -f guestbook/k8s/deployment.yaml --dry-run=server
  error: error validating data: kind not set
  ```
- **원인**: PR #13에서 apiVersion을 고치다가 `kind: Deployment` 줄까지 지움 → Argo CD가 Deployment로 인식 못 해서 관리 목록에서 빠짐, `prune: true` 때문에 기존 Deployment도 삭제된 것으로 보임. image 이름도 CI가 안 만드는 `inhatc-devops-guestbook`
- **조치**: PR #15 — `kind` 복구, `image: ghcr.io/seoyoooooni/guestbook:6087efd` (GHCR 패키지 화면에서 이름 확인)
- **결과**: 머지 30초 만에 Pod 2개 Running, Endpoints 2개, `Redis 연결 성공`. Healthy는 "Git에 적힌 것 기준"이라 Git 파일이 틀리면 못 잡음

![argocd-no-deploy](images/00-1-argocd-healthy-no-deploy.png)
![argocd-recovered](images/00-10-argocd-recovered.png)

### 실패 3. `.gitignore` 한 줄 추가했다가 Secret이 올라갈 뻔함 (PR #14)
- **증상**: `.gitignore`에 `.DS_Store`를 추가했더니 `git status`에 `guestbook/k8s/secret.yaml`이 Untracked로 보임
- **확인**: `git diff .gitignore` → `guestbook/k8s/secret.yaml.DS_Store` 한 줄로 붙어 있음 (`\ No newline at end of file`)
- **원인**: 마지막 줄 끝에 줄바꿈이 없는 상태에서 `cat >>`로 이어 써서 두 규칙이 합쳐짐 → 둘 다 깨짐
- **조치**: 줄 분리 후 `echo ".DS_Store" >> .gitignore`, `git check-ignore -v`로 두 규칙 확인
- **결과**: 커밋 전에 `git status`를 본 덕분에 비밀번호 노출을 막음. `git add .` 대신 파일을 지정해서 add

### 실패 4. probe 경로 오타 → 재시작 반복 (PR #27, 일부러 한 실험)
- **증상**: RESTARTS가 계속 증가
- **확인**: `kubectl get events --sort-by=.lastTimestamp | grep -i liveness` → `Liveness probe failed: HTTP probe failed with statuscode: 404`
- **원인**: 없는 경로라 404 → 3번 실패 → 재시작. 문법은 맞아서 CI·dry-run·Argo CD 모두 통과
- **조치**: `git revert` PR #28 (`rollout undo`는 selfHeal이 다시 틀린 값으로 되돌림)
- **결과**: RESTARTS 0, 예전 ReplicaSet(5fbbc9689b)을 재사용

![restarts](images/05-9-probe-restarts.png)

### 실패 5. 모니터링 스택 설치하다 클러스터가 멈춤
- **증상**: `helm install ... kube-prometheus-stack` 중 kubectl이 `TLS handshake timeout`, guestbook Pod도 재시작
- **확인**: `docker stats minikube` → 메모리 3.35GiB / 3.9GiB, CPU 160%
- **원인**: minikube 4GB에 Argo CD + Prometheus + Grafana를 다 올려서 자원 부족
- **조치**: `helm uninstall`, namespace 삭제 → `kubectl top`(metrics-server)으로 모니터링
- **결과**: 복구. 모니터링 도구도 자원을 먹음 → 설치 전에 클러스터 크기 확인

## 8. 모니터링

```
$ kubectl top pods          # 평소            # busybox로 부하 1분 후
guestbook-...-q8skz   6m   32Mi              50m   34Mi
guestbook-...-tjx7g   7m   29Mi              64m   31Mi
guestbook-...-zzwvc   19m  34Mi              59m   35Mi
```
- 부하가 3개 Pod에 고르게 나뉨 (Service 로드밸런싱), CPU limits 500m / 메모리 limits 128Mi까지 여유 → 포화 아님

## 9. 도구별 느낀 점

- **도커/컴포즈**: "내 컴퓨터에선 되는데"를 이미지 하나로 끝냄. 컴포즈로 웹·Redis·nginx를 한 번에 띄우는 건 편했지만 컴퓨터 한 대가 한계
- **쿠버네티스**: Pod를 지워도 새로 생기고, 개수를 손으로 바꿔도 원래대로 돌아옴. "명령"이 아니라 "원하는 상태"를 적는다는 게 처음엔 어색했는데 장애 복구할 때 파일 두 줄만 고치면 돼서 실감함
- **GitHub Actions**: 빨간X가 뜨면 머지 자체가 안 돼서 실수가 main에 못 들어옴. 그런데 초록✓도 파이썬만 본 결과라는 걸 실패 1·2에서 배움
- **Argo CD**: kubectl을 안 쳐도 PR 머지만으로 배포되고 기록이 Git에 남음. 반대로 Git에 틀린 게 올라가면 그것도 그대로 배포되고 초록불이 뜸

## 10. 다시 한다면 무엇을 먼저?

1. 배포 PR 올리기 전에 `kubectl apply --dry-run=server`를 습관으로 (더 나아가 CI에 매니페스트 검사 추가)
2. 이미지 이름·태그는 직접 치지 않고 GHCR 패키지 화면에서 복사
3. 막힐 때마다 바로 기록 (이번엔 git log로 거꾸로 찾아야 했음)
4. 클러스터 자원부터 확인하고 도구 설치

## 부록: PR 목록

| PR | 내용 |
|---|---|
| #14 | .DS_Store, __pycache__ Git 추적 제외 |
| #15 | 장애 복구: kind 복구, 이미지 이름 수정 |
| #16 | secret.yaml.example 추가 |
| #17 | hello ConfigMap 삭제 (prune) |
| #18 | 제목 CI/CD (코드) |
| #19 | CI 빨간X 실험 (닫음) |
| #20 | week12 README |
| #21 | APP_TITLE·THEME_COLOR |
| #22 | 배포 7d63707 |
| #23 | replicas 3 |
| #24 | 디자인: 카드 검정, 버튼 흰 글자 (코드) |
| #25 | 배포 0dfe965 |
| #26 | NodePort 30081 |
| #27 | probe 경로 일부러 틀림 |
| #28 | #27 revert |
| #29 | week10·11 README |
| #30 | week13 README |

터미널 기록: [logs/](logs/)
