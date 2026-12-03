# Step 32: OpenROAD.RepairDesignPostGPL

Chèn buffer, đổi cỡ cell để sửa slew, cap, fanout. Giai đoạn: 3. Placement. Thời gian chạy: 00:00:30.150. Thư mục: `openlane/runs/tungbuoc/32-openroad-repairdesignpostgpl`

Step này tạo hoặc thay đổi: netlist, ODB (layout), DEF (layout), SDC, netlist có chân nguồn.

## Chỉ số thay đổi

| Chỉ số | Trước | Sau |
|---|---|---|
| `design__instance__area` | 121438 | 130156 |
| `design__instance__area__class:multi_input_combinational_cell` | 71658 | 71722 |
| `design__instance__area__class:timing_repair_buffer` | – | 7317 |
| `design__instance__area__stdcell` | 121438 | 128820 |
| `design__instance__count` | 12410 | 14008 |
| `design__instance__count__class:timing_repair_buffer` | – | 1242 |
| `design__instance__count__stdcell` | 12410 | 13652 |
| `design__instance__utilization` | 0.5183 | 0.5498 |
| `design__instance__utilization__stdcell` | 0.5183 | 0.5498 |
| `route__wirelength__estimated` | – | 398186 |

## File báo cáo của LibreLane

- `openroad-repairdesignpostgpl.log`

Xem layout sau step này: `python3 scripts/step.py view 32`

## Đánh giá

(điền sau khi xem số liệu)
