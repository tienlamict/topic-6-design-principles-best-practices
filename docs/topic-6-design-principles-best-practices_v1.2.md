# Topic 6 — Design Principles & Best Practices cho Operator mới

> **Trọng tâm:** Tổng hợp các nguyên tắc thiết kế để đưa ra đề xuất Operator riêng. Đây là topic "meta" — kết hợp kiến thức từ các topic 2, 3, 4, 5, đồng thời rút ra checklist nguyên tắc + requirement template làm cơ sở trực tiếp cho phần design proposal ở Phần IV của luận văn.

---

## 1. Coverage Map

| File | Mức độ liên quan | Đóng góp chính cho Topic 6 |
|------|-----------------|----------------------------|
| `07_Best_practices_for_building_Kubernetes_Operators_and_stateful_apps.md` (Google Cloud, **19/10/2018**) | ⭐⭐⭐ Trung tâm | 5 nguyên tắc: one-per-app, dùng SDK/Kubebuilder, declarative APIs, multiple controllers, async sync loops; 3 best practices về monitoring/logging |
| `05_k8s-kubebuilder-best-practices.md` | ⭐⭐⭐ Trung tâm | Idempotent reconciliation, K8s API conventions, Status Conditions, single-Kind-per-controller, K8s logging conventions |
| `02_CNCF_Operator_WhitePaper.pdf` (**2021**) | ⭐⭐⭐ Trung tâm | Requirement Analysis 4 bước, Operator scopes, Security (2 perspectives), framework comparison, Operator Lifecycle Management, Successful Patterns, Emerging Patterns |
| `01_case-study-from-Kuaishou.md` | ⭐⭐ Cao (validate) | Bằng chứng thực tế cho layered design, hierarchical CRD, multi-controller pattern |
| `08_Resource_Utilization_Boost_-_Large-Scale_Redis_Migration_from_Bare_Metal_to_Kubernetes.md` | ⭐⭐ Cao (validate) | P10K design lessons: Prepare/Commit phases, functional programming idempotency, async heavy operations |
| `06_Understanding_and_Implementing_the_Reconciliation_Loop_Pattern.md` | ⭐⭐ Cao (kỹ thuật) | Idempotency rationale, owner references, return values cho async pattern |
| `09_How_do_Kubernetes_Operators_Handle_Concurrency_.md` | ⭐ Bổ trợ | Workqueue stingy property — nền tảng cho idempotency |
| `04_k8s-ha-database-api.md` | ⭐ Bổ trợ | Ví dụ thực tiễn về compartmentalization (InstanceSet làm 1 layer riêng) |
| `10_Rearchitecting_Kubernetes_for_the_Edge.md` | — | Không trực tiếp về design principles |
| `03_*` (Raft / Redis spec) | — | Không liên quan |

⚠️ **Cảnh báo về độ cũ của nguồn:** Nguồn trung tâm nhất về architecture principles ([`07`]) là bài blog năm **2018**; whitepaper CNCF là **2021**. Khi trích trong luận văn cần: (a) ghi rõ năm, (b) đối chiếu với tài liệu Kubebuilder/controller-runtime hiện hành để phát hiện phần đã lỗi thời (xem §12 — ví dụ điển hình là `kube-rbac-proxy`).

---

## 2. Định nghĩa & mục đích

### 2.1. Design Principles là gì?

Design Principles cho Kubernetes Operator là tập hợp các nguyên tắc kiến trúc và quy ước phát triển nhằm đảm bảo operator: (i) tích hợp tốt với hệ sinh thái Kubernetes, (ii) dễ bảo trì và mở rộng, (iii) chịu lỗi tốt trong môi trường phân tán, và (iv) an toàn về mặt bảo mật. Các nguyên tắc này được tích lũy từ kinh nghiệm cộng đồng và công bố qua Google Cloud blog [`07`, 2018], Kubebuilder docs [`05`], và CNCF Operator Whitepaper [`02`, 2021].

### 2.2. Tại sao cần một bộ nguyên tắc thống nhất?

CNCF Whitepaper [`02`, §Designing Operators, p.26] nhấn mạnh rằng cần một requirement analysis toàn diện để xác định yêu cầu và điều kiện của Operator, và rằng requirement analysis có tính quyết định tới thành bại của Operator. Một operator được thiết kế tuỳ tiện sẽ dẫn đến: (a) khó tích hợp với tooling chuẩn của K8s (kubectl, monitoring), (b) bottleneck do design sai (xem case Kuaishou P10K [`08`]), (c) khó audit/secure (xem [`02`, §Security]).

### 2.3. Mục tiêu của Topic 6 trong luận văn

Topic 6 đóng vai trò **"meta-topic"** — không phân tích một giải pháp cụ thể mà tổng hợp framework đánh giá để: (1) làm tiêu chí chấm điểm các operator hiện có (Spotahome, OpsTree, KubeBlocks), (2) làm checklist thiết kế cho operator đề xuất ở Phần IV.

---

## 3. Cơ chế hoạt động — các nhóm nguyên tắc

Các nguyên tắc chia thành **6 nhóm**, tương ứng 6 góc nhìn về một operator.

### 3.1. Nhóm A — Architecture Principles

#### A1–A5: Từ Google Cloud [`07`, 2018]

