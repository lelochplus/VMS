# Step 35: OpenROAD.CTS

Tổng hợp cây clock. Giai đoạn: 4. CTS. Thời gian chạy: 00:00:32.841. Thư mục: `openlane/runs/tungbuoc/35-openroad-cts`

Step này tạo hoặc thay đổi: netlist, ODB (layout), DEF (layout), SDC, netlist có chân nguồn.

## Chỉ số thay đổi

| Chỉ số | Trước | Sau |
|---|---|---|
| `design__instance__area` | 128820 | 135240 |
| `design__instance__area__class:clock_buffer` | – | 4606 |
| `design__instance__area__class:clock_inverter` | – | 478 |
| `design__instance__area__stdcell` | 128820 | 133903 |
| `design__instance__count` | 13652 | 14367 |
| `design__instance__count__class:clock_buffer` | – | 319 |
| `design__instance__count__class:clock_inverter` | – | 40 |
| `design__instance__count__stdcell` | 13652 | 14011 |
| `design__instance__utilization` | 0.5498 | 0.5715 |
| `design__instance__utilization__stdcell` | 0.5498 | 0.5715 |
| `route__wirelength__estimated` | 398186 | 418996 |

## File báo cáo của LibreLane

- `cts.rpt`
- `openroad-cts.log`

Xem layout sau step này: `python3 scripts/step.py view 35`

## Đánh giá

(điền sau khi xem số liệu)
