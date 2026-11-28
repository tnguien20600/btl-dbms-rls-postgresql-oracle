# Bảo mật mức dòng, mức cột và tối ưu truy vấn trên PostgreSQL 18, đối chứng Oracle Database

Source code và kết quả demo của bài tập lớn cuối kỳ môn Hệ quản trị CSDL: 
*Triển khai và đánh giá cơ chế bảo mật mức dòng, mức cột và tối ưu hóa truy vấn trên PostgreSQL 18, đối chứng Oracle Database*.

Bối cảnh là một hệ ví điện tử gồm chi nhánh, khách hàng, ví, giao dịch, nhân viên và ca trực. Mọi ca thử và phép đo đều chạy trong **phiên đăng nhập thật** của các tài khoản thử. Các tài khoản này không phải superuser và không sở hữu bảng: `u_owner_a`, `u_owner_b` (chủ ví), `sp_01`, `sp_02` (hỗ trợ), `kyc_01` (KYC).

## CÁC CÂU HỎI NGHIÊN CỨU 

- **RQ1 – Row-Level Security.** Chủ ví chỉ thấy dữ liệu của mình. Nhân viên chỉ thấy khách hàng thuộc chi nhánh mình đang có ca, trong khung giờ `shift_start <= now() < shift_end`. Phạm vi lan từ `customers` sang `wallets` và `transactions`, nên vẫn đúng khi JOIN 3 bảng hoặc khi truy vấn trực tiếp `transactions`. `WITH CHECK` chặn UPDATE đưa dòng ra ngoài phạm vi (KYC) và chặn INSERT giao dịch vào ví của người khác. Oracle đối chứng bằng VPD với `update_check => TRUE`.
- **RQ2 – Quyền theo cột.** Nhân viên hỗ trợ không được đọc cột `phone`, chỉ đọc được cột sinh `phone_last4` (`GENERATED ALWAYS AS (right(phone, 4)) STORED`). Oracle tính `phone_last4` bằng `SUBSTR` trong khung nhìn.
- **RQ3 – Chi phí truy vấn.** Đo p95 của truy vấn "20 giao dịch mới nhất của một ví" (JOIN `transactions`–`wallets`–`customers`) do `sp_01` chạy, ở ba cấu hình:
  - **C0**: tắt RLS/VPD;
  - **C1**: bật RLS/VPD;
  - **C2**: C1 + chỉ mục ghép `ix_tx_wallet_time (wallet_id, occurred_at DESC, transaction_id DESC)`.

  Quyền cột giữ nguyên ở cả ba cấu hình. Mỗi lần đo đều kiểm tra kết quả trả về ở C0/C1/C2 có giống hệt nhau không.

## Môi trường

| Thành phần | Phiên bản |
| --- | --- |
| Máy | Windows 11 Pro, Intel Core i7-12700H, RAM 39,7 GB |
| PostgreSQL | 18.6 (bộ cài EDB), tham số mặc định |
| Oracle | Oracle AI Database 26ai Free 23.26.4, PDB `FREEPDB1` |
| Python | 3.11 + `psycopg[binary]` 3, `oracledb`, `matplotlib` |

## Cấu trúc thư mục

```
sql/                            PostgreSQL (chạy bằng postgres trong psql / PSQL Tool)
  00_roles_and_databases.sql    3 nhóm vai trò, 5 tài khoản thử, 2 CSDL wallet_100k, wallet_1m
  01_schema.sql                 6 bảng và chỉ mục nền
  02_load_data.sql              sinh dữ liệu tất định theo :n_tx; in số dòng, phân bố, md5_transactions
  03_security_policies.sql      đặc quyền (bảng + cột) và chính sách RLS -> trạng thái C1
  06_export_csv.sql             xuất CSV từ wallet_1m để nạp sang Oracle
  config_c0/c1/c2.sql           chuyển cấu hình C0/C1/C2; config_show.sql in trạng thái hiện tại
python/
  tests_pg.py                   27 ca thử RQ1/RQ2 bằng tài khoản thật -> security_cases_pg_*.csv
  plans_pg.py                   EXPLAIN (ANALYZE, BUFFERS, VERBOSE) bằng phiên sp_01 -> plan_pg_*, result_pg_*
  bench_rq3.py                  p95, tương đương C0/C1/C2, chi phí ghi, dung lượng chỉ mục
  make_chart_5_1.py             vẽ Biểu đồ 5.1 từ p95_by_run_*.csv
  compare_systems.py            gộp hai hệ -> bang_6_1_1m.csv, cross_equivalence, derived_p95, Biểu đồ 6.1
oracle/sql/
  00_ora_users.sql              người dùng WALLET, 3 vai trò, 5 tài khoản thử (chạy bằng sysdba trong FREEPDB1)
  01_ora_schema.sql             lược đồ Oracle (ánh xạ kiểu từ PostgreSQL)
  03_ora_security.sql           context WALLET_CTX, trigger đăng nhập, hàm và chính sách VPD, khung nhìn
  ora_config_c0/c1/c2.sql, ora_config_show.sql
oracle/python/
  ora_common.py                 kết nối, câu truy vấn RQ3, md5, p95 dùng chung
  load_oracle.py                nạp CSV vào Oracle, in md5 để so với PostgreSQL
  tests_oracle.py               kịch bản đối chứng 1: 7 ca (đọc phạm vi + UPDATE ra ngoài phạm vi)
  ora_plans.py                  DBMS_XPLAN.DISPLAY_CURSOR('ALLSTATS LAST') cho phiên sp_01
  bench_rq3_oracle.py           kịch bản đối chứng 2: p95 theo đúng quy trình của bench_rq3.py
out/                            kết quả thực nghiệm (xem bảng bên dưới)
  hinh/                         ảnh chụp màn hình và ảnh dựng từ tệp kế hoạch
  logs/                         đầu ra của từng bước (step2_* … step13_*)
  taskmgr_rerun*/               lần chạy lại chỉ để chụp Task Manager (không phải số liệu chính thức)
  TOM_TAT_KET_QUA.md            tóm tắt toàn bộ số liệu; NHAT_KY_SUA_LOI.md: các lỗi đã gặp và cách sửa
KICH_BAN_THUC_NGHIEM.md         kịch bản chi tiết các bước, danh sách 27 ca thử, sự cố thường gặp
```

