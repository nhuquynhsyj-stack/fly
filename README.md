# Xếp Tài Taxi Xanh — Sân Bay Cần Thơ

App cho tài xế Taxi Xanh ở Cần Thơ: tự động cập nhật giờ hạ cánh thật, tính giờ chụp tài, giờ xuất phát từ trung tâm, và quyết định **GIỮ BẢNG / HÊN XUI / CHỤP LẠI**.

## Tính năng
- **Tự động cập nhật:** Mở app là tự lấy giờ bay đến VCA, cứ 5 phút tự làm mới 1 lần khi đang mở app. Có công tắc BẬT/TẮT + nút Cập nhật ngay.
- **Timeline hôm nay:** Hạ cánh - Chụp tài (-30 phút) - Xuất phát từ trung tâm (-55 phút) - Hết khách dự kiến.
- **Luật xếp tài:**
  - ATR72 (Đà Lạt, Côn Đảo, Phú Quốc): hạ cánh + 35 phút = hết khách.
  - A321 / A20N / A21N (Hà Nội, Đà Nẵng, Hải Phòng): hạ cánh + 60 phút = hết khách.
  - Khoảng trống = giờ hạ cánh tiếp theo - giờ hết khách.
  - < 60 phút = GIỮ BẢNG, 60-80 phút = HÊN XUI, > 80 phút = CHỤP LẠI, chỉ giữ 2 tài ở bãi.
- **Máy tính nhanh:** Nhập giờ hết khách + giờ hạ cánh tiếp theo để tính giữ bảng hay chụp lại.
- **Thêm / sửa / xóa chuyến** thủ công khi cần. Dữ liệu lưu ở trình duyệt (localStorage), mở lên là dùng ngay.
- **Cài như app:** Thêm vào màn hình chính trên điện thoại (Add to Home Screen) để mở như app thật.

## Chạy ở máy
```bash
npm install
npm run dev
```

## Build để up lên GitHub Pages
```bash
npm run build
```

## Up lên GitHub (từng bước)
1. Vào https://github.com/new tạo repo mới tên `xep-tai-taxi-xanh` (để Public).
2. Ở máy, trong thư mục này chạy:
```bash
git init
git add .
git commit -m "Xep Tai Taxi Xanh - Can Tho"
git branch -M main
git remote add origin https://github.com/<ten-cua-ban>/xep-tai-taxi-xanh.git
git push -u origin main
```
3. Bật GitHub Pages: vào repo > **Settings > Pages** > Source chọn **GitHub Actions**. File `.github/workflows/deploy.yml` đã có sẵn trong repo này, push lên là tự deploy.

Sau khi deploy xong, link sẽ là: `https://<ten-cua-ban>.github.io/xep-tai-taxi-xanh/`

## Lưu ý về giờ bay thật
App tự lấy giờ bay qua nguồn công khai (Airportia / FlightAware) qua proxy. Nếu nguồn bị chặn, app giữ nguyên giờ đã lưu và hiện thông báo, bạn bấm **Cập nhật ngay** để thử lại hoặc sửa tay.
