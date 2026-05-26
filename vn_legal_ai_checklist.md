# Checklist: Trợ lý Ảo Pháp luật Việt Nam (GraphRAG)

> **Stack**: Microsoft GraphRAG (Python) · **Domain**: Hệ thống văn bản pháp luật Việt Nam (đa lĩnh vực)
> **Mục tiêu**: Chuyển từ RAG thuần vector sang Knowledge Graph có khả năng multi-hop reasoning trên toàn bộ hệ thống pháp luật VN
> **Trạng thái**: ☐ Chưa thực hiện · ⚙️ Đang làm · ✅ Hoàn thành

---

## Phần 1 — Thu thập & Chuẩn hóa dữ liệu

| # | Hạng mục | File hướng dẫn | Trạng thái |
|---|----------|---------------|-----------|
| 1.1 | Xác định danh mục văn bản theo lĩnh vực ưu tiên (lao động, dân sự, hình sự, doanh nghiệp, đất đai...) | `skills/01_data_collection.md` | ☐ |
| 1.2 | Thu thập Bộ luật / Luật gốc từ vbpl.vn cho từng lĩnh vực | `skills/01_data_collection.md` | ☐ |
| 1.3 | Thu thập văn bản hướng dẫn thi hành: Nghị định, Thông tư, Quyết định | `skills/01_data_collection.md` | ☐ |
| 1.4 | Phân tách cấu trúc phân cấp: Phần → Chương → Mục → Điều → Khoản → Điểm | `skills/01_data_collection.md` | ☐ |
| 1.5 | Chuẩn hóa text: bỏ header/footer, chuẩn hóa encoding UTF-8, tách file theo Điều | `skills/01_data_collection.md` | ☐ |
| 1.6 | Xây dựng metadata mapping: loại văn bản, cơ quan ban hành, ngày ban hành, ngày hiệu lực, tình trạng hiệu lực | `skills/02_ontology_design.md` | ☐ |
| 1.7 | Gán nhãn lĩnh vực pháp luật cho từng văn bản (domain tagging) | `skills/02_ontology_design.md` | ☐ |

---

## Phần 2 — Thiết kế Ontology pháp luật

| # | Hạng mục | File hướng dẫn | Trạng thái |
|---|----------|---------------|-----------|
| 2.1 | Định nghĩa entity types cấu trúc văn bản: `VAN_BAN`, `CHUONG`, `MUC`, `DIEU`, `KHOAN`, `DIEM` | `skills/02_ontology_design.md` | ☐ |
| 2.2 | Định nghĩa entity types ngữ nghĩa pháp lý chung: `CHU_THE`, `HANH_VI`, `NGHIA_VU`, `QUYEN`, `CHE_TAI`, `DIEU_KIEN`, `DINH_NGHIA`, `THOI_HAN`, `MUC_TIEN`, `THU_TUC` | `skills/02_ontology_design.md` | ☐ |
| 2.3 | Định nghĩa entity types mở rộng theo lĩnh vực (domain-specific entities) | `skills/02_ontology_design.md` | ☐ |
| 2.4 | Định nghĩa relation types cốt lõi: `contains`, `cites`, `amends`, `repeals`, `guides`, `obligates`, `entitles`, `prohibits`, `penalizes`, `requires_condition`, `applies_to` | `skills/02_ontology_design.md` | ☐ |
| 2.5 | Gắn nhãn loại quy phạm: `NGHIA_VU`, `QUYEN`, `CAM_DOAN`, `DINH_NGHIA`, `THU_TUC`, `CHE_TAI` | `skills/02_ontology_design.md` | ☐ |
| 2.6 | Schema JSON/YAML cho GraphRAG entity config (`settings.yaml` → `entity_extraction`) | `skills/02_ontology_design.md` | ☐ |

---

## Phần 3 — Xây dựng Knowledge Graph với GraphRAG

