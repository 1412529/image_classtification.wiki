Implicit feedback for recommender systems
Bạch Thiên Quốc Minh Thông


1.Content-based recommendation System
Phương pháp này dựa trên đặc trưng của từng item để giới thiệu các item có cùng đặc trưng cho user,Ví dụ:nếu user A thích xem phim hành động thì hệ thống sẽ gợi ý bộ phim hành động cho user này(dựa trên đánh giá độ hay của các bộ phim)
Các bước xây dựng một hệ thống recommendation bằng phương pháp content-based
-Đầu tiên chúng ta phải xác định được item profile(đặc trưng của item) như bài hát có tên bài hát,ca sĩ thể hiện,thể loại,năm sáng tác,...goi vecto đặc trưng của item i là x(i),tập vecto x là X
-Cần xác định utility matrix cho bài toán(đây là ma trân mô tả sự đánh giá của user đối với item)
Gọi ma trận này mà ma trận Y
 
Chúng ta cần phải xác định tập vecto w cho tập user u  để thỏa mãn
	 
Y=X.W+bias
Ở đây chúng ta có tập dữ liêu train là các Y(i,j) đã được rated bởi các user,dựa vào tập dữ liệu này và vecto đặc trưng X của item đã được xác định,chúng ta sẽ cố gắng xác định ma trận W để cho hàm mất mát là nhỏ nhất
-Sau khi tìm được ma trận W dựa vào các item đã được rated,ta sẽ sử dụng nó để rating cho các sản phẩm mà chưa được user rate:Y(i,j)=x(i).w(j)
Nhược điểm phương pháp:
Việc xây dựng vecto đặc trưng cho các item là khá phức tạp bởi vì các đặc trưng này thường mô tả bằng ngôn ngữ tự nhiên,việc chuẩn hóa vecto đó để thành vecto trọng số là khó khăn và không phải lúc nào cũng thực hiện được.Còn nếu chúng ta không chuẩn hóa các vecto này mà đưa vào tính toán thì những phương pháp tính đơn giản như khoảng cách cosine,euclide tỏ ra không chính xác vì vấn đề ngữ nghĩa của thành phần vecto,muốn xử lý chính xác thì phải sử dụng các kĩ thuật xử lý ngôn ngữ tự nhiên phức tạp
-Không tận dụng được mối quan hệ với các user khác,vì thường user khi mua hay sử dụng thường phân theo một số nhóm nhất định,việc xác định quan hệ giữa các user có thể đưa ra các quyết định chính xác và nhanh chóng

2.Collaborative Filtering
Hệ thống gợi ý items dựa trên sự tương quan (similarity) giữa các users và/hoặc items. Có thể hiểu rằng ở nhóm này một item được recommended tới một user dựa trên những users có hành vi tương tự.Ví dụ user A,B,C thích xem phim hành động và user B,C ngoài phim hành động ra còn thích phim kiếm hiệp,thì có thể user A cũng thích phim kiếm hiệp
 
Ma trận Y:Utility matrix(rate của user với item,dấu ? là các item user chưa rate)
Các bước xây dựng recommendation system sử dụng k-NN:
User-user Collaborative Filtering
-Tiến hành chuẩn hóa ma trận Y theo từng cột theo các bước:
+Tính trung bình cộng các phần tử của cột
 
+Trừ các phần tử của cột với trung bình cộng tương ứng.Các phần tử chưa được rate sẽ thay thế bằng giá trị không
-Sau khi chuẩn hóa xong ta sẽ được ma trận Y1 với ý nghĩa:ô giá trị dương là user thích item,ô giá trị âm là use ko thích item,ô bằng 0 là chưa xác định
-Tiến hành tính độ tương tự giữa các user theo công thức:
 
Với r(u,i) là rating của user u với item i, r(u) là trung bình rating của user u,tương tự với r(v,i) và r(v)
 
-Xác định các user gần với user cần đánh giá(đã rated item đang xét)
-Dựa trên rated của các user trên để xác định rated của user cần xác định rating với item tương ứng
 
Việc xác định cần dùng bao  nhiêu user gần đó để tính ra rating cho user ban đầu là tùy thuộc vào kích thước bài toán và độ lớn của tập dữ liệu
Nhược điểm phương pháp:
-Số lượng user thường rất lớn so với item nên việc xây dựng ma trận tương tự giữa user để dự đoán là tốn rất nhiều bộ nhớ
-Ma trận rating ban đầu thường rất thưa do user lười rating nên sau này đối với các user lười rating khi có sự thay đổi sẽ dẫn đến kết quả thay đổi rất nhiều,và phải tính lại
Item-item Collaborative Filtering
Tương tự như user-user collaborative Filtering,phương pháp này tính độ tương tự giữa các item và khi cần sẽ recommend ra các item gần item đang xét nhất
3.Implicit feedback for recommender systems:
Trong thực tế,đa số user thường rất ít khi rating khi mua hoặc sử dụng dịch vụ hay xem bộ phim,ngoài ra,một số thao tác khác như giao dịch mua bán hàng ngày hay việc xem tivi không thể đánh giá mức độ hài lòng của user bằng cách rating được,mà phải đánh giá thông qua một số tiêu chí khác như:sản phẩm này user mua nhiều lần nên có thể thích nó(hoặc có thể không thích nhưng nó cần thiết) hay đánh giá user thích bộ phim bằng cách xem thử họ có xem hết bộ phim đó ko?hay là số lần họ xem bộ phim đó.Việc đánh giá độ hài lòng của khách hàng dựa trên các tiêu chí không thực sự rõ ràng trên(implicit feedback) thường được chuyển thành chuẩn hóa các tiêu chí trên theo 1 tiêu chí mới thể hiện mức độ quan tâm,thích của khách hàng đối với sản phẩm rồi sử dụng tiếp các phương pháp đã biết để xây dựng hệ thống tư vấn
Các bước chuyển đổi(cụ thể ở đây là giao dịch mua hàng)
-Từ các giao dịch,liệt kê số lượng mua của từng sản phẩm với từng user,số lượng item i user u mua là r(u,i)
P(u,i) là tập biến(0,1) co biết user thích hay không thích item
P(u,i)=1 nếu r(u,i)>0 và bằng 0 khi r(u,i)<0
Ngoài ra để chính xác hơn ta còn sử dụng c(u.i) đo độ tin cậy là mức độ mà user u thực sự thích item i với c(u,i)=1+a.r(u.i) (a=40)
Từ c(u,i) và p(u,i) ta có thể xác định chính xác hơn rating của user u với item i

