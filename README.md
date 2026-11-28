# Ngôn ngữ lập trình Lumen (Lumen Programming Language) - v1.2.0

**Lumen** là một ngôn ngữ lập trình kịch bản thông dịch (interpreted scripting language), Turing-complete, được thiết kế với cú pháp hiện đại, thanh lịch và trực quan. Trình thông dịch (interpreter) được hiện thực hoàn toàn bằng **C++17** chuẩn (chỉ sử dụng C++ Standard Library, không phụ thuộc bất kỳ thư viện bên ngoài nào).

---

## 1. Thiết kế cú pháp cốt lõi

Lumen được thiết kế để khác biệt rõ rệt so với các ngôn ngữ họ C/C++, Java hay JavaScript:
- **KHÔNG sử dụng cặp ngoặc `{}`** cho khối lệnh (block).
- **KHÔNG sử dụng dấu chấm phẩy `;`** để kết thúc câu lệnh (dùng xuống dòng tự nhiên).
- **Quy tắc kết thúc khối (Block Termination)**: Lumen sử dụng tường minh từ khóa **`end`** để đóng các khối lệnh (`if`, `while`, `for`, `fn`, `try`). Cách tiếp cận này giúp mã nguồn rõ ràng, tránh các lỗi thụt đầu dòng (indentation tab vs space) và hoạt động cực kỳ mượt mà trong chế độ dòng lệnh tương tác REPL.

### Chú thích (Comments)
- Chú thích một dòng: bắt đầu bằng ký tự `#` hoặc `//`
  ```lumen
  # Đây là chú thích một dòng
  let x = 100
  ```
- Chú thích nhiều dòng: đóng mở bằng `###` hoặc `/* ... */`
  ```lumen
  ###
  Đây là chú thích nhiều dòng trong Lumen.
  Nội dung bên trong được bỏ qua hoàn toàn bởi Lexer.
  ###
  ```

---

## 2. Hệ thống kiểu dữ liệu & Giá trị

Lumen hỗ trợ các kiểu dữ liệu nguyên bản:
1. **`int`**: Số nguyên 64-bit có dấu (`int64_t`). Ví dụ: `42`, `-10`, `0`.
2. **`float`**: Số thực dấu phẩy động độ chính xác kép (`double`). Ví dụ: `3.14159`, `-0.5`, `1.0e-3`.
3. **`string`**: Chuỗi ký tự UTF-8, hỗ trợ các ký tự thoát (`\n`, `\t`, `\"`, `\\`).
4. **`bool`**: Giá trị logic `true` hoặc `false`.
5. **`null`**: Đại diện cho giá trị rỗng / không xác định (`null`).
6. **`array`**: Mảng động (0-indexed), hỗ trợ chỉ mục âm, có thể chứa nhiều kiểu dữ liệu hỗn hợp: `[1, "hai", 3.0, true]`.
7. **`map`** *(Mới v1.1)*: Kiểu dữ liệu bảng băm ánh xạ Key-Value / Object, hỗ trợ truy cập dạng ngoặc vuông `map["key"]` và dạng dấu chấm `map.key`.
8. **`function`**: Hàm là đối tượng hạng nhất (First-Class Citizen), hỗ trợ hàm ẩn danh (lambda) và bao đóng từ vựng (lexical closure).

---

## 3. Cú pháp & Tính năng ngôn ngữ

### 3.1. Khai báo biến & Gán giá trị
```lumen
let x = 10
let name = "Lumen"
let arr = [1, 2, 3]

# Gán lại giá trị
x = 25
arr[0] = 99
```

### 3.2. Bảng ánh xạ / Đối tượng (Map & Dot-Notation) *(Mới v1.1)*
```lumen
let user = {
    name: "Alex",
    age: 28,
    active: true
}

# Truy cập và gán bằng dot syntax hoặc index syntax
print(user.name)       # "Alex"
user.city = "Hà Nội"   # Thêm thuộc tính mới
user["salary"] = 2500  # Gán qua chỉ mục

# Duyệt qua các key của Map
for k in user do
    print(k, "=>", user[k])
end
```

### 3.3. Xử lý ngoại lệ (Try / Catch & Throw) *(Mới v1.1)*
Lumen cho phép bắt và phục hồi các lỗi runtime thay vì làm crash chương trình:
```lumen
try
    let res = 100 / 0
catch err
    print("Bắt được lỗi an toàn:", err)
end

# Ném lỗi tùy biến trong logic nghiệp vụ
fn check_score(s)
    if s < 0 or s > 100 then
        throw "Điểm số không hợp lệ: " + str(s)
    end
    return "Hợp lệ"
end
```

