# Bản Đồ ATM và Ngân Hàng - Quận Cầu Giấy, Hà Nội

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![GIS](https://img.shields.io/badge/GIS-OpenStreetMap-orange.svg)

Dự án xây dựng bản đồ tương tác hiển thị phân bố các ATM và chi nhánh ngân hàng tại Quận Cầu Giấy, Hà Nội sử dụng dữ liệu từ OpenStreetMap và công nghệ GIS.

## Tính Năng

- **Bản đồ tương tác** hiển thị vị trí ATM và ngân hàng với Folium
- **Bản đồ nhiệt** thể hiện mật độ tập trung các điểm dịch vụ
- **Phân tích thống kê** số lượng và phân bố theo từng ngân hàng
- **Phân tích không gian** tính toán khoảng cách và mật độ điểm dịch vụ
- **Trực quan hóa dữ liệu** với biểu đồ và đồ thị
- **Xuất dữ liệu** sang định dạng CSV và GeoJSON

## Demo

Xem các bản đồ trực tiếp:
- [Bản đồ ATM và Ngân hàng](BanDo_ATM_NganHang_CauGiay.html)
- [Bản đồ chỉ ATM](BanDo_ATM_CauGiay.html)
- [Bản đồ chỉ Ngân hàng](BanDo_NganHang_CauGiay.html)
- [Bản đồ nhiệt](BanDo_Nhiet_ATM_NganHang_CauGiay.html)

## Kết Quả

**Thống kê tổng quan:**
- Tổng số ATM: **35 điểm**
- Tổng số chi nhánh ngân hàng: **21 điểm**
- Diện tích khảo sát: **~3.94 km²**
- Mật độ ATM: **8.89 ATM/km²**
- Mật độ ngân hàng: **5.34 chi nhánh/km²**

**Top 5 ngân hàng có nhiều ATM nhất:**
1. BIDV - 7 ATM
2. Agribank - 5 ATM
3. MB Bank - 4 ATM
4. TPBank - 4 ATM
5. VPBank - 3 ATM

## Cài Đặt

### Yêu cầu hệ thống

- Python 3.8 trở lên
- Kết nối Internet (để tải dữ liệu từ OpenStreetMap)

### Cài đặt thư viện

```bash
pip install -r requirements.txt
```

### Thư viện sử dụng

```
osmnx>=1.2.0          # Truy xuất dữ liệu từ OpenStreetMap
folium>=0.14.0        # Tạo bản đồ tương tác
geopandas>=0.12.0     # Xử lý dữ liệu không gian
matplotlib>=3.5.0     # Trực quan hóa dữ liệu
pandas>=1.4.0         # Xử lý dữ liệu bảng
numpy>=1.22.0         # Tính toán số học
contextily>=1.2.0     # Thêm basemap
scipy>=1.8.0          # Tính toán khoa học
shapely>=2.0.0        # Xử lý hình học
```

## Sử Dụng

### Chạy Jupyter Notebook

```bash
jupyter notebook ATM_NganHang_CauGiay.ipynb
```

### Cấu trúc dự án

```
Final/
├── ATM_NganHang_CauGiay.ipynb              # Notebook chính
├── BanDo_ATM_NganHang_CauGiay.html         # Bản đồ tổng hợp
├── BanDo_ATM_CauGiay.html                  # Bản đồ riêng ATM
├── BanDo_NganHang_CauGiay.html             # Bản đồ riêng ngân hàng
├── BanDo_Nhiet_ATM_NganHang_CauGiay.html   # Bản đồ nhiệt
├── ATM_CauGiay.csv                         # Dữ liệu ATM (CSV)
├── NganHang_CauGiay.csv                    # Dữ liệu ngân hàng (CSV)
├── ATM_CauGiay.geojson                     # Dữ liệu ATM (GeoJSON)
├── NganHang_CauGiay.geojson                # Dữ liệu ngân hàng (GeoJSON)
├── requirements.txt                        # Thư viện Python
├── README.md                               # File này
└── cache/                                  # Thư mục cache OSMnx
```

## Phương Pháp

### 1. Thu thập dữ liệu

- Nguồn: **OpenStreetMap (OSM)**
- Công cụ: **OSMnx library**
- Phạm vi: Quận Cầu Giấy, Hà Nội, Việt Nam

### 2. Xử lý dữ liệu

- Lọc và chuẩn hóa tên ngân hàng
- Chuyển đổi dữ liệu sang định dạng GeoDataFrame
- Tính toán tọa độ và thuộc tính không gian

### 3. Phân tích

- **Thống kê mô tả:** Đếm số lượng, phân loại theo ngân hàng
- **Phân tích không gian:** Tính khoảng cách, mật độ điểm
- **Trực quan hóa:** Biểu đồ cột, biểu đồ tròn, histogram

### 4. Tạo bản đồ

- **Folium:** Bản đồ tương tác với markers, popups, tooltips
- **Plugins:** Fullscreen, LocateControl, MeasureControl, Heatmap
- **Layer Control:** Phân tách lớp ATM và ngân hàng

## Kết Quả Nghiên Cứu

### Phân bố không gian

- ATM và ngân hàng tập trung chủ yếu ở **khu vực trung tâm** Cầu Giấy
- Mật độ cao nhất tại các **trục đường chính** và **khu vực thương mại**
- Khoảng cách trung bình giữa các ATM: **~2-3 km**

### Ngân hàng thương mại

- **BIDV** dẫn đầu về số lượng ATM và chi nhánh
- Các ngân hàng lớn (Agribank, MB Bank, VPBank) có sự hiện diện mạnh
- Một số ngân hàng nước ngoài (ANZ, HSBC) cũng có mặt trong khu vực

## Ứng Dụng Thực Tiễn

- **Quy hoạch đô thị:** Hỗ trợ quyết định vị trí điểm dịch vụ mới
- **Phân tích kinh doanh:** Đánh giá cạnh tranh và thị phần
- **Dịch vụ công dân:** Tra cứu ATM/ngân hàng gần nhất
- **Nghiên cứu học thuật:** Dữ liệu cho nghiên cứu GIS và đô thị

## Hạn Chế

- Dữ liệu OSM có thể **chưa đầy đủ** hoặc **chưa cập nhật**
- Một số ATM trong tòa nhà/trung tâm thương mại có thể **thiếu thông tin chi tiết**
- Chưa phân tích **mối quan hệ với mật độ dân cư** và các yếu tố kinh tế xã hội

## Hướng Phát Triển

- [ ] Tích hợp dữ liệu từ nhiều nguồn (Google Maps API, dữ liệu chính thức)
- [ ] Phân tích xu hướng thay đổi theo thời gian
- [ ] Xây dựng API tra cứu và định tuyến
- [ ] Mở rộng phạm vi sang các quận khác
- [ ] Phân tích tương quan với dữ liệu kinh tế, dân số


## Tài Liệu Tham Khảo

- [OpenStreetMap](https://www.openstreetmap.org) - Nguồn dữ liệu bản đồ mở
- [OSMnx Documentation](https://osmnx.readthedocs.io) - Thư viện Python cho OSM
- [Folium Documentation](https://python-visualization.github.io/folium) - Thư viện tạo bản đồ tương tác
- [GeoPandas Documentation](https://geopandas.org) - Thư viện xử lý dữ liệu địa lý

## Tác Giả

Dự án được thực hiện trong môn học **Hệ thống Thông tin Không gian (GIS)**

## Giấy Phép

Dự án này được phân phối dưới giấy phép MIT. Xem file `LICENSE` để biết thêm chi tiết.

---

**Lưu ý:** Để chạy notebook, cần kết nối Internet để tải dữ liệu từ OpenStreetMap. Thời gian xử lý phụ thuộc vào tốc độ mạng và kích thước dữ liệu.

Nếu gặp vấn đề, vui lòng tạo [Issue](../../issues) hoặc liên hệ trực tiếp.
