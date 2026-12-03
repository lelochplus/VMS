# Step 13: OpenROAD.Floorplan

Tạo die, vùng core và các hàng cell (layout đầu tiên). Giai đoạn: 2. Floorplan + PDN. Thời gian chạy: 00:00:03.208. Thư mục: `openlane/runs/tungbuoc/13-openroad-floorplan`

Step này tạo hoặc thay đổi: netlist, ODB (layout), DEF (layout), SDC, netlist có chân nguồn.

## Chỉ số thay đổi

| Chỉ số | Trước | Sau |
|---|---|---|
| `design__core__area` | – | 234295 |
| `design__die__area` | – | 250667 |
| `design__instance__area` | 117271 | 117271 |
| `design__instance__area__class:buffer` | – | 170.2 |
| `design__instance__area__class:inverter` | – | 371.6 |
| `design__instance__area__class:multi_input_combinational_cell` | – | 71658 |
| `design__instance__area__class:sequential_cell` | – | 45072 |
| `design__instance__area__cover` | – | 0 |
| `design__instance__area__macros` | – | 0 |
| `design__instance__area__padcells` | – | 0 |
| `design__instance__area__stdcell` | – | 117271 |
| `design__instance__count__class:buffer` | – | 34 |
| `design__instance__count__class:inverter` | – | 99 |
| `design__instance__count__class:multi_input_combinational_cell` | – | 6828 |
| `design__instance__count__class:sequential_cell` | – | 2119 |
| `design__instance__count__cover` | – | 0 |
| `design__instance__count__macros` | – | 0 |
| `design__instance__count__padcells` | – | 0 |
| `design__instance__count__stdcell` | – | 9080 |
| `design__instance__utilization` | – | 0.5005 |
| `design__instance__utilization__stdcell` | – | 0.5005 |

## File báo cáo của LibreLane

- `openroad-floorplan.log`

Xem layout sau step này: `python3 scripts/step.py view 13`

## Đánh giá

(điền sau khi xem số liệu)