| # | Hạng mục | File hướng dẫn | Trạng thái |
|---|----------|---------------|-----------|
| 3.1 | Cấu hình `graphrag init` cho corpus pháp luật Việt Nam | `skills/03_graphrag_pipeline.md` | ☐ |
| 3.2 | Tùy chỉnh entity extraction prompt cho văn bản pháp luật tiếng Việt | `skills/03_graphrag_pipeline.md` | ☐ |
| 3.3 | Tùy chỉnh relationship extraction prompt: nhận dạng `cites`, `amends`, `obligates`, `prohibits`, `guides` | `skills/03_graphrag_pipeline.md` | ☐ |
| 3.4 | Cấu hình chunking strategy: ưu tiên tách theo Khoản, không cắt giữa câu pháp lý | `skills/03_graphrag_pipeline.md` | ☐ |
| 3.5 | Cấu hình community detection theo lĩnh vực pháp luật | `skills/03_graphrag_pipeline.md` | ☐ |
| 3.6 | Chạy indexing pipeline: `graphrag index --root ./vn-legal-graphrag` | `skills/03_graphrag_pipeline.md` | ☐ |
| 3.7 | Kiểm tra output: entities.parquet, relationships.parquet, communities.parquet | `skills/03_graphrag_pipeline.md` | ☐ |
| 3.8 | Mô hình hóa quan hệ dẫn chiếu chéo liên văn bản (Luật ↔ Nghị định ↔ Thông tư) | `skills/03_graphrag_pipeline.md` | ☐ |

---

## Phần 4 — Multi-hop Reasoning & Suy luận trên đồ thị

| # | Hạng mục | File hướng dẫn | Trạng thái |
|---|----------|---------------|-----------|
| 4.1 | Triển khai Global Search cho câu hỏi tổng quát liên lĩnh vực | `skills/04_reasoning_retrieval.md` | ☐ |
| 4.2 | Triển khai Local Search cho câu hỏi cụ thể về một Điều/Khoản | `skills/04_reasoning_retrieval.md` | ☐ |
| 4.3 | Xây dựng multi-hop query: truy vết chuỗi `hành vi → nghĩa vụ → chế tài` qua nhiều văn bản | `skills/04_reasoning_retrieval.md` | ☐ |
| 4.4 | Lọc theo temporal: chỉ trả kết quả từ văn bản còn hiệu lực | `skills/04_reasoning_retrieval.md` | ☐ |
| 4.5 | Lọc theo domain: giới hạn phạm vi tìm kiếm theo lĩnh vực pháp luật | `skills/04_reasoning_retrieval.md` | ☐ |
| 4.6 | Hiển thị reasoning path và trích dẫn Điều/Khoản cụ thể trong câu trả lời | `skills/04_reasoning_retrieval.md` | ☐ |
| 4.7 | Rule-based validation layer: mã hóa các quy tắc cứng theo từng lĩnh vực để xác thực kết quả LLM | `skills/04_reasoning_retrieval.md` | ☐ |

---

## Phần 5 — Đánh giá & Kiểm thử

| # | Hạng mục | File hướng dẫn | Trạng thái |
|---|----------|---------------|-----------|
| 5.1 | Xây dựng bộ test cases 50+ câu hỏi đa lĩnh vực có ground truth | `skills/04_reasoning_retrieval.md` | ☐ |
| 5.2 | Đo Precision/Recall trên tập test, so sánh GraphRAG vs RAG thuần vector | `skills/04_reasoning_retrieval.md` | ☐ |
| 5.3 | Kiểm tra multi-hop accuracy: câu hỏi yêu cầu ≥ 2 Điều liên kết | `skills/04_reasoning_retrieval.md` | ☐ |
| 5.4 | Kiểm tra citation accuracy: câu trả lời có trích đúng số Điều/Khoản không | `skills/04_reasoning_retrieval.md` | ☐ |
| 5.5 | Kiểm tra cross-domain accuracy: câu hỏi liên quan ≥ 2 lĩnh vực pháp luật | `skills/04_reasoning_retrieval.md` | ☐ |

---

## Hướng dẫn mở rộng domain

Khi thêm một lĩnh vực pháp luật mới vào hệ thống, thực hiện theo thứ tự:

1. **Skill 01** — Thu thập văn bản lĩnh vực mới, đặt vào `data/raw/<domain>/`
2. **Skill 02** — Bổ sung domain-specific entity types vào `settings.yaml`
3. **Skill 03** — Chạy lại indexing với corpus mới, kiểm tra cross-domain relationships
4. **Skill 04** — Thêm hard rules đặc thù lĩnh vực vào `RuleValidator`, bổ sung test cases

## Ghi chú

- Ưu tiên thực hiện theo thứ tự: Phần 1 → 2 → 3 → 4 → 5
- Bắt đầu với 1 lĩnh vực để validate pipeline, sau đó mở rộng sang các lĩnh vực khác
- Xem chi tiết hướng dẫn kỹ thuật tại thư mục `skills/`