- **A1. Develop one Operator per application** — Một operator chỉ nên quản lý một application duy nhất. Ví dụ kinh điển [`07`, §1]: Airflow dùng MySQL + Redis → cần **3 operator riêng biệt**. Lý do: tách biệt domain expertise. CNCF [`02`, p.23] xác nhận lại bằng ví dụ PodTato Head (4 service + 1 database → 5 operator).
- **A2. Use an SDK like Kubebuilder** — Google [`07`, §2] khuyến nghị dùng SDK để không phải học chi tiết low-level của các thư viện Kubernetes. CNCF [`02`, p.29] nhắc lại cùng ý ("Use a framework like Operator-SDK…") và bổ sung lý do: tiết kiệm scaffolding + có sẵn bộ tooling cho development/testing. → Đây chính là nguyên tắc dẫn tới quyết định chọn Kubebuilder ở Phần IV (xem §7.1).
- **A3. Use declarative APIs** — Người dùng chỉ khai báo *desired state*, operator tự xác định các bước thực thi [`07`, §3]. Tương phản với imperative API (user phải liệt kê thứ tự các bước). Đồng nhất với triết lý nguyên thuỷ của Kubernetes API.
- **A4. Compartmentalize features via multiple controllers** — Mỗi feature lớn (scaling, backup, restore, monitoring) do một controller chuyên biệt phụ trách [`07`, §4]. Google nhấn mạnh mỗi controller nên tương ứng một CRD cụ thể để phạm vi trách nhiệm rõ ràng. Đây là Single Responsibility Principle ở cấp độ K8s controller.
- **A5. Use asynchronous sync loops** — Khi gặp lỗi, controller phải *return ngay lập tức* và để workqueue lên lịch retry, **không** block bằng cách poll cho đến khi thành công [`07`, §5]. Long-running operations (backup, migration) cũng phải async — controller quay lại "ngủ" và kiểm tra lại sau.

#### A6–A9: Từ CNCF [`02`, §Designing Operators, p.29]

- **A6. Operator phải robust khi bị stop/remove** — Application instance phải tiếp tục chạy bình thường ngay cả khi operator dừng hoặc bị gỡ. Nguyên tắc này phân biệt rõ data plane (Redis pods) và control plane (operator).
- **A7. Backward compatibility** — Operator mới phải luôn hiểu được các resource version cũ đã được tạo trước đó. Quan trọng cho rolling upgrade của bản thân operator.
- **A8. Tận dụng K8s primitives có sẵn** — CNCF khuyến nghị operator nên dùng các primitive built-in như ReplicaSet, Service thay vì tự viết lại; ưu tiên code đã được hiểu rõ và kiểm thử kỹ. → Liên quan trực tiếp tới tranh luận StatefulSet vs InstanceSet ở Topic 4: chọn *không* dùng StatefulSet phải có lý do kỹ thuật rõ ràng vì đang đi ngược nguyên tắc này.
- **A9. Test với test suite mô phỏng failure** — CNCF khuyến nghị kiểm thử operator bằng test suite mô phỏng các failure của Pod, configuration, storage và networking.

### 3.2. Nhóm B — Reconciliation & API Conventions

Từ Kubebuilder Good Practices [`05`]:

- **B1. Idempotency là bắt buộc** — Reconcile có thể chạy nhiều lần với cùng input và phải cho kết quả tương đương [`05`, §Why should reconciliations be idempotent]. Kubebuilder nêu rõ việc viết reconciliation logic theo từng event cụ thể là đi ngược khuyến nghị của operator pattern. Lý do sâu xa: workqueue dedup gộp nhiều event thành một, nên controller không thể giả định "1 event = 1 reconcile". OneUptime [`06`, §Idempotency Is Non-Negotiable] khẳng định độc lập cùng nguyên tắc.
- **B2. Tuân thủ K8s API conventions** — Đảm bảo (i) tương tác mượt với hệ sinh thái, (ii) dễ debug bằng kubectl quen thuộc, (iii) tận dụng tooling sẵn có, (iv) future-proof khi K8s API tiến hoá [`05`].
- **B3. Một controller cho một CRD** — Cụ thể là tránh pattern `install_all_controller.go` [`05`]. Lý do: complexity tăng, scalability bottleneck, vi phạm Single Responsibility, error isolation kém, race condition khi nhiều CR có dependency lẫn nhau. **Nguồn thứ hai:** CNCF [`02`, p.25] có mục riêng "One CRD per Controller" nêu mọi CRD do operator quản lý nên được cài đặt trong một controller duy nhất, vì lý do dễ đọc code và separation of concerns. → Nguyên tắc này có **2 nguồn độc lập**.
- **B4. Adopt Status Conditions theo K8s API conventions** — 4 lợi ích [`05`]: (i) Standardization, (ii) Readability, (iii) Extensibility, (iv) Observability.

### 3.3. Nhóm C — Logging & Observability

- **C1. K8s Logging Conventions** [`05`] — khác hẳn Go conventions thông thường:
  - Bắt đầu bằng chữ hoa, không có dấu chấm cuối câu.
  - Voice chủ động, past tense ("Could not delete" thay vì "Cannot delete").
  - Khi nói về object phải nêu rõ Kind ("Deleted Pod" thay vì "Deleted").
  - Structured logging với key-value pairs.
  - Lý do: log trong K8s được aggregate và parse bởi Fluentd/Loki, hiển thị trên dashboard → cần format nhất quán.
- **C2. Application/node/cluster-level log aggregation** [`07`, Monitoring §1] — log riêng từng container không scalable; cần aggregator (Stackdriver, Elasticsearch, Fluentd, Kibana). Yêu cầu kèm theo: log message phải có prefix định danh application để filter được.
- **C3. Properly label your metrics** [`07`, Monitoring §2] — dùng labels để Prometheus aggregate/query hiệu quả.
- **C4. Expose metrics qua pod endpoints, không qua logs** [`07`, Monitoring §3] — exporter open-source expose HTTP endpoint kiểu Prometheus là pattern chuẩn.
  - **Cập nhật thực thi 2024–2025:** Cả Kubebuilder lẫn Operator SDK đã **ngừng dùng `kube-rbac-proxy`** để bảo vệ metrics endpoint; cơ chế thay thế là authn/authz tích hợp sẵn của controller-runtime (`WithAuthenticationAndAuthorization`). Ngoài ra registry `gcr.io/kubebuilder/` đã ngừng phục vụ. → Mọi scaffold hoặc tài liệu hướng dẫn cũ có `kube-rbac-proxy` đều **không còn dùng được**; cần lưu ý khi khảo sát code của Spotahome/OpsTree ở Phần III (có thể dùng làm tiêu chí "độ cập nhật" khi chấm điểm).

