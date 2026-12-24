<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue) </div>

#

## [v.3.26.1223.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612230-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Phát hành đồng bộ `OTH.Adapter` (`v.1.26.1223.0`): chuẩn hóa thứ tự xác định `MA_DOITUONG_KCB` theo QĐ 3276/QĐ-BYT (`XML4750_MA_DOITUONG_KCB_QD3276()`), bổ sung Guard không BHYT, tối ưu cache `Common.HisObj.Dmdoituong` & static cache `current.system` (TTL 60s), và xử lý các edge case theo chỉ đạo #67483.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1143
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md
- 📕: Đối soát E2E trên `db_vienydhdt_122026` (cấp 3) & `an_omon_full_07122026` (cấp 2) (0% PII):
  - ![Bảng kê 01/KBCB Trước (1.17) vs Sau (1.1)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220235-477_debug-image-bangke-01kbcb-truoc-vs-sau-1143.png)
  - ![XML3176 Case 2, 3, 4, 5c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220236-482_debug-image-xml4750-case2-3-4-5c-1143.png)
  - ![XML3176 Case 5a Không BHYT -> 9](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220303-483_capture_qa-adm-5a_1797908590661.png)
  - ![XML3176 Case 5b Cấp cứu & Hồi quy cấp 2 Ô Môn](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220349-486_debug-image-xml4750-omon-case5b-cap2-1143.png)
  - ![XML01 Grid Case 2, 3, 4, 5c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612230125-502_composed_grid_1797989102837.png)
  - ![XML01 Grid Case 5a, 5b & Hồi quy cấp 2 Ô Môn](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612230125-503_composed_grid_1797989104418.png)

## [v.3.26.1222.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612220-NasDHSolutions.json)</sup></sup></sub>
﻿- 🐛: Đồng bộ logic xác định MA_DOITUONG_KCB theo QĐ 3276/QĐ-BYT từ OTH.Adapter (XML4750_MA_DOITUONG_KCB_QD3276): thêm Guard không BHYT (trừ thẻ tạm 	hetam = 1), đưa 10 và nhóm không phải tự đến (1.2 -> 1.1 -> 1.3 -> 1.4 -> 1.5 -> 1.7) lên trước nhóm tự đến (1.16/1.17 -> 1.13/1.14/1.18 -> 1.11 -> 1.12 -> 1.15 -> 3.6 -> 3.2 -> 3.3), dùng IsNoiTruThuc() cho 1.15/3.6/3.2, và cache in-memory 5 tham số current.system.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1143
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md
- 📕: Đối soát E2E trên 192.168.50.79:5433 / db_vienydhdt_122026 & 192.168.50.79:5438 / an_omon_full_07122026 (0% PII):
  - ![Bảng kê 01/KBCB Trước (1.17) vs Sau (1.1)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220235-477_debug-image-bangke-01kbcb-truoc-vs-sau-1143.png)
  - ![XML3176 Case 2, 3, 4, 5c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220236-482_debug-image-xml4750-case2-3-4-5c-1143.png)
  - ![XML3176 Case 5a Không BHYT -> 9](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220303-483_capture_qa-adm-5a_1797908590661.png)
  - ![XML3176 Case 5b Cấp cứu & Hồi quy cấp 2 Ô Môn](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220349-486_debug-image-xml4750-omon-case5b-cap2-1143.png)

## [v.3.26.1212.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612120-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Entity, OTH.Adapter, OTH.XForms.v.1.0] Phát hành đồng bộ `HospitalServices.exe` hỗ trợ cấu hình con thuộc `XML07` (`HasExportXML07_BANT_TheoNgay`, `HasExportXML07_BANT_TheoDot`) cho dịch vụ gửi/đồng bộ tự động XML4750 lên Cổng BHXH.
- 🐛: Đảm bảo dịch vụ tự động bỏ qua `<LOAIHOSO>XML7</LOAIHOSO>` đúng với hồ sơ BANT điều trị theo ngày / theo đợt khi cấu hình tắt, đồng thời giữ nguyên 100% các bảng XML khác và Bệnh án Nội trú.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1107
- 📗: Không thay đổi DDL/DML CSDL (0 DDL runtime). Tài liệu đặc tả DH-02: [Mo-ta-yeucau-1107-cau-hinh-xml07-bant.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-yeucau-1107-cau-hinh-xml07-bant.md)
- 📕: Bảo toàn 100% dịch vụ tự động tại các bệnh viện chưa cấu hình 2 khóa mới (mặc định `true`).
![XFrmOptionBHXH — Chế độ Xem tương thích ngược JSON cũ (2 option con thụt lề mặc định True, khóa ReadOnly & mờ khi XML07 cha tắt)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmoptionbhxh-xml07-bant-default-view-1107.png)
![XFrmOptionBHXH — Chế độ Sửa bật XML07 cha & tắt riêng 2 option con BANT theo ngày / theo đợt](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmoptionbhxh-xml07-edit-bant-off-1107.png)
![XFrmBKXuatXML4750 — Hồ sơ BANT không sinh XML7 (tab XML07 trống, các bảng XML còn lại bất biến 100%)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmbkxuatxml4750-bant-no-xml7-1107.png)
![XFrmBKXuatXML4750 — Hồ sơ Bệnh án Nội trú vẫn sinh đầy đủ XML7 (CHI_TIEU_DU_LIEU_GIAY_RA_VIEN)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmbkxuatxml4750-noitru-has-xml7-1107.png)

## [v.3.26.1209.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ bộ thư viện QĐ 3556/QĐ-BYT & XML 130-4750 sau PR #508 (`OTH.Entity v1.26.1209.0`, `OTH.Adapter v1.26.1209.1`): cập nhật đầy đủ các chỉnh sửa logic giám định BHYT, tính miễn cùng chi trả theo từng dòng (`MucHuongTheDong3556`), đồng bộ `IsUse3556` và bảo toàn dữ liệu XML 4750/3176/3556.
- 🐛: Khắc phục nguy cơ sai lệch đối soát chi phí hoặc không đồng bộ thư viện nền `OTH.Entity` / `OTH.Adapter` giữa các phân hệ khi cập nhật QĐ 3556.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167#issuecomment-58044 (hdhiswork/TOLAPTRINH#167)
- 📗: Không phát sinh bảng/cột mới tại module EXE. Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: `HospitalServices.exe`: đồng bộ thư viện nền phục vụ tra cứu/đối soát và tương thích ngược cả 2 chế độ `V_APDUNG_QD3556 = NotUse` và `Use`.

## [v.3.26.1207.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612071-NasDHSolutions.json)</sup></sup></sub>
- ✨: Build và phát hành đồng bộ `HospitalServices.exe` với bộ thư viện QĐ 3556 mới (`OTH.Entity`, `DH.PublicCLS`, `OTH.Adapter`).
- 🐛: Không.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167
- 📗: Không thay đổi cấu trúc CSDL. Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: `HospitalServices.exe` đồng bộ phiên bản DLL QĐ 3556 mới nhất.

## [v.3.26.1207.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành đồng bộ `HospitalServices.exe` cùng các bản vá QĐ 3556/4750 (`OTH.Entity`, `OTH.Adapter`).
- 🐛: Đồng bộ thư viện `OTH.Entity` và `OTH.Adapter` mới nhất theo rà soát QĐ 3556/4750 (`comment-57096`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167#issuecomment-57096 (hdhiswork/TOLAPTRINH#167)
- 📗: Không phát sinh bảng/cột mới. Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: `HospitalServices.exe` chạy đồng bộ với các DLL QĐ 3556/4750 mới nhất.

## [v.3.26.1204.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32612040-NasDHSolutions.json)</sup></sup></sub>
- ✨: QĐ 3556/QĐ-BYT (Phát hành đồng bộ `HospitalServices.exe` kèm `OTH.Entity.dll v.1.26.1204.2`, `OTH.Adapter.dll v.1.26.1204.2`, `OTH.XForms.v.1.0.dll v.1.26.1204.1`, `DH.PublicCLS.dll v.3.26.1204.3`, `DataHelper.dll v.1.26.1204.0`): đồng bộ toàn bộ logic giám định, Check-in, tách chuẩn XML theo ngày mốc hồ sơ (`ResolveQdXmlVersion` / `IsUse3556`), cụm tính tiền trần 6 TLCS, `NhieuMa` (`01;02`, `01;03`, `2;...`) và gói dữ liệu XML1–XML14 / `skss_bmte` theo QĐ 3556/QĐ-BYT.
- 🐛: Không.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167
- 📗: Chạy script cập nhật cấu trúc CSDL QĐ 3556 trong mô tả trước khi bật cấu hình áp dụng QĐ 3556 (`EOptionBHXH`). Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: Dịch vụ tự động `HospitalServices.exe` giám định và gửi hồ sơ XML 4750/3176/3556 lên cổng BHXH đúng chuẩn QĐ 3556/QĐ-BYT theo ngày mốc từng hồ sơ.

## [v.3.26.1118.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32611180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32611180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32611180-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalServices] Bổ sung và đồng bộ tính năng ghi nhận người thực hiện, ngày kết quả công khám bảng XML3 theo QĐ 3176/4750 (BV TMĐ TG)
- 🐛: Đồng bộ cập nhật từ OTH.Entity, OTH.Adapter và OTH.XForms.v.1.0 cho dịch vụ HospitalServices
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/993
- 📗: Lưu cấu hình EOptionBHXH vào current.coderun
- 📕: Dịch vụ HospitalServices đồng bộ dữ liệu xuất XML 4750/3176 với người thực hiện và ngày kết quả công khám
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-993/debug-image-admin-xfrmbkxuatxml4750-xml03-congkham.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-993/debug-image-admin-xfrmoptionbhxh-cauhinh-xml3.png)

