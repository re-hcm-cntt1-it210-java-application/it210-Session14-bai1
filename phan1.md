Trace code hiện tại
public void processPayment(Long orderId, Long walletId, double totalAmount) {
Session session = HibernateUtils.getSessionFactory().openSession();
try {

        // 1. Lấy đơn hàng
        Order order = session.get(Order.class, orderId);

        // 2. Đổi trạng thái thành PAID
        order.setStatus("PAID");

        // 3. Update xuống DB
        session.update(order);

        // 4. Giả lập lỗi
        if (true) throw new RuntimeException("Kết nối đến cổng thanh toán thất bại!");

        // 5. Trừ tiền ví
        Wallet wallet = session.get(Wallet.class, walletId);
        wallet.setBalance(wallet.getBalance() - totalAmount);
        session.update(wallet);

    } catch (Exception e) {
        System.out.println("Lỗi hệ thống: " + e.getMessage());
    } finally {
        session.close();
    }
}
Vì sao đơn hàng bị cập nhật sai trạng thái?

Hệ thống đã:

Đổi trạng thái Order → "PAID"
Gọi session.update(order)

Sau đó xảy ra Exception trước khi trừ tiền ví.

Vấn đề lớn nhất:

Code không sử dụng Transaction.

Nghĩa là:

Không có:

Transaction tx = session.beginTransaction();

Không có:

tx.commit();

Không có:

tx.rollback();
Điều gì xảy ra bên trong?

Hibernate có thể tự động flush dữ liệu xuống database trước khi exception xảy ra.

Nên:

Order đã đổi thành "PAID"
Nhưng Wallet chưa bị trừ tiền

=> Dữ liệu bị mất tính toàn vẹn (Inconsistent Data)

Những lệnh transaction còn thiếu
1. beginTransaction()

Dùng để bắt đầu giao dịch:

Transaction tx = session.beginTransaction();
2. commit()

Chỉ khi mọi thao tác thành công mới ghi dữ liệu xuống DB:

tx.commit();
3. rollback()

Nếu có lỗi thì hoàn tác toàn bộ:

tx.rollback();
Ý nghĩa nghiệp vụ

Thanh toán là nghiệp vụ dạng:

All or Nothing

Hoặc:

Cập nhật Order + Trừ tiền Wallet đều thành công
Hoặc không có gì được lưu

Đây chính là tính chất:

ACID - Atomicity