### 3.4. Nhóm D — Security (CNCF [`02`, §Security, p.12–16])

Whitepaper phân tách **2 perspectives**:

1. **Operator Developer** (p.13–14) — với 3 focus area: transparency & documentation, operator scope, vulnerability analysis.
2. **Application Developer / Operator-"Users"** (p.15–16) — góc nhìn người triển khai và vận hành operator.

#### D1–D6: Perspective Operator Developer

- **D1. Operator Scope phải rõ ràng** [`02`, p.14] — 3 loại: Cluster-wide / Namespace / External operator. Cluster-wide thực thi CR trên toàn cluster bất kể namespace; Namespace operator bị "nhốt" trong một namespace (được xem là an toàn hơn về bản chất); External operator quản lý tài nguyên ngoài cluster nên phải làm rõ bản chất kênh giao tiếp ra ngoài. Nếu không công bố thông tin về communication, API tạo ra, trách nhiệm của controller và metric endpoint thì người dùng bị phơi trước nhiều loại tấn công.
- **D2. Transparency & Documentation** [`02`, p.13] — cung cấp threat model diagram, use case dự kiến, documented RBAC scopes, communication ports, API calls available, quy trình security disclosure/incident response, thông tin logging & monitoring endpoint, và công bố các CVE trong quá khứ (CNCF coi việc công khai CVE cũ là dấu hiệu trưởng thành của project chứ không phải điểm trừ).
- **D3. Vulnerability Analysis qua supply chain** [`02`, p.14] — áp dụng CNCF Cloud Native Security Whitepaper, tập trung ở develop và distribute layers (ký image, audit dependency), kèm threat modeling.
- **D4. Secure by Default** [`02`, p.16] — defaults phải an toàn; insecure defaults buộc người dùng phải cấu hình thêm mới an toàn là phản pattern.
- **D5. Operator không nên tự cài operator khác** [`02`, p.25–26] — Lý do CNCF nêu rõ: nếu operator cấp cao tự ship và cài cert-manager/prometheus-operator/postgres-operator ở runtime thì tác giả operator đó phải gánh luôn việc duy trì phiên bản của các dependency và toàn bộ bài toán CRD lifecycle management. Giải pháp đúng là **giao cho package manager giải quyết dependency lúc install** (OLM là một package manager như vậy).
- **D6. Không giả định namespace triển khai** [`02`, p.26] — operator phải hoạt động được ở bất kỳ namespace nào.

#### D7–D9: Perspective Application Developer / User

- **D7. Least privilege RBAC** [`02`, p.15] — chỉ cấp tập quyền tối thiểu; **chỉ dùng ClusterRole khi thực sự bắt buộc**, còn lại cấp quyền cụ thể theo resource/namespace. CNCF cảnh báo rằng các bộ scaffold như Operator SDK sinh ra **RBAC defaults khá rộng** mà developer thường không tinh chỉnh lại. Với operator quản lý tài nguyên ngoài cluster (federated/cross-cluster, cloud resource) phải cấu hình cloud IAM để tránh chiếm quyền tài khoản cloud khi operator bị compromise.
- **D8. Namespace riêng cho operator** [`02`, p.15] — đặt operator ở namespace riêng, tách khỏi namespace của các subordinate resource, để giảm rủi ro khi RBAC ở namespace ứng dụng bị lộ hoặc bị lạm dụng.
- **D9. Cảnh giác "land grab" quyền + review install script** [`02`, p.15–16] — việc một operator xin quyền admin không nhất thiết là ác ý, nhưng luôn là **red flag** (thường là dấu hiệu operator chưa được tinh chỉnh least-privilege, và có thể kéo theo các điểm yếu bảo mật khác). Trước khi chạy install script cần trả lời: script tạo Role/RoleBinding gì, kéo image và YAML từ nguồn thứ ba nào, các repo đó có được maintain không, script có xin `privileged` hay host sharing trong securityContext không. Ngoài ra, nếu tổ chức đã dùng SELinux/AppArmor/seccomp thì nên tự viết cấu hình cho operator — CNCF đánh giá chi phí việc này là không lớn.

> **Ý nghĩa cho luận văn:** D7–D9 chính là bộ tiêu chí có thể dùng để **chấm điểm bảo mật** Spotahome / OpsTree / KubeBlocks ở Phần III (operator xin ClusterRole hay Role? RBAC có được tinh chỉnh hay để nguyên default của scaffold? có tài liệu threat model không?). Đây là chỗ dễ tạo đóng góp riêng nhất.

### 3.5. Nhóm E — Requirement Engineering (CNCF)

Trước khi viết operator, cần làm Requirement Analysis 4 bước [`02`, §Designing Operators, p.27]:

1. **Feasibility Assessment** — tìm lý do hợp lý và có thể giải thích được cho việc dùng Operator; đối chiếu lợi ích của Operator với công sức phải bỏ ra để implement và vận hành nó. Đây là bước **decide-or-not-decide**.
2. **Study existing documentation & interview admins** — thu thập danh sách system check activities, business KPI, SLA, đối chiếu với incident report / bug tracking list. Mục đích: hiểu "Day-2 operations" đang được vận hành thủ công như thế nào.
3. **Describe a concrete scenario** — theo công thức "**who does what, when, how, and why**". Ví dụ điển hình: kịch bản failover.
4. **Describe what the Operator needs to know** — để chạy scenario đó một cách độc lập và giữ application ở trạng thái ổn định.

