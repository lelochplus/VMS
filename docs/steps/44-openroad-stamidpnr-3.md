# Step 44: OpenROAD.STAMidPNR-3

STA sau global routing. Giai đoạn: 5. Routing. Thời gian chạy: 00:00:28.443. Thư mục: `openlane/runs/tungbuoc/44-openroad-stamidpnr-3`

## Kiểm tra tự động

| Kết quả | Tiêu chí | Chỉ số | Giá trị |
|---|---|---|---|
| ĐẠT | Setup slack ≥ 0 ở corner xấu nhất | `timing__setup__ws` | 15.22 |
| ĐẠT | Hold slack ≥ 0 ở corner xấu nhất | `timing__hold__ws` | 0.2993 |

## Chỉ số thay đổi

| Chỉ số | Trước | Sau |
|---|---|---|
| `clock__skew__worst_hold` | -0.4362 | -0.441 |
| `clock__skew__worst_hold__corner:nom_tt_025C_1v80` | -0.4362 | -0.441 |
| `clock__skew__worst_setup` | 0.3199 | 0.3226 |
| `clock__skew__worst_setup__corner:nom_tt_025C_1v80` | 0.3199 | 0.3226 |
| `power__internal__total` | 0.006431 | 0.006436 |
| `power__leakage__total` | 6.326e-08 | 6.328e-08 |
| `power__switching__total` | 0.002796 | 0.003076 |
| `power__total` | 0.009228 | 0.009511 |
| `timing__hold__ws` | 0.2868 | 0.2993 |
| `timing__hold__ws__corner:nom_tt_025C_1v80` | 0.2868 | 0.2993 |
| `timing__setup__ws` | 15.48 | 15.22 |
| `timing__setup__ws__corner:nom_tt_025C_1v80` | 15.48 | 15.22 |

## File báo cáo của LibreLane

- `checks.rpt`
- `clock.rpt`
- `max.rpt`
- `min.rpt`
- `openroad-stamidpnr-3.log`
- `power.rpt`
- `skew.max.rpt`
- `skew.min.rpt`
- `tns.max.rpt`
- `tns.min.rpt`
- `unpropagated.rpt`
- `violator_list.rpt`
- `wns.max.rpt`
- `wns.min.rpt`
- `ws.max.rpt`
- `ws.min.rpt`

Xem layout sau step này: `python3 scripts/step.py view 44`

## Đánh giá

(điền sau khi xem số liệu)
