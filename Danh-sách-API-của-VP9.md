#1. Insert camera

Khi camera được cắm vào, server sẽ tự động nhận dạng thông tin camera và gọi API lưu chữ thông tin để quản lý.

##1.1 Request URL
    http://cp.cam9.tv:3000/camera?action=insert&device_id_camera=C0-F8-DA-C7-BB-56&device_id_server=00:26:2d:4a:2a:d4&type_camera=1&IPcamera=10.10.98.98

###1.1.1 Mô tả:
1. **device_id_camera**
2. **device_id_server**
3. **type_camera**
4. **IPcamera**

##1.2 Response Result
Chuỗi JSON kết quả thực hiện

    "{\"error\":\"7\",\"message\":\"Địa chỉ mac của camera đã tồn tại\"}"    

#2. Load type camera

##2.1 Request URL

    http://cp.cam9.tv:3000/camera?action=load_type_camera

##2.2 Response result

    Bullet camera 1M:Camera STIP7016H-1M:1280×720;Bullet camera 1M:Camera STIP1029E-2M:1920x1080;Dome camera 1M:Camera STIP758H-1M:1280x720;Dome camera 2M:Camera STIP758M-2.2M:1920x1080;Bullet camera 5M:STIP129M-5M:1280×720;Bullet camera 5M:STIP121M-5M:1280×720;

###2.2.1 Mô tả kết quả

Dấu chấm phẩy (;) phân cách các loại camera, dấu hai chấm (:) phân cách các giá trị trong dữ liệu camera.
1. Dữ liệu đầu tiên là tên của loại camera
2. Dữ liệu thứ hai là mã của camera
3. Dữ liệu thứ ba là độ phân giải tối đa

#3. Tìm tất cả các camera thuộc server
Client sẽ gửi lên một địa chỉ mac của server, API sẽ trả về tất cả các camera thuộc server đó. Trường hợp này sử dụng khi reset đầu thu.

##3.1 Request URL
    http://cp.cam9.tv:3000/camera?action=get_all_camera_from_server&device_id_server=be:9f:a8:cd:c6:d8

##3.2 Response result
    1010146;10.10.14.6;rtsp://10.10.14.6:554/user=admin&password=&channel=1&stream=1.sdp?;rtsp://10.10.14.6:554/user=admin&password=&channel=1&stream=0.sdp?;1280x720 
    1010148;10.10.14.8;rtsp://10.10.14.8:554/user=admin&password=&channel=1&stream=1.sdp?;rtsp://10.10.14.8:554/user=admin&password=&channel=1&stream=0.sdp?;1920x1080

Mỗi bản ghi cách nhau bởi kí tự xuống dòng "\n", mỗi trường dữ liệu trong bản ghi cách nhau bởi dấu chấm phẩy (;)

#4. Cập nhật khi có camera mới gắn vào server

Khi client có một camera mới cắm vào server, server sẽ phát hiện ra IP camera và gửi thông tin lên cho API để cập nhật vào CSLD để quản lý.

##4.1 Request URL
    http://cp.cam9.tv:3000/camera?action=update_ip_camera&device_id_server=002170568e92&ip=ip_addr1;ip_addr2&device_id_camera=mac-addr1;mac_addrr2

##4.2 Response result
    Tren server khong ton tai camera=mac-addr1
    Tren server khong ton tai camera=mac_addrr2
Server trả về kết quả insert với mỗi địa chỉ mac gửi lên.

#5 Số camera chịu tải tối đa của server

Tùy vào cấu hình của đầu thu và người quản trị config thông tin xem đầu thu đó có thể chịu tải được bao nhiêu camera trên cms, khi client request lấy số lượng max camera của đầu thu đó, API trả về số lượng camera mà đầu thu đó có thể chịu tải.

##5.1 Request URL
    http://cp.cam9.tv:3000/camera?action=get_max_camera&device_id_server=be:9f:a8:cd:c6:d8

##5.2 Response result
    1