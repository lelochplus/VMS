# Step 41: OpenROAD.RepairDesignPostGRT

Sửa slew, cap sau global routing. Giai đoạn: 5. Routing. Thời gian chạy: 00:01:38.866. Thư mục: `openlane/runs/tungbuoc/41-openroad-repairdesignpostgrt`

Step này tạo hoặc thay đổi: netlist, ODB (layout), DEF (layout), SDC, netlist có chân nguồn.

## Chỉ số thay đổi

| Chỉ số | Trước | Sau |
|---|---|---|
| `design__instance__area` | 147957 | 147997 |
| `design__instance__area__class:timing_repair_buffer` | 20034 | 20074 |
| `design__instance__area__stdcell` | 146621 | 146661 |
| `design__instance__count` | 17755 | 17757 |
| `design__instance__count__class:timing_repair_buffer` | 4630 | 4632 |
| `design__instance__count__stdcell` | 17399 | 17401 |
| `design__instance__utilization` | 0.6258 | 0.626 |
| `design__instance__utilization__stdcell` | 0.6258 | 0.626 |
| `global_route__wirelength` | 716351 | 716323 |
| `route__wirelength__estimated` | 439614 | 439672 |

## File báo cáo của LibreLane

- `openroad-repairdesignpostgrt.log`

Xem layout sau step này: `python3 scripts/step.py view 41`

## Đánh giá

(điền sau khi xem số liệu)
