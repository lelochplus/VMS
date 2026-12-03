# Step 37: OpenROAD.ResizerTimingPostCTS

Sửa setup/hold sau CTS. Giai đoạn: 4. CTS. Thời gian chạy: 00:03:31.411. Thư mục: `openlane/runs/tungbuoc/37-openroad-resizertimingpostcts`

Step này tạo hoặc thay đổi: netlist, ODB (layout), DEF (layout), SDC, netlist có chân nguồn.

## Chỉ số thay đổi

| Chỉ số | Trước | Sau |
|---|---|---|
| `design__instance__area` | 135240 | 147957 |
| `design__instance__area__class:timing_repair_buffer` | 7317 | 20034 |
| `design__instance__area__stdcell` | 133903 | 146621 |
| `design__instance__count` | 14367 | 17755 |
| `design__instance__count__class:timing_repair_buffer` | 1242 | 4630 |
| `design__instance__count__hold_buffer` | – | 3388 |
| `design__instance__count__setup_buffer` | – | 0 |
| `design__instance__count__stdcell` | 14011 | 17399 |
| `design__instance__utilization` | 0.5715 | 0.6258 |
| `design__instance__utilization__stdcell` | 0.5715 | 0.6258 |
| `route__wirelength__estimated` | 418996 | 439614 |

## File báo cáo của LibreLane

- `openroad-resizertimingpostcts.log`

Xem layout sau step này: `python3 scripts/step.py view 37`

## Đánh giá

(điền sau khi xem số liệu)
