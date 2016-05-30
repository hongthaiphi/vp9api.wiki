[1. Insert camera](https://github.com/hongthaiphi/vp9api/wiki/Danh-s%C3%A1ch-API-c%E1%BB%A7a-VP9#1-insert-camera)

[2. Load type camera](https://github.com/hongthaiphi/vp9api/wiki/Danh-s%C3%A1ch-API-c%E1%BB%A7a-VP9#2-load-type-camera)

[3. Tìm tất cả các camera thuộc server](https://github.com/hongthaiphi/vp9api/wiki/Danh-s%C3%A1ch-API-c%E1%BB%A7a-VP9#3-t%C3%ACm-t%E1%BA%A5t-c%E1%BA%A3-c%C3%A1c-camera-thu%E1%BB%99c-server)

[4. Cập nhật khi có camera mới gắn vào server](https://github.com/hongthaiphi/vp9api/wiki/Danh-s%C3%A1ch-API-c%E1%BB%A7a-VP9#4-c%E1%BA%ADp-nh%E1%BA%ADt-khi-c%C3%B3-camera-m%E1%BB%9Bi-g%E1%BA%AFn-v%C3%A0o-server)

[5. Số camera chịu tải tối đa của server](https://github.com/hongthaiphi/vp9api/wiki/Danh-s%C3%A1ch-API-c%E1%BB%A7a-VP9#5-s%E1%BB%91-camera-ch%E1%BB%8Bu-t%E1%BA%A3i-t%E1%BB%91i-%C4%91a-c%E1%BB%A7a-server)

[6. Insert server vào site ROOT (site_id=1)](https://github.com/hongthaiphi/vp9api/wiki/Danh-s%C3%A1ch-API-c%E1%BB%A7a-VP9#6-insert-server-v%C3%A0o-site-root-site_id1)

[7. Cập nhật phiên bản cho module](https://github.com/hongthaiphi/vp9api/wiki/Danh-s%C3%A1ch-API-c%E1%BB%A7a-VP9#7-c%E1%BA%ADp-nh%E1%BA%ADt-phi%C3%AAn-b%E1%BA%A3n-cho-module)

[8. Update server module](https://github.com/hongthaiphi/vp9api/wiki/Danh-s%C3%A1ch-API-c%E1%BB%A7a-VP9#8-update-server-module)

[9. API trả về thông tin phiên bản của các Modules](https://github.com/hongthaiphi/vp9api/wiki/Danh-s%C3%A1ch-API-c%E1%BB%A7a-VP9#9-api-tr%E1%BA%A3-v%E1%BB%81-th%C3%B4ng-tin-phi%C3%AAn-b%E1%BA%A3n-c%E1%BB%A7a-c%C3%A1c-modules)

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


#5. Số camera chịu tải tối đa của server

Tùy vào cấu hình của đầu thu và người quản trị config thông tin xem đầu thu đó có thể chịu tải được bao nhiêu camera trên cms, khi client request lấy số lượng max camera của đầu thu đó, API trả về số lượng camera mà đầu thu đó có thể chịu tải.

##5.1 Request URL
    http://cp.cam9.tv:3000/camera?action=get_max_camera&device_id_server=be:9f:a8:cd:c6:d8

##5.2 Response result
    1


#6. Insert server vào site ROOT (site_id=1)

##6.1 Request URL
    http://cp.cam9.tv:3000/camera?action=insertServer&device_id_server=10.10.98.983&siteId=12&hostname=ngon

##6.2 Response result
    "{\"error\":\"16\",\"message\":\"Đã tồn tại dinh danh may chu: 10.10.98.983\"}"


#7. Cập nhật phiên bản cho module
Cập nhật phiên bản các module cho các server của khách hàng, các quá trinh đều chạy tự động.
Client sẽ gửi thông tin địa chỉ mac của server lên cho API. API sẽ trả về thông tin các phiên bản mới nhất đã được cấu hình trên cms.

##7.1 Request URL
    http://cp.cam9.tv:3000/module?action=get_latest_version&device_id_server=00:26:2d:4a:2a:d4

##7.2 Response result
    2;"Update_server_status;"dùng để check server on hay off";1.4.1;1464324363;http://cp.cam9.tv/module/Update_server_status/1.4.1.sh 
    1;"Update_server_module;"dùng để chạy update các phiên bản mới";1.2.4;1464567324;module_upload/1/1.2.4.ppt

Các bản ghi phân tách bằng dấu xuống dòng "\n". Dữ liệu trong các bản ghi cách nhau bằng dấu hai chấm (;). Thông tin trả về gồm:

    module_id;Tên module;Mô tả;version;lastupdate;path_file2


#8. Update server module

##8.1 Request URL
    http://cp.cam9.tv:3000/module?action=get_module&device_id_server=00:26:2d:4a:2a:d4

##8.2 Response result
    1.2.4;module_upload/1/1.2.4.ppt


#9. API trả về thông tin phiên bản của các Modules

Trả về danh sách các module có phiên bản mới hơn phiên bản của module hiện tại đang chạy trên server

##9.1 Request URL
    http://cp.cam9.tv:3000/module?action=compare_version&device_id_server=00:26:2d:4a:2a:d4&current_version=1.0.2&module_id=2

##9.2 Response result
    1;updateServerModules;”Cập nhật các Modules";1.1.1;2016-05-27 09:46:25;http://cp.cam9.tv/module/Update_server_module/1.1.1.sh