### 3.4. Hệ thống Module & Nạp tệp (Import) *(Mới v1.1)*
Chia nhỏ chương trình thành các file thư viện dùng chung:
```lumen
import "examples/13_modules_import/math_utils.lum"

let area = circle_area(10)
print("Diện tích:", area)
```

### 3.5. Vòng lặp
- **Vòng lặp `while`**:
  ```lumen
  let i = 1
  while i <= 5 do
      print("i =", i)
      i = i + 1
  end
  ```
- **Vòng lặp `for .. in`**:
  ```lumen
  for fruit in ["Táo", "Cam", "Chuối"] do
      print("Trái cây:", fruit)
  end

  for n in range(1, 10, 2) do
      print("Số lẻ:", n)
  end
  ```
- Hỗ trợ `break` và `continue`.

### 3.6. Hàm, Đệ quy & Closures
```lumen
fn make_counter(start)
    let count = start
    return fn()
        count = count + 1
        return count
    end
end

let c = make_counter(10)
print(c()) # 11
print(c()) # 12
```

### 3.7. Thư viện tích hợp sẵn (Built-in Functions)
- **I/O & Tệp tin**: `print(...)`, `input([prompt])`, `read_file(path)`, `write_file(path, content)`, `append_file(path, content)`
- **Tập hợp & Map**: `len(obj)`, `push(arr, val)`, `pop(arr)`, `range(start, stop[, step])`, `keys(map)`, `values(map)`, `has(container, key)`
- **Xử lý chuỗi**: `split(str, delim)`, `join(arr, delim)`, `trim(str)`, `upper(str)`, `lower(str)`, `replace(str, from, to)`
- **Toán học & Tiện ích**: `abs(x)`, `sqrt(x)`, `floor(x)`, `ceil(x)`, `min(a, b)`, `max(a, b)`, `pow(a, b)`, `clock()`, `type(val)`, `str(val)`, `int(val)`, `float(val)`, `assert(cond [, msg])`

### 3.9. Khối `{}` và `for` kiểu C (mới)

Cú pháp khối mới dùng `{ ... }` thay cho `then/do ... end` (cú pháp cũ vẫn tương thích):

```lumen
if x > 0 {
    println("positive")
} else {
    println("non-positive")
}

while i < 3 {
    i++
}

for (let i = 0; i < 3; i++) {
    println(i)
}

fn add(a, b) {
    return a + b
}

try {
    risky()
} catch (e) {
    println(e.kind)
} finally {
    cleanup()
}

match value {
    1: println("one")
    2, 3: println("small")
    else: println("other")
}
```

### 3.8. Cú pháp và tính năng mới trong v1.2

**Tham số mặc định, variadic, `++`/`--`:**
```lumen
fn add(a, b = 10)
    return a + b
end
print(add(1))       # 11

fn total(...items)
    let s = 0
    for x in items do
        s += x
    end
    return s
end
print(total(1, 2, 3))  # 6

let n = 1
n++                # tương đương n += 1
```

**Toán tử bitwise và luỹ thừa:**
```lumen
print(6 & 3, 6 | 3, 6 ^ 3, 6 << 1, 6 >> 1, ~6)
print(2 ** 10)
```

**`match`:**
```lumen
match score do
    10 then print("tuyệt vời")
    8, 9 then print("giỏi")
    else print("cần cố thêm")
end
```
`_` đóng vai trò pattern wildcard; `else` là nhánh mặc định. Có thể viết `else if` thay cho `elif`.

**Lỗi có cấu trúc, `finally`, rethrow:**
```lumen
try
    read_file("/nope")
catch err
    print(err.kind, err.message, err.line, err.col)
    # throw (không đối số) để ném lại lỗi hiện tại
finally
    print("luôn chạy")
end
```
`throw <giá trị>` tạo `UserError`; giá trị kiểu `error` (từ biến catch) giữ nguyên `kind`.

**Import namespaced:**
```lumen
import "examples/13_modules_import/math_utils.lum" as math
print(math.circle_area(2))

from "examples/13_modules_import/math_utils.lum" import circle_area
print(circle_area(2))
```
Import thường vẫn hợp nhất tên vào scope hiện tại; module được cache và phát hiện import vòng tròn.

