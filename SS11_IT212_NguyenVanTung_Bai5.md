Input

* `orderAmount` (VNĐ)  
* `purchaseDate` (để xác định cuối tuần)  
* `customerTier` (NORMAL / VIP)

Output

* `loyaltyPoints` (int)  
* Log tính toán \+ kết quả kiểm thử

Luồng xử lý (ASCII)

START  
 |  
 v  
Nhận orderAmount  
 |  
 |-- amount \< 0 \--\> Throw IllegalArgumentException  
 |  
 v  
Base Point \= amount / 100000  
 |  
 v  
Nếu cuối tuần → x2  
 |  
 v  
Nếu VIP → \+20% sau cùng  
 |  
 v  
Làm tròn xuống → Trả kết quả  
END

### Workflow / Mega-Prompt

Đóng vai Senior Java Developer \+ QA Engineer.

Mục tiêu:  
Xây dựng tính năng Loyalty Points cho hệ thống TechShop đạt chuẩn production.

Business Rules:  
1\. Cứ mỗi 100.000 VNĐ \= 1 điểm.  
2\. Nếu mua vào Thứ 7 hoặc Chủ Nhật → nhân đôi tổng điểm.  
3\. Nếu khách hàng VIP → cộng thêm 20% trên tổng điểm sau ưu đãi cuối tuần.  
4\. Nếu orderAmount \< 0 → ném IllegalArgumentException.

Yêu cầu thực hiện:

Bước 1:  
Sinh class Java 17 tên LoyaltyPointCalculator.  
Phương thức:  
int calculatePoints(BigDecimal orderAmount, LocalDate purchaseDate, CustomerTier tier)

Bước 2:  
Thêm Javadoc đầy đủ cho class và method.  
Thêm comment giải thích các đoạn logic quan trọng.

Bước 3:  
Viết Unit Test bằng JUnit 5\.

Bao phủ test:  
\- Đơn hàng bình thường  
\- Đơn hàng cuối tuần  
\- VIP  
\- VIP \+ cuối tuần  
\- orderAmount \= 0  
\- orderAmount âm  
\- Giá trị biên 99.999 và 100.000

Ràng buộc:  
\- Dùng BigDecimal  
\- Clean Code  
\- Không hardcode  
\- Chỉ xuất code Java trong markdown

### Minh chứng chạy thực tế (Text Log mẫu)

Prompt → AI

Sinh tính năng Loyalty Points theo mô tả.

AI → Kết quả

public class LoyaltyPointCalculator {

   /\*\*  
    \* Tính điểm thưởng khách hàng.  
    \*/  
   public int calculatePoints(  
           BigDecimal orderAmount,  
           LocalDate purchaseDate,  
           CustomerTier tier) {

       if (orderAmount.compareTo(BigDecimal.ZERO) \< 0\) {  
           throw new IllegalArgumentException(  
                   "Order amount cannot be negative");  
       }

       int points \=  
               orderAmount.divide(  
                       BigDecimal.valueOf(100000),  
                       RoundingMode.DOWN)  
                       .intValue();

       DayOfWeek day \= purchaseDate.getDayOfWeek();

       if (day \== DayOfWeek.SATURDAY  
               || day \== DayOfWeek.SUNDAY) {  
           points \*= 2;  
       }

       if (tier \== CustomerTier.VIP) {  
           points \=  
                   (int) Math.floor(points \* 1.2);  
       }

       return points;  
   }  
}  
class LoyaltyPointCalculatorTest {

   private final LoyaltyPointCalculator calculator \=  
           new LoyaltyPointCalculator();

   @Test  
   void shouldCalculateNormalOrder() {  
       assertEquals(  
               5,  
               calculator.calculatePoints(  
                       BigDecimal.valueOf(500000),  
                       LocalDate.of(2026,7,1),  
                       CustomerTier.NORMAL  
               )  
       );  
   }

   @Test  
   void shouldDoubleWeekendPoints() {  
       assertEquals(  
               10,  
               calculator.calculatePoints(  
                       BigDecimal.valueOf(500000),  
                       LocalDate.of(2026,7,4),  
                       CustomerTier.NORMAL  
               )  
       );  
   }

   @Test  
   void shouldApplyVipBonus() {  
       assertEquals(  
               12,  
               calculator.calculatePoints(  
                       BigDecimal.valueOf(500000),  
                       LocalDate.of(2026,7,4),  
                       CustomerTier.VIP  
               )  
       );  
   }

   @Test  
   void shouldThrowWhenNegative() {  
       assertThrows(  
               IllegalArgumentException.class,  
               () \-\> calculator.calculatePoints(  
                       BigDecimal.valueOf(-1),  
                       LocalDate.now(),  
                       CustomerTier.NORMAL  
               )  
       );  
   }  
}  
