# Step 38: OpenROAD.STAMidPNR-2

STA sau khi sửa timing. Giai đoạn: 4. CTS. Thời gian chạy: 00:00:25.911. Thư mục: `openlane/runs/tungbuoc/38-openroad-stamidpnr-2`

## Kiểm tra tự động

| Kết quả | Tiêu chí | Chỉ số | Giá trị |
|---|---|---|---|
| ĐẠT | Setup slack ≥ 0 ở corner xấu nhất | `timing__setup__ws` | 15.48 |
| ĐẠT | Hold slack ≥ 0 ở corner xấu nhất | `timing__hold__ws` | 0.2868 |

## Chỉ số thay đổi

| Chỉ số | Trước | Sau |
|---|---|---|
| `clock__skew__worst_setup` | 0.3207 | 0.3199 |
| `clock__skew__worst_setup__corner:nom_tt_025C_1v80` | 0.3207 | 0.3199 |
| `power__internal__total` | 0.006317 | 0.006431 |
| `power__leakage__total` | 5.927e-08 | 6.326e-08 |
| `power__switching__total` | 0.002731 | 0.002796 |
| `power__total` | 0.009048 | 0.009228 |
| `timing__hold__ws` | 0.125 | 0.2868 |
| `timing__hold__ws__corner:nom_tt_025C_1v80` | 0.125 | 0.2868 |
| `timing__setup__ws` | 15.5 | 15.48 |
| `timing__setup__ws__corner:nom_tt_025C_1v80` | 15.5 | 15.48 |

## File báo cáo của LibreLane

- `checks.rpt`
- `clock.rpt`
- `max.rpt`
- `min.rpt`
- `openroad-stamidpnr-2.log`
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

Xem layout sau step này: `python3 scripts/step.py view 38`

## Đánh giá

(điền sau khi xem số liệu)
