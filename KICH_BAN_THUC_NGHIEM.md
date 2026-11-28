# Kịch bản thực nghiệm Phần II: RLS và chi phí truy vấn trên PostgreSQL 18, đối chứng Oracle 26ai Free


Kịch bản dựa trên góp ý của giảng viên trong buổi làm việc ngày 23/11/2026
| Nhận xét | Đã sửa trong kịch bản |
| --- | --- |
| 1. Chốt RLS + chi phí truy vấn là trục chính; Oracle chỉ 1–2 kịch bản đối chứng | RQ1 (RLS) và RQ3 (chi phí) là trục chính; RQ2 (số điện thoại, quyền cột) giữ ở mức phụ, 5 ca. C0 → C1 chỉ bật/tắt RLS, quyền cột giữ nguyên ở mọi cấu hình. Oracle còn 2 kịch bản, chỉ ở quy mô 1M |
| 2. Kiểm chứng bằng nhiều tài khoản thật; có SELECT/JOIN và INSERT/UPDATE bị từ chối; không kết luận bằng superuser/chủ bảng | Mọi ca thử, kế hoạch thực thi và phép đo đều chạy trong phiên **đăng nhập thật** bằng `u_owner_a`, `sp_01`, `kyc_01`. Các tài khoản này không phải superuser, không sở hữu bảng. Thêm 3 ca INSERT. Thêm 1 ca **đối chứng** cho thấy superuser bỏ qua RLS |
| 3. Phải trình diễn được truy vấn, chính sách, ca thử; ba cấu hình phải trả dữ liệu tương đương | Mỗi bước có minh chứng (ảnh, CSV, tệp kế hoạch). Script đo p95 tự kiểm tra cả 24 ví trả kết quả y hệt nhau ở C0, C1, C2; `plans_pg.py` ghi kết quả để so bằng `fc` |

> **Trạng thái chạy thử.** Phần PostgreSQL đã chạy thử trên PostgreSQL 16 (Linux) ở cả 100k và 1M: 27/27 ca đạt, kế hoạch thu được bằng phiên `sp_01`, kết quả C0/C1/C2 trùng nhau. **Phần Oracle chưa chạy thử** vì môi trường của mình không có Oracle; lần chạy đầu có thể cần sửa vài chỗ. Số liệu đưa vào báo cáo phải lấy từ máy Windows của nhóm (PostgreSQL 18, Oracle 26ai Free).

---

## 0. Bộ file và thứ tự chạy

```
C:\btl\
├─ sql\                          (chạy trong pgAdmin 4 -> PSQL Tool, bằng postgres)
│   00_roles_and_databases.sql   vai trò + 2 CSDL                      (1 lần)
│   01_schema.sql                6 bảng + chỉ mục nền                   (mỗi CSDL)
│   02_load_data.sql             sinh dữ liệu tất định                  (mỗi CSDL)
│   03_security_policies.sql     đặc quyền + chính sách RLS -> C1       (mỗi CSDL)
│   06_export_csv.sql            xuất CSV để nạp sang Oracle            (chỉ wallet_1m)
│   config_c0.sql / config_c1.sql / config_c2.sql / config_show.sql
├─ python\                       (chạy trong Command Prompt)
│   tests_pg.py                  27 ca thử, đăng nhập thật              -> Bảng 5.1
│   plans_pg.py                  EXPLAIN bằng phiên sp_01, C0/C1/C2      -> Hình 5.3
│   bench_rq3.py                 p95, tương đương kết quả, chi phí ghi   -> Biểu đồ 5.1, Bảng 5.2
│   make_chart_5_1.py            vẽ Biểu đồ 5.1
│   compare_systems.py           gộp hai hệ                             -> Bảng 6.1, Biểu đồ 6.1
└─ oracle\
    ├─ sql\    00_ora_users.sql, 01_ora_schema.sql, 03_ora_security.sql, ora_config_c0/c1/c2.sql, ora_config_show.sql
    └─ python\ ora_common.py, load_oracle.py, tests_oracle.py, ora_plans.py, bench_rq3_oracle.py
```

