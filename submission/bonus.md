# Bonus — Day 19

## ⭐ Train C (v1 + "đêm giả") so với A và B

C = D19-v1 cộng 27 khung sáng bị `lam_toi` (nguồn `aug`, chỉ vào train, cùng số khung với 27 khung pool của B). Cùng test niêm phong, 15 epoch, imgsz=640.

| Mô hình | mAP50 toàn test | mAP50 tối | recall tối | recall người tối |
|---|---:|---:|---:|---:|
| A · D19-v1 | 0,300 | 0,296 | 0,345 | 0,301 |
| B · D19-v2 (+27 khung pool thật) | 0,303 | 0,301 | 0,340 | 0,285 |
| C · v1 + đêm giả | 0,299 | 0,300 | 0,343 | 0,280 |

C không tốt hơn A: recall người lát tối 0,280 so với 0,301 (−0,021), thấp hơn cả B (0,285). mAP50 lát tối 0,300 gần bằng A và B (0,296–0,301). Khoảng tin cậy 95 % theo phiên của recall người lát tối rộng (A 0,17–0,42, B 0,16–0,40, 10 phiên có người), nên chênh vài điểm phần trăm giữa A, B, C đều nằm trong nhiễu: bằng chứng chỉ cho thấy đêm giả **không cải thiện** recall người lát tối ở thang này, chưa đủ để nói nó làm kém đi.

**Vì sao đêm giả không thay được đêm thật.** `lam_toi` chỉ giảm sáng phi tuyến, ám xanh và thêm nhiễu: ảnh tối đều, không có nguồn sáng. Ảnh đêm thật trong test (T0012, T0018) có đèn đường, đèn pha vàng cam, vùng chói cục bộ cạnh vùng đen, màu và tương phản khác hẳn; người ở đó bị che bóng hoặc nằm trong vùng sáng. Khung đêm giả còn kế thừa nhãn và bố cục của ảnh ban ngày (cùng cảnh, cùng góc), nên không thêm phiên độc lập nào, trong khi lát tối bị giới hạn bởi số phiên (10 phiên). Nó có thể giúp mô hình quen với ảnh thiếu sáng, nhưng với số liệu này thì không thay được phiên đêm thật.

## BTVN 2 — Hàng chờ không phụ thuộc hộp dự đoán

Chính sách **Đ**: xếp khung pool theo độ sáng khung tăng dần (`SANG_KHUNG`), tối đa 4 khung mỗi phiên, 27 suất (cùng ngân sách còn lại với chính sách K). Chỉ so độ phủ, không train thêm. Pool có 9 phiên tối và 96 khung tối.

| Chính sách | số khung | số phiên | phiên tối | khung thuộc phiên tối | khung M0 không đề xuất người |
|---|---:|---:|---:|---:|---:|
| K (kết hợp, đã gửi) | 27 | 14 | 3 | 7 | 1 |
| Đ (độ sáng) | 27 | 8 | 8 | 27 | 14 |

Hai danh sách chỉ trùng 2 khung. Đ phủ 8/9 phiên tối (K chỉ 3/9) và toàn bộ 27 khung đều tối, nhưng chỉ có 8 phiên tổng cộng (K: 14), và 14/27 khung là khung M0 không đề xuất người (cảnh rất tối hoặc ít người), nghĩa là suất gán nhãn có thể rơi vào khung gần như trống. Đánh đổi: độ sáng cho độ phủ phiên tối cao hơn rõ rệt nhưng mất đa dạng ngày/đêm và mẫu nền; K cân bằng hơn nhưng bỏ phí độ phủ phiên tối. Vì chưa train với Đ, mình chưa kết luận Đ cho recall người lát tối tốt hơn. Pool đã chốt ở Phần 5 nên đây là phân tích ngoại tuyến.