**Kế thừa class đơn:**
```lumen
class Animal
    fn speak()
        return "..."
    end
end
class Dog < Animal
    fn speak()
        return "woof"
    end
end
```
Method của lớp cha được kế thừa; method cùng tên ở lớp con được ưu tiên.

**Unicode nhất quán:** `len`, `s[i]`, `slice`, `for c in s`, `split(s, "")`, `ord`, `chr` đều theo code point; escape `\uXXXX` (kể cả surrogate pair) và `\xNN` hoạt động trong chuỗi; lexer bỏ qua BOM.

---

## 4. Các giải pháp An toàn & Nâng cấp Kỹ thuật trong v1.1

1. **Chống tràn ngăn xếp C++ (Call Stack Overflow Protection)**:
   - Giới hạn độ sâu ngăn xếp cuộc gọi hàm đệ quy (`MAX_CALL_DEPTH = 1000`).
   - Khi vượt quá giới hạn, ném `StackOverflowError` an toàn có thể bắt được bằng `try ... catch` trong Lumen, ngăn chặn hoàn toàn việc OS bắn lỗi `SIGSEGV` (Segmentation fault).
2. **Loại bỏ nguy cơ rò rỉ bộ nhớ chu kỳ (Cyclic Reference in Closures)**:
   - Tối ưu hóa việc liên kết tên hàm đệ quy trong `call_function`: chỉ thiết lập liên kết nội bộ khi hàm chưa tồn tại trong closure cha, loại bỏ chuỗi tham chiếu vòng kín `std::shared_ptr`.
3. **Mở rộng Pipeline AST & Lexer**:
   - Thêm các node AST: `MapExpr`, `TryCatchStmt`, `ThrowStmt`, `ImportStmt`.
   - Tokenizer tự động hỗ trợ nhóm dấu ngoặc `{ ... }` cho Map literals mà không làm ảnh hưởng đến nguyên tắc thiết kế không dùng `{}` cho block code.
4. **Hệ thống theo dõi mã nguồn và trỏ lỗi trực quan (Caret ^)**:
   - Tự động hiển thị chính xác dòng mã nguồn và dấu `^` tại cột gây lỗi cho tất cả các loại lỗi runtime và syntax.

---

## 5. Cấu trúc thư mục dự án

```
lumen/
├── CMakeLists.txt          # Cấu hình build CMake
├── Makefile                # Cấu hình build chuẩn
├── README.md               # Tài liệu chi tiết
├── include/                # Header files C++17
│   ├── ast.hpp             # AST Nodes (bổ sung Map, TryCatch, Throw, Import)
│   ├── environment.hpp     # Scope chain, tra cứu biến và closure
│   ├── error.hpp           # LumenError (bổ sung StackOverflow, UserError, IOError)
│   ├── interpreter.hpp     # Interpreter (CallStack guard, Builtins mở rộng)
│   ├── lexer.hpp           # Tokenizer
│   ├── parser.hpp          # Recursive Descent Parser
│   ├── token.hpp           # TokenType & Token
│   └── value.hpp           # LumenValue (bổ sung Map type)
├── src/                    # Triển khai C++17
│   ├── ast.cpp
│   ├── interpreter.cpp
│   ├── lexer.cpp
│   ├── main.cpp            # Entry point & REPL
│   ├── parser.cpp
│   ├── token.cpp
│   └── value.cpp
├── lib/                    # THƯ VIỆN CHUẨN VIẾT BẰNG CHÍNH LUMEN (Self-Hosted Stdlib)
│   ├── lumath.lum          # Toán học: PI, E, gcd, lcm, factorial, is_prime, sin, cos, sum, mean
│   ├── lustr.lum           # Chuỗi: pad_left, pad_right, starts_with, ends_with, count, capitalize
│   ├── lucollect.lum       # Tập hợp: map, filter, reduce, find, chunk, flatten, zip, unique, sort (merge sort)
│   ├── lutest.lum          # Khung kiểm thử Unit Test: describe, it, assert_eq, assert_true, test_summary
│   └── luregex.lum         # Regex thuần Lumen: re_test, re_search, re_replace, re_split...
├── bin/
│   └── lumen               # Binary thực thi của trình thông dịch
├── examples/               # Bộ test kiểm thử toàn diện (01–23)
│   ├── 01_hello.lum ... 15_standard_library_demo.lum
│   ├── 16_unicode_and_escapes.lum
│   ├── 17_bitwise_and_power.lum
│   ├── 18_slice_and_format.lum ... 23_oop.lum
│   └── 13_modules_import/{math_utils.lum,main.lum}
├── tests/
│   ├── expected/           # Output chuẩn của các example có output ổn định
│   └── regression.lum      # Test hồi quy cho các lỗi đã sửa
└── lumen_dist/             # Bản đóng gói: binary + lib + examples + README
```

