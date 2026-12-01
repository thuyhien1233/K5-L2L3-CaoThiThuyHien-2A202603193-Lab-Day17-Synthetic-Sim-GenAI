# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

> Ghi công dữ liệu mô phỏng: Ảnh RGB và nhãn phân đoạn trong lô này được trích xuất từ **CARLA Simulator 0.9.16** (CARLA Simulator contributors / Computer Vision Center — CVC), phát hành theo giấy phép **CC BY 4.0** (chi tiết tại `data/class_pack/ATTRIBUTION.csv`).

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Ngã tư đô thị cạnh tòa nhà gạch đỏ cao tầng bên trái, trời chập tối đúng cấu hình mặt trời `-8°` nhưng không thấy hạt mưa rơi trong không trung (mặt đường chỉ hơi loang bóng mờ); xe buýt `#1` đặt chắn ngang vạch vàng đôi giữa đường vắng hoàn toàn không có xe con hay người đi bộ nền nào khác (lệch yêu cầu mật độ S-01), đặc biệt **bánh trước xe buýt bị lơ lửng khỏi mặt nhựa** và đèn nội thất xe tắt tối om.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.986`, `579×242 px`) và `person #3` (`vis=1.00`, `42×128 px`) bám rất sát phần nhìn thấy (box `bus #1` mở rộng sang phải bao trọn gương chiếu hậu thò ra, mask xe buýt đã khoét sạch vùng `person #3` đứng đè phía trước); không thiếu nhãn vật thể hiển thị, nhưng cần lọc bỏ 11 `car` (gồm `car #2` bị xe buýt che kín 100%) và 3 `person` có `visibility=0.0`, `bbox_xywh=null` trong `objects.json`.
- Cần cải thiện kịch bản: Bật cơ chế hạ chạm đất (`snap-to-ground` hoặc chạy ổn định vật lý vài chục tick trước khi chụp) để bánh trước xe buýt tiếp xúc mặt đường; tăng `precipitation` từ `42` lên `75–85` kèm hiệu ứng hạt mưa camera; dịch vị trí spawn `car #2` lệch sang trái/phải để không bị thân xe buýt che khuất hoàn toàn.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đoạn đường dốc có tường chắn đá xám cao bên phải và đèn đường chiếu sáng tạo vệt phản chiếu ướt rõ dưới lòng đường (nhưng vẫn thiếu tia mưa rơi); lỗi mô phỏng rất nặng khi **đuôi xe buýt `#1` leo hẳn lên vỉa hè trái và đâm xuyên qua thân cây xanh**; người đi bộ `#3` lặp lại y hệt ngoại hình/trang phục ảnh 01 bước gần bánh trước, xung quanh vắng bóng phương tiện phụ.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.938`, `659×271 px`) tự động trừ chính xác phần thân cây và tán lá che phía trước bên trái, box của `person #3` (`vis=1.00`, `48×145 px`) khít sát người, còn 29 `car` và 10 `person` ẩn (`vis=0.0`) cần loại bỏ; tuy nhãn khớp pixel nhưng bản thân ảnh mắc lỗi xe đâm xuyên cây nên loại khỏi tập huấn luyện thực tế.
- Cần cải thiện kịch bản: Bổ sung kiểm tra va chạm hình học (`collision check` với cây cối và bó vỉa) bằng `world.try_spawn_actor()` thay vì ép tọa độ cứng làm xe buýt xuyên cây; random hóa blueprint `walker.pedestrian.*` để thay đổi quần áo, giới tính và dáng đi của người sang đường.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Giao lộ rộng có hàng cột đèn hai bên, đèn tín hiệu giao thông phía xa bên phải và tòa nhà trắng phía sau; bầu trời chập tối nhưng mặt đường xám phẳng trông gần như khô ráo, không thể hiện được điều kiện mưa `42` của kịch bản S-01; xe buýt `#1` nằm chắn ngang 90° qua vạch vàng đôi giữa ngã tư trống trơn không một bóng xe con nào, `person #3` bước sang trái ở giữa thân xe.
- Nhận xét nhãn: Hai đối tượng hiển thị gồm `bus #1` (`vis=0.987`, `569×240 px`) và `person #3` (`vis=0.999`, `40×120 px`) đều có bounding box và instance mask chính xác, ôm gọn cả cần gương chiếu hậu phải của xe buýt; không sót vật thể nào trên ảnh, chỉ cần lọc 5 `car` có `visibility=0.0` trong metadata.
- Cần cải thiện kịch bản: Tăng `precipitation_deposits` (`75–90`) và `wetness` (`85–100`) để mặt nhựa ngã tư có vũng nước phản chiếu ánh đèn đường/đèn tín hiệu; bổ sung 3–5 xe con dừng chờ đèn đỏ ở các nhánh giao lộ trong vùng nhìn `FOV 90°`.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Lặp lại đoạn đường dốc cạnh tường đá và hàng cây bên trái như ảnh 02 nhưng lùi xa hơn trước ngã rẽ phải; đuôi xe buýt `#1` gác lên vỉa hè sát sau gốc cây trái (tán lá che góc trên trái xe buýt), còn `person #3` lại đi bộ **trên bậc vỉa hè trái** cạnh bánh sau thay vì băng qua làn xe ego như S-01 mô tả; điểm tích cực là nhánh đường bên phải có xe sedan đỏ sẫm (`car #16`) bật đèn pha và đèn hậu chạy qua.
- Nhận xét nhãn: Cả 3 đối tượng nhìn thấy gồm `bus #1` (`vis=0.926`, `533×230 px`), `person #3` (`vis=1.00`, `44×123 px`) và `car #16` (`vis=1.00`, `129×39 px`) đều được gán box và mask chuẩn, sát rìa vật thể và đúng lớp; 23 `car` và 11 `person` bị che/ngoài khung (`vis=0.0`) cần lọc bỏ.
- Cần cải thiện kịch bản: Đặt điểm xuất phát và đích đến của `person #3` cắt ngang qua làn đường chính trước mũi xe ego thay vì đi dọc trên vỉa hè trái, đồng thời dịch xe buýt sang phải 1,5–2 m để toàn bộ bánh sau nằm dưới lòng đường, tránh leo vỉa hè sau gốc cây.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đường dốc cạnh quảng trường lát gạch có dãy chậu hoa đen bên phải; xe buýt `#1` đặt quá gần camera (`box rộng 713 px`) và do mặt đường dốc nên **toàn bộ phần đuôi cùng bánh sau xe buýt lơ lửng cao khỏi mặt nhựa**, trong khi mũi xe thúc sát vào chậu hoa trên vỉa hè phải; `person #3` bước ngang trước gầm xe, còn xe con phía trước (`car #4`) bị xe buýt che kín gần hết.
- Nhận xét nhãn: `bus #1` (`vis=0.987`, `713×316 px`) và `person #3` (`vis=0.999`, `46×156 px`) có nhãn sát vật (bốt đỏ phía xa bên phải là vật tĩnh trang trí nên không gán nhãn là đúng); tuy nhiên **`car #4` chỉ có `vis=0.012` với box dẹt `77×5 px` (55 pixel)** lộ khe cực mảnh dưới gầm xe buýt cạnh đầu gối người đi bộ — không thể nhận diện bằng mắt nên **bắt buộc phải lọc bỏ** theo ngưỡng `min_visible`.
- Cần cải thiện kịch bản: Tránh đặt xe buýt xoay ngang trên đoạn đường có độ dốc dọc lớn làm kênh bánh xe lơ lửng, kiểm tra khoảng cách tối thiểu tới chậu hoa vỉa hè, và áp dụng bộ lọc hậu xử lý loại bỏ annotation có `visibility < 0.15`.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khúc cua/ngã ba khu dân cư có tường bê tông bên trái và nhà mái đỏ bên phải; trời tối âm u, mặt đường bên trái có vũng nước phản chiếu ánh đèn cột điện khá hợp bối cảnh mưa tối nhưng vẫn không thấy hạt mưa rơi; xe buýt `#1` đỗ chắn ngang đường với đầu xe rọi đèn sát hàng rào phải, chỉ có `person #3` băng qua trước cửa xe, thiếu hoàn toàn giao thông phụ.
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.985`, `628×255 px`) và `person #3` (`vis=1.00`, `44×138 px`) bám sát đường viền thực tế của đối tượng (bao gồm gương phải của xe buýt), không có vật thể thừa hay thiếu nhãn; 8 `car` và 2 `person` ẩn (`vis=0.0`) cần loại khi xuất tập huấn luyện.
- Cần cải thiện kịch bản: Đổi góc `yaw` của xe buýt nghiêng chéo `25°–35°` bám theo nhánh rẽ tại ngã ba thay vì chặn ngang 90° thúc đầu vào hàng rào, đồng thời thêm 1 người đi bộ thứ hai đang ló ra một nửa từ sau đuôi xe buýt (`vis ~ 0.4–0.6`).

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Giao lộ nhiều làn cạnh tòa nhà gạch đỏ cao tầng bên phải (cùng tòa nhà với ảnh 01 từ hướng khác); đuôi xe buýt `#1` thò lên vỉa hè trái, `person #3` đi ngang giữa đường; bên mép trái có xe sedan xanh đen (`car #12`) bật đèn sáng đang tiến vào ngã tư, còn `car #7` nằm khuất sau xe buýt chỉ lộ gầm bánh và ánh đèn hậu đỏ phản chiếu trên mặt đường ẩm.
- Nhận xét nhãn: `bus #1` (`vis=0.986`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.935`, `207×71 px`, cắt nhẹ mũi xe tại biên trái `x=0`) có box/mask chuẩn xác; riêng **`car #7` (`vis=0.183`, box dẹt `82×18 px`, 885 px)** chỉ lộ dải hẹp gầm và lốp dưới bụng xe buýt nên rất nhập nhằng — nên lọc bỏ nếu đặt ngưỡng `min_visible = 0.20` hoặc đánh dấu `occluded` nặng khi kiểm thử.
- Cần cải thiện kịch bản: Dịch xe buýt tiến sang phải khoảng `2 m` để đuôi xe nằm trọn dưới lòng đường và giúp `car #7` phía sau lộ ra `35–50%` thân xe thay vì chỉ hở khe gầm dưới bụng xe buýt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Khung hình chụp **bên trong hầm chui/gầm cầu kín** có tường gạch men trắng bên phải và trụ bê tông lớn bên trái — lệch hẳn kịch bản S-01 "đêm mưa" vì trong hầm không có bầu trời tối hay mưa rơi (dù sàn hầm vẫn loang bóng nước gượng gạo); xe buýt `#1` bị ép xoay ngang 90° kẹt cứng giữa trụ hầm và tường gạch (phi vật lý vì chiều dài xe không thể quay đầu ngang như vậy trong hầm hẹp).
- Nhận xét nhãn: `bus #1` (`vis=0.986`, `606×260 px`) và `person #3` (`vis=1.00`, `49×138 px`) có box/mask khít vật thể; riêng **`car #2` (`vis=0.031`, box `38×9 px`, 185 px)** chỉ là một khe sáng đỏ mỏng dưới cản sau xe buýt ngay sau lưng người đi bộ — **cần lọc bỏ** do `visibility` quá thấp (`3,1%`).
- Cần cải thiện kịch bản: Loại bỏ các waypoint nằm trong hầm chui (`tunnel`/`underpass`) khỏi vùng lấy mẫu của kịch bản mưa đêm ngoài trời, hoặc trong hầm chỉ cho phép xe buýt đỗ/di chuyển dọc theo chiều làn đường (`yaw` lệch tối đa `±10°`).

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Ngã tư khu chung cư trắng gắn nhiều dàn nóng điều hòa và cột gạch bên phải; trời chập tối, mặt nhựa bên trái có vệt ướt phản sáng nhẹ nhưng vẫn thiếu hạt mưa trong không khí; xe buýt `#1` chắn ngang hai làn với bánh trước tỳ sát bó vỉa phải, khoang xe tối đen, chỉ có một mình `person #3` băng qua trước thân xe giữa giao lộ hoàn toàn vắng xe cộ.
- Nhận xét nhãn: Hai nhãn `bus #1` (`vis=0.988`, `614×275 px`) và `person #3` (`vis=1.00`, `43×133 px`) đều sát vật, phân định rõ biên giới giữa người đi bộ và sườn xe buýt phía sau; không thiếu nhãn đối tượng hiển thị, 6 đối tượng ẩn (`vis=0.0`) cần loại bỏ.
- Cần cải thiện kịch bản: Bật đèn chiếu sáng nội thất xe buýt và đèn pha xe ego/xe nền để tạo độ tương phản sáng – tối đặc trưng ban đêm; tăng lưu lượng xe chạy thực tế qua giao lộ phía trước camera.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khúc đường cong ngoại ô ven bùng binh có bãi cỏ xanh và nhà gỗ; bố cục rất thiếu tự nhiên vì **bánh trước xe buýt `#1` lao hẳn ra ngoài lòng đường đè lên thảm cỏ lề phải**, mặt nhựa ở tiền cảnh lộ rõ các **đường ghép nối đa giác (polygon tiling seams)** sắc cạnh và khô khốc không giống đường mưa; `person #3` đi ngang trước bánh sau xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.980`, `604×255 px`) và `person #3` (`vis=1.00`, `45×129 px`) có mask và box ôm khít phần hiển thị của từng đối tượng, không sót vật thể nào trong khung hình; 3 đối tượng `vis=0.0` cần lọc.
- Cần cải thiện kịch bản: Ràng buộc chỉ chọn đoạn đường thẳng có bề rộng tối thiểu `2–3 làn` khi tạo tình huống xe buýt chắn ngang để đầu xe không tràn lên bãi cỏ; tăng `wetness` và `precipitation_deposits` để làm mờ vết nối texture mặt đường ở tiền cảnh.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường hai chiều ven tường rào gạch đỏ có cây lá vàng và cột đèn đường; xe buýt `#1` chắn ngang với bánh trước cấn lên rãnh thoát nước vỉa hè phải, mặt đường tiền cảnh lộ các ô vuông đổ bóng (shading grid artifact của CARLA) và gần như không thấy hiệu ứng mưa rơi hay vũng nước; vẫn chỉ có duy nhất nhân vật `person #3` quen thuộc trên mặt đường trống.
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.989`, `544×239 px`) và `person #3` (`vis=1.00`, `38×115 px`) khớp sát biên đối tượng (tính cả bánh xe phụ lấp ló dưới gầm xe buýt và gương chiếu hậu phải); không thiếu nhãn, 1 `car` ẩn (`vis=0.0`) cần bỏ.
- Cần cải thiện kịch bản: Điều chỉnh cấu hình camera post-processing / shadow cascade và tăng `precipitation` (`70+`) để xóa hiệu ứng ô vuông trên mặt đường; thay đổi ngẫu nhiên quần áo tối màu, áo khoác và tốc độ chạy bộ cho người đi bộ.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đường phố sát dãy chung cư nhiều tầng màu kem có ban công và cửa cuốn gara bên phải; xe buýt `#1` đỗ gần camera chắn ngang qua vạch vàng đôi, mặt đường dốc nhẹ khiến **phần đuôi xe buýt nhô cao hơi hẫng khỏi mặt nhựa**; `person #3` bước qua ngay trước bánh sau; dù `objects.json` có tới 21 xe và 13 người đang chạy trên bản đồ nhưng khung hình trống rỗng không thấy một ai khác.
- Nhận xét nhãn: `bus #1` (`vis=0.978`, `680×302 px`) và `person #3` (`vis=1.00`, `52×146 px`) có box và mask chuẩn xác, bám khít vật thể; toàn bộ 34 đối tượng còn lại (`21 car`, `13 person`) đều có `visibility=0.0`, `bbox_xywh=null` cần lọc sạch khi xuất nhãn.
- Cần cải thiện kịch bản: Thay vì spawn ngẫu nhiên 40 xe và 20 người rải rác khắp toàn bản đồ `Town03` (khiến chúng nằm khuất sau các dãy nhà), cần giới hạn bán kính spawn giao thông nền trong khoảng `15–60 m` phía trước hướng nhìn của camera ego.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Lặp lại đoạn đường dốc có tường chắn đá xám cao bên phải (cùng khu vực với ảnh 02 và 04); đầu xe buýt `#1` thúc quá sát vào tường đá phải tạo quầng đèn pha tròn chói gắt trên mặt tường; điểm tốt là phía sau đuôi xe buýt bên trái có một xe con (`car #17`) bật đèn pha đang đi tới bị che khuất một phần, còn `car #2` bị thân xe buýt che gần kín.
- Nhận xét nhãn: `bus #1` (`vis=0.989`), `person #3` (`vis=1.00`) sát vật; **`car #17` (`vis=0.265`, box `23×29 px`, 410 px)** bao đúng phần mũi và đèn pha xe ló ra sau đuôi buýt — **nên giữ lại** làm mẫu che khuất thực tế; ngược lại **`car #2` (`vis=0.028`, box dẹt `80×6 px`, 144 px)** chỉ là khe gầm mảnh dưới đuôi xe buýt — **nên lọc bỏ**.
- Cần cải thiện kịch bản: Dịch xe buýt sang trái `1,5–2 m` để cản trước không dí sát tường đá gây lóa cục bộ, và thiết lập ngưỡng lọc giữ `car` có `visibility ≥ 0.20` kèm `area ≥ 400 px²` (giữ được `car #17`, tự động loại `car #2`).

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Vẫn nằm trên trục đường tường chắn đá xám và ngã rẽ phải giống ảnh 04 (đã tiến qua khỏi gốc cây trái, có cột đèn đường bên trái); xe buýt `#1` chắn ngang hai làn, `person #3` bước sang trái giữa đường (bàn chân hơi tách bóng nhẹ khỏi mặt nhựa), và bên phải có xe sedan đỏ (`car #14`) bật đèn hậu đang di chuyển ở nhánh giao lộ, khá sát mô tả S-01 về thành phần đối tượng nhưng thiếu hạt mưa rõ.
- Nhận xét nhãn: Đủ 3 nhãn `bus #1` (`vis=0.987`, `615×263 px`), `person #3` (`vis=1.00`, `48×140 px`) và `car #14` (`vis=0.968`, `181×59 px`, chạm mép phải khung hình `x=960`) đều khít sát phần hiển thị và đúng lớp; 30 đối tượng `vis=0.0` cần loại bỏ.
- Cần cải thiện kịch bản: Giữ cấu trúc đa đối tượng (`bus` + `person` + `car` phụ) như frame này nhưng phân tán địa điểm sang các khu phố khác nhau hoặc bản đồ khác (`Town05`, `Town10HD`), tránh chụp lặp đi lặp lại cùng một bức tường đá xám.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục lặp lại đúng đoạn đường dốc có vỉa hè cao bên trái và tường đá xám bên phải (cùng tuyến đường với ảnh 02, 04, 13, 14); **bánh sau xe buýt `#1` lún cắt ngang vào gờ bê tông vỉa hè trái** (đáy lốp bị cắt phẳng phi vật lý), `person #3` bước qua trước bánh trước xe buýt; mặt đường bóng ướt nhưng vắng bóng hoàn toàn 41 xe và người phụ đang ở khu vực khác của bản đồ.
- Nhận xét nhãn: `bus #1` (`vis=0.981`, `564×230 px`) và `person #3` (`vis=0.999`, `38×122 px`) có box/mask khớp đúng các pixel không bị che (phần đáy bánh sau chìm dưới mặt vỉa hè đã được loại khỏi mask); 30 `car` và 11 `person` có `visibility=0.0` cần lọc.
- Cần cải thiện kịch bản: Áp đặt khoảng cách tối thiểu giữa các điểm thu thập (`min_location_distance ≥ 50 m`) để không sinh quá nhiều ảnh trùng nền tường đá, đồng thời kiểm tra va chạm bánh xe với bậc vỉa hè cao.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường hai làn khu dân cư có dãy nhà tường đá bên trái và ghế gỗ công viên, thùng rác, hàng rào cây xanh bên phải; xe buýt `#1` chắn ngang đường với `person #3` băng qua trước bánh trước; trên vỉa hè phải xuất hiện thêm người đi bộ thứ hai (`person #7`) nhưng lại **đứng bất động thẳng đơ như ma-nơ-canh** và mặc áo sát nách mùa hè không hợp thời tiết mưa đêm.
- Nhận xét nhãn: Ba đối tượng `bus #1` (`vis=0.978`, `629×271 px`), `person #3` (`vis=0.999`, `48×145 px`) và `person #7` (`vis=1.00`, `53×187 px`) đều có box và mask rất chuẩn, sát vật (mép phải gương xe buýt gần chạm biên trái `person #7` nhưng mask hai lớp tách bạch hoàn toàn); 4 đối tượng ẩn (`vis=0.0`) cần loại.
- Cần cải thiện kịch bản: Gắn `WalkerAIController` cho mọi người đi bộ phụ như `person #7` để có chuyển động bước đi tự nhiên, chọn trang phục áo dài tay/áo khoác hợp trời mưa tối và cho một số người đi bộ ló ra từ phía sau xe buýt (`vis = 0.3–0.6`).

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đại lộ rộng nhiều làn gần cầu vượt thép màu đỏ phía xa bên trái và tường gạch dài bên phải; trời tối, mặt đường bên trái bóng ướt nhưng chính giữa làn lộ đường ranh giới ô vuông shading giả tạo và không thấy tia mưa; xe buýt `#1` đỗ vuông góc 90° giữa đại lộ vắng lặng chỉ có `person #3` bước trước bánh sau, thiếu hẳn xe con phía trước và giao thông nền.
- Nhận xét nhãn: `bus #1` (`vis=0.984`, `656×298 px`) và `person #3` (`vis=1.00`, `53×148 px`) có box và mask khít sát vật thể, không sót hay gán nhầm vật thể nào trên hình; chỉ có 1 `car` ẩn (`vis=0.0`) cần lọc bỏ.
- Cần cải thiện kịch bản: Trên đại lộ nhiều làn, đổi tư thế xe buýt sang đỗ dọc sát làn phải (trạm dừng xe buýt) và cho người đi bộ bước ra từ đầu xe buýt sang làn trái — tình huống thực tế hơn nhiều so với xe buýt nằm chắn ngang giữa đại lộ.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường hai làn hẹp có hàng rào gỗ trắng thấp bên phải và vỉa hè rộng bên trái; xe buýt `#1` đặt sát camera (`box rộng 726 px` chiếm gần trọn chiều ngang khung hình) khiến **đuôi xe trèo lên bậc vỉa hè trái**; mặt đường có đốm sáng phản chiếu dưới gầm xe nhưng không thấy mưa rơi, chỉ có `person #3` đi ngang trước cửa xe và không thấy bất kỳ xe/người nào trong số 26 đối tượng phụ trên map.
- Nhận xét nhãn: `bus #1` (`vis=0.986`, `726×292 px`) và `person #3` (`vis=1.00`, `52×163 px`) đều có box và mask bám sát ranh giới thực tế của vật thể; 14 `car` và 12 `person` có `visibility=0.0` ngoài tầm nhìn/sau xe buýt cần lọc bỏ.
- Cần cải thiện kịch bản: Tăng khoảng cách từ camera ego tới xe buýt lên `13–16 m` (thay vì quá sát `~9–10 m`) và xoay xe buýt chéo `30°–45°` trên đường hai làn hẹp để đuôi xe không leo lên vỉa hè trái.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Giao lộ lớn có đèn tín hiệu giao thông đang bật đỏ ở cả hai góc và các dãy nhà gạch nâu sáng đèn cửa sổ phía sau; xe buýt `#1` nằm ngang ngay trên vạch dừng ngã tư với hai bánh hơi hẫng nhẹ trên mặt nhựa loang ướt; `person #3` bước ngang giữa đường, nhưng dù là ngã tư lớn có đèn đỏ lại không có chiếc xe nào dừng chờ ở các làn xung quanh.
- Nhận xét nhãn: `bus #1` (`vis=0.988`, `582×237 px`) và `person #3` (`vis=1.00`, `27×126 px`, box hẹp ngang do đúng nhịp bước hai chân chụm nhau) có box và mask rất khít, chuẩn xác; 4 `car` ẩn (`vis=0.0`) cần loại khi xuất nhãn.
- Cần cải thiện kịch bản: Cho xe buýt thực hiện quỹ đạo rẽ trái qua ngã tư theo `TrafficManager` kết hợp đặt hàng xe con bật đèn pha dừng chờ vạch đèn đỏ ở hướng đối diện để tạo bối cảnh giao lộ đêm mưa chân thực.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đoạn đường nằm dưới **gầm cầu cạn đường sắt bằng thép**; xuất hiện đồng thời hai lỗi vật lý rõ rệt: **bánh sau xe buýt `#1` lơ lửng hẳn trên không** phía trên vạch vàng đôi, còn **đầu xe và gương phải thúc sát/chồng vào trụ cầu bê tông tròn** bên phải; mái cầu che kín nên không thể hiện hiệu ứng mưa rơi; chỉ có `person #3` đi trước bánh trước xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.986`, `594×258 px`) và `person #3` (`vis=1.00`, `41×128 px`) có mask và box chuẩn theo pixel hiển thị (gương chiếu hậu phải nằm trước mặt trụ cầu nên vẫn thuộc mask xe buýt); 9 `car` và 5 `person` có `vis=0.0` cần lọc bỏ.
- Cần cải thiện kịch bản: Kiểm tra va chạm với hệ thống trụ cầu cạn (`bridge pillars`) và bật cân bằng hệ thống treo (`physics tick`) để cả bốn bánh xe buýt chạm mặt đường trước khi thu nhận dữ liệu cảm biến.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Giao lộ phía trước cầu cạn thép có đèn tín hiệu đỏ bên phải; xe buýt `#1` chắn ngang, `person #3` băng qua trước bánh sau, và phía bên trái sau đuôi xe buýt có xe sedan xanh đen (`car #4`) bật đèn pha sáng trắng rọi xuống mặt đường ướt đang ló ra hơn nửa thân xe — đạt ý đồ kịch bản S-01 tốt hơn hẳn các ảnh trống, dù vẫn thiếu tia mưa rơi rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.985`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.580`, `129×77 px`) có box/mask rất tốt (cần giữ `car #4` làm mẫu che khuất một phần); ngược lại ngay sát mép bánh sau xe buýt có **`car #2` (`vis=0.001`, box `6×2 px`, chỉ 9 pixel!)** — một chấm nhiễu cực nhỏ lộ qua khe gầm, **bắt buộc phải lọc bỏ**.
- Cần cải thiện kịch bản: Giữ cách bố trí xe phụ `car #4` lệch sau đuôi xe buýt như frame này, đồng thời áp dụng quy tắc lọc tự động loại bỏ mọi box có diện tích `< 400 px²` (`20×20 px`) hoặc `visibility < 0.10` để xóa sạch nhiễu nhãn `car #2`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Lại chụp **bên trong hầm chui Town03** (giống ảnh 08) với tường gạch trắng và dãy đèn huỳnh quang trần hầm — không phản ánh kịch bản đêm mưa ngoài trời; xe buýt `#1` bị nhét xoay ngang 90° chắn kín hai làn hầm phi thực tế, phần đuôi xe bên trái bị **trụ bê tông lớn che khuất một phần** (`vis=0.862`), `person #3` đi ngang trước bánh trước.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.862`, `552×249 px`) được cắt gọn cạnh trái đúng theo mép nghiêng của trụ bê tông che khuất, `person #3` (`vis=1.00`, `44×137 px`) bám sát người; 14 `car` và 5 `person` ẩn (`vis=0.0`) cần loại bỏ.
- Cần cải thiện kịch bản: Loại bỏ khu vực đường hầm khỏi tập waypoint kịch bản mưa đêm S-01 (dành riêng hầm cho kịch bản thiếu sáng/đèn hầm với xe chạy dọc làn hợp lý).

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường dưới gầm cầu cạn thép màu vàng (cùng khu vực cầu cạn với ảnh 20, 26) cạnh tòa nhà gạch đỏ bên phải và ghế công viên bên trái; mặt đường bên trái bóng ướt phản chiếu rõ nhưng xe buýt `#1` bị lỗi đặt độ cao trên mặt cắt ngang đường: **bánh sau và đuôi xe lơ lửng khỏi mặt nhựa**, còn **bánh trước lại lún chìm một phần xuống khối bê tông vỉa hè phải**; chỉ có `person #3` giữa đường.
- Nhận xét nhãn: `bus #1` (`vis=0.984`, `683×282 px`) và `person #3` (`vis=1.00`, `49×153 px`) có mask và box khớp đúng phần pixel hiển thị trên ảnh (đáy bánh trước bị cắt phẳng theo mặt vỉa hè nơi lốp xe chìm xuống); 1 `car` ẩn (`vis=0.0`) cần lọc bỏ.
- Cần cải thiện kịch bản: Cho phép bộ mô phỏng vật lý khớp độ nghiêng ngang (`roll`/`pitch`) và va chạm bánh xe (`wheel collider`) với mặt đường/vỉa hè trước khi chụp thay vì đặt cứng `Transform` phẳng ngang.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: **Ảnh hỏng vật lý nặng nhất trong cả lô 30 ảnh**: bên trong hầm nhiều cột, chiếc xe buýt `#1` bị spawn **đâm xuyên thẳng qua giữa một trụ bê tông vuông khổng lồ**, cắt thân xe thành hai nửa đầu – đuôi rời nhau hai bên cột kèm bánh xe lơ lửng; `person #3` bước đi ngay trước mặt cột tối sẫm nên rất khó nhìn thấy; hoàn toàn sai cả tính vật lý lẫn bối cảnh đêm mưa.
- Nhận xét nhãn: Do `bus #1` (`vis=0.660`, `628×274 px`) bị cột cắt đôi nhưng chỉ xuất 1 bounding box bao ngoài duy nhất nên **hơn 1/3 diện tích giữa box thực chất là mặt trụ bê tông** (gây nhiễu nghiêm trọng nếu đưa vào train detector), dù mask phân đoạn vẫn tách đúng hai mảnh thân xe; `person #3` (`vis=1.00`, `53×150 px`) sát vật; **cần loại bỏ hoàn toàn frame lỗi này**.
- Cần cải thiện kịch bản: Bắt buộc kiểm tra va chạm 3D với kiến trúc tĩnh trước khi sinh xe buýt, loại bỏ vùng hầm có cột chắn giữa đường, và thêm bước kiểm tra QC tự động loại các frame mà `bus` bị chia thành nhiều vùng mask rời lớn hoặc chồng lấn cột/tường.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư có vạch sang đường sọc trắng (zebra crosswalk) ở tiền cảnh, trời tối mù sương nhẹ (`fog=12` thể hiện khá rõ ở hậu cảnh) và mặt nhựa sẫm ướt thực tế hơn các frame khác; phía trước mũi xe buýt `#1` bên phải có xe con màu đỏ (`car #6`) bật đèn pha sáng chạy cắt ngang, còn `person #3` băng qua ngay sau vạch sang đường — khá gần tinh thần kịch bản S-01.
- Nhận xét nhãn: `bus #1` (`vis=0.987`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.457`, `57×36 px` — phần đầu xe đỏ ló ra sau mũi xe buýt, nên giữ lại) đều có box/mask chuẩn; tuy nhiên ngay mép dưới bánh sau xe buýt xuất hiện **`car #2` (`vis=0.002`, box `3×3 px`, chỉ 7 pixel!)** — nhiễu nhãn siêu nhỏ **bắt buộc phải lọc bỏ**.
- Cần cải thiện kịch bản: Phát huy bối cảnh vạch qua đường zebra này nhưng xoay xe buýt dừng dọc ngay trước vạch zebra ở làn bên phải (che khuất người đi bộ đang bước trên vạch trắng sang làn trái), đồng thời lọc sạch các box dưới `20×20 px` như `car #2`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường thẳng dưới gầm cầu cạn đường sắt thép màu vàng (lặp lại khu vực gầm cầu của ảnh 20 và 23); **bánh sau xe buýt `#1` lại lơ lửng cao khỏi vạch vàng đôi**, mũi xe ép sát vỉa hè gạch đỏ bên phải; mặt đường tiền cảnh lộ các ô vuông đổ bóng nhân tạo và khô ráo do nằm dưới gầm cầu, chỉ có `person #3` bước giữa đường.
- Nhận xét nhãn: `bus #1` (`vis=0.987`, `654×279 px`) và `person #3` (`vis=1.00`, `48×146 px`) bám sát vật; riêng ở cuối đường gầm cầu phía rất xa bên trái (`x=113, y=230`) có **`car #4` (`vis=1.00`, box `9×4 px`, chỉ 27 pixel)** — dù `visibility=1.0` (không bị che) nhưng kích thước quá nhỏ (nhỏ hơn nhiều mức `20×20 px`) nên **phải lọc bỏ theo diện tích tối thiểu (`min_area`)**.
- Cần cải thiện kịch bản: Thiết lập đồng thời cả hai tiêu chí lọc nhãn là `min_area ≥ 400 px²` (để loại vật ở quá xa như `car #4` `9×4 px`) lẫn `min_visible ≥ 0.15`, hạn chế lấy mẫu lặp dưới gầm cầu cạn và sửa lỗi bánh xe buýt lơ lửng.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Camera ego đặt lệch sát một khối tường tối đen bên trái (choán gần 1/3 ảnh), còn **phần đuôi xe buýt `#1` đâm xuyên thẳng vào trong lòng bức tường trái** (logo `CARLA` bị cắt cụt ngay mặt tường) và mũi xe rọi đèn chói vào tường phải; `person #3` đứng sát chân tường trái trong bóng tối rất khó phân biệt bằng mắt thường, mặt đường ướt bóng nhưng bố cục hoàn toàn lỗi vật lý.
- Nhận xét nhãn: Nhãn tự động `bus #1` (`vis=0.797`, `492×243 px`) và `person #3` (`vis=1.00`, `29×131 px`) ôm sát phần diện tích lộ ra ngoài mặt tường, không có nhãn thừa; tuy vậy do xe buýt bị cắt xuyên tường phi thực tế nên cần loại bỏ ảnh này khỏi tập huấn luyện.
- Cần cải thiện kịch bản: Đảm bảo xe gắn camera ego luôn spawn ở tâm làn đường hợp lệ (không áp sát tường chắn) và kiểm tra toàn bộ hộp bao 3D (`bounding_box.extent`) của xe buýt không giao cắt với tường hay địa hình hai bên đường.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Ngã tư đô thị cạnh tòa nhà góc cong nhiều tầng bên phải (gần khu vực ảnh 12); mặt đường có vệt phản chiếu mờ, nhưng **bánh sau và gầm sau xe buýt `#1` bị nhấc lơ lửng cao khỏi mặt nhựa** trong khi bánh trước hơi lún nhẹ; `person #3` bước trước bánh trước xe buýt, ngoài ra trên vỉa hè phải sát rìa ảnh có thêm người đi bộ phụ (`person #29` mặc áo caro đứng quay lưng vào tường).
- Nhận xét nhãn: Cả 3 đối tượng hiển thị gồm `bus #1` (`vis=0.980`, `670×274 px`), `person #3` (`vis=1.00`, `53×152 px`) và `person #29` (`vis=0.999`, `40×92 px` gần biên phải) đều có box và mask khít sát vật, đúng lớp; 22 `car` và 13 `person` ẩn (`vis=0.0`) cần loại bỏ.
- Cần cải thiện kịch bản: Sửa lỗi đặt góc nghiêng làm bánh sau xe buýt lơ lửng trên mặt giao lộ nghiêng; đưa người đi bộ phụ như `person #29` vào vị trí đang bước ló ra từ sau thân/đầu xe buýt thay vì đứng quay mặt vào tường trên vỉa hè xa làn xe.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Giao lộ có đèn tín hiệu hai bên (đèn vàng bên trái, đèn đỏ phía trên xe buýt); xe buýt `#1` chắn ngang vạch dừng với mũi xe và gương phải ép sát cột đèn tín hiệu màu trắng bên phải; mặt đường xám nhạt trông khô ráo thiếu hiệu ứng mưa đêm, chỉ có `person #3` băng qua trước bánh sau còn xe phía sau bị che khuất hoàn toàn (chỉ thấy ánh đèn hậu đỏ hắt mờ dưới mặt đường).
- Nhận xét nhãn: `bus #1` (`vis=0.982`, `598×245 px`) và `person #3` (`vis=1.00`, `40×131 px`) có box và mask chuẩn xác (gương phải xe buýt sát cột đèn trắng nhưng mask tách sạch không lem sang cột đèn); 8 `car` (kể cả xe chỉ hắt ánh đèn đỏ dưới gầm nhưng thân xe bị che 100%) và 2 `person` đã được gán `visibility=0.0`, `bbox_xywh=null` đúng quy tắc.
- Cần cải thiện kịch bản: Dời xe con phía sau lệch sang trái `2–3 m` để xuất hiện một phần trong khung hình, giữ khoảng cách an toàn giữa đầu xe buýt với cột đèn giao thông và tăng cường hạt mưa cùng độ bóng ướt mặt nhựa.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường dốc có tường chắn đá xám bên phải và cột đèn vỉa hè trái (lần thứ 7 bối cảnh tường đá này xuất hiện trong 30 ảnh); cản trước xe buýt `#1` thúc sát tường đá phải làm lóa một vùng sáng trắng lớn trên tường, `person #3` đi ngang trước bánh trước, còn dưới gầm sau xe buýt lộ một khe hẹp đáy bánh của `car #2`.
- Nhận xét nhãn: `bus #1` (`vis=0.985`, `539×226 px`) và `person #3` (`vis=1.00`, `38×117 px`) có box/mask bám sát vật; riêng **`car #2` (`vis=0.094`, box dẹt `81×11 px`, 428 px)** chỉ lộ hai mẩu đáy lốp xe đen dưới gầm sau xe buýt (`visibility < 10%`), không đủ đặc trưng nhận dạng xe con nên **cần lọc bỏ** với ngưỡng `min_visible = 0.15`.
- Cần cải thiện kịch bản: Giảm tần suất lấy mẫu trùng lặp tại đoạn đường tường đá dốc, xoay xe buýt đỗ song song/chéo nhẹ sát lề thay vì đâm đầu vào tường, và lọc tự động các mảnh nhãn gầm xe có `visibility < 0.15`.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Vị trí và vật lý của xe buýt phi thực tế:** Cả 30 ảnh đều ép xe buýt nằm chắn ngang ~90° giữa đường bất chấp địa hình, dẫn tới hàng loạt lỗi hình học nghiêm trọng: bánh xe bay lơ lửng khỏi mặt đường dốc (ảnh `01, 05, 12, 20, 23, 26, 28`), leo vỉa hè/bãi cỏ (`02, 04, 10, 15, 18, 23`), kẹt ngang trong hầm hẹp (`08, 22`), đâm xuyên qua thân cây (`02`), xuyên tường (`27`) và nghiêm trọng nhất là đâm xuyên giữa trụ bê tông hầm làm tách đôi thân xe (`24`).
  2. **Thiếu tính đa dạng đối tượng, mật độ giao thông thấp và lặp bối cảnh:** Toàn bộ 30 ảnh chỉ lặp lại duy nhất **một nhân vật `person #3`** cùng quần áo/tư thế đi trước xe buýt (`vis ≈ 1.00`, không có ca nào người chính hay người phụ đang ló ra một nửa từ phía sau xe buýt như S-01 yêu cầu); dù cấu hình tối đa 40 xe và 20 người nhưng do spawn rải rác khắp `Town03` nên đa số frame trống trơn hoặc xe `car #2` bị xe buýt che kín 90–100% chỉ lộ vài pixel gầm xe (`vis = 0.001–0.094` ở ảnh `05, 08, 13, 21, 25, 30` gây nhiễu nhãn nếu không lọc); nền cảnh lặp lại nhiều lần (đoạn tường chắn đá xám xuất hiện 7/30 ảnh, gầm cầu sắt 3 ảnh, trong hầm 3 ảnh).
  3. **Hiệu ứng thời tiết "đêm mưa" và ánh sáng phương tiện chưa đạt:** Với `precipitation = 42` và `wetness` thấp, hầu như không thấy hạt mưa rơi, sương mù mờ hay tia nước bắn trên cả 30 ảnh (nhiều ảnh mặt đường khô lộ vết ghép đa giác/ô vuông đổ bóng ở ảnh `10, 11, 17, 26`, thậm chí 3 ảnh chụp trong hầm kín `08, 22, 24` không liên quan trời mưa); khoang xe buýt tắt đèn tối đen và thiếu hiệu ứng lóa đèn pha ngược chiều trên đường ướt.
- Tình huống còn thiếu:
  - **Người đi bộ bị che khuất một phần (partial occlusion `vis = 0.25–0.70`) và trẻ em thấp bé:** Thiếu hẳn cảnh người đi bộ (đặc biệt là trẻ em chiều cao thấp) mới bước ló đầu/nửa người ra từ điểm mù phía sau hoặc phía trước xe buýt đang đỗ sát lề đường.
  - **Đêm mưa lớn thực tế:** Mặt đường ngập nước phản chiếu mạnh đèn neon/đèn hậu đỏ, hạt mưa dày làm nhòe kính chắn gió và đèn pha xe ngược chiều gây lóa camera.
  - **Điều kiện suy giảm tầm nhìn khắc nghiệt:** Sương mù dày đặc làm mờ biên vật thể ở xa hoặc nắng chiều/đèn pha chiếu ngược sáng gắt trực diện vào ống kính.
  - **Đặc thù giao thông đô thị Việt Nam:** Ngõ/phố hẹp ban ngày có ô tô đỗ lấn làn xen lẫn người đi bộ, và đường phố giờ tan tầm đông đúc có nhiều xe buýt, taxi/ô tô con cùng người điều khiển xe hai bánh sát nhau.
- Đề xuất kịch bản cho lần chạy sau:
  - **Bố trí vật lý & hành vi hợp lệ:** Dùng `world.try_spawn_actor()` có kiểm tra va chạm + chạy `world.tick()` 20–30 bước để hệ thống treo hạ chạm đất hoàn toàn trước khi ghi hình; loại bỏ waypoint trong hầm kín; chia 70% frame xe buýt đỗ song song sát lề phải/trạm dừng và 30% frame xe buýt đang rẽ chéo `25°–45°` qua giao lộ thay vì chặn vuông góc 90° giữa đường.
  - **Đa dạng hóa người đi bộ & mật độ vùng nhìn:** Random hóa toàn bộ danh sách `walker.pedestrian.*` (bao gồm cả model trẻ em `0009–0014`, trang phục tối màu/áo khoác), gắn `WalkerAIController` cho 2–4 người băng qua từ **phía sau/mũi xe buýt** tại thời điểm `visibility` đạt `0.30–0.80`; spawn 8–15 xe con bật đèn (`VehicleLightState.Position | LowBeam`) tập trung trong bán kính `15–55 m` quanh xe ego trên nhiều bản đồ (`Town03`, `Town05`, `Town10HD`).
  - **Tăng cường thời tiết & quy tắc lọc nhãn tự động:** Tăng `precipitation = 75–90`, `precipitation_deposits = 80–95`, `wetness = 85–100`, `fog_density = 20–35`; ở khâu xuất nhãn COCO/CVAT, áp dụng bộ lọc kép `min_area ≥ 400 px²` (tương đương `20×20 px` ở `960×540`) và `min_visible ≥ 0.15` (kèm kiểm tra loại frame có mask `bus` bị chia cắt bởi vật cản tĩnh) để loại sạch các mảnh nhãn gầm xe vài pixel.