| Bước | Việc | Minh chứng → mục báo cáo |
| --- | --- | --- |
| 1 | Vai trò và CSDL | Ảnh danh sách tài khoản → 5.1 |
| 2 | Lược đồ | Ảnh `\d wallet.customers`, `\dt wallet.*` → 3.2, Hình 3.1 |
| 3 | Nạp dữ liệu 100k, 1M | Số dòng, phân bố, md5, giao dịch trùng thời điểm → 3.3 |
| 4 | Đặc quyền + RLS | Ảnh chính sách, quyền → 4.1.1, 4.2.1, 5.1 |
| 5 | 27 ca thử bằng tài khoản thật | `security_cases_pg_*.csv` → Bảng 5.1; ảnh chụp tay → Hình 5.1, 5.2 |
| 6 | Kế hoạch C0/C1/C2 bằng phiên `sp_01` | `plan_pg_*.txt`, `result_pg_*.txt` → Hình 5.3, 5.4.4, 5.5.1 |
| 7 | Đo p95, chi phí ghi | CSV p95, `equivalence_*`, `write_cost_*`, `index_bytes_*` → 5.4, 5.5, Bảng 5.2 |
| 8 | Biểu đồ 5.1 | `bieu_do_5_1_p95_postgresql.png` |
| 9–13 | Oracle: 2 kịch bản đối chứng ở 1M | Bảng 6.1, Hình 6.1, Biểu đồ 6.1 |

---

# PHẦN A. POSTGRESQL

## 1. Chuẩn bị máy

1. Chép các thư mục vào `C:\btl\` và tạo thêm `C:\btl\out`.
2. Cài Python 3 (tick "Add python.exe to PATH"), rồi chạy trong Command Prompt:
   ```
   py -m pip install "psycopg[binary]" matplotlib oracledb
   ```
3. Trong pgAdmin 4, chuột phải server → **PSQL Tool** (CSDL `postgres`). Ghi lại cho 1.6.2 và Bảng 2.1:
   ```sql
   SELECT version();
   SHOW shared_buffers; SHOW work_mem; SHOW jit; SHOW io_method;
   ```
4. Chạy file trong PSQL Tool bằng `\i 'C:/btl/sql/<tên>.sql'` (dấu `/`). Đổi CSDL bằng `\c wallet_1m`.

## 2. Bước 1: vai trò và hai CSDL

```
\i 'C:/btl/sql/00_roles_and_databases.sql'
```

Tạo ba nhóm vai trò `app_customer`, `app_support`, `app_kyc` và năm tài khoản đăng nhập `u_owner_a`, `u_owner_b`, `sp_01`, `sp_02`, `kyc_01` (mật khẩu `Btl@2026`). Không tài khoản nào là superuser.

Tạo hai CSDL `wallet_100k`, `wallet_1m`, đặt múi giờ mặc định UTC. **Chụp** bảng cuối script.

## 3. Bước 2–3: lược đồ và dữ liệu

```
\c wallet_100k
\i 'C:/btl/sql/01_schema.sql'
\set n_tx 100000
\i 'C:/btl/sql/02_load_data.sql'

