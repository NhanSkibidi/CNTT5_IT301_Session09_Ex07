PHÂN TÍCH LỖI: HÀNG YÊU CẦU HỖ TRỢ DÙNG DEQUE


1. Chạy tay kịch bản với mã hiện tại

Kịch bản:
- Thêm YC01: waiting = [YC01], trả về: không có
- Thêm YC02: waiting = [YC01, YC02], trả về: không có
- Thêm YC03: waiting = [YC01, YC02, YC03], trả về: không có
- Thêm gấp GAP1: waiting = [YC01, YC02, YC03, GAP1], trả về: không có
- Phục vụ lần 1: waiting = [YC01, YC02, YC03], trả về: GAP1
- Phục vụ lần 2: waiting = [YC01, YC02], trả về: YC03
- Phục vụ lần 3: waiting = [YC01], trả về: YC02
- Thêm YC04: waiting = [YC01, YC04], trả về: không có
- Phục vụ lần 4: waiting = [YC01], trả về: YC04
- Phục vụ lần 5: waiting = [], trả về: YC01
- Phục vụ lần 6: waiting = [], lỗi IndexError: pop from an empty deque

ADT đang hoạt động: Ngăn xếp (Stack - LIFO), vì cả add (append) và serve (pop) đều thao tác ở cùng đầu bên phải.


2. Vì sao GAP1 vẫn ra đầu tiên

Với mã hiện tại, GAP1 được phục vụ đầu tiên chỉ là sự tình cờ vì add_urgent("GAP1") được gọi ngay trước khi gọi serve(), nên GAP1 vừa được đặt vào đỉnh ngăn xếp (bên phải).

Nếu thêm một yêu cầu thường (ví dụ YC04) ngay sau GAP1 thì YC04 sẽ bị đẩy vào bên phải đè lên trên GAP1, khiến YC04 bị phục vụ trước cả GAP1.


3. Sửa serve, add_urgent; hai yêu cầu gấp

- Sửa serve dùng self.waiting.popleft() để lấy người đứng đầu bên trái (đúng hàng đợi FIFO vì add thêm vào bên phải bằng append).
- Sửa add_urgent dùng self.waiting.appendleft(code) để đưa yêu cầu gấp lên ngay đầu bên trái.

Với hai yêu cầu gấp G1 rồi G2:
- Gọi add_urgent("G1"): G1 đứng ở đầu hàng bên trái.
- Gọi add_urgent("G2"): G2 được appendleft vào bên trái, đứng trước G1.
- Khi phục vụ: G2 được phục vụ trước G1. Điều này hoàn toàn đúng với đặc tả ("nhiều yêu cầu gấp thì cái đến sau đứng trước").


4. Hàng rỗng

Sửa serve: kiểm tra nếu hàng waiting rỗng (if not self.waiting) thì trả về None ngay lập tức.

Không nên ghi None vào danh sách gần nhất (recent), vì None nghĩa là không có yêu cầu nào được phục vụ. Nếu ghi None vào sẽ làm mất chỗ và đẩy các mã yêu cầu thật đã phục vụ ra khỏi 3 vị trí gần nhất.


5. recent với maxlen

- recent dùng deque(maxlen=3) kết hợp appendleft: phần tử mới nhất ở bên trái, cũ nhất ở bên phải. Khi đã đủ 3 mã và thêm mã mới bằng appendleft, mã cũ nhất nằm ở bên phải sẽ tự động bị đẩy bỏ.
- Nếu đổi sang append (mới nhất nằm ở bên phải, cũ nhất ở bên trái), để recent_list() vẫn trả về mới nhất trước thì phải đảo ngược thứ tự khi chuyển sang list (ví dụ dùng list(reversed(self.recent))).


6. Bộ dữ liệu thử

Bộ 1: Hàng rỗng rồi gọi serve()
- Mong đợi: serve() trả về None, recent_list() trả về [].
- Sau khi sửa: serve() trả về None, recent_list() là [].

Bộ 2: Chỉ có yêu cầu gấp: add_urgent("G1"), add_urgent("G2"), rồi phục vụ 2 lượt
- Mong đợi: phục vụ lần lượt G2, G1; recent_list() là ['G1', 'G2'].
- Sau khi sửa: ra ['G2', 'G1'], recent_list() là ['G1', 'G2'].

Bộ 3: Phục vụ 5 lượt (add A, B, C, D, E rồi serve 5 lần) và xem gần nhất
- Mong đợi: phục vụ A, B, C, D, E; recent_list() là ['E', 'D', 'C'].
- Sau khi sửa: phục vụ đúng A, B, C, D, E; recent_list() là ['E', 'D', 'C'].

Bộ 4: Xen kẽ thêm và phục vụ: add("A"), add_urgent("G1"), add("B"), serve(), add_urgent("G2"), serve(), serve()
- Mong đợi: phục vụ lần lượt G1, G2, A; còn lại B trong hàng; recent_list() là ['A', 'G2', 'G1'].
- Sau khi sửa: phục vụ đúng G1, G2, A; recent_list() là ['A', 'G2', 'G1'].


7. Chi phí Big-O của bốn thao tác sau khi sửa

- add(code): O(1) vì append vào cuối deque mất thời gian hằng số.
- add_urgent(code): O(1) vì appendleft vào đầu deque mất thời gian hằng số.
- serve(): O(1) vì popleft ở đầu waiting và appendleft vào recent đều mất thời gian hằng số.
- recent_list(): O(1) vì recent có tối đa 3 phần tử cố định (tổng quát là O(k) với k = 3).
