# Phân tích và thiết kế: đọc phiếu nhập kho và bảng test báo lỗi

## 1. Input / Output

| Hàm | Đầu vào | Kết quả bình thường | Xử lý các bẫy |
|---|---|---|---|
| `parse_line(line)` | Một dòng dạng chuỗi `mã;số lượng;đơn giá`. | Tuple `(mã_đã_chuẩn_hóa, số_lượng, đơn_giá)`; bỏ khoảng trắng hai đầu từng cột và chuyển mã thành chữ hoa. | Báo đúng `ValueError` đầu tiên theo thứ tự năm kiểm tra. Vì vậy `AB1;x;y` báo lỗi mã; `-3` và `2.5` báo lỗi số nguyên; `000` chuyển thành 0 rồi báo số lượng phải lớn hơn 0. Dòng rỗng lỗi số cột, còn `SP01;5;` lỗi đơn giá. |
| `read_receipt(lines)` | Iterable các dòng phiếu. | Tuple gồm list các mặt hàng hợp lệ và list thông báo lỗi có số dòng bắt đầu từ 1. | Một dòng sai chỉ thêm lỗi tương ứng rồi tiếp tục dòng sau. Dòng hợp lệ có khoảng trắng/chữ thường vẫn được chuẩn hóa; dòng rỗng được ghi lỗi ở đúng vị trí. |
| `check_error_table(cases)` | List các cặp `(dòng_phiếu, lời_báo_chờ_đợi)`. | List số thứ tự (từ 1) các dòng bảng không đạt. | Dòng hợp lệ trong bảng lỗi không đạt; dòng sai nhưng lời báo khác toàn câu cũng không đạt. Dòng sai nhiều mục được so theo lỗi đầu tiên, giúp bắt lỗi kiểm tra sai thứ tự. |
| `coverage(cases)` | Cùng dạng bảng lỗi. | Dict đủ năm chuỗi trong `MESSAGES`, mỗi giá trị là số dòng chờ chuỗi đó. | Lời báo lạ không được tính vào năm nhóm; bảng rỗng vẫn trả đủ năm khóa với giá trị 0. |

Trong trường hợp thường, `parse_line` trả tuple đã chuẩn hóa, `read_receipt` gom tuple và lỗi, `check_error_table` kiểm tra lời báo thực tế với lời báo dự kiến, còn `coverage` đếm số ca cho từng loại lỗi. Bẫy 1 được giải quyết bằng thứ tự kiểm tra cố định; Bẫy 2 bằng `strip()` và `upper()`; Bẫy 3 bằng kiểm tra chuỗi chữ số rồi mới đổi sang `int`; Bẫy 4 bằng kiểm tra số cột trước và cho phép đơn giá 0; Bẫy 5 bằng so sánh nguyên văn thông báo và đánh dấu dòng hợp lệ là không đạt.

## 2. Giải thuật `parse_line` và lưu đồ

- **B1:** Tách chuỗi theo `;`. Nếu số cột khác 3, báo `MESSAGES[0]`.
- **B2:** Bỏ khoảng trắng đầu/cuối của ba cột, đổi mã sang chữ hoa. Nếu mã không dài 4 ký tự, không bắt đầu bằng `SP`, hoặc hai ký tự cuối không phải chữ số thập phân, báo `MESSAGES[1]`.
- **B3:** Kiểm tra số lượng bằng `isdecimal()`. Nếu sai, báo `MESSAGES[2]`. Phương thức này loại dấu trừ, dấu chấm và chuỗi rỗng; nó cũng tránh nhận vài ký tự `isdigit()` coi là số nhưng `int()` không chuyển được.
- **B4:** Đổi số lượng sang `int`. Nếu bằng 0, báo `MESSAGES[3]`.
- **B5:** Kiểm tra đơn giá bằng `isdecimal()`. Nếu sai, báo `MESSAGES[4]`; nếu đúng thì chuyển thành `int` và trả tuple.

```mermaid
flowchart TD
    A[Nhận line] --> B[Tách theo dấu chấm phẩy]
    B --> C{1. Có đúng 3 cột?}
    C -- Không --> E0[ValueError: dòng phải có 3 cột]
    C -- Có --> D[Strip các cột, upper mã]
    D --> E{2. Mã SP và đúng 2 chữ số?}
    E -- Không --> E1[ValueError: mã hàng không hợp lệ]
    E -- Có --> F{3. Số lượng chỉ gồm chữ số?}
    F -- Không --> E2[ValueError: số lượng phải là số nguyên]
    F -- Có --> G[Chuyển số lượng sang int]
    G --> H{4. Số lượng lớn hơn 0?}
    H -- Không --> E3[ValueError: số lượng phải lớn hơn 0]
    H -- Có --> I{5. Đơn giá chỉ gồm chữ số?}
    I -- Không --> E4[ValueError: đơn giá phải là số nguyên]
    I -- Có --> J[Trả mã, số lượng, đơn giá]
```