`out/export_*.csv` (khoảng 79 MB) không được đưa vào repo. Có thể sinh lại bằng `sql/06_export_csv.sql`.

## Chạy lại

Cài thư viện: `py -m pip install "psycopg[binary]" matplotlib oracledb`. Các lệnh dưới đây giả định mã nguồn nằm ở `C:/btl` và kết quả ghi vào `C:/btl/out`.

> **Mật khẩu.** Mật khẩu người quản trị (`postgres`, `SYSTEM`) truyền bằng tham số `--admin-password` / `--system-password`, không lưu trong mã. Các tài khoản thử dùng **mật khẩu mặc định trong script**: `Btl@2026` cho PostgreSQL, `Btl2026` cho Oracle.

**PostgreSQL**: chạy trong psql bằng `postgres`. Thực hiện bước 2-3 cho cả hai CSDL: `wallet_100k` với `n_tx 100000`, `wallet_1m` với `n_tx 1000000`.

```
\i 'C:/btl/sql/00_roles_and_databases.sql'
\c wallet_1m
\i 'C:/btl/sql/01_schema.sql'
\set n_tx 1000000
\i 'C:/btl/sql/02_load_data.sql'
\i 'C:/btl/sql/03_security_policies.sql'
```

Sau đó chạy trong Command Prompt, lặp lại với `--db wallet_100k`. 

```
cd C:\btl\python
py tests_pg.py  --db wallet_1m --admin-password <mk> --out C:/btl/out
py plans_pg.py  --db wallet_1m --admin-password <mk> --sql-dir C:/btl/sql --out C:/btl/out
py bench_rq3.py --db wallet_1m --admin-password <mk> --sql-dir C:/btl/sql --out C:/btl/out
py make_chart_5_1.py --out C:/btl/out
```

**Oracle (quy mô 1.000.000 giao dịch).** 

```
sqlplus / as sysdba    ->  ALTER SESSION SET CONTAINER = FREEPDB1;  @C:/btl/oracle/sql/00_ora_users.sql
psql (wallet_1m)       ->  \set outdir 'C:/btl/out'   \i 'C:/btl/sql/06_export_csv.sql'
sqlplus wallet/<mk thử>@localhost:1521/FREEPDB1 @C:/btl/oracle/sql/01_ora_schema.sql
cd C:\btl\oracle\python
py load_oracle.py --src wallet_1m --csv-dir C:/btl/out          (md5 phải trùng với wallet_1m)
sqlplus wallet/<mk thử>@localhost:1521/FREEPDB1 @C:/btl/oracle/sql/03_ora_security.sql
py tests_oracle.py --tag ora_1m --out C:/btl/out
py ora_plans.py --tag ora_1m --system-password <mk SYSTEM> --sql-dir C:/btl/oracle/sql --out C:/btl/out
py bench_rq3_oracle.py --tag ora_1m --sql-dir C:/btl/oracle/sql --out C:/btl/out
cd C:\btl\python && py compare_systems.py --out C:/btl/out
```

## Bảng tra: báo cáo ↔ tệp trong `out/`

