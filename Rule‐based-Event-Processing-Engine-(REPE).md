🎯 **Mục tiêu**
---------------

Thiết kế một **Rule Engine** chạy nền -- chuyên nhận **input từ các nguồn**, áp dụng tập hợp **quy tắc có thể cấu hình**, và thực thi hành động tương ứng (ví dụ: alert, log, trigger command). Tương tự như các hệ thống automation rule như trong **home automation, log monitoring, financial triggers**, v.v.

* * * * *

🧩 **Tính năng chính:**
-----------------------

1.  **Input Sources**: Có thể từ file, socket, REST API, timer (polling)

2.  **Rule Engine**:

    -   Rule định nghĩa bằng DSL hoặc JSON/YAML

    -   Rule gồm `condition` + `action`

    -   Có thể kết hợp nhiều điều kiện (`AND`, `OR`, `NOT`)

3.  **Action System**:

    -   Log

    -   Gửi HTTP

    -   Thực hiện shell command

    -   Trigger callback

* * * * *

📦 **Kiến trúc sơ bộ UML**
--------------------------


`+-----------------+       +-------------------+      +-----------------+
|   InputSource   |-----> |   EventDispatcher |----->|    RuleEngine   |
+-----------------+       +-------------------+      +-----------------+
                                                |
                                                v
                                        +------------------+
                                        |   RuleEvaluator  |
                                        +------------------+
                                                |
                                                v
                                        +------------------+
                                        |     Action       |
                                        +------------------+`

* * * * *

🧠 **C++17 và Design Pattern sử dụng:**
---------------------------------------

| Kỹ thuật | Áp dụng cụ thể |
| --- | --- |
| **Template Policy** | Cho input (FileInput, SocketInput, ...) |
| **std::variant / std::any** | Cho kiểu dữ liệu trong sự kiện (`EventData`) |
| **Factory Pattern** | Tạo action từ JSON hoặc YAML |
| **Strategy Pattern** | Cho các hành động: log, gửi HTTP, exec command... |
| **Observer Pattern** | Dispatcher → RuleEngine |
| **Composite Pattern** | Điều kiện phức tạp: AND / OR / NOT giữa các conditions |
| **CRTP / Template** | Cho plugin rule evaluator |
| **std::function / lambda** | Gán callback runtime |
| **std::optional** | Trạng thái chưa chắc chắn (timeout, missing value...) |
| **constexpr if / structured bindings** | Tối ưu hóa logic xử lý |

* * * * *

💡 **Ví dụ Rule bằng JSON** (đơn giản)
--------------------------------------

json

CopyEdit

`{
  "id": "r001",
  "condition": {
    "type": "and",
    "conditions": [
      { "field": "temp", "op": ">", "value": 30 },
      { "field": "humidity", "op": "<", "value": 70 }
    ]
  },
  "action": {
    "type": "exec",
    "command": "echo 'High Temp Low Humidity'"
  }
}`

* * * * *

✨ **Phức tạp hơn bạn có thể làm:**
----------------------------------

-   Hỗ trợ **hot reload rule** (dùng file watcher hoặc signal)

-   Hỗ trợ **plugin evaluator** bằng template CRTP

-   Xây dựng **mini-DSL** parser dùng `Boost.Spirit` hoặc `PEGTL`

-   Sử dụng `std::shared_mutex` + `std::atomic` cho thread-safe rules

-   Tối ưu bằng compile-time rule nếu biết trước rules

* * * * *

🎓 **Bạn sẽ luyện những gì:**
-----------------------------

| Kỹ năng | Mức độ luyện tập |
| --- | --- |
| Template & Meta-programming | ⭐⭐⭐⭐ |
| Design Pattern hiện đại | ⭐⭐⭐⭐ |
| Memory safety + ownership | ⭐⭐⭐⭐ |
| CMake Project + Testable design | ⭐⭐⭐⭐ |
| JSON-based config + DSL parser | ⭐⭐⭐ |
| High-performance architecture | ⭐⭐⭐⭐ |