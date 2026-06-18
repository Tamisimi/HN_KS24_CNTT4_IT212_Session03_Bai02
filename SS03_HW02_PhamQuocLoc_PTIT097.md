# [Khá]2. Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng

### Prompt tối ưu (Cấu trúc 5 thành phần):

**Vai trò:**  
Bạn là một **Senior Business Analyst** chuyên viết đặc tả yêu cầu chức năng (Functional Requirements) theo chuẩn SRS, có kinh nghiệm sâu về hệ thống Authentication sử dụng JWT và RBAC.

**Mục tiêu:**  
Viết chi tiết phần **Functional Requirements** cho Module Đăng nhập (Login) của dự án Shop AI.

**Ngữ cảnh:**  
Module Authentication của Shop AI sử dụng JWT cho việc quản lý phiên và RBAC cho phân quyền. Hệ thống cần đảm bảo bảo mật cao, chống brute-force attack và xử lý tốt các trường hợp ngoại lệ trong quá trình đăng nhập.

**Ràng buộc (Bắt buộc phải tuân thủ):**  
- Phải đặc tả rõ ràng cách hệ thống xử lý **3 edge cases** sau:  
  1. Người dùng nhập sai mật khẩu quá 5 lần (cần có cơ chế khóa tạm thời tài khoản).  
  2. Token JWT hết hạn trong lúc phiên làm việc đang diễn ra (refresh token hoặc yêu cầu đăng nhập lại).  
  3. Tài khoản người dùng đang ở trạng thái **Inactive** (khóa) nhưng vẫn cố gắng đăng nhập.  
- Sử dụng best practices về bảo mật Authentication.  
- Không được bỏ qua bất kỳ edge case nào đã nêu.

**Định dạng Output:**  
Trả về theo định dạng Functional Requirement chuyên nghiệp, bao gồm các phần sau cho từng Use Case:  
- FR-ID  
- Requirement Description  
- Pre-conditions  
- Main Flow  
- Alternative Flows  
- Exception Flows (phải chi tiết 3 edge cases ở trên)  
- Post-conditions  
- Non-functional requirements liên quan (bảo mật, performance)

Hãy bắt đầu viết chi tiết và chuyên nghiệp.
