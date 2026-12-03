# Step 19: OpenROAD.TapEndcapInsertion

Chèn tap cell và endcap. Giai đoạn: 2. Floorplan + PDN. Thời gian chạy: 00:00:01.335. Thư mục: `openlane/runs/tungbuoc/19-openroad-tapendcapinsertion`

Step này tạo hoặc thay đổi: netlist, ODB (layout), DEF (layout), SDC, netlist có chân nguồn.

## Chỉ số thay đổi

| Chỉ số | Trước | Sau |
|---|---|---|
| `design__instance__area` | 117271 | 122774 |
| `design__instance__area__class:fill_cell` | – | 1336 |
| `design__instance__area__class:tap_cell` | – | 4166 |
| `design__instance__area__stdcell` | 117271 | 121438 |
| `design__instance__count` | 9080 | 12766 |
| `design__instance__count__class:fill_cell` | – | 356 |
| `design__instance__count__class:tap_cell` | – | 3330 |
| `design__instance__count__stdcell` | 9080 | 12410 |
| `design__instance__utilization` | 0.5005 | 0.5183 |
| `design__instance__utilization__stdcell` | 0.5005 | 0.5183 |

## File báo cáo của LibreLane

- `openroad-tapendcapinsertion.log`

Xem layout sau step này: `python3 scripts/step.py view 19`

## Đánh giá

(điền sau khi xem số liệu)