## [v.3.26.1110.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32611100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32611100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32611100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp thư viện `OTH.Adapter` mới nhất (`v.1.26.1106.0`), hỗ trợ nhận diện toa thuốc 0 đồng (chương trình viện trợ ARV) trong `sqlToa0Dong` khi tính toán Bảng 1 XML130/4750 và XML3176.
- 🐛: Sửa lỗi dịch vụ `HospitalServices` gửi tự động hồ sơ lên cổng BHXH bị lệch thông tin XML 3176 `so_ngay_dtri = 0` và `ma_loai_kcb = 08` so với module Reports (`so_ngay_dtri = 35`, `ma_loai_kcb = 05`). Loại bỏ điều kiện lọc cứng `AND COALESCE(bhyt,0) = 1` trong `sqlToa0Dong` tại `XML4750_MA_LOAI_KCB()` và `XML4750_MA_LOAI_KCB_1804()` trong `AGiamDinh.4750.XML01.cs` để thống nhất với hàm `get_SO_NGAY_DTRI_Toa0Dong`.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1081
- 📗: Không thay đổi cấu trúc database; truy vấn dữ liệu từ bảng `current.pshdxn`, `current.pscls`, `xml130.bang1`.
- 📕: Nghiệp vụ bệnh nhân điều trị ARV ngoại trú theo ngày (`bant = 1`), cấp toa thuốc ARV 0 đồng (`thanhtien = 0, thanhtienbhyt = 0, bhyt = 0`). Khi dịch vụ `HospitalServices` chạy giám định và gửi hồ sơ tự động lên cổng BHXH, hệ thống nhận diện đúng toa 0 đồng để xác định `ma_loai_kcb = 05` và tính đủ `so_ngay_dtri = 35` ngày dùng thuốc, khớp chính xác 100% giữa HospitalServices, Admin và Reports.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1081/debug-image-admin-xuatxml-so-ngay-dtri-35.jpg)

## [v.3.26.1009.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32610090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32610090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32610090-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32610090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32610090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32610090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Bổ sung lại mã CSKCB 79426 - Viện Y Dược Học Dân Tộc (TP HCM) vào danh sách đơn vị MaBVBH
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/953
- 📕: Cấp key bản quyền HIS cho Viện Y Dược Học Dân Tộc sử dụng phân hệ theo hợp đồng

## [v.3.26.1008.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32610080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32610080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32610080-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung mã CSKCB 79426 - Viện Y Dược Học Dân Tộc (TP HCM) vào danh sách đơn vị theo hợp đồng MaBVBH_ByHopDong
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/953
- 📕: Cấp key bản quyền HIS cho Viện Y Dược Học Dân Tộc sử dụng phân hệ theo hợp đồng

## [v.3.26.1007.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32610070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32610070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32610070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp chuẩn hóa giao diện bản quyền DH.HIS Services (Dịch vụ viện phí) khi kích hoạt DHHIS_BANQUYEN
- 🐛: Đồng bộ nhận diện thương hiệu DH.HIS, thanh trạng thái 4 ô logoDH và tiêu đề Form Home
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34#issuecomment-47093 (hdhiswork/DUAN#34)
- 📗: Không thay đổi CSDL
- 📕: Chuẩn hóa nhận diện thương hiệu DH.HIS theo biến môi trường DHHIS_BANQUYEN = 1
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-statusbar-thanhtrangthai-dhhis.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmhome-tieude-12phanhe.png)

## [v.3.26.0925.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609250-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Đóng gói các DLL OTH.Entity.dll, OTH.Adapter.dll mới nhất — khắc phục lỗi XML1 thiếu thông tin giấy chuyển tuyến (GIAY_CHUYEN_TUYEN) đối với đối tượng KCB 1.3 (bệnh nhân có giấy chuyển viện đến tiếp nhận ngoại trú/nội trú).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1009
- 📕: Thực hiện theo mô tả [BỔ SUNG THÔNG TIN GIAY_CHUYEN_TUYEN TRONG XML1 ĐỐI VỚI ĐỐI TƯỢNG KCB 1.3](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Mo-ta-bo-sung-giay-chuyen-tuyen-xml1-doi-tuong-1.3.md)

![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1009/debug-image-admin-xfrmbkxuatxml4750-giaychuyentuyen13.png)

![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1009/debug-image-admin-xfrmbkxuatxml4750-chuoixml-chitiet.png)

## [v.3.26.0917.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Đồng bộ dữ liệu KCB lên CSDL Ngành Y Tế #830
- ✨:  THỰC HIỆN CHỨC NĂNG GHI NHẬN TRẠNG THÁI GỬI XML
[Mô tả](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-chuc-nang-ghi-nhan-trang-thai-gui-cong-file-xml.md)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/830

## [v.3.26.0916.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609165-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609165-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609165-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: không tự động cập nhật về bản cũ và không tự khởi động lại. LƯU Ý: Khi cập nhật phiên bản mới nhất này, sau đó đồng ý lùi phiên bản cũ thì phần mềm sẽ lùi toàn bộ phiên bản cũ (sẽ xuất hiện lỗi cũ, do phiên bản cũ gây ra, nếu có).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/956#issuecomment-35978 (hdhiswork/LOI#956)

## [v.3.26.0916.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609164-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609164-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609164-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Test sửa lỗi tự động cập nhật.

## [v.3.26.0916.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609163-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609163-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609163-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Test sửa lỗi tự động cập nhật.

## [v.3.26.0916.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609162-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609162-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609162-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Test sửa lỗi tự động cập nhật.

## [v.3.26.0916.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609161-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609161-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609161-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Test sửa lỗi tự động cập nhật.

## [v.3.26.0916.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609160-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Test sửa lỗi tự động cập nhật.

## [v.3.26.0915.6]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609156-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609156-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609156-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Test sửa lỗi tự động cập nhật.

## [v.3.26.0915.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609155-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609155-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609155-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Test sửa lỗi tự động cập nhật.

## [v.3.26.0915.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609154-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609154-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609154-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Test sửa lỗi tự động cập nhật.

