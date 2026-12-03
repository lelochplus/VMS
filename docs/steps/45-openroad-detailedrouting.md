# Step 45: OpenROAD.DetailedRouting

Định tuyến chi tiết. Giai đoạn: 5. Routing. Thời gian chạy: 00:24:37.099. Thư mục: `openlane/runs/tungbuoc/45-openroad-detailedrouting`

Step này tạo hoặc thay đổi: netlist, ODB (layout), DEF (layout), SDC, netlist có chân nguồn.

## Kiểm tra tự động

| Kết quả | Tiêu chí | Chỉ số | Giá trị |
|---|---|---|---|
| ĐẠT | Không có lỗi DRC | `route__drc_errors` | 0 |

## Chỉ số thay đổi

| Chỉ số | Trước | Sau |
|---|---|---|
| `design__instance__area` | 148082 | 148167 |
| `design__instance__area__class:antenna_cell` | 85.08 | 170.2 |
| `design__instance__area__stdcell` | 146746 | 146831 |
| `design__instance__count` | 17791 | 17825 |
| `design__instance__count__class:antenna_cell` | 34 | 68 |
| `design__instance__count__stdcell` | 17435 | 17469 |
| `design__instance__utilization` | 0.6263 | 0.6267 |
| `design__instance__utilization__stdcell` | 0.6263 | 0.6267 |
| `route__drc_errors` | – | 0 |
| `route__wirelength` | – | 515917 |

## File báo cáo của LibreLane

- `openroad-detailedrouting.log`

Xem layout sau step này: `python3 scripts/step.py view 45`

## Đánh giá

(điền sau khi xem số liệu)
