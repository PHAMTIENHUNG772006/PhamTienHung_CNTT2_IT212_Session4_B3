Đáp án lựa chọn: Phương án B

Đây là phương án tối ưu nhất vì đáp ứng đầy đủ các nguyên tắc của Chain-of-thought (CoT) và cấu trúc của một Prompt chất lượng cao, giúp AI suy luận đúng quy trình tính thuế, hạn chế lỗi logic, lỗi làm tròn số và sai ranh giới giữa các bậc thuế.

1. Tại sao chọn phương án B?
Đánh giá theo nguyên tắc Chain-of-thought (CoT)

CoT yêu cầu AI chia bài toán phức tạp thành các bước nhỏ rồi mới sinh lời giải.

Phương án B thực hiện đúng điều này.

Bước	Mục đích
Phân tích thu nhập tính thuế	Xác định đúng đầu vào trước khi tính
Liệt kê công thức từng bậc	Tránh cộng nhầm hoặc bỏ sót bậc
Dry-run bằng ví dụ cụ thể	Kiểm chứng thuật toán trước khi code
Sinh code cuối cùng	Code bám sát logic đã kiểm chứng

Nhờ vậy AI gần như không bỏ sót bước nào.

2. Đánh giá theo cấu trúc 5 thành phần của Prompt
Thành phần	Phương án B
Role	Đóng vai Java Developer + Chuyên gia tài chính
Task	Viết class tính thuế TNCN lũy tiến
Context	Đã mô tả đầy đủ nghiệp vụ tính thuế
Constraint	Java 17, BigDecimal, biểu thuế rõ ràng
Output Format	Phân tích → Dry-run → Sinh code

Đây là Prompt đầy đủ nhất trong ba phương án.

3. Điểm mạnh nổi bật của phương án B
Có Role rõ ràng giúp AI hiểu cả nghiệp vụ và kỹ thuật.
Chỉ rõ Java 17.
Yêu cầu dùng BigDecimal để tránh sai số của double.
Đưa đầy đủ các bậc thuế.
Có quy trình suy luận trước khi viết code.
Có bước Dry-run giúp kiểm chứng logic.
Hạn chế lỗi ở ranh giới các bậc thuế.
Giảm nguy cơ AI viết code sai ngay từ đầu.
4. Vì sao không chọn A?
Prompt A

"Hãy viết hàm Java tính thuế thu nhập cá nhân lũy tiến theo biểu thuế Việt Nam hiện hành. Hãy tối ưu nhất."

Nhược điểm
Không có Context.
Không có Role.
Không yêu cầu BigDecimal.
Không yêu cầu suy luận từng bước.
Không kiểm thử bằng ví dụ.
"Tối ưu nhất" là yêu cầu mơ hồ.
Nguy cơ

AI có thể:

dùng double
tính sai ranh giới bậc thuế
áp dụng nhầm biểu thuế
không trừ giảm trừ gia cảnh đúng

=> Độ chính xác không cao.

5. Vì sao không chọn C?
Prompt C

"Hãy đóng vai Senior Developer. Hãy viết một class Java tính thuế TNCN lũy tiến sử dụng Java Stream API song song để tính toán cực nhanh."

Nhược điểm

Sai trọng tâm bài toán.

Thuế TNCN là:

bài toán nghiệp vụ
nhiều điều kiện
ít dữ liệu

không phải bài toán xử lý Big Data.

Việc ép dùng:

Parallel Stream
tối ưu hiệu năng

không làm thuật toán đúng hơn.

Ngược lại còn có thể:

code khó đọc
khó bảo trì
tăng nguy cơ lỗi
hiệu năng không cải thiện đáng kể

=> Tối ưu sai mục tiêu.

6. Kết luận
Phương án	Đánh giá
A	Thiếu thông tin, AI dễ suy diễn và sinh lỗi logic.
B	✅ Tốt nhất: đầy đủ Role, Context, Constraint, CoT và Output Format; giúp AI suy luận đúng trước khi viết code.
C	Tập trung tối ưu hiệu năng thay vì tính đúng nghiệp vụ; dễ làm phức tạp lời giải.
7. Mã nguồn Java hoàn chỉnh
import java.math.BigDecimal;
import java.math.RoundingMode;

public class PersonalIncomeTaxCalculator {

    private static final BigDecimal PERSONAL_DEDUCTION =
            new BigDecimal("11000000");

    private static final BigDecimal DEPENDENT_DEDUCTION =
            new BigDecimal("4400000");

    private static final BigDecimal INSURANCE_RATE =
            new BigDecimal("0.105");

    private static final BigDecimal[] LIMITS = {
            new BigDecimal("5000000"),
            new BigDecimal("10000000"),
            new BigDecimal("18000000"),
            new BigDecimal("32000000"),
            new BigDecimal("52000000"),
            new BigDecimal("80000000")
    };

    private static final BigDecimal[] RATES = {
            new BigDecimal("0.05"),
            new BigDecimal("0.10"),
            new BigDecimal("0.15"),
            new BigDecimal("0.20"),
            new BigDecimal("0.25"),
            new BigDecimal("0.30"),
            new BigDecimal("0.35")
    };

    public static BigDecimal calculateTax(BigDecimal grossIncome,
                                          int dependents,
                                          boolean hasInsurance) {

        BigDecimal insurance = BigDecimal.ZERO;

        if (hasInsurance) {
            insurance = grossIncome.multiply(INSURANCE_RATE);
        }

        BigDecimal taxableIncome = grossIncome
                .subtract(PERSONAL_DEDUCTION)
                .subtract(DEPENDENT_DEDUCTION.multiply(BigDecimal.valueOf(dependents)))
                .subtract(insurance);

        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO;
        }

        return calculateProgressiveTax(taxableIncome)
                .setScale(0, RoundingMode.HALF_UP);
    }

    private static BigDecimal calculateProgressiveTax(BigDecimal income) {

        BigDecimal tax = BigDecimal.ZERO;
        BigDecimal previousLimit = BigDecimal.ZERO;

        for (int i = 0; i < LIMITS.length; i++) {

            if (income.compareTo(previousLimit) <= 0) {
                break;
            }

            BigDecimal taxablePart =
                    income.min(LIMITS[i]).subtract(previousLimit);

            tax = tax.add(taxablePart.multiply(RATES[i]));

            previousLimit = LIMITS[i];
        }

        if (income.compareTo(LIMITS[LIMITS.length - 1]) > 0) {

            BigDecimal remaining =
                    income.subtract(LIMITS[LIMITS.length - 1]);

            tax = tax.add(
                    remaining.multiply(RATES[RATES.length - 1])
            );
        }

        return tax;
    }

    public static void main(String[] args) {

        BigDecimal grossIncome = new BigDecimal("30000000");

        BigDecimal tax = calculateTax(
                grossIncome,
                1,
                false
        );

        System.out.println("Thuế TNCN phải nộp: " + tax + " VND");
    }
}
