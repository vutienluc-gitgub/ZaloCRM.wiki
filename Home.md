3. Quy trình làm việc rất tiện lợi từ nay về sau
Khi bạn muốn chỉnh sửa giao diện, logo hoặc tính năng:

Chỉnh sửa code ở máy tính (thư mục d:\VinhPhatERP_v3\ZaloCRM).
Push lên GitHub của bạn:
bash
git -C d:\VinhPhatERP_v3\ZaloCRM add .
git -C d:\VinhPhatERP_v3\ZaloCRM commit -m "feat: tùy biến giao diện ZaloCRM cho Vĩnh Phát"
git -C d:\VinhPhatERP_v3\ZaloCRM push origin main
Cập nhật lên VPS: Mở terminal SSH vào VPS và chạy:
bash
cd /srv/zcrm && git pull origin main && docker compose up -d --build app
Hệ thống trên VPS sẽ tự động kéo code từ chính GitHub của bạn về và build lại trong 1-2 phút!