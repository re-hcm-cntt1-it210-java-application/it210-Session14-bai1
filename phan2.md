public void processPayment(Long orderId, Long walletId, double totalAmount) {

    Session session = HibernateUtils
            .getSessionFactory()
            .openSession();

    Transaction transaction = null;

    try {

        // Bắt đầu transaction
        transaction = session.beginTransaction();

        // 1. Lấy đơn hàng
        Order order = session.get(Order.class, orderId);

        // Cập nhật trạng thái
        order.setStatus("PAID");

        session.update(order);

        // 2. Lấy ví khách hàng
        Wallet wallet = session.get(Wallet.class, walletId);

        // Kiểm tra số dư
        if (wallet.getBalance() < totalAmount) {
            throw new RuntimeException("Ví không đủ tiền!");
        }

        // Trừ tiền
        wallet.setBalance(
                wallet.getBalance() - totalAmount
        );

        session.update(wallet);

        // Giả lập lỗi hệ thống
        // if (true) throw new RuntimeException("Lỗi hệ thống");

        // Commit toàn bộ
        transaction.commit();

        System.out.println("Thanh toán thành công!");

    } catch (Exception e) {

        // Rollback nếu lỗi
        if (transaction != null) {
            transaction.rollback();
        }

        System.out.println(
                "Thanh toán thất bại: " + e.getMessage()
        );

    } finally {

        session.close();
    }
}