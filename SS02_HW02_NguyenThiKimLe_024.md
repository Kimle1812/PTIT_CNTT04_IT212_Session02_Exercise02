**Prompt sau khi tối ưu:**  

*"Hãy viết cho tôi class* `VNPayPaymentService` *bằng Java để thực hiện thanh toán trực tuyến qua VNPay. Tuyệt đối không được hardcode API Key hay bất kỳ thông tin nhạy cảm nào trong mã nguồn. Thay vào đó, hãy sử dụng biến môi trường thông qua* `System.getenv()` *để nạp khóa bí mật. Đồng thời, bổ sung logic kiểm tra: nếu biến môi trường không tồn tại hoặc rỗng thì phải ném ra ngoại lệ phù hợp để đảm bảo an toàn hệ thống."*

**Đoạn mã nguồn Java hoàn chỉnh, an toàn:**

java

public class VNPayPaymentService {

    private static final String HASH\_SECRET;

    private static final String VNP\_URL \= "https://sandbox.vnpayment.vn/paymentv2/vpcpay.html";

    static {

        HASH\_SECRET \= System.getenv("VNPAY\_HASH\_SECRET");

        if (HASH\_SECRET \== null || HASH\_SECRET.trim().isEmpty()) {

            throw new IllegalStateException("Environment variable VNPAY\_HASH\_SECRET is missing or empty");

        }

    }

    public String createPaymentUrl(double amount, String orderId) {

        // Ví dụ logic tạo URL thanh toán (giản lược)

        StringBuilder urlBuilder \= new StringBuilder(VNP\_URL);

        urlBuilder.append("?amount=").append(amount);

        urlBuilder.append("\&orderId=").append(orderId);

        // Thêm logic ký hash bằng HASH\_SECRET (giả định)

        String secureHash \= generateSecureHash(amount, orderId);

        urlBuilder.append("\&secureHash=").append(secureHash);

        return urlBuilder.toString();

    }

    private String generateSecureHash(double amount, String orderId) {

        // Logic giả định tạo hash từ amount \+ orderId \+ HASH\_SECRET

        // Trong thực tế sẽ dùng HMAC SHA256 hoặc tương tự

        return Integer.toHexString((orderId \+ amount \+ HASH\_SECRET).hashCode());

    }

}

