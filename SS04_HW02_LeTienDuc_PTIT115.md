1.Nội dung Prompt sau khi tối ưu:
Hãy đóng vai trò là một Java Debugger chuyên nghiệp.

Tôi đang chạy thử lớp UserManager và gặp lỗi NullPointerException. Dưới đây là mã nguồn gây lỗi:

import java.util.List;

public class UserManager {
private List<String> users;

    public void addUser(String user) {
        users.add(user);
    }
}

Stack Trace thực tế:

Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
at UserManager.addUser(UserManager.java:7)
at Main.main(Main.java:6)

Yêu cầu:
- Giải thích nguyên nhân gốc rễ của lỗi.
- Chỉ ra dòng code gây lỗi.
- Đề xuất cách sửa an toàn nhất.
- Khởi tạo danh sách bằng ArrayList.
- Không phá vỡ tính bao đóng OOP, không để biến users thành public.
- Trả về mã Java hoàn chỉnh trong khối code markdown.
- Giải thích ngắn gọn bằng tiếng Việt.

2. Mã Java hoàn chỉnh và an toàn
   import java.util.ArrayList;
   import java.util.List;

public class UserManager {

    private final List<String> users;

    public UserManager() {
        this.users = new ArrayList<>();
    }

    public void addUser(String user) {
        if (user == null || user.isBlank()) {
            throw new IllegalArgumentException("Tên người dùng không được rỗng");
        }

        users.add(user);
    }

    public List<String> getUsers() {
        return new ArrayList<>(users);
    }
}