---

## 6. Hướng dẫn Biên dịch & Chạy

### 6.1. Biên dịch
```bash
cd projects/lumen
make -j4
```

### 6.2. Chạy test
```bash
make test
```
`make test` chạy tất cả example, so sánh output với `tests/expected/` (khi có) và chạy `tests/regression.lum`. Ngoài ra có thể chạy riêng: `./bin/lumen tests/regression.lum`.

### 6.3. Chạy một file và REPL
```bash
./bin/lumen examples/18_slice_and_format.lum
./bin/lumen
```

REPL hỗ trợ `help`, `clear`, `exit` và `quit`.

---

## 7. Hướng dẫn sử dụng đầy đủ (v1.2 hiện có)

### 7.1. Giá trị, biến và biểu diễn khi in

Khai báo dùng `let`; gán lại không cần `let`. Câu lệnh kết thúc bằng xuống dòng.

```lumen
let age = 16
age += 1
let user = {name: "Linh", active: true}
let scores = [8, 9, 10]
print(age, user.name, scores)
# 17 Linh [8, 9, 10]
```

`print(...)` và `str(value)` dùng các biểu diễn chuẩn: số thực nguyên vẫn có `.0`, boolean là `true`/`false`, null là `null`; chuỗi top-level không có dấu ngoặc kép, nhưng chuỗi lồng trong array/map có dấu ngoặc kép. Hàm in thành `<function>`.

```lumen
print(3.0, null, "hi", [1, "a"], {a: 1, b: "x"})
# 3.0 null hi [1, "a"] {a: 1, b: "x"}
```

### 7.2. Toán tử và biểu thức

| Nhóm | Toán tử |
| --- | --- |
| Số học | `+`, `-`, `*`, `/`, `%`, `**`, unary `+`/`-` |
| So sánh | `==`, `!=`, `<`, `<=`, `>`, `>=` (có thể xâu chuỗi: `1 < 2 < 3`) |
| Logic (short-circuit) | `and`, `or`, `not` |
| Bitwise | `&`, `\\|`, `^`, `~`, `<<`, `>>` (chỉ dùng với `int`) |
| Gán | `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `**=`, `&=`, `\\|=`, `^=`, `<<=`, `>>=` |
| Tăng/giảm | `x++`, `x--`, `++x`, `--x` |
| Containment | `x in collection`, `x not in collection` |

`+` cũng nối chuỗi khi một trong hai toán hạng là chuỗi, và nối hai array. Compound assignment hoạt động với biến, phần tử array và thuộc tính map; target/index chỉ được đánh giá một lần.

**Type annotation (tùy chọn, kiểm tra runtime):**
```lumen
let x: int = 5
fn add(a: int, b: int) -> int
    return a + b
end
```

Lưu ý: `int / int` trả `int` khi chia hết, ngược lại trả `float` (ví dụ `6 / 2 == 3`, `7 / 2 == 3.5`). `%` trên số nguyên theo quy ước C (`-7 % 2 == -1`). Tràn số nguyên báo `OverflowError`.

```lumen
let title = "Lum"
title += "en"
let xs = [1, 2]
xs += [3]
xs[0] += 9
let profile = {points: 10}
profile.points += 5
```

Biểu thức điều kiện có cú pháp `giá_trị_đúng if điều_kiện else giá_trị_sai`; nhánh không chọn sẽ không được đánh giá. Có thể lồng ở nhánh `else`.

```lumen
let fee = 0 if user.active else 5000
let label = "A" if age >= 18 else "B" if age >= 13 else "C"
```

`in` dùng so sánh sâu cho array, kiểm tra chuỗi con cho string và kiểm tra key cho map:

```lumen
print([1, 2] in [[1, 2], [3]])
print("ell" in "hello")
print("name" in user)
```

### 7.3. Luồng điều khiển, hàm và lỗi

```lumen
if score >= 8 then
    print("good")
elif score >= 5 then
    print("pass")
else
    print("retry")
