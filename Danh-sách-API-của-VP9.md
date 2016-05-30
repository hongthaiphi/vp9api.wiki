#Insert camera

Khi camera được cắm vào, server sẽ tự động nhận dạng thông tin camera và gọi API lưu chữ thông tin để quản lý.

##Request URL
    http://cp.cam9.tv:3000/camera?action=insert&device_id_camera=C0-F8-DA-C7-BB-56&device_id_server=00:26:2d:4a:2a:d4&type_camera=1&IPcamera=10.10.98.98

###Mô tả:
1. **device_id_camera**
2. **device_id_server**
3. **type_camera**
4. **IPcamera**

##Response Result
Chuỗi JSON kết quả thực hiện

    "{\"error\":\"7\",\"message\":\"Địa chỉ mac của camera đã tồn tại\"}"    

#Load type camera

##Request URL

    http://cp.cam9.tv:3000/camera?action=load_type_camera

##Response result

    Bullet camera 1M:Camera STIP7016H-1M:1280×720;Bullet camera 1M:Camera STIP1029E-2M:1920x1080;Dome camera 1M:Camera STIP758H-1M:1280x720;Dome camera 2M:Camera STIP758M-2.2M:1920x1080;Bullet camera 5M:STIP129M-5M:1280×720;Bullet camera 5M:STIP121M-5M:1280×720;