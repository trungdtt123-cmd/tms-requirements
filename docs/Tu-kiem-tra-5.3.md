# Tự kiểm tra thực hành 5.3 — TMS

Sinh viên: Nguyễn Duy Trường — dtc245200120

## 1. Kanban
[Board thực tế](https://github.com/users/trungdtt123-cmd/projects/1/views/1)

| Trạng thái | Số issue |
|---|---:|
| Backlog | 8 |
| In Analysis | 0 |
| Specified | 0 |
| In Development | 0 |
| In Review | 0 |
| Done | 0 |

Các yêu cầu mới được khởi tạo, chưa giả định đã phân tích hoặc triển khai. Không có issue nào được gắn `blocked`. P0-Critical thể hiện mức ưu tiên cao, không đồng nghĩa đang bị chặn bởi phụ thuộc. Developer có thể lọc cột Specified, label `ready-for-dev` và kiểm tra FEAT cha, đặc tả, acceptance criteria trước khi nhận việc. Hiện chưa có issue nào được xác nhận sẵn sàng.

## 2. Issue Template và GitHub Actions

Template chuẩn hóa nội dung ban đầu: mã yêu cầu, mô tả, quan hệ cha-con, tiêu chí chấp nhận; giúp người tạo không bỏ sót trường quan trọng. Actions kiểm tra hoặc thực hiện công việc lặp lại bằng quy tắc, kể cả sau khi issue được chỉnh sửa. Có thể sử dụng riêng nhưng sẽ mất một lớp kiểm soát: template không đảm bảo dữ liệu chính xác, workflow không thay thế việc thu thập yêu cầu rõ ràng. Kết hợp cả hai hiệu quả hơn.

## 3. UC thiếu liên kết và label

Việc thiếu label use-case khiến issue chưa được tự động đưa vào Project theo bộ lọc. Workflow Check Traceability hiện kiểm tra issue có label use-case hoặc tiêu đề bắt đầu bằng [UC]; nếu thiếu label, thiếu tham chiếu FEAT hợp lệ hoặc thiếu liên kết ngược, báo lỗi trong Actions. Nếu cả label và tiền tố đều thiếu, workflow chưa nhận diện chắc chắn đó là UC, nên BA phải rà soát danh sách issue chưa gắn label, phân loại, sửa liên kết hai chiều và kiểm tra lại. Không coi mọi issue không nhãn là UC.

## 4. Thiết kế workflow Auto Label Needs Analysis

Mẫu YAML hoàn chỉnh dưới đây là thiết kế cho câu tự kiểm tra, chưa bật thành workflow trong repository. Label needs-analysis đã tồn tại. Sự kiện opened chạy khi mở issue mới; điều kiện loại trừ issue có label bug tại thời điểm mở.

```yaml
name: Auto Label Needs Analysis
on:
  issues:
    types: [opened]
permissions:
  issues: write
jobs:
  label:
    if: ${{ !contains(github.event.issue.labels.*.name, 'bug') }}
    runs-on: ubuntu-latest
    steps:
      - name: Add needs-analysis
        env:
          GH_TOKEN: ${{ github.token }}
          GH_REPO: ${{ github.repository }}
          ISSUE_NUMBER: ${{ github.event.issue.number }}
        run: gh issue edit "$ISSUE_NUMBER" --add-label needs-analysis
```

## 5. Khả năng đáp ứng dự án 12 người, 80 UC

GitHub Issues & Projects phù hợp nếu nhóm quen Git, sử dụng chung quy trình, template và quy tắc đặt tên. Các hạn chế nổi bật là truy vết nhiều tầng khó kiểm soát, cấu trúc trường dữ liệu và quy tắc chuyển trạng thái không chuyên sâu như công cụ RM chuyên dụng, ma trận và báo cáo cần bổ sung. Có thể dùng mã NEED/FEAT/UC nhất quán, custom fields và views, liên kết hai chiều, ma trận traceability, Actions kiểm tra định kỳ và BA rà soát hàng tuần. Nếu nhu cầu kiểm soát quy trình, báo cáo và quyền truy cập tăng mạnh, đánh giá chuyển sang công cụ RM chuyên dụng như Jira.