CNCF nhấn mạnh [`02`, p.26]: mọi requirement phải được **documented, measurable, testable, traceable**, liên hệ được với các requirement đã xác định, và chi tiết đủ để phục vụ system design.

### 3.6. Nhóm F — Lifecycle & Testing

Từ §Operator Lifecycle Management [`02`, p.20–21] và §Designing Operators [`02`, p.29]:

- **F1. Upgrade operator không được ảnh hưởng managed resources** [`02`, p.20] — trong lúc nâng cấp operator, các resource nó đang quản lý phải được giữ nguyên trạng thái và khoẻ mạnh. Hệ quả thiết kế: quá trình upgrade operator không được kích hoạt một đợt rolling-update ngoài ý muốn lên các Redis pod.
- **F2. Upgrade declarative state = versioning CRD** [`02`, p.20] — declarative state chính là API của operator; khi cần thay đổi phải dùng cơ chế CRD version, và version của CRD cũng là chỉ dấu về mức độ ổn định của operator (v1alpha1 → v1beta1 → v1). Gắn trực tiếp với A7 (backward compatibility).
- **F3. Quản lý quan hệ giữa các CRD** [`02`, p.20–21] — khi số lượng Operator & CRD tăng lên, độ phức tạp quản lý tăng theo: xung đột giữa các operator có chức năng chồng lấn (ví dụ hai operator cùng lo ingress), và quan hệ phụ thuộc/luồng dữ liệu giữa các CRD (ví dụ CRD *DB cluster* và CRD *DB backup*). CNCF cho rằng cần một model cụ thể cùng cơ chế policy-based để quản lý, và ghi nhận **KubeVela** và **Crossplane** là các nỗ lực cộng đồng theo hướng compose CRD; KubeVela còn quản lý cả data dependency giữa các custom resource.
- **F4. Failure-simulation testing** [`02`, p.29] — test operator với test suite mô phỏng failure của Pod, configuration, storage, networking (trùng với A9, đặt lại ở đây cho đủ vòng đời).

> **Ý nghĩa cho luận văn:** F2 + F3 rất sát với thiết kế Redis Operator phân tầng (Cluster → Shard/Component → InstanceSet): đây chính là bài toán "quan hệ giữa các CRD" mà CNCF nêu. Nên trích F3 khi biện luận cho lựa chọn CRD hierarchy ở Phần IV.

---

## 4. API / Components / Frameworks

### 4.1. So sánh Operator Frameworks

CNCF [`02`, §Operator Frameworks, p.16–20] và phần "Use the right Tool" [`02`, p.27–28]:

| Framework | Ngôn ngữ | Use case khuyến nghị | Trade-off / Giới hạn |
|-----------|----------|----------------------|----------------------|
| **Operator SDK (Helm)** | YAML/Helm | Đã có Helm chart, không cần capability cao | Đơn giản, nhanh; không hỗ trợ logic phức tạp |
| **Operator SDK (Ansible)** | Ansible | Tương tự Helm, declarative | Tương tự Helm |
| **Operator SDK (Go) / Kubebuilder** | Go | Cần feature phức tạp, cần flexibility | Effort lớn hơn, đổi lại full power |
| **Kopf** | Python | Operator ad-hoc (here-and-now, one-time, non-generalisable); tổ chức chuyên Python 3.7+ | Ít code generation và tooling hơn Kubebuilder |
| **Metacontroller** | Bất kỳ (qua webhook) | Lambda-style controller, không muốn lo boilerplate | Giới hạn chính thức [`02`, p.19]: chỉ implement được một số pattern nhất định; kiến trúc hiện tại phụ thuộc vào **một metacontroller duy nhất trong cluster**; **không nhận biết external state** — chỉ dựa hoàn toàn vào cluster state. *(Suy luận thêm, không có trong nguồn: mỗi lần sync là một webhook call nên có chi phí latency.)* |
| **Bare programming language** | Java/… | Khi không có framework cho ngôn ngữ tổ chức đang dùng | Nhiều boilerplate, dễ sai |

CNCF chốt lại trong "Use the right programming language" [`02`, p.28–29]: **Operator viết bằng Go phổ biến hơn hẳn**, vì (i) Kubernetes viết bằng Go nên thư viện client được tối ưu, (ii) Operator SDK — với Kubebuilder nhúng bên trong ("Operator SDK with embedded Kubebuilder", p.29) — hỗ trợ Go out-of-the-box, tiết kiệm scaffolding và cho code generation miễn phí.

### 4.2. Operator Lifecycle Management

Whitepaper nói về OLM ở **ba chỗ khác nhau**, cần phân biệt:

| Vị trí | Nội dung |
|--------|----------|
| §Operator Frameworks → CNCF Operator Framework, **p.16–17** | Mô tả OLM như một thành phần của Operator Framework, với 5 capability |
| §Operator Lifecycle Management, **p.20–21** | Vòng đời của **bản thân operator**: upgrade operator, upgrade declarative state (CRD versioning), quản lý quan hệ giữa các CRD (xem Nhóm F, §3.6) |
| §Emerging Patterns, **p.30** | OLM như một **pattern tương lai** (xem §4.3) |

Năm capability của OLM [`02`, p.17]:

- **Continuous over-the-Air Updates & Catalogs of Operators** — cơ chế publish và nguồn cập nhật.
- **Dependency Model** — operator có thể phụ thuộc vào cluster feature hoặc vào operator khác.
- **Discoverability** — cho tenant ít đặc quyền, vốn thường không list được CRD hay không thấy operator cài ở namespace khác.
- **Cluster Stability** — tránh xung đột runtime giữa các operator trên cluster multi-tenant, đồng thời tôn trọng bản chất global của CRD cùng các vấn đề tinh tế của CRD versioning/conversion.
- **Declarative UI controls** — cho phép console sinh giao diện phong phú cho người dùng cuối.