\c wallet_1m
\i 'C:/btl/sql/01_schema.sql'
\set n_tx 1000000
\i 'C:/btl/sql/02_load_data.sql'
```

| Thành phần | Quy tắc sinh |
| --- | --- |
| Chi nhánh | BR01–BR05 |
| Khách hàng | 20.000; khách *i* thuộc `BR0{1 + (i−1) mod 5}` → mỗi chi nhánh 4.000 |
| Ví | 25.000; ví *w* thuộc khách `(w−1) mod 20000 + 1` |
| Giao dịch | 20% dồn vào 20 ví "nhiều giao dịch" (ví 1–20); 80% rải đều ví 21–25000; thời điểm trong 300 ngày từ 01/01/2026 |
| Trùng thời điểm | Ví 1: các giao dịch hạng 19–22 cùng thời điểm, ranh giới 20 dòng chỉ phân định bằng `transaction_id DESC` |
| Tài khoản chủ ví | Khách 1 (BR01) = `u_owner_a`; khách 6 (BR01) = `u_owner_b` |
| Ca | `sp_01` ở BR01; `sp_02` ở BR02; `kyc_01` ở BR01 + BR02; từ 1 ngày trước đến 30 ngày sau lúc nạp |
| Hạt giống | `hashtextextended(…, 42)`: cùng `n_tx` → cùng dữ liệu trên mọi máy |

**Chép số liệu** in cuối script vào 3.3: số dòng, phân bố theo nhóm ví, `md5_transactions`, 23 giao dịch mới nhất của ví 1. **Chụp** `\d wallet.customers` (cột `phone_last4 … generated always as … stored`).

## 4. Bước 4: đặc quyền và chính sách RLS

```
\i 'C:/btl/sql/03_security_policies.sql'
```

Chạy trong cả hai CSDL. Kết quả là trạng thái C1.

| Lớp | Đối tượng | Quy tắc |
| --- | --- | --- |
| Đặc quyền | `wallets`, `transactions` | SELECT cho cả ba nhóm; **INSERT `transactions` chỉ cho chủ ví** |
| Đặc quyền | `customers` | Chủ ví, KYC: SELECT mọi cột; KYC: UPDATE(`branch_id`); hỗ trợ: SELECT các cột trừ `phone` (RQ2, phụ) |
| RLS | `shift_assignments` | Nhân viên chỉ thấy ca của mình |
| RLS SELECT | `customers` | Chủ ví: `owner_role = current_user`. Nhân viên: có ca ở đúng chi nhánh và `shift_start <= now() < shift_end` |
| RLS UPDATE | `customers` (KYC) | `USING` (dòng cũ) + `WITH CHECK` (giá trị mới), cùng điều kiện ca |
| RLS SELECT | `wallets`, `transactions` | Phạm vi "lan" qua truy vấn con: ví hiện khi hồ sơ chủ ví được thấy; giao dịch hiện khi ví được thấy |
| RLS INSERT | `transactions` (chủ ví) | `WITH CHECK`: chỉ tạo giao dịch trên ví mình được thấy |

Bảng thuộc sở hữu `postgres`. Superuser và chủ bảng **luôn bỏ qua RLS**, nên không có kết luận nào lấy từ phiên `postgres`. **Chụp** ba bảng kiểm tra cuối script.

## 5. Bước 5: 27 ca thử bằng tài khoản thật (Bảng 5.1)

```
cd C:\btl\python
py tests_pg.py --db wallet_1m --admin-password <mk postgres> --out C:/btl/out
py tests_pg.py --db wallet_100k --admin-password <mk postgres> --out C:/btl/out
```

Script mở **một phiên đăng nhập riêng** cho từng tài khoản `u_owner_a`, `sp_01`, `kyc_01`, chạy câu lệnh trong phiên đó, và ghi kết quả vào cột `actual`. Phiên `postgres` chỉ dùng để:

- tính đáp án kỳ vọng bằng điều kiện viết tay;
- đổi ca hoặc số điện thoại rồi khôi phục;
- chạy ca đối chứng R1-22.

Mọi INSERT/UPDATE của tài khoản thử đều `ROLLBACK`.

| Mã | Tài khoản | Nội dung | Kỳ vọng |
| --- | --- | --- | --- |
| R1-01 | u_owner_a | Đọc toàn bộ `customers` | Chỉ hồ sơ 1 |
| R1-02 | u_owner_a | Đọc hồ sơ khách 6 (người khác, cùng chi nhánh) | 0 dòng, không lỗi |
| R1-03 | u_owner_a | JOIN 3 bảng | Đúng số giao dịch và mã băm tập mã |
| R1-04 | sp_01 | JOIN 3 bảng, 20 GD mới nhất ví 20001 | Đúng danh sách |
| R1-05 | sp_01 | 20 GD mới nhất ví 1 (trùng thời điểm ở ranh giới) | Đúng danh sách và thứ tự |
| R1-06 | sp_01 | JOIN 3 bảng trên ví 3 (khách BR03) | 0 |
| R1-07 | sp_01 | Đếm GD ví 3 chỉ từ `transactions`, không JOIN | 0 (phạm vi lan sang giao dịch) |
| R1-08 | sp_01 | Đếm hồ sơ thấy được | 4.000 (= BR01) |
| R1-09 | kyc_01 | Đếm hồ sơ thấy được | 8.000 (= BR01 + BR02) |
| R1-10 | sp_01 | Ngay sau thời điểm đầu ca | Thấy |
| R1-11 | sp_01 | Trước đầu ca 10 giây | 0 |
| R1-12 | sp_01 | 10 giây trước cuối ca | Thấy |
| R1-13 | sp_01 | Ngay sau thời điểm cuối ca | 0 |
| R1-14 | kyc_01 | UPDATE khách 6 BR01 → BR02 | 1 dòng |
| R1-15 | kyc_01 | UPDATE khách 3 (BR03, bị ẩn) | 0 dòng |
| R1-16 | kyc_01 | UPDATE khách 6 → BR03 | `42501 new row violates row-level security policy` |
| R1-17 | (postgres kiểm tra) | Chi nhánh khách 6 sau đó | Vẫn BR01 |
| R1-18 | sp_01 | UPDATE `branch_id` | `42501 permission denied` |
| R1-19 | u_owner_a | INSERT giao dịch vào ví 20001 của mình | 1 dòng |
| R1-20 | u_owner_a | INSERT giao dịch vào ví 6 của người khác | `42501 new row violates row-level security policy` |
| R1-21 | sp_01 | INSERT giao dịch | `42501 permission denied` |
| R1-22 | postgres | **Đối chứng:** đếm GD ví 3 bằng superuser | Khác 0 (bỏ qua RLS), trái với R1-07 |
| R2-01 | sp_01 | Đọc `phone_last4` khách 1 | 4 số cuối |
| R2-02 | sp_01 | Đọc `phone` | `42501 permission denied` |
| R2-03 | u_owner_a | Đọc `phone` của mình | Đủ 10 số |
| R2-04 | sp_01 | Sau khi đổi 6 số đầu: `phone_last4` | Không đổi |
| R2-05 | u_owner_a | Sau khi đổi 6 số đầu: `phone` | Số mới |

Khi viết 5.2.3, phân biệt bốn kiểu kết quả:

- **thành công** (R1-14, R1-19);
- **thành công 0 dòng** do dòng bị ẩn (R1-15);
- **lỗi chính sách** `WITH CHECK` (R1-16, R1-20);
- **lỗi đặc quyền** (R1-18, R1-21).

R1-22 dùng để giải thích vì sao mọi kết luận khác đều lấy từ tài khoản thử.

**Ảnh chụp tay cho Hình 5.1 và 5.2** (cũng là phần trình diễn trước lớp). Trong pgAdmin, đăng ký thêm server cùng máy với Username `kyc_01`, `u_owner_a`, `sp_01`, rồi mở PSQL Tool **từ chính các server đó**:

```sql
-- cửa sổ kyc_01 (Hình 5.1a: UPDATE)
SELECT current_user, now();
BEGIN; UPDATE wallet.customers SET branch_id = 'BR02' WHERE customer_id = 6; ROLLBACK;  -- UPDATE 1
BEGIN; UPDATE wallet.customers SET branch_id = 'BR02' WHERE customer_id = 3; ROLLBACK;  -- UPDATE 0
BEGIN; UPDATE wallet.customers SET branch_id = 'BR03' WHERE customer_id = 6; ROLLBACK;  -- lỗi WITH CHECK

