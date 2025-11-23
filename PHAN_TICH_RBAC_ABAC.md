# Phân Tích: Triển Khai RBAC/ABAC và Demo Exploit

## ✅ KẾT LUẬN: DỰ ÁN RẤT PHÙ HỢP CHO ĐỀ TÀI

Dự án này **HOÀN TOÀN PHÙ HỢP** để làm đề tài về:
- **Triển khai RBAC (Role-Based Access Control)** 
- **Demo phân quyền user/role**
- **Exploit khi không kiểm tra đúng quyền**

---

## 📊 HIỆN TRẠNG HỆ THỐNG PHÂN QUYỀN

### 1. Cấu trúc Database
- Bảng `users` có trường `user_type` với các giá trị:
  - `NULL` hoặc không có → **User thường**
  - `'employee'` → **Nhân viên**
  - `'admin'` → **Quản trị viên**

### 2. Các Role và Quyền Hiện Tại

| Role | Quyền Truy Cập |
|------|----------------|
| **User** | - Xem sản phẩm<br>- Đặt hàng<br>- Xem giỏ hàng<br>- Thanh toán |
| **Employee** | - Tất cả quyền User<br>- Dashboard<br>- Quản lý sản phẩm (CRUD)<br>- Xem báo cáo tồn kho |
| **Admin** | - Tất cả quyền Employee<br>- Quản lý tài khoản (CRUD)<br>- Phân quyền user |

### 3. Middleware Phân Quyền Hiện Tại

```javascript
// Kiểm tra nhân viên (employee trở lên)
function authenticateEmployee() {
    if (res.locals.isAdmin) return next(); // ⚠️ LỖ HỔNG: Chỉ check truthy
    res.redirect('/login')
}

// Kiểm tra admin
function authenticateAdmin() {
    if (res.locals.isAdmin == "admin") return next();
    res.redirect('/dashboard/forbidden')
}
```

---

## 🚨 CÁC LỖ HỔNG BẢO MẬT CÓ THỂ KHAI THÁC

### 1. SQL Injection trong Authentication

**Vị trí:** `src/controllers/users.js`

```javascript
// Lỗ hổng 1: getUserByEmail()
getUserByEmail(email) {
    this.con.query('SELECT * FROM `users` WHERE `email` = "' + email + '"', ...)
    // ⚠️ Có thể inject: email = '" OR 1=1 --'
}

// Lỗ hổng 2: getUserById() 
getUserById(id) {
    this.con.query('SELECT * FROM `users` WHERE `id` = "' + id + '"', ...)
    // ⚠️ Có thể inject: id = '" UNION SELECT 1, "admin", "admin", "admin", "admin@admin.com" --'
}

// Lỗ hổng 3: isAdmin()
isAdmin(id) {
    this.con.query('SELECT * FROM `users` WHERE `id` = "' + id + '"', ...)
    // ⚠️ Có thể inject để bypass kiểm tra quyền
}
```

**Exploit Demo:**
- Bypass authentication bằng SQL Injection
- Privilege escalation: User thường → Admin
- Truy cập dữ liệu nhạy cảm

### 2. Logic Bug trong Middleware

**Vấn đề:** `authenticateEmployee()` chỉ kiểm tra truthy value

```javascript
function authenticateEmployee() {
    if (res.locals.isAdmin) return next(); // ⚠️ BUG
    // Nếu isAdmin = "employee" → truthy → cho phép truy cập
    // Nếu isAdmin = "admin" → truthy → cho phép truy cập  
    // Nếu isAdmin = null/undefined → falsy → từ chối
}
```

**Exploit:**
- User có thể thay đổi `user_type` trong database thành bất kỳ giá trị truthy nào
- Không cần là "admin" vẫn có thể truy cập dashboard

### 3. Logic Bug trong isAdmin()

**Vấn đề:** Hàm `isAdmin()` trả về giá trị `user_type`, không phải boolean

```javascript
isAdmin(id) {
    // ...
    if (result[0].user_type) resolve(result[0].user_type);
    // ⚠️ Trả về "employee" hoặc "admin" hoặc bất kỳ string nào
    // Không phải true/false
}
```

**Kết quả:**
- `res.locals.isAdmin` có thể là `"employee"`, `"admin"`, hoặc bất kỳ string nào
- Middleware `authenticateEmployee()` sẽ cho phép nếu giá trị là truthy

### 4. Session Manipulation

**Vấn đề:** Session lưu user ID, không validate lại quyền mỗi request

```javascript
// Session chỉ lưu ID
passport.serializeUser(function(user, done) {
    done(null, user.id);
});

// Nếu user thay đổi user_type trong DB sau khi login
// Session vẫn giữ nguyên, nhưng quyền đã thay đổi
```

