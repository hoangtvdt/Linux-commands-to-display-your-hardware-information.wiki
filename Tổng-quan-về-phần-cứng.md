## Lệnh Inxi:
- Lệnh Inxi liệt kê chi tiết về hệ thống, CPU, đồ họa, âm thanh, mạng, ổ đĩa, phân vùng, cảm biến, v.v.
> inxi -Fxz
- -F: Liệt kê thông tin đầy đủ.
- -xz: Hiển thị thêm chi tiết thông tin.

***

## Lệnh hwinfo và lshw:
- Các lệnh hwinfo và lshw hiển thị nhiều thông tin giống nhau ở các định dạng khác nhau:
> hwinfo --short hoặc lshw -short
- Liệt kê thông tin về: CPU, Keyboard, Mouse, Disk, Các Card (Mạng, âm thanh, đồ họa, USB, ...)
- Các lệnh: hwinfo và lshw nếu chạy riêng lẻ thì sẽ hiển thị chi tiết hơn nhưng khó để đọc hiểu tài liệu.

***

## Chi tiết CPU:
- Xem chi tiết CPU bằng cách phát lệnh lscpu hoặc lshw:
> lscpu hoặc lshw -C cpu
- Liệt kê chi tiết: sản phẩm (dòng đời), nhà cung cấp, phiên bản, kích thước, băng thông, ...
- Bạn có thể rút gọn dòng lệnh để kiểm tra chi tiết bằng cách:
> lshw -C cpu | grep -i product (xem sản phẩm) , lscpu | grep -i mhz (xem tốc độ), lscpu | grep -i bogo (đánh giá hiệu năng)

***

## Kiểm tra bộ nhớ (Ram -- Memory):
- Để liệt kê từng thanh Ram và dung lượng của nó, hãy dùng lệnh dmidecode:
> dmidecode -t memory | grep -i size
- Để biết thêm chi tiết về bộ nhớ hệ thống, bao gồm loại, kích thước, tốc độ và điện áp của từng thanh RAM, hãy thử:
> lshw -short -C memory
-  Muốn biết là bộ nhớ tối đa bạn có thể cài đặt trên máy tính của mình thì gõ lệnh:
> dmidecode -t memory | grep -i max
- Bây giờ hãy tìm hiểu xem có bất kỳ khe mở nào để chèn thêm thẻ nhớ không. Bạn có thể làm điều này mà không cần mở máy tính bằng cách chạy lệnh này:
> lshw -short -C memory | grep -i empty
- Bạn muốn xem thông tin VGA (card đồ họa) thì sử dụng lệnh này:
> lspci | grep -i vga
- Xem thông tin chi tiết hơn về VGA thì sau khi bạn đã gõ dòng lệnh trên sẽ hiện ra mã số VGA, bạn hãy gõ dòng lệnh này:
> lspci -v -s 00:02.0 (mã số tùy vào thiết bị của bạn)
- Cuối cùng là dòng lệnh hiển thị thông tin bộ nhớ được tính theo megabytes (MB): kích thước, sử dụng, còn trống, ...
> free -m
- Lệnh trên cung cấp cho bạn chi tiết hơn về việc sử dụng bộ nhớ. Nó cho thấy việc sử dụng CPU và bộ nhớ tổng thể hiện tại và cũng phân tích nó bằng ID tiến trình, ID người dùng và các lệnh đang được chạy. Nó hiển thị đầu ra văn bản toàn màn hình:
> top hoặc htop

***
## Đĩa, hệ thống tập tin và thiết bị: 
- Để hiển thị một dòng mô tả từng thiết bị đĩa:
> lshw -short -C disk
- Hiển thị thông tin chi tiết về phân vùng SATA cụ thể: kiểu máy và số sê-ri, chế độ được hỗ trợ,...:
> hdparm -i /dev/sda
- Để liệt kê tất cả các đĩa có tất cả các phân vùng đã xác định, cùng với kích thước của mỗi ổ đĩa:
> lsblk
- Để biết thêm chi tiết, bao gồm số lượng các sectors, kích thước, ID và loại hệ thống tập tin, và các khu vực bắt đầu và kết thúc phân vùng:
> fdisk -l
- Để khởi động Linux, bạn cần xác định các phân vùng có thể gắn kết với bộ tải khởi động GRUB. Bạn có thể tìm thấy thông tin này với lệnh blkid. Nó liệt kê mỗi mã định danh duy nhất của phân vùng (UUID) và loại hệ thống tệp của nó (ví dụ: ext3 hoặc ext4):
> blkid
- Để liệt kê các hệ thống tệp được gắn kết, các điểm gắn kết của chúng và không gian được sử dụng và có sẵn cho mỗi (tính bằng megabyte):
> df -m
- Cuối cùng, bạn có thể liệt kê chi tiết cho tất cả các USB và PCI bus và các thiết bị với các lệnh này:
> lsusb hoặc lspci

***

## Mạng:
- Để xem chi tiết phần cứng về card mạng của bạn, thực thi lệnh:
> lshw -C network
- Liệt kê tất cả các inteface hiện đang có, thậm chí là không sử dụng:
> ifconfig -a hoặc ip -a
- Để hiển thị defaut gatewat và bảng định tuyến, hãy đưa ra một trong hai lệnh sau:
> ip route | column -t hoặc netstat -r

***

## Software (phần mềm):
- Lệnh này hiển thị ngày và phiên bản UEFI hoặc BIOS:
> dmidecode -t bios
- Xem phiên bản Kernel, tên máy chủ:
> uname -a

