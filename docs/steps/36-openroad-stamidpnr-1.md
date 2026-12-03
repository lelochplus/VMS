# Step 36: OpenROAD.STAMidPNR-1

STA sau CTS. Giai đoạn: 4. CTS. Thời gian chạy: 00:00:12.910. Thư mục: `openlane/runs/tungbuoc/36-openroad-stamidpnr-1`

## Kiểm tra tự động

| Kết quả | Tiêu chí | Chỉ số | Giá trị |
|---|---|---|---|
| ĐẠT | Setup slack ≥ 0 ở corner xấu nhất | `timing__setup__ws` | 15.5 |
| ĐẠT | Hold slack ≥ 0 ở corner xấu nhất | `timing__hold__ws` | 0.125 |
| ĐẠT | Không vi phạm max slew | `design__max_slew_violation__count` | 0 |
| ĐẠT | Không vi phạm max capacitance | `design__max_cap_violation__count` | 0 |
| KHÔNG ĐẠT | Không vi phạm max fanout | `design__max_fanout_violation__count` | 67 |

## Chỉ số thay đổi

| Chỉ số | Trước | Sau |
|---|---|---|
| `clock__skew__worst_hold` | -3.593 | -0.4362 |
| `clock__skew__worst_hold__corner:nom_tt_025C_1v80` | -3.593 | -0.4362 |
| `clock__skew__worst_setup` | 2.327 | 0.3207 |
| `clock__skew__worst_setup__corner:nom_tt_025C_1v80` | 2.327 | 0.3207 |
| `design__max_cap_violation__count` | 73 | 0 |
| `design__max_cap_violation__count__corner:nom_tt_025C_1v80` | 73 | 0 |
| `design__max_fanout_violation__count` | 222 | 67 |
| `design__max_fanout_violation__count__corner:nom_tt_025C_1v80` | 222 | 67 |
| `design__max_slew_violation__count` | 7719 | 0 |
| `design__max_slew_violation__count__corner:nom_tt_025C_1v80` | 7719 | 0 |
| `power__internal__total` | 0.006594 | 0.006317 |
| `power__leakage__total` | 5.057e-08 | 5.927e-08 |
| `power__switching__total` | 0.001557 | 0.002731 |
| `power__total` | 0.008151 | 0.009048 |
| `timing__hold__tns` | -17360 | 0 |
| `timing__hold__tns__corner:nom_tt_025C_1v80` | -17360 | 0 |
| `timing__hold__wns` | -14.01 | 0 |
| `timing__hold__wns__corner:nom_tt_025C_1v80` | -14.01 | 0 |
| `timing__hold__ws` | -14.01 | 0.125 |
| `timing__hold__ws__corner:nom_tt_025C_1v80` | -14.01 | 0.125 |
| `timing__setup__tns` | -193.4 | 0 |
| `timing__setup__tns__corner:nom_tt_025C_1v80` | -193.4 | 0 |
| `timing__setup__wns` | -5.118 | 0 |
| `timing__setup__wns__corner:nom_tt_025C_1v80` | -5.118 | 0 |
| `timing__setup__ws` | -5.118 | 15.5 |
| `timing__setup__ws__corner:nom_tt_025C_1v80` | -5.118 | 15.5 |

## File báo cáo của LibreLane

- `checks.rpt`
- `clock.rpt`
- `max.rpt`
- `min.rpt`
- `openroad-stamidpnr-1.log`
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

Xem layout sau step này: `python3 scripts/step.py view 36`

## Đánh giá

(điền sau khi xem số liệu)
