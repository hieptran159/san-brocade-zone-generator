# san-brocade-zone-generator
Tạo cấu hình device-alias, zone và zoneset cho Fibre Channel switch (mẫu đang dùng Dell DS 7720B)

Dùng tại: https://hieptran159.github.io/san-brocade-zone-generator/

- **Hai fabric:** thẻ Fabric A và Fabric B có danh sách port và cấu hình riêng; tạo lệnh cho từng fabric rồi dán vào switch của đúng fabric đó. pWWN nhập ở cả hai fabric thì báo lỗi.
- **Import hàng loạt:** dán cột alias và cột pWWN, mỗi dòng một cái. Dòng trống ở giữa được giữ nguyên để hai cột không lệch nhau; hai cột khác số dòng thì công cụ hỏi lại.
- **Dữ liệu mẫu:** mỗi fabric mở sẵn vài dòng mẫu (chữ mờ); khi import, các dòng mẫu của phần đó tự xoá, dòng đã sửa tay thì giữ lại.
- **Kiểm tra trước khi tạo lệnh:** thiếu alias hoặc pWWN, pWWN không đủ 16 số hex, tên sai ký tự hoặc quá dài, alias / pWWN / tên zone bị trùng.
- **`cfgenable` là dòng cuối:** switch hỏi xác nhận thì gõ `y`, lệnh tự lưu vào flash nên không cần `cfgsave`. Lệnh này thay toàn bộ zoning đang chạy trên fabric; kiểm tra lại bằng `cfgactvshow`.

Lệnh đối chiếu với [Fabric OS Command Reference 9.2.x](https://techdocs.broadcom.com/us/en/fibre-channel-networking/fabric-os/fabric-os-commands/9-2-x/Fabric-OS-Commands/cfgEnable.html), chưa chạy thử trên switch thật. Hãy thử trên môi trường kiểm thử trước.
