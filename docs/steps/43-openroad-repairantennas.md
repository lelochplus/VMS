# Step 43: OpenROAD.RepairAntennas

Chèn diode sửa vi phạm antenna. Giai đoạn: 5. Routing. Thời gian chạy: 00:02:25.277. Thư mục: `openlane/runs/tungbuoc/43-openroad-repairantennas`

Step này tạo hoặc thay đổi: ODB (layout), DEF (layout).

## Kiểm tra tự động

| Kết quả | Tiêu chí | Chỉ số | Giá trị |
|---|---|---|---|
| ĐẠT | Không có vi phạm antenna | `antenna__violating__nets` | 0 |
| ĐẠT | Không có vi phạm antenna | `antenna__violating__pins` | 0 |
| ĐẠT | Không có vi phạm antenna | `route__antenna_violation__count` | 0 |

## Chỉ số thay đổi

| Chỉ số | Trước | Sau |
|---|---|---|
| `antenna__violating__nets` | 66 | 0 |
| `antenna__violating__pins` | 83 | 0 |
| `antenna_diodes_count` | – | 34 |
| `design__instance__area` | 147997 | 148082 |
| `design__instance__area__class:antenna_cell` | – | 85.08 |
| `design__instance__area__stdcell` | 146661 | 146746 |
| `design__instance__count` | 17757 | 17791 |
| `design__instance__count__class:antenna_cell` | – | 34 |
| `design__instance__count__stdcell` | 17401 | 17435 |
| `design__instance__utilization` | 0.626 | 0.6263 |
| `design__instance__utilization__stdcell` | 0.626 | 0.6263 |
| `route__antenna_violation__count` | 66 | 0 |

## File báo cáo của LibreLane

- `2-openroad-checkantennas/reports/antenna.rpt`
- `2-openroad-checkantennas/reports/antenna_summary.rpt`

Xem layout sau step này: `python3 scripts/step.py view 43`

## Đánh giá

(điền sau khi xem số liệu)