**Exploit:**
- Admin có thể đăng nhập, sau đó downgrade account thành user
- Session vẫn còn → vẫn có quyền admin

---

## 🎯 KẾ HOẠCH TRIỂN KHAI ĐỀ TÀI

### Phase 1: Phân Tích Lỗ Hổng (Demo Exploit)

1. **SQL Injection Exploit**
   - Demo bypass authentication
   - Demo privilege escalation
   - Demo data exfiltration

2. **Logic Bypass Exploit**
   - Demo bypass `authenticateEmployee()` 
   - Demo truy cập dashboard với user thường
   - Demo session manipulation

3. **Privilege Escalation**
   - User → Employee
   - Employee → Admin
   - User → Admin (direct)

### Phase 2: Triển Khai RBAC Đúng Cách

1. **Sửa SQL Injection**
   - Dùng parameterized queries
   - Input validation
   - Prepared statements

2. **Sửa Logic Bug**
   - Kiểm tra chính xác role: `user_type === 'admin'`
   - Validate quyền mỗi request
   - Session validation

3. **Triển Khai RBAC Hoàn Chỉnh**
   - Tách riêng roles và permissions
   - Middleware kiểm tra permission cụ thể
   - Audit log cho các thao tác quan trọng

### Phase 3: Triển Khai ABAC (Optional)

1. **Attribute-Based Access Control**
   - Kiểm tra quyền dựa trên attributes:
     - User location
     - Time of access
     - Resource ownership
     - IP address

2. **Policy Engine**
   - Centralized policy management
   - Dynamic permission checking

---

## 📝 CÁC DEMO CÓ THỂ LÀM

### Demo 1: SQL Injection để Bypass Authentication
```sql
-- Trong form login, email field:
" OR 1=1 -- 
-- Password: anything
```

### Demo 2: Privilege Escalation qua SQL Injection
```sql
-- Trong isAdmin() function, inject:
" UNION SELECT 1, 'admin', 'password', 'admin@admin.com', 'admin' -- 
```

### Demo 3: Logic Bypass
- Đăng nhập với user thường
- Thay đổi `user_type` trong DB thành `"employee"` hoặc bất kỳ string nào
- Refresh trang → có quyền truy cập dashboard

### Demo 4: Session Fixation
- Admin đăng nhập
- Downgrade account trong DB
- Session vẫn còn → vẫn có quyền admin

---

## 🔧 CẢI THIỆN ĐỀ XUẤT

### 1. Sửa SQL Injection
```javascript
// Thay vì:
this.con.query('SELECT * FROM users WHERE email = "' + email + '"', ...)

// Dùng:
this.con.query('SELECT * FROM users WHERE email = ?', [email], ...)
```

### 2. Sửa Logic Bug
```javascript
// authenticateEmployee() - SỬA
function authenticateEmployee() {
    return async (req, res, next) => {
        if (!req.isAuthenticated()) {
            return res.redirect('/login');
        }
        
        const userType = await User.getUserType(req.user.id);
        if (userType === 'employee' || userType === 'admin') {
            return next();
        }
        res.redirect('/login');
    }
}

// authenticateAdmin() - SỬA
function authenticateAdmin() {
    return async (req, res, next) => {
        if (!req.isAuthenticated()) {
            return res.redirect('/login');
        }
        
        const userType = await User.getUserType(req.user.id);
        if (userType === 'admin') {
            return next();
        }
        res.redirect('/dashboard/forbidden');
    }
}
```

### 3. Thêm Permission-Based Access Control
```javascript
// Kiểm tra permission cụ thể
function hasPermission(permission) {
    return async (req, res, next) => {
        const userPermissions = await User.getPermissions(req.user.id);
        if (userPermissions.includes(permission)) {
            return next();
        }
        res.status(403).send('Forbidden');
    }
}

// Sử dụng:
router.delete("/products/delete", 
    authenticateEmployee(), 
    hasPermission('products:delete'), 
    async (req, res) => { ... }
);
```

---

## 📚 TÀI LIỆU THAM KHẢO

1. **OWASP Top 10** - SQL Injection, Broken Access Control
2. **RBAC vs ABAC** - So sánh và triển khai
3. **Express.js Security Best Practices**
4. **Passport.js Authentication**

---

## ✅ KẾT LUẬN

Dự án này **RẤT PHÙ HỢP** cho đề tài vì:

✅ Đã có hệ thống phân quyền cơ bản  
✅ Có nhiều lỗ hổng bảo mật có thể demo exploit  
✅ Code dễ hiểu, dễ sửa đổi  
✅ Có thể triển khai cả RBAC và ABAC  
✅ Có thể so sánh "trước khi sửa" và "sau khi sửa"  

**Đề xuất:** Bắt đầu với việc demo các exploit, sau đó triển khai RBAC đúng cách và so sánh.