### 4.3. Emerging Patterns

§"Emerging Patterns of the Future" [`02`, p.30] liệt kê **2** pattern:

- **Operator Lifecycle Management (như một pattern)** — khi operator ngày càng phức tạp, có versioning và controller phân tán, nảy sinh nhu cầu quản lý và minh bạch hoá operator cùng resource của chúng. Pattern này hỗ trợ tái sử dụng operator thông qua discoverability, tối thiểu hoá dependency và declarative UI controls; đồng thời việc duy trì vòng đời trong cluster cho phép lặp, thử nghiệm và kiểm thử hành vi mới.
- **Policy-Aware Operators** — phần lớn operator hiện có tập RBAC **tĩnh**; hướng đang được phát triển là cấp quyền **động theo hành vi** mà operator cần thực hiện, ví dụ nâng quyền tạm thời để tạo trực tiếp một resource hoặc để yêu cầu nạp một CRD vào API server. Tương lai xa hơn là để policy engine điều khiển authorization của operator. CNCF dẫn KubePlus và OAM làm tiền lệ.

**Operator of Operators (Meta-operator)** — thuộc §**Successful Patterns** [`02`, p.23–25], **không phải** Emerging Pattern. Có 2 biến thể:

1. Meta operator định nghĩa CRD cho toàn bộ stack, rồi tự tạo custom resource cho từng component — mỗi component lại do một operator riêng quản lý.
2. Higher-level workload operator **phụ thuộc** vào các operator general-purpose sẵn có (cert-manager, prometheus-operator, postgres-operator). Trong trường hợp này operator cấp cao **không được** tự ship và cài các dependency đó lúc runtime (xem D5) — phải để package manager (OLM) xử lý dependency resolution lúc install.

Động lực của pattern: giảm gánh nặng nhận thức khi phải quản lý nhiều operator bất đồng bộ cùng thay đổi resource, và đảm bảo tính liên tục giữa các release version; một CRD duy nhất diễn đạt được desired state của cả stack.

### 4.4. Mapping principles → bằng chứng từ Kuaishou

| Principle | Implementation tại Kuaishou |
|-----------|------------------------------|
| A1 (One per app) | Có Redis Operator riêng, không gộp với MySQL/etc. [`01`] |
| A4 (Compartmentalize) | Layered CRD: Cluster → Component → InstanceSet, mỗi layer 1 controller [`01`] |
| A5 (Async sync loops) | Heavy operations được async hoá ở Prepare phase [`08`] |
| A8 (Tận dụng primitive) | *Ngoại lệ có chủ đích:* Kuaishou/KubeBlocks **thay** StatefulSet bằng InstanceSet — cần lập luận kỹ ở Phần IV vì đi ngược A8 [`04`, `08`] |
| B1 (Idempotency) | Cách tiếp cận "functional programming", Prepare function tất định, Commit idempotent [`08`] |
| B3 (One CRD per controller) | Tách InstanceSet Ctrl ở member cluster, Cluster/Component Ctrl ở federation [`01`] |
| F3 (Quan hệ giữa CRD) | Hierarchy Cluster → Component → InstanceSet chính là lời giải cho bài toán CRD dependency [`01`] |

→ Suy luận: **bộ nguyên tắc Topic 6 không phải lý thuyết suông** — Kuaishou đã áp dụng và xác nhận ở quy mô 10K pods. Riêng A8 là chỗ Kuaishou *đi ngược* nguyên tắc — điểm này cần biện luận cẩn thận, không nên trích như bằng chứng ủng hộ.

---

## 5. Edge cases / Failure modes (khi vi phạm nguyên tắc)

| Vi phạm | Hậu quả thực tế |
|---------|-----------------|
| **B1 (idempotency)** | Resource bị kẹt và cần can thiệp thủ công [`05`]; race condition giữa các lần reconcile do workqueue gộp event |
| **B3 (một controller ôm nhiều CRD)** | Bottleneck hiệu năng, lỗi ở 1 CR ảnh hưởng tất cả [`05`]; khó scale, khó test. Đối chiếu Kuaishou: nếu KubeBlocks là monolithic thì không thể tách federation/member [`01`] |
| **A5 (asynchronous sync loops)** | Workqueue bị block, các CR khác không được xử lý kịp; có thể gây timeout cascade |
| **A1 (gộp nhiều app)** | Domain expertise bị pha trộn, code khó maintain |
| **A6 (operator dừng → app chết)** | Control plane trở thành SPOF của data plane — với Redis production là không chấp nhận được |
| **A7 / F2 (backward compatibility, CRD versioning)** | Upgrade operator làm hỏng CR đang tồn tại; không rollback được |
| **A9 / F4 (không test failure)** | Lỗi chỉ lộ ra ở production, đúng lúc đang có sự cố |
| **C1 (logging conventions)** | Log không parse được bởi aggregator → mất observability ở production |
| **D4 (insecure default)** | Người dùng phải tự cấu hình mới an toàn → thực tế bị bỏ qua → lỗ hổng |
| **D7 (RBAC quá rộng)** | Operator bị compromise = leo thang toàn cluster; với cross-cluster/cloud IAM còn có thể dẫn tới chiếm quyền tài khoản cloud [`02`, p.15] |
| **Bỏ qua Requirement Analysis** | Operator được viết nhưng không giải quyết vấn đề thực; CNCF coi đây là yếu tố quyết định thành bại [`02`, p.26] |

### 5.1. Khi nào KHÔNG nên viết operator?

CNCF nêu trong Conclusion [`02`, p.30]: Operator là một pattern để quản lý các yêu cầu chuyên biệt và hỗ trợ vận hành, **nhưng cũng mang theo những phức tạp cần được cân nhắc trước khi triển khai**.

