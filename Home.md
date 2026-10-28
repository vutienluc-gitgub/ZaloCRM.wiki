<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Quy trình làm việc ZaloCRM</h1>
<p>Khi bạn muốn chỉnh sửa giao diện, logo hoặc tính năng, hãy làm theo 3 bước dưới đây.</p>
<h2>Bước 1: Chỉnh sửa code ở máy tính</h2>
<p>Chỉnh sửa code trong thư mục:</p>
<pre><code>d:\VinhPhatERP_v3\ZaloCRM
</code></pre>
<h2>Bước 2: Push lên GitHub</h2>
<pre><code class="language-bash">git -C d:\VinhPhatERP_v3\ZaloCRM add .
git -C d:\VinhPhatERP_v3\ZaloCRM commit -m "feat: tùy biến giao diện ZaloCRM cho Vĩnh Phát"
git -C d:\VinhPhatERP_v3\ZaloCRM push origin main
</code></pre>
<h2>Bước 3: Cập nhật lên VPS</h2>
<p>Mở terminal SSH vào VPS và chạy:</p>
<pre><code class="language-bash">cd /srv/zcrm &amp;&amp; git pull origin main &amp;&amp; docker compose up -d --build app
</code></pre>
<p>Hệ thống trên VPS sẽ tự động kéo code từ chính GitHub của bạn về và build lại trong 1-2 phút.</p>
<h2>Tóm tắt nhanh</h2>

Bước | Nơi thực hiện | Việc cần làm
-- | -- | --
1 | Máy tính | Chỉnh sửa code
2 | Máy tính | git add → commit → push origin main
3 | VPS (SSH) | git pull → docker compose up -d --build app

</body></html><!--EndFragment-->
</body>
</html>