## [v.3.26.0915.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609153-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609153-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609153-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: không tự động cập nhật về bản cũ và không tự khởi động lại.
![](https://lh3.googleusercontent.com/pw/AP1GczPVuwFUBkWRyGRSPAqlCKNghc-4SzOjfm4j73jwiSpqix211j0WQa7-CjjPpo-DNyk3fCNfHm67p_vnv9w_pgWRw8ezX_OAvj_Ny9hgfLi8yl296aFH2X1R4hOKTo-EFgYG5nHD_iymBn-zQKQqaqFQ=w1659-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/956#issuecomment-35920 (hdhiswork/LOI#956)

## [v.3.26.0915.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609152-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609152-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609152-NasDHSolutions.json)</sup></sup></sub>

- ✨: Test log nhật ký cập nhật module.

## [v.3.26.0915.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609151-NasDHSolutions.json)</sup></sup></sub>

- ✨: Test log nhật ký cập nhật module.

## [v.3.26.0915.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609150-NasDHSolutions.json)</sup></sup></sub>

- ✨: Test log nhật ký cập nhật module.

## [v.3.26.0912.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609120-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp cấu hình BuildZip|AnyCPU (xuất bin\BuildZip) + Pre/PostBuildEvent gọi visualstudio-external-tool.js; nhận Resources/Roo.Exe.dll.zip đóng gói tự động khi build Roo.Exe
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/845
- 📕: Updater Roo.Exe trong phân hệ luôn là bản mới nhất, thống nhất nguồn tải cập nhật remote/local
- Thực hiện theo mô tả [Mô tả bổ sung cấu hình AppUpdate Postgres App tách biệt DB HIS chính](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Mo-ta-bo-sung-cau-hinh-appupdate-postgres-app-tru-db-his-chinh.md)

![](https://images-worker.tlt11.workers.dev/i/01a08e79-8ad8-7ce3-944c-604c313576cc)
![](https://images-worker.tlt10.workers.dev/i/01a08e79-d157-7b05-94ff-19611903d50b)
![](https://images-worker.tlt02.workers.dev/i/01a08f3b-912b-7723-8dc2-6350fb2e951c)

> ⚠️ **Lộ trình triển khai an toàn:** bản client cũ không biết CSDL remote (chỉ đọc `{DB}_app` local). Phải publish bản mới bằng **cách cũ** cho mọi trạm xong, rồi mới tạo/bật remote (`EOptionAdmin.Enabled = true`), sau đó mới publish tiếp lên remote. Không bật remote khi còn trạm cũ.

## [v.3.26.0911.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609111-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi phần mềm Services đang chạy báo có phiên bản mới, đồng ý cập nhật liên tục. Dù đã chạy phiên bản mới vẫn báo và cập nhật phần mềm.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/956#issuecomment-34659 (hdhiswork/LOI#956)

## [v.3.26.0911.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Đồng bộ dữ liệu KCB lên CSDL Ngành Y Tế #830
- 🐛: Services chưa gửi được hồ sơ KCB lên cổng CSDL Ngành Y Tế
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/830

## [v.3.26.0908.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609080-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalServices & OTH.Entity, OTH.Adapter, OTH.XForms.v.1.0] Bổ sung tùy chọn cấu hình trong Form Option BHXH (`XFrmOptionBHXH`) cho phép xác định `MA_DOITUONG_KCB (1.16, 1.17)` theo toàn bộ mã ICD (mặc định) hoặc chỉ theo mã ICD bệnh chính.
- 🐛: [HospitalServices & OTH.Adapter] Khắc phục lỗi Cổng BHXH từ chối hồ sơ khi xác định mã đối tượng KCB 1.16/1.17 dựa trên chẩn đoán phụ trong khi chẩn đoán chính không thuộc cấp chuyên môn 1.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/911
- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/26
- 📕: Cập nhật nạp thư viện OTH mới phục vụ background services xuất/đồng bộ dữ liệu XML giám định BHXH (HospitalServices.exe).
- Thực hiện theo mô tả [TÙY CHỌN XÁC ĐỊNH MÃ ĐỐI TƯỢNG KCB (1.16, 1.17) THEO ICD CHÍNH TRONG FORM OPTION BHXH](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Mo-ta-xac-dinh-ma-doi-tuong-kcb-116-117-theo-icd-chinh.md)
  ![](https://images-worker.tlt22.workers.dev/i/01a080ee-1446-74e7-91b0-f92d16f8247e)

## [v.3.26.0907.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609071-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - Số ngày điều trị trên form chỉ định CLS Prescription và Mô tả ma_loai_kcb_QD1804: MA_LOAI_KCB = 02 và 08 thiếu cách lấy SO_NGAY_DTRI #986

	+ Cập nhật: Services

	Fix lỗi BA_NGOAITRU không lấy được SO_NGAY_DTI khi MA_LOAI_KCB = '08'

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/986

## [v.3.26.0907.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - XML3176 BANT đợt lấy mã bệnh kèm theo cấu hình lấy chẩn đoán ra viện
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/885
- 📕: Cập nhật thư viện : Bổ sung option lấy chẩn đoán kèm theo và chẩn đoán ra viện khi xuất XML và xử lý theo option khi xuất XML1

![](https://i.vgy.me/YRQFVl.png)

## [v.3.26.0902.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32609020-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - XML 3176 mã loại KCB 02 bệnh án ngoại trú ngày không lấy được thông tin Quá trình bệnh lý (BV Ô Môn) #984
	
	+ Cập nhật: Services
	
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/984

## [v.3.26.0819.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32608190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32608190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32608190-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng load dữ liệu `XML4750/XML3176` `bang1.ngay_vao_noi_tru` theo `bang1.ma_loai_kcb là 05 hoặc 08` theo mô tả: [XML130/QD3176/bang1.ngay_vao_noi_tru.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3176/bang1.ngay_vao_noi_tru.md).
![](https://lh3.googleusercontent.com/pw/AP1GczPy7DKJxeeL23ICtX91dnnpk8rHXJLIkv-m1rY6noxowcLvHaQdxZQoT1yUXZkBh6Qt5DW12EzxieIXjqSVs5q9SaHLhlGKxrIfzPLRlrUbki1Fb6CMhbaRTfFLDBL3eFddIwAkAm4XMxmg_3qoIPEN=w1555-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPI07rkWYwhrFa8k3jK6ayX0Tno0u5k82v-buG3g3dlzYBBfoBrAuCEi_3V2P8_iXp3HPVSsMbp8vpxSqO6KOdTMF-CSvEGvwpw0vsYx3TAShJ9il9FiCFzAz-mEYjdAGwpMn7-O4d0swL_jKxsOsEP=w1555-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/882#issuecomment-33248 (hdhiswork/YEUCAU#882)

## [v.3.26.0814.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32608140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32608140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32608140-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ công văn 2746/BHXH-CNTT sử dụng ĐDCN/CCCD thay thế mã số BHXH - Hệ thống thông tin giám định BHYT. Bổ sung chức năng cấu hình `[Sử dụng mã kiểm tra thông tuyến cổng BHYT]` theo mô tả [BHXH-THONGTUYEN/Ma-kiem-tra-thong-tuyen-cong-BHYT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Ma-kiem-tra-thong-tuyen-cong-BHYT.md). Lưu ý: hiện tại test trên cổng đào tạo => cổng chưa cập nhật.
![](https://lh3.googleusercontent.com/pw/AP1GczPK7T-jgKgMibDneH2zJXWJqZxLurYKGwNHpkjVT9ynUu99TC1GxN6pHgPQVNNcqKCvQEXPSWNI9QoEZnq5JyApq58WDHNewC-0AqHFt9QfkV8iB3buBezs1QEuh1MBAVfw_wAFHlRL3BTqKirLhdKk=w1651-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOoABq7MlhxSEmP1QpK7nIR0dLORBu9Z_AhsFOWk1a0BrAmKjZTTgZMSVuHAjTdNyPqPZQEiLDFGteqoCntwetWPnVXxQcYnKdxpNLSS4LSSvfo285beACBr4cRKPYy9fzsRk2CWmMrRGKi0NUjyMh_=w1452-h826-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/862#issuecomment-32791 (hdhiswork/YEUCAU#862)

## [v.3.26.0811.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32608112-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32608112-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32608112-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật theo QĐ 1804 theo yêu cầu [#839](https://i.dh-his.com/hdhiswork/YEUCAU/issues/839).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/965#issuecomment-32541 (hdhiswork/LOI#965)

## [v.3.26.0811.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32608111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32608111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32608111-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật theo QĐ 1804 theo yêu cầu [#839](https://i.dh-his.com/hdhiswork/YEUCAU/issues/839).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/965#issuecomment-32541 (hdhiswork/LOI#965)

## [v.3.26.0811.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32608110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32608110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32608110-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật theo QĐ 1804 theo yêu cầu [#839](https://i.dh-his.com/hdhiswork/YEUCAU/issues/839).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/965#issuecomment-32541 (hdhiswork/LOI#965)

## [v.3.26.0723.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32607231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32607231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32607231-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật cách tính mức hưởng khi xuất XML đối với người bệnh bệnh án ngoại trú theo mô tả: [XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/852#issuecomment-31238

## [v.3.26.0723.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32607230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32607230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32607230-NasDHSolutions.json)</sup></sup></sub>
- ✨: cầu - Cấp key HIS và Buiding các module triển khai cho Phòng khám đa khoa Thánh Tâm (TP. HCM (tỉnh Bình Dương cũ))- Yêu
- ✨: **_Bổ sung key theo Hợp đồng: `74167`._**
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/851#issuecomment-31292

## [v.3.26.0714.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32607140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32607140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32607140-NasDHSolutions.json)</sup></sup></sub>
- ✨: `---(Ghi- ✨:  cầu: Đồng bộ dữ liệu KCB lên CSDL Ngành Y Tế- Yêu
- ✨:  ***Thêm option cấu hình gửi dữ liệu SYT Vĩnh Long.***
- ✨:  ***Thay đổi cách tổ chức giao diện đối với các thông số kết nối tới hệ thống bên ngoài theo dạng Tab quản lý.***
- ✨:  ***Thêm chức năng gửi hồ sơ lên SYT Vĩnh Long.***
![](https://zbzmkkizcbbvkjszwlbz.storage.supabase.co/storage/v1/object/public/o6s22.0121k/public-bucket-proxy/DESKTOP-281KMLH-explorer-2026-07-14-08h17p43.635.png)
![](https://deggavwnuhuivxjcccbl.storage.supabase.co/storage/v1/object/public/othau25.05/public-bucket-proxy/DESKTOP-281KMLH-explorer-2026-07-14-08h17p32.513.png)
![](https://nxgwivvwptepiotfhfja.storage.supabase.co/storage/v1/object/public/o25.8plus.0424/public-bucket-proxy/DESKTOP-281KMLH-explorer-2026-07-14-08h33p58.368.png)
![](https://htufsdhcxkdtrxdzvvjw.storage.supabase.co/storage/v1/object/public/o6s21.1231g/public-bucket-proxy/DESKTOP-281KMLH-explorer-2026-07-14-08h59p54.622.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/830#issuecomment-30746

## [v.3.26.0713.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32607131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32607131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32607131-NasDHSolutions.json)</sup></sup></sub>
- ✨:  cầu - Kết nối Hệ thống thông tin lĩnh vực sức khỏe bà mẹ - trẻ em, sức khỏe sinh sản (SKBMTE/SKSS)- Yêu
- ✨:  *** Thêm cấu hình gửi dữ liệu.*** 
![](https://fjegkdsbbtdmikvgejxj.storage.supabase.co/storage/v1/object/public/doanonghien/public-bucket-proxy/DESKTOP-281KMLH-explorer-2026-07-13-14h48p09.176.png)
![](https://ycdtffavntbzqzhzgtds.storage.supabase.co/storage/v1/object/public/tuyethoai625/public-bucket-proxy/DESKTOP-281KMLH-explorer-2026-07-13-14h55p32.930.png)
![](https://pgurpzubjhgilszrscdl.storage.supabase.co/storage/v1/object/public/o25.ip8plus.0424/public-bucket-proxy/DESKTOP-281KMLH-explorer-2026-07-13-20h08p55.954.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/596

## [v.3.26.0713.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32607130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32607130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32607130-NasDHSolutions.json)</sup></sup></sub>
- ✨:  cầu - Kết nối Hệ thống thông tin lĩnh vực sức khỏe bà mẹ - trẻ em, sức khỏe sinh sản (SKBMTE/SKSS)- Yêu
- ✨:  *** Thêm cấu hình gửi dữ liệu.*** 
![](https://fjegkdsbbtdmikvgejxj.storage.supabase.co/storage/v1/object/public/doanonghien/public-bucket-proxy/DESKTOP-281KMLH-explorer-2026-07-13-14h48p09.176.png)
![](https://ycdtffavntbzqzhzgtds.storage.supabase.co/storage/v1/object/public/tuyethoai625/public-bucket-proxy/DESKTOP-281KMLH-explorer-2026-07-13-14h55p32.930.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/596

## [v.3.26.0520.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32605200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32605200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32605200-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cấu hình `XML01.NGAY_VAO_NOI_TRU` đối với hồ sơ có `XML01.MA_LOAI_KCB = 02`.
![](https://lh3.googleusercontent.com/pw/AP1GczMvPFIsymuz1Q_pxf-tz2GKYCqVt7Fl_Jxt4W_GSR3nc8wVNR8g6WzmkYUZhD_nnHVEwVjQrBUb2X31RRuOkEsO1AQLJy-i-5nxzRchDzKk6gVVBn2wWf4ECM9DfYEmUbxxh8nn1pAhrPANUe1j-4L4=w1248-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNgRTLYydV6D6KQ-H62-VDDWQh7QZmuNyeI7ah3Skj5h3fqs5WtdDijuRtWjuOJcZ5opaZl18wxZMWrDgtpviXZR7nEoGGS1hmAcJwIYtRNTDXT9P16LViV8JDirvIt0x9QK5nNiT4Z6G9eXol0V6dy=w1185-h543-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/855#issuecomment-27975

## [v.3.26.0425.6]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604256-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604256-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604256-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Admin, service, printer Khi cài đặt mới không tạo được shortcut (BV Thạnh Trị)- Lỗi
- 🐛:  ***Chỉnh lỗi không tạo được shortcut khi cài đặt.*** ![](https://images-worker.tlt47.workers.dev/i/019dc314-4bde-74f8-89d0-d9738c0cfa19)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/701#issuecomment-26569

## [v.3.26.0425.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604255-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604255-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604255-NasDHSolutions.json)</sup></sup></sub>
- ✨: `---(Ghi - 🐛:  Admin, service, printer Khi cài đặt mới không tạo được shortcut (BV Thạnh Trị)- Lỗi
- 🐛:  ***Chỉnh lỗi không tạo được shortcut khi cài đặt.*** ![](https://images-worker.tlt47.workers.dev/i/019dc314-4bde-74f8-89d0-d9738c0cfa19)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/701#issuecomment-26569

## [v.3.26.0425.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604254-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604254-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604254-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Admin, service, printer Khi cài đặt mới không tạo được shortcut (BV Thạnh Trị)- Lỗi
- 🐛:  ***Chỉnh lỗi không tạo được shortcut khi cài đặt.*** ![](https://images-worker.tlt47.workers.dev/i/019dc314-4bde-74f8-89d0-d9738c0cfa19)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/701#issuecomment-26569

## [v.3.26.0425.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604253-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604253-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604253-NasDHSolutions.json)</sup></sup></sub>
- ✨- 🐛:  Admin, service, printer Khi cài đặt mới không tạo được shortcut (BV Thạnh Trị)- Lỗi
- 🐛:  ***Chỉnh lỗi không tạo được shortcut khi cài đặt.*** ![](https://images-worker.tlt47.workers.dev/i/019dc314-4bde-74f8-89d0-d9738c0cfa19)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/701#issuecomment-26569

## [v.3.26.0425.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604252-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604252-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604252-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Admin, service, printer Khi cài đặt mới không tạo được shortcut (BV Thạnh Trị)- Lỗi
- 🐛:  ***Chỉnh lỗi không tạo được shortcut khi cài đặt.*** ![](https://images-worker.tlt47.workers.dev/i/019dc314-4bde-74f8-89d0-d9738c0cfa19)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/701#issuecomment-26569

## [v.3.26.0425.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604251-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Admin, service, printer Khi cài đặt mới không tạo được shortcut (BV Thạnh Trị)- Lỗi
- 🐛:  ***Chỉnh lỗi không tạo được shortcut khi cài đặt.*** ![](https://images-worker.tlt47.workers.dev/i/019dc314-4bde-74f8-89d0-d9738c0cfa19)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/701#issuecomment-26569

## [v.3.26.0425.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604250-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Admin, service, printer Khi cài đặt mới không tạo được shortcut (BV Thạnh Trị)- Lỗi
- 🐛:  ***Chỉnh lỗi không tạo shortcut khi cài đặt.*** ![](https://images-worker.tlt46.workers.dev/i/019dc306-389a-742c-9786-28e47fccf28b)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/701#issuecomment-26569

## [v.3.26.0418.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604180-NasDHSolutions.json)</sup></sup></sub>

- 🐛: XML13 theo QD3176 bỏ trường TEN_DICH_VU, TEN_THUOC
![](https://lh3.googleusercontent.com/pw/AP1GczO7r7IPlJGdnVMt9sPgRKGE6aNndZSl3AtB0VEOHOwhlFwlPKWBiHpFV4Q_N7n_CsKd4ZFfeNamVF2XS2_X-SkPPdHtujJ6VGCrjUx6QKYwweLEkCPr8O7fOdoVrJxhNmBtqUouwxGmwYCorKlfsli6=w1658-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNnKzoAprOMtS1gsiOjCQ-czKRMyRTE57wg5E0hmM4VbXbqP7NqSV6oWWoa0B4wEmnKEwzzB6mA8K9D_7sHg0NNPjaS3OUuTroBpq-2KjJQ_pCcNIoE6Ng9sTEJB9QschgzGUwtVcci_eNL-hektTNz=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/818#issuecomment-26282

## [v.3.26.0406.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Ghi nhận các thông tin khi kiểm tra thông tuyến #133
- ✨: Bổ sung chức năng xóa lịch sử tra cứu thông tin kiểm tra thông tuyến.
https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-thuc-hien-chuc-nang-ghi-nhan-cac-thong-tin-kiem-tra-thong-tuyen.md
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/133

## [v.3.26.0401.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32604010-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Services: Gửi không thành công hồ sơ Checkin ký số USB Viettel Token.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/789
- 📕: ghi log session khi ký thành công - nameLogFile = 'LogKetQuaKySoViettel'.
- 📕: lưu session vào file tạm để sử dụng cho các lần ký tiếp theo trước khi session hết hạn.

## [v.3.26.0330.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603301-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Services: Gửi không thành công hồ sơ Checkin ký số USB Viettel Token
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/789
- 📕: ghi log kết quả ký số viettel để kiểm tra session - nameLogFile = 'LogKetQuaKySoViettel'

## [v.3.26.0330.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603300-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Services: Gửi không thành công hồ sơ Checkin ký số USB Viettel Token
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/789
- 📕: ghi log kết quả ký số viettel để kiểm tra session - nameLogFile = 'LogKetQuaKySoViettel'

## [v.3.26.0324.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603240-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Services: Gửi không thành công hồ sơ Checkin ký số USB Viettel Token
- 🐛: Lỗi session không hợp lệ - 100800
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/789
- 📕: Tạo lại session khi thấy lỗi 100800

## [v.3.26.0323.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Services: Gửi không thành công hồ sơ Checkin ký số USB Viettel Token
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/789

## [v.3.26.0320.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603203-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603203-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603203-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Services: Gửi không thành công hồ sơ Checkin ký số USB Viettel Token (push lại do tải không được)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/789

## [v.3.26.0320.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603202-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603202-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603202-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Services: Gửi không thành công hồ sơ Checkin ký số USB Viettel Token
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/789

## [v.3.26.0320.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603201-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Services: Gửi không thành công hồ sơ Checkin ký số USB Viettel Token
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/789

## [v.3.26.0320.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603200-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Services: Gửi không thành công hồ sơ Checkin ký số USB Viettel Token
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/789

## [v.3.26.0318.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603180-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603180-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Servies: Icon hiển thị tràn màn hình #729
- 🐛:  ***Chỉnh lỗi icon tràn màn hình.***
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/729

## [v.3.26.0317.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603170-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Services: Gửi không thành công hồ sơ Checkin ký số USB Viettel Token
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/789

## [v.3.26.0316.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603160-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Services: Gửi không thành công hồ sơ Checkin ký số USB Viettel Token #789
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/789

## [v.3.26.0306.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603060-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi ký số file XML checkin.
![](https://lh3.googleusercontent.com/pw/AP1GczMiThYD5SWD44TaHq9O8LRytUlOOkrqEtpAkjfyywBziHB0Vffin1taXq_xCdCWApkTDFRMhJaUYo7s2EaS-nNfBcp6wPcPVngRIqdFbtBEiXp15b6dbbLX6t0TXKTm0xXv-0gt1bQXPt8sjrpThbWu=w858-h741-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/699

## [v.3.26.0305.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603052-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603052-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603052-NasDHSolutions.json)</sup></sup></sub>


- 🐛: Sửa lỗi ký số file XML checkin.
![](https://lh3.googleusercontent.com/pw/AP1GczMiThYD5SWD44TaHq9O8LRytUlOOkrqEtpAkjfyywBziHB0Vffin1taXq_xCdCWApkTDFRMhJaUYo7s2EaS-nNfBcp6wPcPVngRIqdFbtBEiXp15b6dbbLX6t0TXKTm0xXv-0gt1bQXPt8sjrpThbWu=w858-h741-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/699

## [v.3.26.0305.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603051-NasDHSolutions.json)</sup></sup></sub>

- ✨: Ghi log nhật ký nội dung trước khi ký số (trường hợp ký số bị lỗi).

## [v.3.26.0305.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603050-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi ký số file XML checkin.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/699

## [v.3.26.0304.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603041-NasDHSolutions.json)</sup></sup></sub>

- ✨: Test ghi log ký số
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/699

## [v.3.26.0304.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603040-NasDHSolutions.json)</sup></sup></sub>

- ✨: Test ghi log ký số
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/699

## [v.3.26.0303.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32603030-NasDHSolutions.json)</sup></sup></sub>

- ✨: Mở lại chức năng ký số checkin theo cấu hình.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/699

## [v.3.26.0224.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32602242-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32602242-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32602242-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin chức năng gửi tự động XML3 sai tên cls so với danh mục (BV DDKTP CT) - LOI - dh-issue- #730
- 🐛:  ***Xử lý không loại bỏ các ký tự rác (không thể hiện trong unicode) đối với trường TEN_DICH_VU, đảm bảo giống danh mục gửi cổng BHXH.***
- ![](https://images-worker.tlt31.workers.dev/i/019c8e89-0e51-7527-a862-b2a2c76555c8)
![](https://images-worker.tlt34.workers.dev/i/019c8e88-d3d4-754b-bcb5-421444e46ef5)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/730

## [v.3.26.0224.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32602241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32602241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32602241-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - ADMIN - QĐ 3176: XML1 - CHAN_DOAN_RV không có dữ liệu - LOI - dh-issue- #749
- 🐛:  ***Chỉ lấy bản ghi có kqcdoan không rỗng, thay vì chỉ lấy bản ghi mới nhất bất kể có dữ liệu hay không, đối với trường hợp cấu hình sử dụng chỉ lấy phòng khám cuối.***
- 🐛: Thay đổi chính: Thêm .Where(x => !String.IsNullOrEmpty(x.kqcdoan)) trước OrderByDescending để lọc ra các bản ghi có kết quả chẩn đoán, sau đó mới sắp xếp theo ngày và lấy bản ghi mới nhất — đảm bảo CHAN_DOAN_RV luôn có dữ liệu ![](https://images-worker.tlt33.workers.dev/i/019c8e4c-729c-7ce3-815e-97fe1e0a58d4)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/749

## [v.3.26.0224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32602240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32602240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32602240-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin chức năng gửi tự động XML3 sai tên cls so với danh mục (BV DDKTP CT) - LOI - dh-issue- #730
- 🐛:  ***Chỉnh lỗi mất dấu Tiếng  Việt khi xuất XML4750.*** ![](https://images-worker.tlt36.workers.dev/i/019c8dd1-d764-71df-8881-3e0813f253dd)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/730

## [v.3.26.0203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32602030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32602030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32602030-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Admin bổ sung Tùy chọn Xuất XML3176 - XML1 cột SO_NGAY_DTRI lấy theo QĐ4750 - YEUCAU - dh-issue- #673
- ✨:  ***Điều chỉnh XML13 theo 3176 (Bổ sung: PP_DIEUTRI).*** ![](https://images-worker.tlt46.workers.dev/i/019c2246-b221-72f4-a621-291276be2371)
![](https://images-worker.tlt23.workers.dev/i/019c2246-ac4a-7375-9239-a76fd45d8db0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/673#issuecomment-23355

## [v.3.26.0202.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32602020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32602020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32602020-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Admin bổ sung Tùy chọn Xuất XML3176 - XML1 cột SO_NGAY_DTRI lấy theo QĐ4750 - YEUCAU - dh-issue- #673
- ✨:  ***Điều chỉnh XML13 theo 3176 (Bỏ: PP_DIEU_TRI, PP_DIEUTRI, MA_NOI_DEN,MA_NOI_DI).***
- ✨:  ***Điều chỉnh XML13 theo 3176 (Lấy lại: TEN_THUOC, TEN_DICH_VU).***
- ✨:  ***Điều chỉnh XML11 theo 3176 (MA_BS: lấy theo cchn trưởng khoa).***
- Lưu ý: XML07.MA_BS (đã lấy theo cchd) ![](https://images-worker.tlt22.workers.dev/i/019c1dfd-a247-7f9b-b2e0-9fa9683c261a)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/673#issuecomment-23355

## [v.3.26.0201.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32602010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32602010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32602010-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Admin bổ sung Tùy chọn Xuất XML3176 - XML1 cột SO_NGAY_DTRI lấy theo QĐ4750 - YEUCAU - dh-issue- #673
- ✨:  ***Bổ sung tùy chọn để cấu hình số ngày điều trị mặc định theo mã loại kcb.***
- ![](https://images-worker.tlt30.workers.dev/i/019c1835-896c-7d68-b946-01cb0f65b5ee)
![](https://images-worker.tlt28.workers.dev/i/019c1836-e3ef-7e31-9be0-9b2d1a52bb9f)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/673

## [v.3.25.1230.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32512301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32512301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32512301-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Chỉnh lỗi gửi check in khi không tìm thấy ICD có capchuyenmon=1 ![](https://images-worker.tlt26.workers.dev/i/019b6dfd-b9d4-7d11-b2ae-e729ff87c45a)

## [v.3.25.1230.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32512300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32512300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32512300-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Admin chức năng xuất XML 4750 bổ sung XML13.ten_dich_vu đối với bệnh nhân không có chi phí cls (BV Ô Môn) - YEUCAU - dh-issue- #622
- ✨:  ***Bổ sung cấu hình mặc định khi XML13 không có dịch vụ được chỉ định.***
- ![](https://images-worker.tlt30.workers.dev/i/019b6d8a-2fe5-700a-beaf-95dfb1066e14)![](https://images-worker.tlt27.workers.dev/i/019b6d8e-87ab-7509-bbdd-855462d2ed2f)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/622#issuecomment-21413

## [v.3.25.1126.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511261-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Liên thông Hồ sơ sức khoẻ điện tử của TTYT Khu Vực Đức Linh (Lâm Đồng) - YEUCAU - dh-issue- #565
- ✨:  ***Bổ sung chức năng gửi dữ liệu lên SYT Lâm Đồng. Chỉnh lỗi không gửi lên được bằng phân hệ Services.*** 
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/26/DESKTOP-2FLMTI6-explorer-2025-11-26-14h23p47.150.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/26/DESKTOP-2FLMTI6-explorer-2025-11-26-14h24p26.808.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/26/DESKTOP-2FLMTI6-explorer-2025-11-26-14h25p45.203.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/565#issuecomment-19669

## [v.3.25.1126.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511260-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Liên thông Hồ sơ sức khoẻ điện tử của TTYT Khu Vực Đức Linh (Lâm Đồng) - YEUCAU - dh-issue- #565
- ✨:  ***Bổ sung chức năng gửi dữ liệu lên SYT Lâm Đồng.*** 
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/26/DESKTOP-2FLMTI6-explorer-2025-11-26-14h23p47.150.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/26/DESKTOP-2FLMTI6-explorer-2025-11-26-14h24p26.808.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/26/DESKTOP-2FLMTI6-explorer-2025-11-26-14h25p45.203.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/565#issuecomment-19669

## [v.3.25.1121.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511210-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Điều chỉnh cột bang3.ngay_kq theo mô tả XML4750.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/627

## [v.3.25.1120.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511201-NasDHSolutions.json)</sup></sup></sub>


- 🐛: Sửa lỗi xuất dữ liệu XML4750 không lấy được ngày kết quả XML3.
![](https://lh3.googleusercontent.com/pw/AP1GczN2sAcCYM0ZNjKv7pWgQZ_tM2fruHvN46ua-nI0bj7bu5PWoHrCMIQMppJn1yQptI5E6IWud7ZkN3TJX_kLw2HKv1R1sOwQa_sb2fQb1nVEByzqIuDOjtJRT16abC_xRAsd2PsB16kiIiFJ3727fpQI=w1656-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/627

## [v.3.25.1120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511200-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi xuất dữ liệu XML4750 không lấy được ngày kết quả XML3.
![](https://lh3.googleusercontent.com/pw/AP1GczN2sAcCYM0ZNjKv7pWgQZ_tM2fruHvN46ua-nI0bj7bu5PWoHrCMIQMppJn1yQptI5E6IWud7ZkN3TJX_kLw2HKv1R1sOwQa_sb2fQb1nVEByzqIuDOjtJRT16abC_xRAsd2PsB16kiIiFJ3727fpQI=w1656-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/627

## [v.3.25.1118.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511180-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Service chức năng gửi tự động không gửi được hồ sơ BANT theo đợt (BV Thạnh Trị) - LOI - dh-issue- #624
- 🐛:  ***Cập nhật mới để kiểm thử gửi hồ sơ BANT xuất viện, không in bảng kê.*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/18/DESKTOP-2FLMTI6-explorer-2025-11-18-19h49p08.463.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/624

## [v.3.25.1106.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511060-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng ghi nhận chẩn đoán sơ bộ theo mô tả [XML130/QD4570/bang1.chan_doan_vao.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/bang1.chan_doan_vao.md) khi xuất XML4750, cột `bang1.chan_doan_vao`:
![](https://lh3.googleusercontent.com/pw/AP1GczPPLQrg0O_KsVekrxgR9tetGMZFB8cz3ZO0F2-XRMzE5pbP4k4iLOGBkRgNa1g-jOBAi87YUCT-fV-POUTmsrpBmhku72u0ZfjOtijSmDSNnumpAavw8QldzxlZfkGk42Utj8P56slLr9kSFcYo6vWL=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/553

## [v.3.25.1104.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32511040-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi `MA_DOITUONG_KCB = 1.3`: psdangky.trangthaichuyentuyen=2 -> mã 1.3 nhưng phần mềm xuất mã khác.
![](https://lh3.googleusercontent.com/pw/AP1GczM-wVtPzqsiA6dPz1NmR36ddrJr9UJbrfWGZC6o8mWKNG29FORdmpaNfmJ2mXf62kn5kU1QTyUlBzwolkGdOaRxZLGJ3h9TwF8Nx48G-kEOSWzddSKUT988HLbd_lHdE1Olz4wNOexV8Umm-O7HFFYo=w909-h319-s-no-gm?authuser=0)

- 🐛: Cập nhật Mô tả: [XML130/QD4570/ma_doituong_kcb_qd3276.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md). Chi tiết tại tại sheet `[MA_DOITUONG_KCB_3276]` của [Google Sheet: MA_DOITUONG_KCB_3276](https://docs.google.com/spreadsheets/d/1BJ-fbwLxY8W1kzgqmW-xd6CwgVw1g28TUTcZxblSans/edit?pli=1&gid=1845462824#gid=1845462824). Gồm:
1. Tại `MA_DOITUONG_KCB = 1.18`: Thêm điều kiện của ngoại trú `&& system.tuyenbv = 3`
![](https://lh3.googleusercontent.com/pw/AP1GczNvX7qZxsC5btnpJNggc1WqF9pTulC15OANKj0lSJm-GV2lqvzxJaqncr9sTphOM38iNKKOZ83N7cqfVCGEHaKklggV-vh6zPCtRg7MIn3UoB65Byl7k7dkHBBOZ3dYpswo5rzHIGMq6q38LNQq8xoj=w1239-h210-s-no-gm?authuser=0)
2. Tại `MA_DOITUONG_KCB = 3.2`: Điều chỉnh điều kiện của nội trú `system.tuyenbv = 3`
![](https://lh3.googleusercontent.com/pw/AP1GczM00wHVkCVMbD3l3d05KKfvXfI3EyqWMbIGgWIrclUEZ9qaKxi-WN_xU9KpLFEAj81GRUTgm0asyBHq3EFWQsn0ezb-xQ7vUT4I5TlQ0e4TpJZRL6nzGMbWT1YJYOcHKeEMaAoNyCoIMX7p-99h5ziO=w1299-h127-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/537

## [v.3.25.1029.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32510290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32510290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32510290-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật `ma_doituong_kcb` theo [Quyết định 3276/QĐ-BYT](https://gofile.me/78TQg/twkbxNC6l) và theo mô tả [XML130/QD4570/ma_doituong_kcb_qd3276.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md) khi xuất dữ liệu XML4750/XML3176.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/537

## [v.3.25.1007.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32510071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32510071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32510071-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật/thay đổi `ma_doituong_kcb` theo mô tả: [XML130/QD4570/ma_doituong_kcb_qd2010.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd2010.md)
=> Thay đổi thứ tự ưu tiên:
![](https://lh3.googleusercontent.com/pw/AP1GczPIMIp3Zb2ii38ELIOeOPdf4tItbeMP-Rldxngmg0drpRa5D2r4GIHgP0AYd5YOlQs8kA6bRkXiPJ44QJrfg6BRn9_z73ZEDUr2yW0eiXPnYzUTHMq8QTjDoiIABDmSVd4_xZ51yjElmzVh-EjVuG9C=w1534-h608-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczPdmIv7XLQM1x2scHDonWeZwE1Kly-gaUqU22lw6-HSM99W--4zD7wBbBt4Aqltnc1oIr7_KFHaXnx7J_hGCK-SComzeuxBQNUYadWhFwKZZTX8_-4TAZxDWIfKrRKbsAUaoslLKVJ80gAIacLhUdtw=w1658-h879-s-no-gm?authuser=1)

=> Thay đổi điều kiện đối với `ma_doituong_kcb = 1.2`:
![](https://lh3.googleusercontent.com/pw/AP1GczPEUwlFeHlv2oHFVrZMcrTcisPnUyeKpiAeQeW04QEB4UOz_7vZqeJ0pmoV5bpeHHBJCVsk2sNt-fT8rXINLRRp4_jHkQQp1Okkq6y9kOgLEd0dDJt0W-UGsSRDCIM_TXQaHv7JVLTFPv289CZxXE-3=w1397-h387-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczMA6L-UhO2XZcuUVDUkai-ey5fuITAE9_v6oDWVxgW3lz_CWBQFihi_BVLeRpJb7oCFY2GUG6v0pNP2s015Fmz-XTgJ-6IDdOE5tUecWDo_2nWvFVpTIO88VZXaHkX4XQVaSesUcMlz7KPTxSPyJzx7=w1654-h879-s-no-gm?authuser=1)

=> Thay đổi điều kiện đối với `ma_doituong_kcb = 1.7 và 1.11`:
![](https://lh3.googleusercontent.com/pw/AP1GczNyDlPSKW7kQLRJG-xWgy6L3y3-SyJItWCeAZN8zsth4L6ZMnQbIxuNuuYdKPPApEnR7aOpWGGSiDOxEvRwafbCboQOHXiZOZF35kbyZaBNcx44ijW27oQhg5hj7HBKUClxC8HjynKIWWdC4a_Kybn9=w1411-h604-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczNg4qBeCX-B8tT1-SbdJRa2dsnRuTj8JmjGs2snT86nJYVkQuJ4OP339Nz9epgR87R-GHHQa7CiuIkEFNr1MRvow1bGGjSJgG--iC8NMTYShliA81Me209qHY1XOxLIwbgnpWucw3riMcRVhzwheCBP=w1654-h879-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczNAC6VQj7bD-4EIzmLabFfMQrbzy-HUPAcjbsmR30lrgcPK-zmF02j_VGcFgzz82Zt_iAkDfNCh4RIdO95BQ7DJT0O2WGCJs5ESJ25Jvp4Nqisz-ODKV4WIdTouSxO2nmArBk1TLlOlmhglxlYmZvC9=w1658-h879-s-no-gm?authuser=1)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/376

## [v.3.25.1007.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32510070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32510070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32510070-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật/thay đổi `ma_doituong_kcb` theo mô tả: [XML130/QD4570/ma_doituong_kcb_qd2010.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd2010.md)
=> Thay đổi thứ tự ưu tiên:
![](https://lh3.googleusercontent.com/pw/AP1GczPIMIp3Zb2ii38ELIOeOPdf4tItbeMP-Rldxngmg0drpRa5D2r4GIHgP0AYd5YOlQs8kA6bRkXiPJ44QJrfg6BRn9_z73ZEDUr2yW0eiXPnYzUTHMq8QTjDoiIABDmSVd4_xZ51yjElmzVh-EjVuG9C=w1534-h608-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczPdmIv7XLQM1x2scHDonWeZwE1Kly-gaUqU22lw6-HSM99W--4zD7wBbBt4Aqltnc1oIr7_KFHaXnx7J_hGCK-SComzeuxBQNUYadWhFwKZZTX8_-4TAZxDWIfKrRKbsAUaoslLKVJ80gAIacLhUdtw=w1658-h879-s-no-gm?authuser=1)

=> Thay đổi điều kiện đối với `ma_doituong_kcb = 1.2`:
![](https://lh3.googleusercontent.com/pw/AP1GczPEUwlFeHlv2oHFVrZMcrTcisPnUyeKpiAeQeW04QEB4UOz_7vZqeJ0pmoV5bpeHHBJCVsk2sNt-fT8rXINLRRp4_jHkQQp1Okkq6y9kOgLEd0dDJt0W-UGsSRDCIM_TXQaHv7JVLTFPv289CZxXE-3=w1397-h387-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczMA6L-UhO2XZcuUVDUkai-ey5fuITAE9_v6oDWVxgW3lz_CWBQFihi_BVLeRpJb7oCFY2GUG6v0pNP2s015Fmz-XTgJ-6IDdOE5tUecWDo_2nWvFVpTIO88VZXaHkX4XQVaSesUcMlz7KPTxSPyJzx7=w1654-h879-s-no-gm?authuser=1)

=> Thay đổi điều kiện đối với `ma_doituong_kcb = 1.7 và 1.11`:
![](https://lh3.googleusercontent.com/pw/AP1GczNyDlPSKW7kQLRJG-xWgy6L3y3-SyJItWCeAZN8zsth4L6ZMnQbIxuNuuYdKPPApEnR7aOpWGGSiDOxEvRwafbCboQOHXiZOZF35kbyZaBNcx44ijW27oQhg5hj7HBKUClxC8HjynKIWWdC4a_Kybn9=w1411-h604-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczNg4qBeCX-B8tT1-SbdJRa2dsnRuTj8JmjGs2snT86nJYVkQuJ4OP339Nz9epgR87R-GHHQa7CiuIkEFNr1MRvow1bGGjSJgG--iC8NMTYShliA81Me209qHY1XOxLIwbgnpWucw3riMcRVhzwheCBP=w1654-h879-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczNAC6VQj7bD-4EIzmLabFfMQrbzy-HUPAcjbsmR30lrgcPK-zmF02j_VGcFgzz82Zt_iAkDfNCh4RIdO95BQ7DJT0O2WGCJs5ESJ25Jvp4Nqisz-ODKV4WIdTouSxO2nmArBk1TLlOlmhglxlYmZvC9=w1658-h879-s-no-gm?authuser=1)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/376

## [v.3.25.1003.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32510031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32510031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32510031-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin: XML1 lấy sai Tiền bảo hiểm thanh toán và tiền bệnh nhân cùng chi trả - LOI - dh-issue- #550
- 🐛:  ***Chỉnh lỗi tính sai chi phí đồng chi trả khi theo tham số baohiem.tinhvuotmuc=1.***  ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-03-15h13p38.426.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/550

## [v.3.25.1003.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32510030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32510030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32510030-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin: XML1 lấy sai Tiền bảo hiểm thanh toán và tiền bệnh nhân cùng chi trả - LOI - dh-issue- #550
- 🐛:  ***Chỉnh lỗi tính sai chi phí đồng chi trả khi theo tham số baohiem.tinhvuotmuc=1.***  ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-03-15h13p38.426.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/550

## [v.3.25.0926.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32509261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32509261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32509261-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu: Xuất XML 4750 hỗ trợ tính lại XML3 cột tiền Bệnh nhân tự trả đối với Stent2 - YEUCAU - dh-issue- #308
- ✨:  ***Tính tiền theo mô tả.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/09/DESKTOP-2FLMTI6-sidekick-2025-09-26-13h51p34.351.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/308

## [v.3.25.0926.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32509260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32509260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32509260-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Services: Ghi nhật ký gửi XML - Dữ liệu đã gửi BHXH tự động lên cổng - LOI - dh-issue- #481
- 🐛:  ***Bổ sung nhật ký khi gửi XML bằng Services.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/09/DESKTOP-2FLMTI6-explorer-2025-09-26-10h17p00.623.png) ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/09/DESKTOP-2FLMTI6-explorer-2025-09-26-10h17p06.956.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/481

## [v.3.25.0924.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32509240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32509240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32509240-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Service gởi check in khi đơn vị có sử dụng Ký số XML - LOI - dh-issue- #472
- 🐛:  ***Không ký số khi gửi XML Check in.***
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/472

## [v.3.25.0909.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32509090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32509090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32509090-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Bổ sung NGAY_TH_YL XML2 theo 4750 và 3762 (BV CLM và Châu thành BT) - YEUCAU - dh-issue- #144
- ✨:  ***Bổ sung theo yêu cầu, nếu NGAY_TH_YL rỗng, sẽ lấy giá trị NGAY_YL.*** ![](https://live.staticflickr.com/65535/54775972754_3a59da2ff3_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/144#issuecomment-14440

## [v.3.25.0820.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32508200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32508200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32508200-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - BV Phụ Sản: Cập nhật danh mục mã đối tượng khám bệnh chữa bệnh theo QĐ 2010/QĐ-BYT - YEUCAU - dh-issue- #376
- ✨:  ***Cập nhật theo mô tả [ma_doituong_kcb_qd2010.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd2010.md).*** 
- ![](https://live.staticflickr.com/65535/54707350475_f09e427448_b.jpg)
- ![](https://live.staticflickr.com/65535/54707214108_b164970a2c_c.jpg) ![](https://live.staticflickr.com/65535/54733205091_8408f3406f_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/376

## [v.3.25.0818.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32508180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32508180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32508180-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Bổ sung NGAY_TH_YL XML2 theo 4750 và 3762 (BV CLM và Châu thành BT) - YEUCAU - dh-issue- #144
- ✨:  ***Bổ sung module theo yêu cầu.*** ![](https://live.staticflickr.com/65535/54728447039_1556299f66_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/144

## [v.3.25.0804.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32508041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32508041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32508041-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - BV Sa Đéc: XML 130 sai số tiền và số lượng thuốc khi bệnh nhân có chỉ định số lượng 3 số thập phân - LOI - dh-issue- #422
- 🐛:  ***Tăng số chữ số làm tròn đối với tiền thuốc, vtyt lên 3 con số.*** ![](https://live.staticflickr.com/65535/54698688405_7329156e63_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/422

## [v.3.25.0804.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32508040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32508040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32508040-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin - Reports XML1 4750 không lấy được GIAY_CHUYEN_TUYEN đối với BANT thanh toán ngày (BV Cái Răng) - LOI - dh-issue- #434
- 🐛:  ***Chỉnh lỗi không lấy được giay_chuyen_tuyen khi có chuyển viện đối với BANT thanh toán ngày lưu thiếu maba trong bảng chuyenvien.*** ![](https://live.staticflickr.com/65535/54697493202_52f3c99dd9_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/434

## [v.3.25.0730.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32507301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32507301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32507301-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Services: BV Phụ Sản - Services gửi tự động chi phí ngoài phạm vi BHYT (<PHAM_VI>2</PHAM_VI>) - LOI - dh-issue- #414
- 🐛:  ***Chỉnh lỗi gửi chi phí ngoài phạm vi.***
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/414

## [v.3.25.0730.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32507300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32507300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32507300-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - XML3 cột Nguoi_thuc_hien load thêm CCHN của Bác sĩ trực (Bác sĩ đọc kết quả) - YEUCAU - dh-issue- #223
- ✨:  ***Chỉnh lỗi lấy sai người thực hiện, trường hợp chidinhcls.nguoi_thuc_hien đã lưu CCHN.*** ![](https://live.staticflickr.com/65535/54688528174_7b743c0b9f_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/223

## [v.3.25.0721.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32507211-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32507211-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32507211-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - XML3 cột Nguoi_thuc_hien load thêm CCHN của Bác sĩ trực (Bác sĩ đọc kết quả) - YEUCAU - dh-issue- #223
- ✨:  ***Thực hiện XML03.NGUOI_THUC_HIEN theo mô tả [QD4570/XML03.NGUOI_THUC_HIEN.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/XML03.NGUOI_THUC_HIEN.md).*** ![](https://staging-jubilee.flickr.com/65535/54668781689_51c3e753a3_c.jpg)![](https://staging-jubilee.flickr.com/65535/54668868520_e47197ae00_b.jpg) ![](https://staging-jubilee.flickr.com/65535/54668770278_4fd7a8c602_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/223

## [v.3.25.0721.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32507210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32507210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32507210-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Services: BV Phụ Sản - Services gửi tự động chi phí ngoài phạm vi BHYT (<PHAM_VI>2</PHAM_VI>) - LOI - dh-issue- #414
- 🐛:  ***Chỉnh lỗi gửi các dịch vụ pham_vi=2.*** ![](https://staging-jubilee.flickr.com/65535/54668653945_9aa86ca149_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/414

## [v.3.25.0703.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32507030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32507030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32507030-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Cập nhật MA_LOAI_RV khi xử trí Chuyển viện theo yêu cầu - YEUCAU - dh-issue- #285
- ✨:  ***Xử lý theo mô tả [XML01.MA_LOAI_RV.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/XML01.MA_LOAI_RV.md).*** ![](https://live.staticflickr.com/65535/54630180893_2f2ecef2f4_c.jpg) 
- ✨:  ***Bổ sung chức năng chọn ma4750 trên danh mục xử trí.*** ![](https://live.staticflickr.com/65535/54629136822_e86f8729b0_b.jpg)
- ✨:  ***Xuất XML theo cấu hình.*** ![](https://live.staticflickr.com/65535/54629112902_952fc57ba5_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/285

## [v.3.25.0519.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32505190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32505190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32505190-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu: Thay đổi cách tính stent thứ 2 ở các module (Reports - Admin - Services -Treatment) - YEUCAU - dh-issue- #232
- ✨:  ***Chỉnh lỗi sai thanh_tien_bh.*** ![](https://live.staticflickr.com/65535/54529635929_a9d30f0a27_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/232

## [v.3.25.0517.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32505170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32505170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32505170-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu: Thay đổi cách tính stent thứ 2 ở các module (Reports - Admin - Services -Treatment) - YEUCAU - dh-issue- #232
- ✨:  ***Xử lý XML03.*** 
  - ***Bổ sung mô tả cách ghi nhận đối với VTYT (ma_nhom = 10) và có dmthuoc.stent = 2 thì t_trantt = 18.000.000***
  - ***Bổ sung mô tả cách ghi nhận đối với VTYT (ma_nhom = 10) và có dmthuoc.stent = 2 thì vẫn tính THANH_TIEN_BH = SO_LUONG * DON_GlA_BH * TYLE_TT_DV/100 * TYLE_TT_BH/100.***
  - ***Bổ sung mô tả cách ghi nhận đối với VTYT (ma_nhom = 10) và có dmthuoc.stent = 2 thì tyle_tt_bh = 100.***
- ![](https://live.staticflickr.com/65535/54525106753_40e000f815_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/232

## [v.3.25.0510.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32505100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32505100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32505100-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - BV Ô Môn: XML9 lấy sai thông tin con (lấy dữ liệu con đã xóa) - LOI - dh-issue- #292
- 🐛:  ***Xử lý XML09 lấy theo trạng thái xoa = 0.*** ![](https://i.imgur.com/dTgBqtG.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/292#issuecomment-7438

## [v.3.25.0505.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32505051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32505051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32505051-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - SẢN NHI TRÀ VINH - Đăng ký nhận bệnh BHYT có mã nơi ĐKBĐ 84001 thì mặc định Đúng Tuyến
- ✨: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Tiep-nhan-benh-dung-tuyen-BV-tuyen-tinh.md
- ✨: ![](https://i.imgur.com/NG1PhhF.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/107

## [v.3.25.0505.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32505050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32505050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32505050-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - SẢN NHI TRÀ VINH - Đăng ký nhận bệnh BHYT có mã nơi ĐKBĐ 84001 thì mặc định Đúng Tuyến
- ✨: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Tiep-nhan-benh-dung-tuyen-BV-tuyen-tinh.md
- ✨: ![](https://i.imgur.com/NG1PhhF.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/107

## [v.3.25.0423.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32504230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32504230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32504230-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - BV Trà Cú: Liên thông dữ liệu Hồ sơ sức khỏe điện tử - YEUCAU - dh-issue- #53
- ✨:  ***Bổ sung chức năng gửi dữ liệu liên thông hồ sơ sức khỏe lên cổng Viettel.*** 
- ![](https://i.imgur.com/zz7Pioe.png)  ![](https://i.imgur.com/wJVVsSt.png)  ![](https://i.imgur.com/uGZG7az.png)
- ✨: ***Bổ sung chức năng gửi tự động theo cấu hình kèm theo khi gửi BHXH*** ![](https://i.imgur.com/AS0VJLN.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/53

## [v.3.25.0422.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32504220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32504220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32504220-NasDHSolutions.json)</sup></sup></sub>

- ✨:  TK - Triển khai 12 trạm xã Châu Thành - Đồng Tháp - TRIENKHAI - dh-issue- #12
- ✨:  ***Bổ sung key bản quyền theo danh sách.***
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/12

## [v.3.24.1227.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32412270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32412270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32412270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module add mã chính thức 96176 Phòng khám đa khoa Y Đức Sài Gòn - YEUCAU
- ☑: https://i.dh-his.com/test/YEUCAU/issues/4

## [v.3.24.1220.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32412200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32412200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32412200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module add mã tạm 96151 Phòng khám đa khoa Sài Gòn Y Đức ·
- ☑: https://github.com/dhhiswork/YeuCau/issues/60

## [v.3.24.1217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32412170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32412170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32412170-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Services mới không gửi tự động được
- 🐛: Cập nhật mới để theo dõi việc gửi tự động ![](https://i.imgur.com/6DXLgBS.jpeg) ![](https://i.imgur.com/OBL93Al.png)
- ☑: https://github.com/dhhiswork/Loi/issues/92

## [v.3.24.1130.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32411300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32411300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32411300-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Hỗ trợ Gửi hồ sơ XML4750 so với ngày hiện tại trên cổng tiếp nhận BHXH
- ✨: Trước khi lấy hồ sơ KCB, sẽ lấy thông tin ngày hiện tại trên cổng BHXH (bằng cách gọi hàm lấy Token, sau đó lấy thông tin Date trong Header của cổng BHXH trả về để lấy ngày giờ), thực hiện loại bỏ những hồ sơ có ngày thanh toán lớn hơn ngày hiện tại của cổng BHXH để gửi.
- ☑: https://github.com/dhhiswork/YeuCau/issues/30

## [v.3.24.1125.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32411251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32411251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalServicesexe%2F32411251-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Service gửi BN không có chi phí BHYT
- 🐛: Chỉnh lỗi, loại bỏ những hồ sơ không có chi phí BHYT để gửi hồ sơ 4750
- ☑: https://github.com/dhhiswork/Loi/issues/26

## [v.3.24.1125.0]()
- 🐛: Lỗi - Service gửi BN không có chi phí BHYT
- 🐛: Chỉnh lỗi, loại bỏ những hồ sơ không có chi phí BHYT để gửi hồ sơ 4750
- ☑: https://github.com/dhhiswork/Loi/issues/26

## [v.3.24.1022.0]()
- 🐛: **💼**: **_Lỗi - Services gửi checkin lỗi không lấy được mã  DV_**
- 🐛: ***Thêm chức năng chỉ gửi những hồ sơ khi XML01.CHAN_DOAN_RV khác rỗng, XML01.MA_BENH_CHINH (Tránh tình trạng Mở khóa, Trả về điều trị vẫn gửi hồ sơ) gây lỗi*** ![](https://i.imgur.com/X8QH4WV.png)
- 🐛: Xử lý lấy Token mỗi khi gửi hồ sơ, xử lý trường hợp gửi được một thời gian là bị lỗi, phải tắt mở lại.
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/104

## [v.3.24.1021.0]()
- 🐛: **💼**: **_Lỗi - Services gửi checkin lỗi không lấy được mã  DV_**
- 🐛: ***Thêm chức năng chỉ gửi những hồ sơ khi XML01.CHAN_DOAN_RV khác rỗng, XML01.MA_BENH_CHINH (Tránh tình trạng Mở khóa, Trả về điều trị vẫn gửi hồ sơ) gây lỗi*** ![](https://i.imgur.com/X8QH4WV.png)
- 🐛: Xử lý lấy Token mỗi khi gửi hồ sơ, xử lý trường hợp gửi được một thời gian là bị lỗi, phải tắt mở lại.
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/104

## [v.3.24.1011.1]()
- 🐛: **💼**: **_Lỗi - Services gửi checkin lỗi không lấy được mã  DV_**
- ✨: Thực hiện theo mô tả [XML130/Hau-gui-checkin-xml.md](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/Hau-gui-checkin-xml.md)
- 🐛: Chỉnh lỗi khi gửi thành công chỉ set checkin_cls = 1, checkin_thuoc=1, checkin_vtyt=1 (nếu có)
- 🐛: Kiểm tra nếu MA_DICH_VU, MA_VAT_TU, MA_THUOC có mới thực hiện gửi. ***Tránh lỗi*** ![](https://i.imgur.com/q1385Ty.png)
- ✨: ***Xử lý ghi nhận lỗi khi gửi API, nếu hồ sơ, checkin gửi lỗi quá 20 lần, sẽ không gửi hồ sơ, checkin này nữa.*** ![](https://i.imgur.com/fpLAau6.gif)
- ✨: ***Lưu ý: Cập nhật cấu trúc*** ![](https://i.imgur.com/0QT8JzM.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/104

## [v.3.24.1011.0]()
- 🐛: **💼**: **_Lỗi - Services gửi checkin lỗi không lấy được mã  DV_**
- ✨: Thực hiện theo mô tả [XML130/Hau-gui-checkin-xml.md](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/Hau-gui-checkin-xml.md)
- 🐛: Chỉnh lỗi khi gửi thành công chỉ set checkin_cls = 1, checkin_thuoc=1, checkin_vtyt=1 (nếu có)
- 🐛: Kiểm tra nếu MA_DICH_VU, MA_VAT_TU, MA_THUOC có mới thực hiện gửi. ***Tránh lỗi*** ![](https://i.imgur.com/q1385Ty.png)
- ✨: ***Xử lý ghi nhận lỗi khi gửi API, nếu hồ sơ, checkin gửi lỗi quá 20 lần, sẽ không gửi hồ sơ, checkin này nữa.*** ![](https://i.imgur.com/fpLAau6.gif)
- ✨: ***Lưu ý: Cập nhật cấu trúc*** ![](https://i.imgur.com/0QT8JzM.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/104

## [v.3.24.1006.0]()
- 🐛: **💼**: **_Hỗ trợ khách hàng - Services Gửi hồ sơ_**
- 🐛: Chỉnh lỗi không gửi được hồ sơ ![](https://i.imgur.com/zY0FnCO.png) ![](https://i.imgur.com/yt5eWwh.png) ![](https://i.imgur.com/x3Bgyaf.png)
- ✨: ***Thay đổi mỗi lần gửi dữ liệu sẽ lấy 100 hồ sơ hoặc checkin để thực hiện***
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/120

## [v.3.24.1004.0]()
- 🐛: **💼**: **_Lỗi - Gửi tự động những BN tháng cũ_**
- 🐛: Chỉnh lỗi lấy sai ngày checkin và ngày thanh toán để gửi hồ sơ ![](https://i.imgur.com/gQv1VUc.png)
- ☑: https://github.com/dh-hos/dhg.hospitalservices/issues/22

## [v.3.24.0921.0]()
- 🐛: **💼**: **_Hỗ trợ khách hàng - Services gửi hồ sơ tới 19 hồ sơ là không gửi tiếp_**
- 🐛:Chỉnh lỗi lấy hồ sơ để gửi dữ liệu ![](https://i.imgur.com/D0OAJ9a.gif)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/102

## [v.3.24.0917.0]()
- ✨: **💼**: **_Yêu cầu - Thực hiện gửi bảng Check in tự động._**
- ✨: ***Chức năng cấu hình gửi tự động theo loại checkin hoặc hồ sơ*** ![](https://i.imgur.com/cAuOKkF.png)
- ✨: ***Bỏ các chức năng gửi hồ sơ theo 4210, thay bằng chức năng gửi CheckIn và Hồ sơ 4750***![](https://i.imgur.com/if3yoev.png)
- ✨: ***Video kiểm thử việc gửi dữ liệu lên cổng đào tạo*** [Video](https://www.youtube.com/watch?v=KBXGYXtGaG0)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/587

## [v.3.24.0916.0]()
- ✨: **💼**: **_Yêu cầu - Thực hiện gửi bảng Check in tự động._**
- ✨: ***Chức năng cấu hình gửi tự động theo loại checkin hoặc hồ sơ*** ![](https://i.imgur.com/cAuOKkF.png)
- ✨: ***Bỏ các chức năng gửi hồ sơ theo 4210, thay bằng chức năng gửi CheckIn và Hồ sơ 4750***![](https://i.imgur.com/if3yoev.png)
- ✨: ***Video kiểm thử việc gửi dữ liệu lên cổng đào tạo*** [Video](https://www.youtube.com/watch?v=KBXGYXtGaG0)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/587

## [v.3.24.0617.0]()
- 🐛: Fix Yêu cầu - Xác định mã lý do vào viện trên bảng kê 6556 và XML 4210 ( trường hợp bệnh nhân có giấy xác nhận cư trú) ![](https://i.imgur.com/lJrTENa.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/389