-- cửa sổ u_owner_a (Hình 5.1b: INSERT)
SELECT current_user;
BEGIN; INSERT INTO wallet.transactions VALUES (9000001, 20001, now(), 50000, 'PAYMENT', NULL); ROLLBACK; -- INSERT 0 1
BEGIN; INSERT INTO wallet.transactions VALUES (9000002, 6, now(), 50000, 'PAYMENT', NULL); ROLLBACK;     -- lỗi WITH CHECK

-- cửa sổ sp_01 (Hình 5.2: đọc số điện thoại, RQ2)
SELECT current_user;
SELECT customer_id, phone_last4 FROM wallet.customers WHERE customer_id = 1;
SELECT customer_id, phone FROM wallet.customers WHERE customer_id = 1;      -- permission denied
```

## 6. Bước 6: kế hoạch thực thi bằng phiên `sp_01` (Hình 5.3)

Tắt dịch vụ Oracle trước Bước 6–7.

```
py plans_pg.py --db wallet_1m   --admin-password <mk> --sql-dir C:/btl/sql --out C:/btl/out
py plans_pg.py --db wallet_100k --admin-password <mk> --sql-dir C:/btl/sql --out C:/btl/out
```

| Cấu hình | RLS | Quyền cột | Chỉ mục trên `transactions` |
| --- | --- | --- | --- |
| C0 | Tắt | Như nhau ở mọi cấu hình | Khóa chính + `ix_tx_wallet` |
| C1 | Bật | Như nhau | Như C0 |
| C2 | Bật | Như nhau | Như C1 + `ix_tx_wallet_time (wallet_id, occurred_at DESC, transaction_id DESC)` |

Với mỗi cấu hình, `postgres` chỉ áp dụng file cấu hình. Câu truy vấn và lệnh `EXPLAIN (ANALYZE, BUFFERS, VERBOSE)` chạy trong phiên **đăng nhập bằng `sp_01`**; dòng đầu tệp kế hoạch ghi rõ tên phiên. Câu lệnh được `PREPARE` và chạy 6 lần trước khi EXPLAIN, giống điều kiện của script đo.

- `plan_pg_<db>_<cfg>.txt` → Hình 5.3, Phụ lục D.
- `result_pg_<db>_<cfg>.txt` → 5.5.1. Kiểm tra bằng `fc C:\btl\out\result_pg_wallet_1m_C0.txt C:\btl\out\result_pg_wallet_1m_C2.txt` (tương tự cho C1). Kỳ vọng: `no differences encountered`.
- Có thể chụp `\i 'C:/btl/sql/config_show.sql'` sau khi chạy từng file cấu hình → Bảng 3.2.

Khi đọc kế hoạch (5.4.4):

1. Nút quét `transactions` và `rows` thực tế.
2. Có hay không nút `Sort`.
3. Các `SubPlan` do RLS sinh ra và `loops` (số lần kiểm tra chính sách).
4. `Buffers` và `Execution Time`.
5. So `rows` ước lượng với `rows` thực tế (liên hệ tài liệu [2]).

## 7. Bước 7: đo p95 và chi phí ghi

```
py bench_rq3.py --db wallet_100k --admin-password <mk> --sql-dir C:/btl/sql --out C:/btl/out
py bench_rq3.py --db wallet_1m   --admin-password <mk> --sql-dir C:/btl/sql --out C:/btl/out
```

Quy trình đo (viết vào 3.4.2):

- **Phiên đo:** đăng nhập bằng `sp_01`, hỗ trợ BR01 đang trong ca.
- **Nhóm ví nhiều giao dịch:** ví 1, 6, 11, 16 (các ví 1–20 thuộc BR01).
- **Nhóm ví ít giao dịch:** 20 ví đầu tiên từ ví 21 trở đi thuộc BR01 và có giao dịch.
- **Lượt đo:** 5 lượt, thứ tự cấu hình xoay vòng (C0→C1→C2, C1→C2→C0, …). Mỗi lượt × cấu hình mở một phiên mới, làm ấm mỗi ví 1 lần, rồi đo 200 truy vấn xen kẽ hai nhóm (100 + 100).
- **Độ trễ:** đo từ lúc gửi đến khi nhận đủ kết quả.
- **p95:** tính theo hạng gần nhất, tức phần tử thứ ⌈0,95·n⌉ sau khi sắp xếp.
- **Tương đương dữ liệu:** với cùng tài khoản `sp_01`, so mã băm kết quả từng ví giữa C0, C1, C2. Dòng cuối phải in `Số ví có kết quả khác nhau…: 0`. Đây là điều kiện giảng viên nêu ở điểm 3.
- **Chi phí ghi:** chèn 10.000 giao dịch rồi hoàn tác, 5 lần mỗi cấu hình; ghi kèm dung lượng từng chỉ mục.

Tệp kết quả gồm `requests_*.csv`, `p95_by_run_*.csv`, `p95_summary_*.csv`, `equivalence_*.csv`, `write_cost_*.csv`, `index_bytes_*.csv`. Trong lúc đo, chụp Task Manager → Performance cho cột tài nguyên của Bảng 5.2.

## 8. Bước 8: Biểu đồ 5.1

```
py make_chart_5_1.py --out C:/btl/out
```

---

# PHẦN B. ORACLE: 2 KỊCH BẢN ĐỐI CHỨNG (quy mô 1M)

| Kịch bản | Nội dung | Mã ca / tệp |
| --- | --- | --- |
| 1. UPDATE đưa dòng ra ngoài phạm vi | `update_check` của VPD so với `WITH CHECK` của PostgreSQL; kèm 2 ca kiểm tra VPD lọc đúng phạm vi đọc | R1-08, R1-09, R1-14 → R1-18 |
| 2. Truy vấn 20 giao dịch mới nhất ở C0/C1/C2 | Kế hoạch `DBMS_XPLAN` và % thay đổi p95 trong từng hệ | `plan_ora_*`, `p95_*_ora_1m.csv` |

## 9. Chuẩn bị và tạo người dùng (một lần)

1. **Hình 2.1:** chạy `SELECT banner_full FROM v$version;` bằng quản trị. Ở phiên `sp_01` chạy:
   ```sql
   SELECT SYS_CONTEXT('USERENV','CON_NAME'), SYS_CONTEXT('USERENV','SESSION_USER') FROM dual;
   ```
2. Tạo người dùng:
   ```
   sqlplus / as sysdba
   SQL> ALTER SESSION SET CONTAINER = FREEPDB1;
   SQL> @C:/btl/oracle/sql/00_ora_users.sql
   ```
   Script tạo `WALLET` (chủ sở hữu), ba vai trò và các tài khoản thử cùng tên với PostgreSQL. Mật khẩu `Btl2026`.

## 10. Nạp cùng bộ dữ liệu 1M

Trong PSQL Tool (PostgreSQL):

```
\c wallet_1m
\set outdir 'C:/btl/out'
\i 'C:/btl/sql/06_export_csv.sql'
```

Trong Command Prompt:

```
sqlplus wallet/Btl2026@localhost:1521/FREEPDB1 @C:/btl/oracle/sql/01_ora_schema.sql
cd C:\btl\oracle\python
py load_oracle.py --src wallet_1m --csv-dir C:/btl/out
sqlplus wallet/Btl2026@localhost:1521/FREEPDB1 @C:/btl/oracle/sql/03_ora_security.sql
```

- `md5_transactions` mà `load_oracle.py` in ra **phải trùng** với giá trị PostgreSQL in ở Bước 3 cho `wallet_1m`. Trùng nghĩa là hai hệ chạy trên cùng dữ liệu → 6.1.1.
- **Ánh xạ kiểu:**

  | PostgreSQL | Oracle |
  | --- | --- |
  | `bigint` | `NUMBER(19)` |
  | `text` | `VARCHAR2` |
  | `numeric(18,2)` | `NUMBER(18,2)` |
  | `timestamptz` | `TIMESTAMP(6)`, quy ước giờ UTC |
  | `jsonb` | `JSON` |

  Cột `phone_last4` được tính bằng `SUBSTR` trong khung nhìn.
- **Thiết kế bảo vệ phía Oracle** (Chương 4, Bảng 4.1):
  - Trigger đăng nhập gọi gói tin cậy `WALLET_CTX_PKG`. Gói ghi `USER_NAME` và `KIND` vào context `WALLET_CTX`; người dùng không tự ghi được.
  - Hàm chính sách trả vị từ theo chủ ví hoặc theo ca. Có hai chính sách: `CUST_SELECT`, và `CUST_UPDATE` với `update_check => TRUE`.
  - Phạm vi lan sang `WALLETS`, `TRANSACTIONS` qua truy vấn con.
  - Truy vấn đọc qua `V_CUSTOMERS_SUPPORT`; KYC sửa qua `V_CUSTOMERS_FULL`.
- **Chụp** các bảng kiểm tra cuối `03_ora_security.sql`.

## 11. Kịch bản 1: UPDATE ra ngoài phạm vi

```
py tests_oracle.py --tag ora_1m --out C:/btl/out
```

Script chạy bằng phiên đăng nhập thật `sp_01`, `kyc_01`. Đầu tiên in ngữ cảnh của từng phiên (kỳ vọng `sp_01/SUPPORT`, `kyc_01/KYC`), sau đó chạy:

| Mã | PostgreSQL | Oracle | Nhận xét |
| --- | --- | --- | --- |
| R1-08, R1-09 | 4.000 / 8.000 hồ sơ | 4.000 / 8.000 hồ sơ | Cùng phạm vi đọc |
| R1-14 | `UPDATE 1` | rowcount 1 | Như nhau |
| R1-15 | `UPDATE 0` | rowcount 0 | Như nhau |
| R1-16 | `42501 new row violates row-level security policy` | `ORA-28115 policy with check option violation` | Cùng quyết định, khác cơ chế và mã lỗi |
| R1-17 | BR01 | BR01 | Giá trị gốc được giữ |
| R1-18 | `42501 permission denied` | `ORA-01031 insufficient privileges` | Lỗi đặc quyền |

Ảnh chụp tay (SQL*Plus đăng nhập `kyc_01`):

```sql
SELECT SYS_CONTEXT('WALLET_CTX','USER_NAME'), SYS_CONTEXT('WALLET_CTX','KIND') FROM dual;
UPDATE wallet.v_customers_full SET branch_id = 'BR03' WHERE customer_id = 6;   -- ORA-28115
ROLLBACK;
```

## 12. Kịch bản 2: kế hoạch và p95 ở C0/C1/C2

Tắt dịch vụ PostgreSQL trước khi đo.

```
py ora_plans.py --tag ora_1m --system-password <mk SYSTEM> --sql-dir C:/btl/oracle/sql --out C:/btl/out
py bench_rq3_oracle.py --tag ora_1m --sql-dir C:/btl/oracle/sql --out C:/btl/out
```

- **C0/C1/C2 phía Oracle:** C0 tắt VPD (`DBMS_RLS.ENABLE_POLICY … FALSE`), C1 bật VPD, C2 thêm `IX_TX_WALLET_TIME`. Văn bản câu truy vấn giống hệt nhau ở cả ba cấu hình.
- **`ora_plans.py`:**
  - Phiên `sp_01` chạy câu truy vấn có `gather_plan_statistics`.
  - Phiên `SYSTEM` chỉ dùng để đọc cursor: tìm đúng `SQL_ID`/`CHILD_NUMBER`, rồi in `DBMS_XPLAN.DISPLAY_CURSOR(…, 'ALLSTATS LAST')`.
  - Khi đọc kế hoạch: so `E-Rows × Starts` với `A-Rows`; xem đường truy cập `TRANSACTIONS` và nút sắp xếp; xem vị từ VPD trong `Predicate Information` → Hình 6.1, 6.3.2–6.3.3.
- **`bench_rq3_oracle.py`:** quy trình giống hệt `bench_rq3.py`, gồm cùng nhóm ví, cùng số lượt và cùng cách tính p95. Script cũng kiểm tra kết quả tương đương giữa C0, C1, C2.

## 13. Gộp hai hệ

```
cd C:\btl\python
py compare_systems.py --out C:/btl/out
```

| Tệp | Dùng cho |
| --- | --- |
| `bang_6_1_1m.csv` | Bảng 6.1: kịch bản 1, hai hệ cạnh nhau |
| `cross_equivalence_1m.csv` | Câu RQ3 ở C1 trả về y hệt nhau giữa hai hệ cho từng ví |
| `derived_p95.csv`, `bieu_do_6_1_p95_change.png` | Biểu đồ 6.1: % thay đổi p95 C0→C1 (chi phí RLS/VPD) và C1→C2 (tác động chỉ mục) trong từng hệ |

Chỉ so **xu hướng % trong từng hệ**, không so mili giây giữa hai hệ, vì bản Free bị giới hạn tài nguyên theo [7].

---

## 14. Sự cố thường gặp

| Hiện tượng | Cách xử lý |
| --- | --- |
| `password authentication failed` (Python) | Kiểm tra mật khẩu `postgres`; tài khoản thử PostgreSQL dùng `Btl@2026` |
| R1-08/R1-09 cho 0 | Ca dài đã hết hạn (quá 30 ngày từ lúc nạp): chạy lại `02_load_data.sql` rồi `03_security_policies.sql` |
| `ERROR: current transaction is aborted` (PSQL Tool) | Gõ `ROLLBACK;` |
| Oracle: `ORA-12514`, `ORA-01017` | Kiểm tra listener/tên dịch vụ `FREEPDB1`; mật khẩu Oracle là `Btl2026` |
| Oracle: ngữ cảnh in ra rỗng | Chạy lại `03_ora_security.sql`; kiểm tra trigger `TRG_WALLET_LOGON` ở trạng thái `ENABLED`, `VALID` |
| Oracle: `ORA-28110`, `ORA-28113`, `ORA-28108` | Hàm chính sách lỗi hoặc chính sách vòng tròn: gửi thông báo lỗi để mình sửa |
| `md5_transactions` hai hệ không trùng | Chạy lại `01_ora_schema.sql` trước khi nạp; kiểm tra đúng `--src wallet_1m` |

## 15. Ghi chú từ lần chạy thử (PostgreSQL 16, Linux, KHÔNG đưa vào báo cáo)

- 27/27 ca đạt ở 100k và 1M; các lỗi đúng loại kỳ vọng:
  - R1-16, R1-20: `new row violates row-level security policy`;
  - R1-18, R1-21, R2-02: `permission denied`.
- R1-22: superuser đếm được 10.000 giao dịch ở ví 3 (1M), trong khi `sp_01` đếm được 0 ở R1-07.
- Kế hoạch C1 (ví 1, 1M): quét khoảng 10.000 giao dịch, mỗi dòng qua kiểm tra chính sách (`SubPlan`, `loops=10000`), rồi `Sort` lấy 20 dòng. C2: `Index Scan using ix_tx_wallet_time` ngay dưới `Limit`, không còn `Sort`. Kết quả C0, C1, C2 trùng nhau.
- Nếu bản 18 trên Windows bật JIT, kế hoạch C1 có thể chịu thêm thời gian JIT; ghi `SHOW jit;` vào hạn chế.

**Khai báo AI:** bộ script và kịch bản được soạn với sự hỗ trợ của Claude (Anthropic); ghi vào phần khai báo AI của báo cáo, kèm việc nhóm đã tự chạy và kiểm chứng.