## 3. Thiết kế bảng `ERROR_CASES`

Bảng có 12 dòng: số lần chờ từng lời báo lần lượt là 3, 3, 2, 2, 2; do đó `sorted(coverage(ERROR_CASES).values())` là `[2, 2, 2, 3, 3]`. Mỗi dòng có nội dung khác nhau. Ở các dòng có nhiều lỗi, lời báo được chọn là lỗi đứng trước trong thứ tự kiểm tra.

| Dòng phiếu | Kiểu sai | Lời báo chờ đợi | Vì sao các kiểm tra trước không báo |
|---|---|---|---|
| `SP01;5` | Thiếu cột đơn giá. | `dòng phải có 3 cột` | Đây là kiểm tra đầu tiên; dòng chỉ có 2 cột. |
| `SP01;5;20;x` | Thừa cột. | `dòng phải có 3 cột` | Đây là kiểm tra đầu tiên; dòng có 4 cột. |
| chuỗi rỗng | Dòng trống, chỉ có 1 cột. | `dòng phải có 3 cột` | Đây là kiểm tra đầu tiên; chưa kiểm tra mã hay số. |
| `SP1;5;20` | Mã thiếu một chữ số. | `mã hàng không hợp lệ` | Đủ 3 cột nên B1 qua; mã sai ở B2. |
| `AB01;5;20` | Tiền tố mã sai. | `mã hàng không hợp lệ` | Đủ 3 cột nên B1 qua; mã sai ở B2. |
| `AB01;năm;20` | Sai cả tiền tố mã và số lượng. | `mã hàng không hợp lệ` | Đủ 3 cột; B2 phải bắt mã trước khi B3 xem số lượng. |
| `SP01;-3;20` | Số lượng có dấu trừ. | `số lượng phải là số nguyên` | Số cột và mã hợp lệ; `-3` không phải toàn chữ số. |
| `SP01;2.5;20` | Số lượng có dấu thập phân. | `số lượng phải là số nguyên` | Số cột và mã hợp lệ; `2.5` không phải toàn chữ số. |
| `SP01;0;20` | Số lượng bằng 0. | `số lượng phải lớn hơn 0` | `0` là số nguyên hợp lệ, nên qua B3 rồi bị B4 bắt. |
| `SP01;000;20` | Số 0 có thêm số 0 ở đầu. | `số lượng phải lớn hơn 0` | `000` là chuỗi chữ số và đổi thành số nguyên 0; B4 bắt lỗi. |
| `SP01;5;x` | Đơn giá chứa chữ. | `đơn giá phải là số nguyên` | Số cột, mã, số lượng dương đều hợp lệ; lỗi nằm ở B5. |
| `SP01;5;` | Đơn giá rỗng. | `đơn giá phải là số nguyên` | Có đủ 3 cột; các kiểm tra B2–B4 qua, chuỗi đơn giá rỗng không phải số. |

## 4. Ba dòng của bảng viết bằng pytest

```python
import re
import pytest
from dong_nhap_kho import parse_line

@pytest.mark.parametrize("line, expected_message", [
    ("SP01;5", "dòng phải có 3 cột"),
    ("AB01;năm;20", "mã hàng không hợp lệ"),
    ("SP01;5;", "đơn giá phải là số nguyên"),
])
def test_parse_line_bao_dung_loi(line, expected_message):
    with pytest.raises(ValueError, match=f"^{re.escape(expected_message)}$"):
        parse_line(line)
```

`pytest.raises(ValueError, ...)` chỉ chấp nhận đúng loại lỗi đã hẹn. `match` là biểu thức chính quy tìm chuỗi con, nên thêm `^` và `$` cùng `re.escape` để kiểm tra toàn bộ lời báo. Không dùng `pytest.raises(Exception)`: lỗi gõ sai tên gây `NameError`, hoặc lỗi chỉ số gây `IndexError`, cũng là `Exception` và có thể làm test đạt nhầm dù hàm không báo đúng `ValueError`.

## 5. Một bản viết sai thứ tự kiểm tra và dòng bắt được nó

Một bản sai có thể kiểm tra số lượng trước mã hàng:

```python
if not quantity_text.isdecimal():
    raise ValueError(MESSAGES[2])
if not valid_code(code):
    raise ValueError(MESSAGES[1])
```

Dòng thứ 6 của `ERROR_CASES`, `AB01;năm;20`, có cả mã sai và số lượng sai. Theo đặc tả, mã phải được kiểm tra trước nên lời báo đúng là `mã hàng không hợp lệ`. Bản đảo thứ tự sẽ báo `số lượng phải là số nguyên`; `check_error_table` so sánh toàn câu và đánh dấu dòng 6 không đạt.