| Mục trong báo cáo | Tệp |
| --- | --- |
| Hình 1.2, Hình 2.1 (phiên bản, ngữ cảnh phiên) | `hinh/hinh_1_2_*.png`, `hinh/hinh_2_1a_*.png`, `hinh/hinh_2_1b_*.png` |
| Hình 3.1, mục 3.2 (lược đồ) | `hinh/hinh_3_1_dt_wallet.png`, `hinh/hinh_3_2_d_customers.png` |
| Mục 3.3 (dữ liệu, md5, giao dịch trùng thời điểm) | `logs/step3_load_*.txt`, `hinh/hinh_3_3a_*.png`, `hinh/hinh_3_3b_*.png` |
| Mục 4.1 (bật RLS, chính sách, quyền cột) | `hinh/hinh_4_1a/b/c_*.png`, `logs/step4_security_*.txt` |
| Bảng 5.1 (27 ca thử PostgreSQL) | `security_cases_pg_wallet_1m.csv`, `security_cases_pg_wallet_100k.csv`, `hinh/bang_5_1_vai_tro_pg.png` |
| Hình 5.1, 5.2 (UPDATE/INSERT bị chặn, đọc `phone`) | `hinh/hinh_5_1a_kyc01_update.png`, `hinh/hinh_5_1b_owner_a_insert.png`, `hinh/hinh_5_2_sp01_phone.png` |
| Hình 5.3, mục 5.4.4 (kế hoạch PG C1/C2) | `plan_pg_wallet_1m_C1.txt`, `plan_pg_wallet_1m_C2.txt` (cả C0, 100k), `hinh/hinh_5_3_*.png` |
| Mục 5.5.1 (C0/C1/C2 trả cùng kết quả) | `result_pg_*.txt`, `equivalence_wallet_*.csv` |
| Biểu đồ 5.1, Bảng 5.2 (p95, chi phí ghi, chỉ mục, tài nguyên) | `p95_summary_wallet_*.csv`, `p95_by_run_wallet_*.csv`, `requests_wallet_*.csv`, `write_cost_wallet_*.csv`, `index_bytes_wallet_*.csv`, `bieu_do_5_1_p95_postgresql.png`, `hinh/taskmgr_pg_*.png` |
| Mục 6.1.1 (cùng dữ liệu, cùng kết quả giữa hai hệ) | `logs/step10_load_oracle.txt`, `cross_equivalence_1m.csv` |
| Bảng 6.1, Hình 6.2 (kịch bản 1: UPDATE ra ngoài phạm vi) | `bang_6_1_1m.csv`, `security_cases_ora_ora_1m.csv`, `hinh/hinh_6_2_kyc01_ora28115.png`, `hinh/hinh_6_x_ora_*.png` |
| Hình 6.1, mục 6.3 (kế hoạch Oracle C1/C2) | `plan_ora_ora_1m_C1.txt`, `plan_ora_ora_1m_C2.txt` (cả C0), `result_ora_ora_1m_C*.txt`, `hinh/hinh_6_1_*.png` |
| Biểu đồ 6.1 (% thay đổi p95 trong từng hệ) | `p95_summary_ora_1m.csv`, `derived_p95.csv`, `bieu_do_6_1_p95_change.png`, `hinh/taskmgr_ora_*.png` |

## Kết quả chính

Số liệu lấy từ `out/TOM_TAT_KET_QUA.md`.

- **PostgreSQL đạt 27/27 ca** ở cả `wallet_100k` và `wallet_1m`. Vi phạm `WITH CHECK` trả lỗi `42501 new row violates row-level security policy`. Thiếu quyền trả lỗi `42501 permission denied`. Ca đối chứng R1-22: superuser đếm được 10000 giao dịch ở ví 3, trong khi `sp_01` đếm được 0.
- **Oracle đạt 7/7 ca.** Lần chạy đầu chỉ đạt 6/7: Oracle 26ai trả `ORA-41900` thay vì `ORA-01031` như kịch bản kỳ vọng. Chi tiết trong `NHAT_KY_SUA_LOI.md`. Ca R1-16 bị chặn bằng `ORA-28115 policy with check option violation`.
- **Hai hệ chạy trên cùng một bộ dữ liệu 1M.** `md5_transactions = df4441e5d5fc95003326a07dac5b8f57` trùng nhau ở PostgreSQL và Oracle. Kết quả RQ3 ở C1 giống hệt nhau giữa hai hệ (24/24 ví). Trong từng hệ, C0/C1/C2 cũng cho kết quả giống nhau: 0 ví khác biệt.
- **p95, nhóm ví nhiều giao dịch, quy mô 1M**: trung vị của 5 lượt, đơn vị ms.

  | Hệ | C0 | C1 | C2 | C0→C1 | C1→C2 |
  | --- | --- | --- | --- | --- | --- |
  | PostgreSQL | 7.9788 | 21.7520 | 0.4552 | +172.6% | −97.9% |
  | Oracle | 28.9247 | 34.4651 | 0.3120 | +19.2% | −99.1% |

  Ở C1, cả hai hệ đều đọc khoảng 10.000 giao dịch của ví rồi mới sắp xếp. Phía PostgreSQL, chính sách RLS được kiểm tra cho từng dòng (`SubPlan loops=10000`).
  Ở C2, chỉ mục ghép cho phép đọc thẳng 20 dòng mới nhất, không còn bước `Sort`. Chỉ nên so **xu hướng % trong từng hệ**, không so mili giây giữa hai hệ, vì bản Oracle Free bị giới hạn tài nguyên.
