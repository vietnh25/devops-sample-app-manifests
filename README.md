# devops-sample-app-manifests

Repo GitOps của [devops-sample-app](https://github.com/vietnh25/devops-sample-app).
ArgoCD theo dõi repo này và tự đưa cluster về đúng trạng thái trong Git.

```
merge vào main (repo app)
  └─ workflow Release: build image → GHCR (tag = 12 ký tự đầu SHA)
       └─ commit vào repo này: sửa chart revision + image tag trong apps/<env>.yaml
            └─ ArgoCD thấy commit mới → helm template → apply → chờ Healthy
```

CI không còn quyền gì trên cluster: không kubeconfig, không SSH. Lịch sử deploy chính là `git log` của repo này.

## Cấu trúc
| Đường dẫn | Ai sửa | Nội dung |
|---|---|---|
| `bootstrap/root.yaml` | người, apply tay 1 lần | App-of-apps, trỏ vào `apps/` |
| `apps/project.yaml` | người (PR) | AppProject: chỉ 2 repo này, chỉ namespace `devops-sample-app` |
| `apps/prod.yaml` | CI sửa 3 dòng `# ci:`, còn lại người | Application prod: chart từ repo app ghim theo commit, values từ `envs/prod` |
| `envs/prod/values.yaml` | người (PR) | Ghi đè riêng cho cluster: domain, StorageClass, pull secret |

## Cài đặt lần đầu
Cần cluster có Traefik, metrics-server (và cert-manager nếu bật TLS), giống yêu cầu của `values-prod.yaml`.

```bash
# 1. ArgoCD (bản stable 3.6.x)
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/install.yaml
kubectl -n argocd rollout status deploy/argocd-server
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo

# 2. Cho ArgoCD đọc repo này (repo private). Tạo fine-grained PAT: chỉ repo này, quyền Contents = Read-only
kubectl -n argocd create secret generic repo-manifests \
  --from-literal=type=git \
  --from-literal=url=https://github.com/vietnh25/devops-sample-app-manifests.git \
  --from-literal=username=x-access-token \
  --from-literal=password='<PAT chỉ đọc>'
kubectl -n argocd label secret repo-manifests argocd.argoproj.io/secret-type=repository
#    Repo public thì bỏ qua bước này.

# 3. Secret mật khẩu DB (không bao giờ vào Git)
kubectl create namespace devops-sample-app
kubectl -n devops-sample-app create secret generic devops-sample-app-db \
  --from-literal=POSTGRES_PASSWORD="$(openssl rand -base64 24)"

# 4. Bootstrap: từ đây ArgoCD tự làm hết
kubectl apply -n argocd -f bootstrap/root.yaml
kubectl -n argocd get applications -w
```

Repo app (`vietnh25/devops-sample-app`) đang public nên ArgoCD đọc chart không cần credential.
Image trên GHCR cũng đang public; nếu chuyển private thì tạo Secret `ghcr-pull` và bật `imagePullSecrets` trong `envs/prod/values.yaml`.

## Vận hành hằng ngày
| Việc | Cách làm |
|---|---|
| Deploy bản mới | Merge PR vào `main` của repo app. Không làm gì thêm |
| Xem đang chạy bản nào | `git log -3 -- apps/prod.yaml`, hoặc UI ArgoCD |
| Rollback | `git revert <commit deploy>` ở repo này rồi push, **hoặc** repo app → Actions → Release → Run workflow, `version` = SHA cũ |
| Deploy lại một commit cũ | Như rollback, nhập SHA của commit đó |
| Đổi domain, StorageClass... | PR sửa `envs/prod/values.yaml` |
| Tạm dừng tự deploy | Bỏ `automated:` trong `apps/prod.yaml` (CI vẫn commit tag, ArgoCD chỉ báo OutOfSync) |
| `kubectl edit` tay | Bị selfHeal đưa về Git trong vài phút: sửa trong Git thay vì sửa tay |

## Thêm môi trường (vd. staging)
1. Copy `apps/prod.yaml` → `apps/staging.yaml`: đổi `metadata.name`, `env`, namespace, `values-prod.yaml` → file values phù hợp, `$values/envs/staging/values.yaml`.
2. Tạo `envs/staging/values.yaml`, thêm namespace vào `destinations` của `apps/project.yaml`.
3. Ở repo app, đặt biến Actions `GITOPS_ENVS=staging prod` (CI cập nhật lần lượt các môi trường).