Tiêu chí thực dụng *(suy luận từ tổng hợp, không phải trích dẫn)*:

- Nếu Helm chart đủ → dùng Helm.
- Nếu application stateless và Deployment/HPA đã chạy tốt → không cần.
- Nếu chỉ install/uninstall mà không có Day-2 ops phức tạp → một script cài đặt là đủ.
- **Operator phù hợp khi**: stateful app, Day-2 ops phức tạp (failover, backup, scale-aware migration, role-based update), và domain knowledge cần được codify.

Bổ sung từ Topic 2 [`02`, §Custom or third-party Operator]: trước khi tự viết, nên (1) hỏi vendor, (2) tìm trên operatorhub.io / artifacthub.io, (3) chỉ viết riêng khi hai cách trên không đáp ứng.

---

## 6. Ưu/nhược điểm

### 6.1. Khi follow đúng các principles

- Tích hợp seamless với hệ sinh thái K8s (kubectl, Prometheus, Grafana, OLM).
- Operator dễ test, dễ extend, dễ contribute (như Kuaishou contribute ngược lên KubeBlocks [`01`]).
- Resilience: workqueue retry + idempotency = tự phục hồi khỏi transient failure.
- Maintainability: tách controller theo Kind giúp người mới onboard nhanh.
- Future-proof: K8s API tiến hoá, operator vẫn tương thích.

### 6.2. Chi phí của việc follow đầy đủ

- **Requirement analysis** tốn thời gian (4 bước CNCF) — dự án nhỏ thấy "tiếc".
- **Multiple controllers** → nhiều CRD → người dùng phải hiểu nhiều object khi debug.
- **Async pattern** → debug khó hơn (phải đọc log ở nhiều thời điểm reconcile, không có một stack trace duy nhất).
- **Idempotency** đòi hỏi code style thiên functional, một số dev không quen.
- **Status Conditions** đòi hỏi thiết kế rõ ràng các condition type.
- **Failure-simulation testing (A9)** đòi hỏi hạ tầng test riêng (envtest/kind + fault injection) — chi phí không nhỏ nhưng là thứ phân biệt operator production-grade với PoC.

### 6.3. Khi nào có thể relax một nguyên tắc?

*(Suy luận, không có nguồn trực tiếp khuyến cáo)* — Trong PoC/prototype:

- Có thể tạm chấp nhận một controller xử lý nhiều CRD, tách sau.
- Có thể bỏ qua Status Conditions nếu chỉ test functional.

Nhưng **không bao giờ relax B1 (idempotency)** — lỗi sẽ xuất hiện ngay từ lần workqueue dedup đầu tiên. Cũng không nên relax **A6** (operator dừng thì app vẫn chạy): vi phạm nó là lỗi kiến trúc, sửa sau rất tốn kém.

---

## 7. Mâu thuẫn giữa các nguồn

### 7.1. Về SDK recommendation

Hiện trạng trong tài liệu project:

- Google [`07`, §2, 2018] khuyến nghị **Kubebuilder** trực tiếp.
- CNCF [`02`, p.29, 2021] gọi là "Operator SDK (with embedded Kubebuilder)" — coi SDK là lớp bao ngoài.
- Hazelcast (qua CNCF [`02`, p.28]) khuyến nghị Operator SDK theo từng case (Helm/Go/Ansible).

Kết quả kiểm chứng bằng nguồn ngoài (2024–2026):

- Quan hệ kỹ thuật được xác nhận: Operator SDK dùng Kubebuilder bên dưới cho project Go, `operator-sdk` CLI làm việc được với project do `kubebuilder` tạo ra; cả hai đều dùng controller-runtime và có cùng layout cơ bản, Operator SDK bổ sung tính năng lên trên phần scaffolding của Kubebuilder.
- Red Hat đã phát hành **deprecation notice cho Operator SDK CLI đi kèm OpenShift từ bản 4.16 (2024)**, nhằm tách Operator SDK khỏi vòng đời của OpenShift; upstream đang tách phần Ansible operator ra repository riêng với mục tiêu trở thành **plugin độc lập của Kubebuilder**, trong khi phần Helm vẫn ở lại Operator SDK.

→ **Không phải mâu thuẫn.** Xu hướng rõ ràng là **Kubebuilder + controller-runtime là nền tảng**, còn Operator SDK là lớp tiện ích phía trên, đang được tái cấu trúc theo hướng plugin.

→ **Khuyến nghị cho Phần IV:** chọn **Kubebuilder + controller-runtime**; chỉ dùng Operator SDK khi cần packaging/bundle/OLM.

### 7.2. Về "sức nặng" của best practices

- CNCF [`02`] dùng tone *guideline* (có thể co giãn) — thậm chí gọi danh sách ở p.29 là "unsorted list of best practices".
- Kubebuilder [`05`] có mục dùng tone gần như bắt buộc; OneUptime [`06`] gọi idempotency là "non-negotiable".

→ Resolution: phân tầng 2 mức — **must-have** (idempotency, một CRD một controller, declarative API, A6 operator-độc-lập-với-app) vs **should-have** (OLM, secure defaults, structured logging, failure-simulation testing).

### 7.3. Không có mâu thuẫn lớn

Ba nguồn chính **bổ sung lẫn nhau**: Google nói về architecture, Kubebuilder nói về reconciliation internals, CNCF tổng hợp và thêm requirement engineering, security, lifecycle.

---

## 8. Claim chỉ 1 nguồn nhắc tới — cần verify thêm

