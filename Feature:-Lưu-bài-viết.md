# Ngắn 
- Lưu bài viết của một thớt bất kì
- Đồng bộ với tài khoản người dùng
- Tối đa 200 bài 

# Lưu bài viết
![](http://i.imgur.com/d0p6pnc.png)
# Xem bài đã lưu
![](http://i.imgur.com/eA96RrM.png)
![](http://i.imgur.com/KQL6ush.png)
# Xoá bài đã lưu 
![](http://i.imgur.com/kzpZ4FB.png)
# Technical detail
Khi người dùng nhất đánh dấu, postId sẽ được lưu trên storage.sync, nếu người dùng đăng nhập browser, bài viết cũng sẽ được lưu cùng trên server của google. Lần sau nếu người dùng có xoá bỏ trình duyệt cài lại thì bài viết đã lưu vẫn sẽ còn đó. 

Vì giới hạn của storage.sync cho 1 kb là 8KB, cho nên chỉ hỗ trợ 200 post.

Khi người dùng xem bài viết đã lưu, html sẽ được load và hiện ra, để tiết kiệm băng thông, html sẽ được lưu xuống local storage của browser.