end

while i < 10 do
    i += 1
end

for item in ["a", "b"] do
    print(item)
end

fn add(a, b)
    return a + b
end

try
    print(10 / 0)
catch err
    print("Lỗi:", err)
end
```

Hỗ trợ `return`, `break`, `continue`, hàm ẩn danh `fn(args) ... end`, closure, đệ quy, default parameter, variadic và `match`. `try` có thể có `finally`; `catch err` nhận error object với `kind`, `message`, `line`, `col`; `throw` trần để ném lại. Giới hạn đệ quy là 1000 lời gọi, giới hạn lồng biểu thức/JSON là 2000/256 để tránh crash interpreter. `break`/`continue` chỉ hợp lệ trong vòng lặp của chính hàm hiện tại.

### 7.4. Tài liệu built-in

| Nhóm | Hàm | Mô tả / ví dụ |
| --- | --- | --- |
| Console | `print(...values)` | In các giá trị, cách nhau một khoảng trắng, **không xuống hàng**. |
| Console | `println(...values)` | In các giá trị rồi xuống hàng. |
| Console | `input([prompt])` | Đọc một dòng từ stdin; EOF trả `null`. |
| Kiểu | `type(v)` | `int`, `float`, `string`, `bool`, `null`, `array`, `map`, `function`, `native_function`, `class`, `instance`, `error`. |
| Kiểu | `str(v)`, `repr(v)`, `int(v)`, `float(v)`, `bool(v)` | Chuyển kiểu; `int`/`float` yêu cầu chuỗi hợp lệ toàn phần và báo `OverflowError` nếu vượt phạm vi. |
| Collection | `len(v)` | Độ dài string (Unicode code point), array hoặc map. |
| Collection | `push(arr, v)`, `pop(arr)` | Thêm cuối (mutate) / lấy phần tử cuối. |
| Collection | `range(stop)`, `range(start, stop[, step])` | Sinh array số nguyên; `step` không được bằng 0. |
| Collection | `keys(map)`, `values(map)` | Trả array key/value. |
| Collection | `has(container, key)` | Kiểm tra key map, phần tử array hoặc chuỗi con. |
| Collection | `slice(v, start, stop)` | Cắt array/string, index âm kiểu Python, clamp biên, không mutate. |
| String | `split(s[, delimiter])`, `join(arr[, delimiter])` | Tách/nối chuỗi. Không có delimiter → tách theo khoảng trắng; delimiter rỗng → tách theo code point. |
| String | `trim(s)`, `upper(s)`, `lower(s)`, `replace(s, from, to)` | Xử lý chuỗi. `upper/lower` hỗ trợ ASCII, Latin-1 và tiếng Việt. |
| Unicode | `ord(ch)`, `chr(code)` | Chuyển Unicode character ↔ code point UTF-8. `ord` cần đúng một character; `chr` nhận 0..`0x10FFFF`, không nhận surrogate. |
| Format | `format(template, ...args)` | `{}`, `{N}`, `{{`, `}}`, `{:d}`, `{:Nd}`, `{:0Nd}`, `{:f}`, `{:.Nf}`, `{:s}`, `{:x}`, `{:o}`, `{:b}`. |
| Math | `abs`, `sqrt`, `floor`, `ceil`, `round`, `trunc`, `min`, `max`, `pow`, `fmod`, `sin`, `cos`, `tan`, `exp`, `log`, `log10`, `log2`, `hypot`, `atan2` | Toán học; tràn số nguyên báo `OverflowError`. |
| Utility | `clock()`, `time()`, `sleep(seconds)` | Thời gian monotonic / epoch / ngủ. |
| Utility | `argv()`, `argc()`, `getenv(name)`, `setenv(name, value)`, `exit([code])` | Tham số dòng lệnh và môi trường. |
| Native | `has_cpp()`, `cpp_compile(code[, path])`, `cpp_run(code[, args...])`, `run_binary(path[, args...])` | Chạy C++/binary. Yêu cầu `--allow-exec` (hoặc `LUMEN_ALLOW_EXEC=1`). `cpp_*` báo lỗi nếu hệ thống không có `clang++`/`g++`. Trả map `{stdout, stderr, exit_code, code}` — `exit_code == 0` là thành công; lỗi biên dịch nằm ở `stderr`. |
| Network | `http_get(url)`, `http_post(url, body)`, `http_request(method, url[, body])` | HTTP/1.1 client qua BSD socket; hỗ trợ cả `http://` và `https://` (OpenSSL, xác thực CA hệ thống). Trả nội dung body, tự decode chunked. |
| UI | `html_view(html_string)`, `html_export(path, html_string)` | `html_view()` in ra khung `LUMEN_HTML_VIEW_START…END` mà AntiGem có thể hiển thị dưới dạng `html_app`; `html_export()` lưu ra file. |
| Utility | `assert(condition[, message])` | Ném `AssertionError` khi điều kiện false. |
| File | `read_file(path)`, `write_file(path, content)`, `append_file(path, content)` | Đọc/ghi/nối file. Hàm ghi hiện trả `true`. |
| File | `file_exists(path)`, `read_lines(path)`, `file_size(path)` | Kiểm tra tồn tại, đọc từng dòng, lấy byte size. |
| File | `file_delete(path)`, `rename(from,to)`, `copy(from,to)`, `dir_list(path)`, `dir_create(path)`, `dir_delete(path)` | Xóa/đổi tên/sao chép file; liệt kê/tạo/xóa đệ quy thư mục. |
| Path | `path_join(parts)`, `cwd()` | `parts` là array các string; lấy thư mục làm việc hiện tại. |
| JSON | `json_parse(s)`, `json_stringify(v[, indent])` | Parse JSON (có `\uXXXX`, surrogate pair) sang Lumen value; stringify sang JSON với escape điều khiển và float round-trip. |

