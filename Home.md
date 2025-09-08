📝 Ôn tập nhanh – Vòng lặp trong Python
1. Khái niệm
Loop: Dùng để lặp lại một khối lệnh nhiều lần.

Giúp tự động hóa thay vì viết lệnh lặp đi lặp lại.

2. Các loại vòng lặp
🔹 While loop
python
Copy code
while condition:
    # code chạy khi condition True
Chạy khi điều kiện còn đúng.

Cẩn thận tránh vòng lặp vô tận.

👉 Ví dụ:

python
Copy code
i = 1
while i <= 5:
    print(i)
    i += 1
🔹 For loop
python
Copy code
for variable in sequence:
    # code chạy cho mỗi phần tử
Dùng với range(), list, string...

👉 Ví dụ:

python
Copy code
for i in range(1, 6):
    print(i)
3. Các lệnh điều khiển vòng lặp
break → thoát vòng lặp ngay lập tức.

continue → bỏ qua lần lặp hiện tại, nhảy sang lần kế tiếp.

4. Nested loop (lồng nhau)
👉 Ví dụ in bảng cửu chương:

python
Copy code
for i in range(1, 4):
    for j in range(1, 4):
        print(i, "*", j, "=", i*j)
