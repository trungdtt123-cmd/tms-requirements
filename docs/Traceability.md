# Traceability Matrix — TMS

Ma trận dựa trên các issue thật trong repository. Trạng thái tại thời điểm khởi tạo là Backlog; chưa có mã nguồn hay kiểm thử nên không đánh dấu Done.

| NEED | FEAT | UC | SUPL | Phase |
|---|---|---|---|---|
| [NEED-01](https://github.com/trungdtt123-cmd/tms-requirements/issues/1) | [FEAT-01](https://github.com/trungdtt123-cmd/tms-requirements/issues/5) | [UC-DK-01](https://github.com/trungdtt123-cmd/tms-requirements/issues/8) | Chưa đặc tả | Phase 1 |
| [NEED-01](https://github.com/trungdtt123-cmd/tms-requirements/issues/1) | [FEAT-02](https://github.com/trungdtt123-cmd/tms-requirements/issues/4) | [UC-TKB-01](https://github.com/trungdtt123-cmd/tms-requirements/issues/6) | Chưa đặc tả | Phase 1 |
| [NEED-02](https://github.com/trungdtt123-cmd/tms-requirements/issues/2) | [FEAT-03](https://github.com/trungdtt123-cmd/tms-requirements/issues/3) | [UC-CTDT-01](https://github.com/trungdtt123-cmd/tms-requirements/issues/7) | Chưa đặc tả | Phase 2 |

Các issue FEAT có task list liên kết đến UC con; từng UC có liên kết ngược về FEAT cha. Phần SUPL sẽ được đặc tả khi cần — bài thực hành 5.3 yêu cầu tối thiểu 2 NEED, 3 FEAT, 3 UC.

Kiểm tra định kỳ: workflow **Check Traceability** kiểm tra các UC có label hoặc tiền tố UC, FEAT cha hợp lệ và liên kết ngược.

- [Danh sách yêu cầu](https://github.com/trungdtt123-cmd/tms-requirements/issues)
- [GitHub Actions](https://github.com/trungdtt123-cmd/tms-requirements/actions)
