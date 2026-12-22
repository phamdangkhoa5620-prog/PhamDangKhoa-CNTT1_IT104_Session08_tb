# Trả lời

Đo trên thẻ "Cơm cá kho tộ", chế độ thiết bị 390 px.

| Đo trên thẻ "Cơm cá kho tộ" | Số đo |
|---|---|
| Bề rộng tính đến viền | 320 px |
| Bề rộng vùng nội dung | 273 px |
| Lề trái, lề phải | 27 px, 27 px |
| Chiều cao tính đến viền | 176 px |
| Bề rộng thẻ tính đến viền khi Cỡ chữ Lớn (tải lại trang) | 400 px |

**Nếu bỏ quy tắc box-sizing, thẻ rộng bao nhiêu và vì sao?**
Thẻ rộng 367 px, vì mặc định `box-sizing: content-box` nên `width: 20rem` (320 px) chỉ tính vùng nội dung, trình duyệt cộng thêm đệm trái phải 40 px và viền trái phải 7 px (6 px + 1 px).

**Vì sao ở Cỡ chữ Lớn thẻ rộng hơn khung 390 px?**
Ở Cỡ chữ Lớn, 1rem = 20 px nên `width: 20rem` thành 400 px; đây là bề rộng cố định, không co theo khung, nên rộng hơn 390 px.