# du-an-files

Kho file gốc (FBX, texture, avatar) cho nút **Tải** ở trang [Dự án](https://phuphulc1.github.io/thu-vien-nhan-vat/du-an/).
Muốn tải thì dùng trang web đó, không cần tải kho này.

## Các dự án

| Dự án | Số con | Số file | ZIP | Cập nhật | Bản kê |
|---|---:|---:|---:|---|---|
| Build An Army | 148 | 875 | 179,0 MB | 31/12/2026 | [m/build-an-army.json](m/build-an-army.json) |
| Dont Slip | 1 | 13 | 3,0 MB | 31/12/2026 | [m/dont-slip.json](m/dont-slip.json) |
| Chop Tree | 70 | 382 | 46,5 MB | 24/12/2026 | [m/chop-tree.json](m/chop-tree.json) |
| Throw Space | 80 | 411 | 111,2 MB | 24/12/2026 | [m/throw-space.json](m/throw-space.json) |
| Age Tower | 14 | 56 | 26,2 MB | 18/12/2026 | [m/age-tower.json](m/age-tower.json) |
| Snipe for Animals | 85 | 368 | 59,1 MB | 15/12/2026 | [m/snipe-for-animals.json](m/snipe-for-animals.json) |
| In this World | 8 | 992 | 93,5 MB | 15/12/2026 | [m/in-this-world.json](m/in-this-world.json) |
| Baby Xmas | 0 | 17 | 1,1 MB | 14/12/2026 | [m/baby-xmas.json](m/baby-xmas.json) |
| Anims Escape Tower | 0 | 29 | 2,3 MB | 14/12/2026 | [m/anims-escape-tower.json](m/anims-escape-tower.json) |
| Quai Xmas Lava | 10 | 52 | 24,4 MB | 09/12/2026 | [m/quai-xmas-lava.json](m/quai-xmas-lava.json) |
| Steal Egg Tunrda Pet | 48 | 283 | 189,3 MB | 08/12/2026 | [m/steal-egg-tunrda-pet.json](m/steal-egg-tunrda-pet.json) |
| Kies | 1 | 8 | 1,4 MB | 07/12/2026 | [m/kies.json](m/kies.json) |
| Chirsmas Speed | 1 | 5 | 2,1 MB | 07/12/2026 | [m/chirsmas-speed.json](m/chirsmas-speed.json) |
| Dumpling | 13 | 42 | 79,4 MB | 04/12/2026 | [m/dumpling.json](m/dumpling.json) |
| Santa Prison | 1 | 13 | 6,1 MB | 03/12/2026 | [m/santa-prison.json](m/santa-prison.json) |
| Dont Stop | 3 | 25 | 24,1 MB | 30/11/2026 | [m/dont-stop.json](m/dont-stop.json) |
| Ant Evolution | 65 | 544 | 84,1 MB | 30/11/2026 | [m/ant-evolution.json](m/ant-evolution.json) |
| Survive your Ideas | 63 | 393 | 42,1 MB | 26/11/2026 | [m/survive-your-ideas.json](m/survive-your-ideas.json) |
| Drag Doll | 10 | 84 | 23,8 MB | 20/11/2026 | [m/drag-doll.json](m/drag-doll.json) |
| Dont Swim | 1 | 5 | 6,2 MB | 17/11/2026 | [m/dont-swim.json](m/dont-swim.json) |

## Cấu trúc

- `f/<2 ký tự đầu>/<md5>`: nội dung 3395 file. File giống hệt nhau chỉ lưu 1 lần, đã nén sẵn nếu nén có lợi.
- `m/<dự án>.json`: bản kê của từng dự án.
  - `f`: `[đường dẫn trên Drive, md5, đã nén?, số byte gốc, số byte lưu, crc32]`
  - `u`: từng con, gồm tên thư mục, avatar và danh sách file
  - `q`: từng clip anim người

## Cập nhật

Kho do máy tạo ra, **không sửa tay**. Trong thư mục `CharLibrary` chạy `./sync_duan.sh`: lấy bản mới từ Drive, tạo lại dữ liệu rồi đẩy cả kho này và trang web.
