# Mô hình, texture và nhận diện nhân vật

Áp dụng cho [THE HUCER v0.1.0](https://github.com/Khanhshn/THE-HUCER/tree/0e30e85aa1f2e78064cf6c892c8d99de101884be). Tài liệu này mô tả dữ liệu tham chiếu và những việc cần kiểm tra.

Phụ trách mô hình và texture Minh, Nam, thầy An, Hà, oan hồn H., cô lao công và mẹ Trang. Đối chiếu model Blender với FBX trong Unity.

## Tệp cần xem

- [MINH_FullRig.blend](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/GameAsset/Characters3D/FullRig/MINH/MINH_FullRig.blend)
- [NAM_FullRig.blend](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/GameAsset/Characters3D/FullRig/NAM/NAM_FullRig.blend)
- [AN_School_Rigged.blend](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/GameAsset/Characters3D/AN/AN_School_Rigged.blend)
- [HA_HUMAN_FullRig.blend](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/GameAsset/Characters3D/FullRig/HA_HUMAN/HA_HUMAN_FullRig.blend)

## Dữ liệu đối chiếu

Dùng bản FullRig của Minh và Nam để đối chiếu. Trong cảnh đuổi bắt, H. dùng Ha.fbx ở Scene03. Hồ sơ cuối game dùng Human.fbx trong Resources/Finale. Thắng giữ bản rig của H. và các NPC nền.

### Dữ liệu trong tệp Blender

Đã mở trực tiếp cả 8 tệp `.blend` (định dạng `5.3.31`) bằng Blender `5.3.0` để xác minh: toàn bộ số liệu mesh đang dùng, đỉnh, xương và ảnh nhúng khớp 8/8 với bảng bên dưới.

| Tệp | Mesh đang dùng | Đỉnh | Xương | Ảnh nhúng |
| --- | --- | --- | --- | --- |
| [AN_School_Rigged.blend](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/GameAsset/Characters3D/AN/AN_School_Rigged.blend) | 2 | 908 | 22 | 3 |
| [HA_HUMAN_FullRig.blend](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/GameAsset/Characters3D/FullRig/HA_HUMAN/HA_HUMAN_FullRig.blend) | 5 | 1272 | 77 | 3 |
| [MINH_FullRig.blend](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/GameAsset/Characters3D/FullRig/MINH/MINH_FullRig.blend) | 5 | 1425 | 71 | 3 |
| [NAM_FullRig.blend](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/GameAsset/Characters3D/FullRig/NAM/NAM_FullRig.blend) | 5 | 1898 | 71 | 3 |
| [HA_Ghost_Rigged_DRAFT_v05.blend](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/GameAsset/Characters3D/HA_GHOST/HA_Ghost_Rigged_DRAFT_v05.blend) | 2 | 1534 | 22 | 4 |
| [C04_Hai_Dang_Thoai_v03.blend](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/GameAsset/Characters3D/LAO_CONG_C04/C04_Hai_Dang_Thoai_v03.blend) | 7 | 4111 | 71 | 0 |
| [Co_Lao_Cong_C04.blend](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/GameAsset/Characters3D/LAO_CONG_C04/Co_Lao_Cong_C04.blend) | 7 | 3827 | 71 | 0 |
| [Trang_FullRig.blend](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/GameAsset/Characters3D/TRANG/Trang_FullRig.blend) | 9 | 3520 | 79 | 1 |

### Đối chiếu tệp FBX trong Unity với nguồn Blender

| FBX trong Unity | Mesh / Đỉnh | Xương FBX | Đối chiếu với `.blend` & vật liệu Unity |
| --- | --- | --- | --- |
| `Assets/TheHucer/Scene01/MINH.fbx` | 1 (`MINH_EXPORT_MESH`, 1.385) | 26 (deform) | Khớp SHA-256 với `GameAsset/Characters3D/FullRig/MINH/MINH_FullRig.fbx`; đủ 11 `.mat` (`MINH__*`) và 3 ảnh mặt 128×128. |
| `Assets/TheHucer/Scene01/NAM.fbx` | 1 (`NAM_EXPORT_MESH`, 1.858) | 26 (deform) | Khớp SHA-256 với `GameAsset/Characters3D/FullRig/NAM/NAM_FullRig.fbx`; đủ 15 `.mat` (`NAM__*`) và 3 ảnh mặt 128×128. |
| `Assets/TheHucer/Scene01/AN.fbx` | 1 (`AN_SKINNED_MESH`, 904) | 22 | Khớp SHA-256 với `GameAsset/Characters3D/AN/AN_School_Rigged.fbx`; đủ 13 `.mat` (`AN__*`) và 3 ảnh mặt 128×128. |
| `Assets/TheHucer/Scene03/Ha.fbx` | 1 (`HA_GHOST_SKINNED_MESH`, 1.530) | 22 | Có 2 shape key (`Basis`, `HairSpread`); 9/18 slot vật liệu có đa giác dùng đều có `.mat` trong `Scene03/Materials/` và 4 ảnh PNG hợp lệ. |
| `Assets/TheHucer/Scene04/Cleaner.fbx` | 3 (`Co_lao_cong`, `Khan_hoa`, `Non_la`, tổng 4.071) | 26 (deform) | Gộp 2 dáng thoại từ `C04_Hai_Dang_Thoai_v03.blend` + dáng đứng từ `Co_Lao_Cong_C04.blend` (khung 2–50, shape key `Khep ngon`); đủ 15 `C04_*.mat`. |
| `Assets/TheHucer/Scene05/Trang.fbx` | 5 (`Trang_Cardigan/Hair/Head/Limbs/Skirt`, tổng 3.480) | 34 (deform) | Khớp 5 mesh từ `Trang_FullRig.blend`; đủ 12 vật liệu nhân vật (kèm 2 vật liệu chổi `Rom`, `Buoc`); `Trang_Face.mat` gắn đúng `TrangAngry.shader` và `T38.png` (192×192). |
| `Assets/TheHucer/Resources/Finale/Human.fbx` | 5 (1.272, gồm `Preview_Ground` và 3 `WGT_*`) | 77 | `Ha.prefab` chỉ dùng `HA_HUMAN_SKINNED_MESH` (1.232 đỉnh) và `HA_HUMAN_RIG`, gắn đủ 13 `.mat` (`Veil.shader`) và 3 ảnh mặt `HaFace5/6/7.png` (128×128). |

## Kịch bản kiểm thử

| Mã | Thao tác | Kết quả mong đợi | Kết quả thực tế |
| --- | --- | --- | --- |
| KHOI-01 | Đối chiếu Minh và Nam trong phòng 506. | Minh tóc Ivy League, quần đen. Nam tóc đen rẽ lệch, không mũ, quần bò xanh nhạt. | Chưa thử trên runtime Unity / bản build Windows. Đã đối chiếu trên Blender 5.3.0 và tài nguyên `Assets/TheHucer/Scene01/`: `MINH_FullRig.blend` & `MINH.fbx` có vật liệu tóc `MINH_Ivy_Close_Cropped` (`MINH__MINH_Ivy_Close_Cropped.mat`) và quần đen `MINH__Trousers_Flat.mat` (`rgb = 0.022, 0.023, 0.024`); `NAM_FullRig.blend` & `NAM.fbx` có cụm tóc rẽ `NAM_Hair_v04_Matte_Black` / `NAM_Hair_v04_Swept_Masses` (không có mesh hay vật liệu mũ) và quần xanh nhạt tách biệt `NAM__Trousers_Flat.mat` (`rgb = 0.27, 0.40, 0.53`). Đủ 6 ảnh mặt PNG 128×128, không thiếu GUID. |
| KHOI-02 | Kiểm tra thầy An ở bàn giảng viên. | Áo vest mở, sơ mi trắng, không cà vạt, kính gọng mảnh và chất liệu ít phản sáng. | Chưa thử trên runtime Unity / bản build Windows. Đã đối chiếu `AN_School_Rigged.blend`, `AN.fbx` và 13 vật liệu `AN__*.mat`: có đủ `Suit_Charcoal_Flat`, `Shirt_Offwhite_Flat`, `Glasses_Gold`, không có vật liệu cà vạt; toàn bộ 13 `.mat` đặt `_Smoothness = 0`, `_Metallic = 0`, `_SpecularHighlights = 0` (ít phản sáng). **Điểm khác biệt cần kiểm tra khi chạy game:** `AN__Glasses_Gold.mat` bị đặt `_SURFACE_TYPE_TRANSPARENT` với `_BaseColor.a = 0.1` (trong khi ở Blender là `alpha = 1.0`, `roughness = 0.55`, `metallic = 0.35`) do `export_scene1_unity.py` khớp chuỗi `"glass"` trong tên `Glasses_Gold`. |
| KHOI-03 | So sánh hai dáng cô lao công và mẹ Trang ở phòng trọ. | Không thiếu texture, vật liệu không chuyển hồng khi đổi dáng. | Chưa thử trên runtime Unity / bản build Windows. Đã đối chiếu `Co_Lao_Cong_C04.blend`, `C04_Hai_Dang_Thoai_v03.blend`, `Cleaner.fbx` (15 vật liệu màu phẳng, 0 ảnh nhúng; khác biệt 284 đỉnh ở `Co_lao_cong` do thêm chi tiết/shape key `Khep ngon`, cả hai cùng bộ 15 tên vật liệu) và `Assets/TheHucer/Scene04/C04_*.mat` (URP/Lit, `_Smoothness = 0.04`). Với mẹ Trang, `Trang_FullRig.blend`, `Trang.fbx` và 12 vật liệu trong `Assets/TheHucer/Scene05/Materials/` khớp tên với `Surfaces.json`; `Trang_Face.mat` trỏ hợp lệ tới `TrangAngry.shader` và `Assets/TheHucer/Scene05/T38.png` (192×192), 0 GUID thiếu. |
| KHOI-04 | Đối chiếu H. trong cảnh 3 với Hà khi trao hồ sơ ở cảnh 6. | Hai hình dạng đúng thời điểm, nét mặt và tóc không bị thiếu vật liệu. | Chưa thử trên runtime Unity / bản build Windows. Đã đối chiếu `Scene03Ha.cs`, `Scene03Setup.cs`, `Scene06Release.cs` cùng asset của hai dạng: Cảnh 3 dùng `Assets/TheHucer/Scene03/Ha.fbx` (có blend shape `HairSpread`, 9/9 vật liệu đang dùng trên đa giác đều có `.mat` trong `Scene03/Materials/` và gắn trong `Scene02_H1_Night.unity`, trong đó `HA_Concept_Face_Front.mat` dùng `HaFace.shader` + `HA_ghost_face_front.png`, tóc dùng `HA_Dark_Brown_Hair.mat` và `HA_Hair_Secondary_Clump.mat`); Cảnh 6 chuyển từ `night.spirit` sang `Resources.Load<GameObject>("Finale/Ha")` (`Ha.prefab` từ `Human.fbx`), đủ 13 `.mat` dùng `Veil.shader` và 3 ảnh mặt `HaFace5/6/7.png`, 0 GUID thiếu. |

## Bàn giao

- **Phiên bản & phạm vi nhập nguồn:** `THE HUCER v0.1.0` (`0e30e85aa1f2e78064cf6c892c8d99de101884be`), gói `04_Khoi_V2` gồm 269/269 tệp nguồn khớp kích thước và SHA-256 trong `Danh_sach.csv` (0 tệp trùng xung đột với `main`, 0 tệp `.meta` thiếu hoặc mồ côi, 0 lỗi tham chiếu texture/shader GUID trên 92 `.mat` và `Ha.prefab`, 21/21 tệp PNG hợp lệ).
- **Môi trường kiểm tra:** Windows, Blender `5.3.0`, Python `3.14.7`, Git. Máy hiện cài Unity `6000.6.3f1` (chưa cài đúng phiên bản dự án `6000.4.7f1`) và kho nhóm đang chờ ghép đủ 8 gói trước khi mở Unity; do đó giữ nguyên trạng thái **Chưa thử** runtime cho `KHOI-01` đến `KHOI-04` cho tới khi kiểm chứng trực tiếp trên bản dựng Unity `6000.4.7f1` / Windows `v0.1.0`.
- **Sai khác và điểm cần lưu ý (tên model, vật liệu, vị trí):**
  1. `AN_School_Rigged.blend` → `Assets/TheHucer/Scene01/Materials/AN__Glasses_Gold.mat`: bị chuyển sang chế độ `Transparent` (`_BaseColor.a = 0.1`) do bộ lọc `'glass' in mat.name.lower()` trong `GameAsset/scripts/export_scene1_unity.py`. Chưa sửa trong PR nhập nguồn để giữ nguyên trạng v0.1.0; cần xác nhận trực quan trong phòng 506 ở Unity `6000.4.7f1`.
  2. `HA_Ghost_Rigged_DRAFT_v05.blend` → `Assets/TheHucer/Scene03/Ha.fbx`: có 18 slot vật liệu nhưng 9 slot không gán cho đa giác nào (`HA_Faded_Navy_Polo`, `HA_Large_Worn_Cloth_Patch`, `HA_Dirty_Offwhite_Trim`, `HA_Faded_Red_Trim`, `HA_Black_Trousers`, `HA_Ghost_Robe_White`, `HA_Ghost_Robe_Inner_Shadow`, `HA_Ghost_Hem_Black_Stains`, `HA_Ghost_Hem_Dark_Red_Stains`); 9 slot đang dùng đều có đủ `.mat` và texture.
  3. `HA_HUMAN_FullRig.blend` → `Assets/TheHucer/Resources/Finale/Human.fbx`: script `export_scene7_ha.py` xuất toàn bộ scene nên `Human.fbx` kèm theo `Preview_Ground` và 3 widget `WGT_HA_HUMAN_*`, tuy nhiên `Ha.prefab` đã tách riêng và chỉ sử dụng `HA_HUMAN_SKINNED_MESH` + `HA_HUMAN_RIG`.
- **Phối hợp nhóm:** Giữ nguyên toàn bộ hệ xương và tên bộ phận trong bản nhập v0.1.0, cần thống nhất với **Thắng** trước khi chỉnh xương/đổi tên bộ phận (đặc biệt giữa `HA_Ghost_Rigged_DRAFT_v05.blend` và `GameAsset/Characters3D/FullRig/HA_GHOST/`). Chụp ảnh nhân vật trong game sau khi mở đủ dự án trên Unity `6000.4.7f1` / bản Windows để bàn giao cho **Huy**.
