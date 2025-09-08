# 📝 Ôn tập nhanh – Vòng lặp trong Python

## 1. Khái niệm
- **Loop**: Dùng để lặp lại một khối lệnh nhiều lần.  
- Giúp **tự động hóa** thay vì viết lệnh lặp đi lặp lại.  

---

## 2. Các loại vòng lặp

### 🔹 While loop
```python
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
5. Hình minh họa (pseudo-code + flowchart ý tưởng)
Start → Check condition → Yes → Run code → Quay lại condition

Nếu No → End.

🎯 Ôn tập nhanh
While: lặp khi điều kiện còn đúng.

For: lặp theo số lần xác định hoặc qua từng phần tử.

break / continue để điều khiển luồng.

css
Copy code

Bạn có muốn mình viết thêm **1–2 bài tập nhỏ** ở cuối (theo format markdown luôn) để sinh viên thực hành ngay trên wiki không?




You said:
Viết lại cho tôi nội dung dạng markdown chỉ cần copy dán vào 


ChatGPT said:
Ok 👍, dưới đây là nội dung dạng Markdown chuẩn (chỉ cần copy–paste vào GitHub Wiki, sẽ hiển thị đẹp ngay):

markdown
Copy code
# 📝 Ôn tập nhanh – Vòng lặp trong Python

## 1. Khái niệm
- **Loop**: Dùng để lặp lại một khối lệnh nhiều lần.  
- Giúp **tự động hóa** thay vì viết lệnh lặp đi lặp lại.  

---

## 2. Các loại vòng lặp

### 🔹 While loop
```python
while condition:
    # code chạy khi condition True
Chạy khi điều kiện còn đúng.

Cẩn thận tránh vòng lặp vô tận.

Ví dụ:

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

Ví dụ:

python
Copy code
for i in range(1, 6):
    print(i)
3. Các lệnh điều khiển vòng lặp
break → thoát vòng lặp ngay lập tức.

continue → bỏ qua lần lặp hiện tại, nhảy sang lần kế tiếp.

4. Nested loop (lồng nhau)
Ví dụ in bảng cửu chương nhỏ:

python
Copy code
for i in range(1, 4):
    for j in range(1, 4):
        print(i, "*", j, "=", i*j)
5. Hình minh họa ý tưởng
Start → Check condition → Yes → Run code → Quay lại condition

Nếu No → End.

🎯 Tóm tắt nhanh
While: lặp khi điều kiện còn đúng.

For: lặp theo số lần xác định hoặc qua từng phần tử.

break / continue để điều khiển luồng.

📝 Bài tập ôn nhanh
Viết chương trình in ra các số từ 1 đến 20, nhưng:

Bỏ qua các số chia hết cho 3

Dừng lại nếu gặp số 15