Ví dụ format:

```lumen
print(format("Hi {}, {:.2f}", "Bob", 3.14159)) # Hi Bob, 3.14
print(format("{:05d}", 42))                    # 00042
```

Lỗi runtime có tên loại (`TypeError`, `ValueError`, `IndexError`, `OverflowError`, `IOError`...) cùng line/column và caret (căn chỉnh theo code point UTF-8). Có thể bắt bằng `try ... catch err ... [finally ...] end`; biến `err` là error object với `kind`, `message`, `line`, `col`, `stack` ( chuỗi stack trace ), in ra chính message. Các key map được lưu có kiểu (`1`, `1.0`, `"1"`, `true`, `null` là các key khác nhau) và in/JSON theo thứ tự ổn định.

### 7.5. Module và thư viện chuẩn

`import` mặc định nạp file và đưa các khai báo vào scope hiện tại; module được cache theo đường dẫn chuẩn hoá và import vòng tròn báo `ImportError`. Có thể dùng namespace hoặc import chọn lọc:

```lumen
import "lumath"
print(factorial(5))

import "examples/13_modules_import/math_utils.lum"
print(circle_area(5))

import "lumath" as m
print(m.factorial(5))

from "lustr" import upper_first
print(upper_first("lumen"))
```

Interpreter tìm module theo thư mục file đang chạy, thư mục hiện hành, `LUMEN_PATH`, `~/.lumen/lib`, `$PREFIX/share/lumen/lib` và `lib/` cạnh thư mục làm việc. Các thư viện kèm theo là `lumath`, `lustr`, `lucollect`, `lutest`, `luregex` và `luds`.

### 7.6. Lập trình hướng đối tượng (OOP)

Khai báo class bằng `class ... end`. `init(...)` là constructor tùy chọn. Tạo object bằng cách gọi tên class; field và method dùng dot notation. Trong method, `self` là instance hiện tại.

```lumen
class Counter
    fn init(start)
        self.value = start
    end

    fn increment()
        self.value += 1
        return self.value
    end
end

let counter = Counter(10)
print(counter.increment()) # 11
print(counter.value)       # 11
```

Field chưa tồn tại đọc ra `null`; có thể tạo bằng gán `self.field = value` (hoặc `this.field = value`).

### Cú pháp OOP kiểu Java (v1.2)

```lumen
class Animal
    public fn init(name)
        this.name = name
    end
    public fn speak()
        return this.name + " speaks"
    end
end

class Dog extends Animal
    public fn init(name)
        super(name)              # gọi constructor lớp cha
    end
    public fn speak()
        return super.speak() + " woof"   # gọi method lớp cha
    end
    public static fn info()
        return "Dog"
    end
end

let d = Dog("Rex")
println(d.speak())       # Rex speaks woof
println(Dog.info())      # Dog
```

- Modifier: `public`, `private`, `protected`, `static` (trước `fn`). **`private` được enforce**: chỉ gọi được từ method cùng class; gọi từ ngoà
