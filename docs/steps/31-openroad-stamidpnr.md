# Step 31: OpenROAD.STAMidPNR

STA sau global placement. Giai đoạn: 3. Placement. Thời gian chạy: 00:00:16.665. Thư mục: `openlane/runs/tungbuoc/31-openroad-stamidpnr`

## Kiểm tra tự động

| Kết quả | Tiêu chí | Chỉ số | Giá trị |
|---|---|---|---|
| KHÔNG ĐẠT | Setup slack ≥ 0 ở corner xấu nhất | `timing__setup__ws` | -5.118 |
| KHÔNG ĐẠT | Hold slack ≥ 0 ở corner xấu nhất | `timing__hold__ws` | -14.01 |
| KHÔNG ĐẠT | Không vi phạm max slew | `design__max_slew_violation__count` | 7719 |
| KHÔNG ĐẠT | Không vi phạm max capacitance | `design__max_cap_violation__count` | 73 |
| KHÔNG ĐẠT | Không vi phạm max fanout | `design__max_fanout_violation__count` | 222 |

## Chỉ số thay đổi

| Chỉ số | Trước | Sau |
|---|---|---|
| `clock__skew__worst_hold` | -1.218 | -3.593 |
| `clock__skew__worst_hold__corner:nom_tt_025C_1v80` | -1.463 | -3.593 |
| `clock__skew__worst_setup` | 1.218 | 2.327 |
| `clock__skew__worst_setup__corner:nom_tt_025C_1v80` | 1.463 | 2.327 |
| `design__max_cap_violation__count` | 38 | 73 |
| `design__max_cap_violation__count__corner:nom_tt_025C_1v80` | 16 | 73 |
| `design__max_fanout_violation__count` | 221 | 222 |
| `design__max_fanout_violation__count__corner:nom_tt_025C_1v80` | 221 | 222 |
| `design__max_slew_violation__count` | 5930 | 7719 |
| `design__max_slew_violation__count__corner:nom_tt_025C_1v80` | 3423 | 7719 |
| `power__internal__total` | 0.006242 | 0.006594 |
| `power__leakage__total` | 1.095e-07 | 5.057e-08 |
| `power__switching__total` | 0.001237 | 0.001557 |
| `power__total` | 0.00748 | 0.008151 |
| `timing__hold__tns` | 0 | -17360 |
| `timing__hold__tns__corner:nom_tt_025C_1v80` | 0 | -17360 |
| `timing__hold__wns` | 0 | -14.01 |
| `timing__hold__wns__corner:nom_tt_025C_1v80` | 0 | -14.01 |
| `timing__hold__ws` | 0.01999 | -14.01 |
| `timing__hold__ws__corner:nom_tt_025C_1v80` | 0.1572 | -14.01 |
| `timing__setup__tns` | 0 | -193.4 |
| `timing__setup__tns__corner:nom_tt_025C_1v80` | 0 | -193.4 |
| `timing__setup__wns` | 0 | -5.118 |
| `timing__setup__wns__corner:nom_tt_025C_1v80` | 0 | -5.118 |
| `timing__setup__ws` | 6.075 | -5.118 |
| `timing__setup__ws__corner:nom_tt_025C_1v80` | 13.24 | -5.118 |

## File báo cáo của LibreLane

- `checks.rpt`
- `clock.rpt`
- `max.rpt`
- `min.rpt`
- `openroad-stamidpnr.log`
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

Xem layout sau step này: `python3 scripts/step.py view 31`

## Đánh giá

(điền sau khi xem số liệu)