| Claim | Nguồn | Mức độ cần verify |
|-------|-------|-------------------|
| **Policy-Aware Operators** là pattern tương lai | CNCF [`02`, p.30] | Cao — chưa có operator production nào trong tài liệu này áp dụng |
| **Metacontroller / lambda controller pattern** | CNCF [`02`, p.18–20] | Trung bình — không project nào trong tập tài liệu dùng; cần check OAM, KubePlus |
| **Operator of Operators (Meta-operator)** | CNCF [`02`, p.23–25] | Trung bình — Kuaishou có layered CRD nhưng không phải meta-operator đúng nghĩa |
| **KubeVela / Crossplane giải bài toán quan hệ CRD** | CNCF [`02`, p.21] | Cao — thông tin 2021, cần kiểm tra trạng thái dự án hiện tại |
| **Backward compatibility là yêu cầu** | CNCF [`02`, p.29] | Thấp — common sense |
| **Secure by default** | CNCF [`02`, p.16] | Thấp — common sense |
| Quy tắc log "past tense" của K8s | Kubebuilder [`05`] | Thấp — convention chuẩn của K8s contributor guide |
| **Operator không nên tự cài operator khác** | CNCF [`02`, p.25–26] | Thấp — CNCF nêu rõ lý do (gánh nặng maintain version + CRD lifecycle) và chỉ định package manager/OLM là lời giải |
| **Một CRD một controller** | Kubebuilder [`05`] + CNCF [`02`, p.25] | Rất thấp — có 2 nguồn độc lập |
| 4 bước Requirement Analysis | CNCF [`02`, p.27] | Thấp — là best practice chuẩn của requirement engineering |
| Functional programming + Prepare/Commit cho P10K | Kuaishou [`08`] | Cao — design *cụ thể* chỉ Kuaishou công bố; chưa thấy ai replicate |

---

## 9. Câu hỏi mở / thông tin còn thiếu

### 9.1. Về principles general

- **Q1:** Trong điều kiện nào thì "compartmentalize via multiple controllers" trở thành over-engineering? Có ngưỡng số controller/CRD nào không?
- **Q2:** Status Conditions cho Redis cluster nên có những condition type nào? (Ready, ClusterFormed, AllShardsHealthy, FailoverInProgress, Migrating?) — không nguồn nào trong project liệt kê.
- **Q3:** Khi nào nên dùng OLM thay vì deploy thủ công bằng Helm? CNCF không nêu tiêu chí cho production cluster.
- **Q11:** Cụ thể cần mô phỏng những failure nào cho một Redis Operator (A9/F4)? CNCF chỉ nói chung "Pod, configuration, storage, networking".

### 9.2. Về security

- **Q4:** RBAC scope tối thiểu cho một Redis Operator? Cần permission gì trên Pod/PVC/Service/ConfigMap? — CNCF chỉ khuyến nghị "document RBAC", không có template.
- **Q5:** Pod Security Standards nào phù hợp (Restricted / Baseline / Privileged)?
- **Q6:** Threat model cụ thể cho Redis Operator? CNCF cung cấp framework chung, không có template Redis-specific.

### 9.3. Về framework selection

- **Q7:** *(Đã trả lời — xem §7.1)* Kubebuilder + controller-runtime là nền tảng; Operator SDK là lớp tiện ích đang được tái cấu trúc theo hướng plugin.
- **Q8:** Khi nào Kopf (Python) thực sự tốt hơn Go? CNCF chỉ nói "ad-hoc operators".

### 9.4. Về requirement engineering

- **Q9:** Làm sao lượng hoá "Day-2 ops complexity" để quyết định feasibility?
- **Q10:** Template cụ thể cho bước "describe what operator needs to know" — mới chỉ có guidance văn xuôi.

### 9.5. Gaps cho luận văn

- **Gap A:** Không nguồn nào trong project so sánh Spotahome vs OpsTree vs KubeBlocks **theo khung principles** này → task của Phần III.
- **Gap B:** Không có template "Operator Maturity Scorecard" sẵn dùng → tự build từ Operator Capabilities Model (Topic 2) + principles này.
- **Gap C:** Chưa có tiêu chí đánh giá **độ cập nhật kỹ thuật** của một operator (ví dụ còn dùng `kube-rbac-proxy` đã bị loại bỏ, còn dùng `apiextensions/v1beta1`…). Đây là tiêu chí dễ đo và có sức thuyết phục ở Phần III.

---

## 10. Tài liệu đọc thêm khuyến nghị (priority order)

### Priority 1 — Đọc/đọc lại trong project

1. `07_Best_practices_for_building_Kubernetes_Operators_and_stateful_apps.md` — đọc full, ngắn nhưng cô đọng nhất. Lưu ý bài từ **2018**.
2. `05_k8s-kubebuilder-best-practices.md` — mục "Why You Should Adopt Status Conditions" và "Why should one avoid…".
3. `02_CNCF_Operator_WhitePaper.pdf` — **§Security (p.12–16)**, **§Operator Frameworks (p.16–20)**, **§Operator Lifecycle Management (p.20–21)**, **§Successful Patterns (p.22–26)**, **§Designing Operators (p.26–29)**, **§Emerging Patterns (p.30)**.

### Priority 2 — Tài liệu ngoài project

