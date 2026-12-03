# Step 12: OpenROAD.STAPrePNR

STA trước đặt cell (clock lý tưởng, chưa có dây). Giai đoạn: 1. Tổng hợp. Thời gian chạy: 00:00:11.911. Thư mục: `openlane/runs/tungbuoc/12-openroad-staprepnr`

Step này tạo hoặc thay đổi: SDF.

## Kiểm tra tự động

| Kết quả | Tiêu chí | Chỉ số | Giá trị |
|---|---|---|---|
| ĐẠT | Setup slack ≥ 0 ở corner xấu nhất | `timing__setup__ws` | 6.075 |
| ĐẠT | Hold slack ≥ 0 ở corner xấu nhất | `timing__hold__ws` | 0.01999 |
| KHÔNG ĐẠT | Không vi phạm max slew | `design__max_slew_violation__count` | 5930 |
| KHÔNG ĐẠT | Không vi phạm max capacitance | `design__max_cap_violation__count` | 38 |
| KHÔNG ĐẠT | Không vi phạm max fanout | `design__max_fanout_violation__count` | 221 |

## Chỉ số thay đổi

| Chỉ số | Trước | Sau |
|---|---|---|
| `clock__skew__worst_hold` | – | -1.218 |
| `clock__skew__worst_hold__corner:nom_tt_025C_1v80` | – | -1.463 |
| `clock__skew__worst_setup` | – | 1.218 |
| `clock__skew__worst_setup__corner:nom_tt_025C_1v80` | – | 1.463 |
| `design__max_cap_violation__count` | – | 38 |
| `design__max_cap_violation__count__corner:nom_tt_025C_1v80` | – | 16 |
| `design__max_fanout_violation__count` | – | 221 |
| `design__max_fanout_violation__count__corner:nom_tt_025C_1v80` | – | 221 |
| `design__max_slew_violation__count` | – | 5930 |
| `design__max_slew_violation__count__corner:nom_tt_025C_1v80` | – | 3423 |
| `power__internal__total` | – | 0.006242 |
| `power__leakage__total` | – | 1.095e-07 |
| `power__switching__total` | – | 0.001237 |
| `power__total` | – | 0.00748 |
| `timing__hold__tns` | – | 0 |
| `timing__hold__tns__corner:nom_tt_025C_1v80` | – | 0 |
| `timing__hold__wns` | – | 0 |
| `timing__hold__wns__corner:nom_tt_025C_1v80` | – | 0 |
| `timing__hold__ws` | – | 0.01999 |
| `timing__hold__ws__corner:nom_tt_025C_1v80` | – | 0.1572 |
| `timing__setup__tns` | – | 0 |
| `timing__setup__tns__corner:nom_tt_025C_1v80` | – | 0 |
| `timing__setup__wns` | – | 0 |
| `timing__setup__wns__corner:nom_tt_025C_1v80` | – | 0 |
| `timing__setup__ws` | – | 6.075 |
| `timing__setup__ws__corner:nom_tt_025C_1v80` | – | 13.24 |

## File báo cáo của LibreLane

- `nom_ff_n40C_1v95/checks.rpt`
- `nom_ff_n40C_1v95/clock.rpt`
- `nom_ff_n40C_1v95/max.rpt`
- `nom_ff_n40C_1v95/min.rpt`
- `nom_ff_n40C_1v95/power.rpt`
- `nom_ff_n40C_1v95/skew.max.rpt`
- `nom_ff_n40C_1v95/skew.min.rpt`
- `nom_ff_n40C_1v95/tns.max.rpt`
- `nom_ff_n40C_1v95/tns.min.rpt`
- `nom_ff_n40C_1v95/unpropagated.rpt`
- `nom_ff_n40C_1v95/violator_list.rpt`
- `nom_ff_n40C_1v95/wns.max.rpt`
- `nom_ff_n40C_1v95/wns.min.rpt`
- `nom_ff_n40C_1v95/ws.max.rpt`
- `nom_ff_n40C_1v95/ws.min.rpt`
- `nom_ss_100C_1v60/checks.rpt`
- `nom_ss_100C_1v60/clock.rpt`
- `nom_ss_100C_1v60/max.rpt`
- `nom_ss_100C_1v60/min.rpt`
- `nom_ss_100C_1v60/power.rpt`
- `nom_ss_100C_1v60/skew.max.rpt`
- `nom_ss_100C_1v60/skew.min.rpt`
- `nom_ss_100C_1v60/tns.max.rpt`
- `nom_ss_100C_1v60/tns.min.rpt`
- `nom_ss_100C_1v60/unpropagated.rpt`
- `nom_ss_100C_1v60/violator_list.rpt`
- `nom_ss_100C_1v60/wns.max.rpt`
- `nom_ss_100C_1v60/wns.min.rpt`
- `nom_ss_100C_1v60/ws.max.rpt`
- `nom_ss_100C_1v60/ws.min.rpt`
- `nom_tt_025C_1v80/checks.rpt`
- `nom_tt_025C_1v80/clock.rpt`
- `nom_tt_025C_1v80/max.rpt`
- `nom_tt_025C_1v80/min.rpt`
- `nom_tt_025C_1v80/power.rpt`
- `nom_tt_025C_1v80/skew.max.rpt`
- `nom_tt_025C_1v80/skew.min.rpt`
- `nom_tt_025C_1v80/tns.max.rpt`
- `nom_tt_025C_1v80/tns.min.rpt`
- `nom_tt_025C_1v80/unpropagated.rpt`
- `nom_tt_025C_1v80/violator_list.rpt`
- `nom_tt_025C_1v80/wns.max.rpt`
- `nom_tt_025C_1v80/wns.min.rpt`
- `nom_tt_025C_1v80/ws.max.rpt`
- `nom_tt_025C_1v80/ws.min.rpt`
- `summary.rpt`

## Đánh giá

(điền sau khi xem số liệu)