1. **Kubernetes API Conventions** — `https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md` — chuẩn cho B2, B4.
2. **Kubebuilder Book** — `https://book.kubebuilder.io/` — CRD, controller, webhook, testing.
3. **CNCF Cloud Native Security Whitepaper** — chi tiết cho D3.
4. **CNCF Supply Chain Security Whitepaper** — cho D3, D9.
5. **Operator Capabilities Model** — `https://operatorframework.io/operator-capabilities/`.
6. **Thảo luận thay thế `kube-rbac-proxy`** trong Kubebuilder (kubernetes-sigs/kubebuilder discussion #3907) — cho C4.

### Priority 3 — Cho phần design proposal Phần IV

1. Codebase các Redis Operator: `spotahome/redis-operator`, `OT-CONTAINER-KIT/redis-operator`, KubeBlocks Redis addon.
2. Ví dụ Status Conditions thực tế từ Postgres/MySQL operator (cho Q2).
3. Tài liệu envtest + fault injection để trả lời Q11.

### Priority 4 — Lý thuyết bổ trợ

1. *Kubernetes Operators* — Dobies & Wood, O'Reilly 2020.
2. *Programming Kubernetes* — Hausenblas & Schimanski, O'Reilly 2019.
3. *Kubernetes Patterns* — Ibryam, 2019.

---

## 11. Kết luận về độ phủ

### 11.1. Coverage ước lượng: **~88%**

**Đã cover tốt (≥90%):**

- Đủ 5 nguyên tắc Google (A1–A5).
- Best practices Kubebuilder (B1–B4 + C1) — full Good Practices page.
- Requirement Analysis 4 bước CNCF.
- Framework comparison, kèm limitation chính thức của Metacontroller.
- Logging conventions (C1).
- Vòng đời operator & CRD versioning (F1–F3).

**Cover trung bình (60–85%):**

- Security — CNCF đầy đủ về framework nhưng *generic*; thiếu threat model Redis-specific.
- OLM — có capability và pattern, thiếu template triển khai.
- Status Conditions — biết "tại sao", thiếu bộ condition type chuẩn cho Redis.

**Cover yếu (<60%):**

- Tiêu chí cụ thể khi nào nên/không nên viết operator — không có decision tree.
- Template requirement analysis — chỉ có structure 4 bước.
- Pod Security Standards / RBAC scope cụ thể cho Redis Operator.
- Chiến lược failure-simulation testing cụ thể (Q11).

### 11.2. Đủ cho luận văn?

**Đủ cho:**

- Phần I (Foundation) — viết được chương design principles general.
- Phần III (Survey) — có khung đánh giá, gồm cả **trục bảo mật (D7–D9)** và **trục độ cập nhật kỹ thuật (Gap C)**.
- Phần IV (Design Proposal) — có checklist nguyên tắc rõ ràng.

**Cần bổ sung trước khi viết Phần IV:**

- Đọc Kubernetes API Conventions chính thức về Status Conditions (Q2).
- Tạo template requirement analysis riêng cho Redis Operator từ 4 bước CNCF.
- Xác định danh sách failure cần mô phỏng (Q11).

### 11.3. Insights quan trọng cho luận văn

1. **Topic 6 là kim chỉ nam, không phải feature list.** Các nguyên tắc như "compartmentalize via multiple controllers", "một CRD một controller" sẽ trực tiếp định hình kiến trúc operator đề xuất ở Phần IV.
2. **Kuaishou là proof-of-concept thực tế** cho phần lớn nguyên tắc. Có thể viết: "Theo nguyên tắc A4 [`07`], được Kuaishou validate ở quy mô 10K pods [`01`], chúng tôi đề xuất layered CRD Cluster → Shard → InstanceSet." Nhưng lưu ý Kuaishou *đi ngược* A8 khi thay StatefulSet bằng InstanceSet — chỗ này phải biện luận, không trích như bằng chứng ủng hộ.
3. **Idempotency (B1) là nguyên tắc quan trọng nhất** — vi phạm nó là hỏng mọi thứ. Mọi controller skeleton phải khởi đi từ idempotency (chi tiết ở Topic 3).
4. **Requirement Analysis 4 bước CNCF** nên trở thành cấu trúc bắt buộc cho chương "Yêu cầu hệ thống" (who/what/when/how/why scenario).
5. **Security là research gap thực sự** — đa phần survey về Redis operator bỏ qua threat model. CNCF có sẵn một bộ tiêu chí **phía người dùng** (least-privilege RBAC, namespace riêng, cảnh giác "land grab") mà gần như không survey nào áp dụng để chấm điểm operator. Đây là chỗ dễ tạo đóng góp riêng nhất của luận văn.
6. **Quan hệ giữa các CRD (F3) là bài toán được CNCF gọi tên nhưng chưa có lời giải chuẩn.** Redis Operator phân tầng chính là một instance của bài toán này → có thể định vị luận văn như một case study cho vấn đề mở đó.

---

## 12. Phụ lục — Ghi chú cập nhật kỹ thuật ngoài tài liệu project

Các thông tin sau **không** có trong tài liệu project (vốn dừng ở 2021), được xác minh từ nguồn ngoài. Cần trích dẫn nguồn gốc khi đưa vào luận văn.

| Nội dung | Trạng thái | Ảnh hưởng |
|---|---|---|
| Operator SDK dùng Kubebuilder bên dưới cho project Go; cùng controller-runtime, cùng layout | Xác nhận | Củng cố §7.1; hợp thức hoá việc chọn Kubebuilder |
| Red Hat deprecate Operator SDK CLI kèm OpenShift từ 4.16 (2024); Ansible operator tách repo, hướng tới thành plugin Kubebuilder; Helm ở lại Operator SDK | Xác nhận | Q7 đã trả lời; ảnh hưởng lựa chọn framework Phần IV |
| `kube-rbac-proxy` bị loại khỏi Kubebuilder & Operator SDK, thay bằng authn/authz của controller-runtime; registry `gcr.io/kubebuilder/` ngừng phục vụ | Xác nhận | C4 (metrics endpoint); tiêu chí "độ cập nhật" ở Phần III |

---

**Status:** ✅ Đã tổng hợp.
**Coverage:** ~88%.
**Tiếp theo:** Có thể proceed sang Topic 2 (Kubernetes Architecture & Operator Pattern) hoặc Topic 3 (Reconciliation Internals); riêng Nhóm F (Lifecycle & Testing) nên được đối chiếu lại sau khi đọc Kubebuilder Book chương Testing.
