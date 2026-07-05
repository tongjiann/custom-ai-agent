# Controller 层设计规范

## 1. REST API 设计原则

### 1.1 URL 命名规范

```
# 资源使用复数名词
GET    /api/users           # 列表查询
GET    /api/users/{id}      # 详情查询
POST   /api/users           # 创建资源
PUT    /api/users/{id}      # 全量更新
PATCH  /api/users/{id}      # 部分更新
DELETE /api/users/{id}      # 删除资源

# 子资源
GET    /api/users/{id}/orders         # 用户的订单列表
GET    /api/orders/{id}/items         # 订单的订单项

# 非 CRUD 操作使用动词（后置）
POST   /api/orders/{id}/cancel        # 取消订单
POST   /api/orders/{id}/refund        # 退款
POST   /api/users/{id}/reset-password # 重置密码
```

### 1.2 HTTP 状态码使用

| 状态码 | 场景 |
|--------|------|
| `200 OK` | 查询成功、更新成功 |
| `201 Created` | 创建成功 |
| `204 No Content` | 删除成功（无返回体） |
| `400 Bad Request` | 参数校验失败、业务规则不满足 |
| `401 Unauthorized` | 未认证 |
| `403 Forbidden` | 无权限 |
| `404 Not Found` | 资源不存在 |
| `409 Conflict` | 资源冲突（如重复创建） |
| `422 Unprocessable Entity` | 业务逻辑校验失败 |
| `500 Internal Server Error` | 服务器内部错误 |

```java
@RestController
@RequestMapping("/api/users")
@RequiredArgsConstructor
public class UserController {
    private final UserService userService;

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Result<UserVO> create(@Valid @RequestBody UserCreateDTO dto) {
        return Result.success(userService.createUser(dto));
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public Result<Void> delete(@PathVariable Long id) {
        userService.deleteUser(id);
        return Result.success();
    }
}
```

## 2. 请求映射

### 2.1 常用注解

```java
@RestController
@RequestMapping("/api/users")
@RequiredArgsConstructor
public class UserController {

    // 路径变量
    @GetMapping("/{id}")
    public Result<UserVO> getById(@PathVariable Long id) { }

    // 多个路径变量
    @GetMapping("/{userId}/orders/{orderId}")
    public Result<OrderVO> getOrder(@PathVariable Long userId, @PathVariable Long orderId) { }

    // 查询参数
    @GetMapping
    public Result<PageResult<UserVO>> list(@Valid UserQueryDTO query) { }
    // GET /api/users?pageNum=1&pageSize=10&keyword=zhang

    // 请求体
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Result<UserVO> create(@Valid @RequestBody UserCreateDTO dto) { }

    // 请求头
    @GetMapping("/me")
    public Result<UserVO> getCurrentUser(@RequestHeader("Authorization") String token) { }

    // 矩阵变量（较少使用）
    @GetMapping("/{id}/attributes")
    public Result<?> getAttributes(@PathVariable Long id, @MatrixVariable String key) { }
}
```

### 2.2 请求参数对象

```java
// 查询参数 DTO
public record UserQueryDTO(
    String keyword,
    Long deptId,
    @DateTimeFormat(pattern = "yyyy-MM-dd")
    LocalDate startDate,
    @DateTimeFormat(pattern = "yyyy-MM-dd")
    LocalDate endDate,
    @Min(1) Integer pageNum,
    @Min(1) @Max(100) Integer pageSize
) {
    public UserQueryDTO {
        pageNum = Objects.requireNonNullElse(pageNum, 1);
        pageSize = Objects.requireNonNullElse(pageSize, 20);
    }
}

// 创建参数 DTO
public record UserCreateDTO(
    @NotBlank(message = "用户名不能为空")
    @Size(min = 2, max = 20, message = "用户名长度2-20位")
    String username,

    @NotBlank(message = "密码不能为空")
    @Size(min = 6, max = 32, message = "密码长度6-32位")
    String password,

    @NotBlank(message = "手机号不能为空")
    @Pattern(regexp = "^1[3-9]\\d{9}$", message = "手机号格式不正确")
    String phone,

    @Email(message = "邮箱格式不正确")
    String email,

    @NotNull(message = "角色不能为空")
    Long roleId
) {}
```

## 3. 参数校验

### 3.1 Bean Validation 注解

```java
// 常用校验注解一览

// 非空校验
@NotNull        // 不能为 null（适用于任何类型）
@NotEmpty       // 不能为 null 且不能为空（字符串、集合、数组）
@NotBlank       // 不能为 null 且 trim 后长度 > 0（字符串专用）

// 数值校验
@Min(value)     // 最小值
@Max(value)     // 最大值
@Positive       // 正数
@PositiveOrZero // 非负数
@Negative       // 负数
@NegativeOrZero // 非正数
@DecimalMin("0.0")    // 最小浮点值
@DecimalMax("100.0")  // 最大浮点值

// 字符串校验
@Size(min, max) // 字符串/集合长度
@Length(min, max) // 字符串长度（Hibernate扩展）
@Pattern(regexp)  // 正则匹配
@Email          // 邮箱格式
@URL            // URL格式

// 日期校验
@Past           // 过去的日期
@PastOrPresent  // 过去或现在
@Future         // 未来的日期
@FutureOrPresent // 未来或现在

// 自定义校验
@Valid          // 级联校验（嵌套对象）
@AssertTrue     // 必须为 true
@AssertFalse    // 必须为 false
```

### 3.2 自定义校验注解

```java
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = PhoneValidator.class)
public @interface Phone {
    String message() default "手机号格式不正确";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class PhoneValidator implements ConstraintValidator<Phone, String> {
    private static final Pattern PHONE_PATTERN = Pattern.compile("^1[3-9]\\d{9}$");

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        if (value == null || value.isEmpty()) {
            return true; // @NotBlank 单独处理空的场景
        }
        return PHONE_PATTERN.matcher(value).matches();
    }
}
```

### 3.3 分组校验

```java
// 定义校验分组
public interface CreateGroup {}
public interface UpdateGroup {}
public interface DeleteGroup {}

public record UserCreateDTO(
    @Null(groups = UpdateGroup.class, message = "更新时不能传ID")
    @NotNull(groups = {DeleteGroup.class}, message = "删除时ID不能为空")
    Long id,

    @NotBlank(groups = CreateGroup.class, message = "创建时用户名不能为空")
    @Size(min = 2, max = 20)
    String username,

    @NotBlank(groups = CreateGroup.class)
    @Size(min = 6, max = 32, groups = {CreateGroup.class, UpdateGroup.class})
    String password
) {}

// Controller 使用
@PostMapping
public Result<?> create(@Validated(CreateGroup.class) @RequestBody UserCreateDTO dto) { }

@PutMapping("/{id}")
public Result<?> update(@PathVariable Long id,
                         @Validated(UpdateGroup.class) @RequestBody UserCreateDTO dto) { }
```

### 3.4 业务级校验

```java
// Service 中做业务校验（不适合放在注解中的复杂校验）
@Service
@RequiredArgsConstructor
public class UserServiceImpl implements UserService {

    @Override
    @Transactional
    public Long createUser(UserCreateDTO dto) {
        // 业务校验
        if (userMapper.existsByUsername(dto.getUsername())) {
            throw new BusinessException("用户名已存在");
        }

        if (userMapper.existsByPhone(dto.getPhone())) {
            throw new BusinessException("手机号已注册");
        }

        // 通过校验，执行创建
        User user = UserConvert.INSTANCE.toEntity(dto);
        userMapper.insert(user);
        return user.getId();
    }
}
```

## 4. 统一响应格式

```java
@Data
public class Result<T> {
    private int code;
    private String message;
    private T data;
    private long timestamp;

    private Result(int code, String message, T data) {
        this.code = code;
        this.message = message;
        this.data = data;
        this.timestamp = System.currentTimeMillis();
    }

    public static <T> Result<T> success(T data) {
        return new Result<>(200, "操作成功", data);
    }

    public static <T> Result<T> success() {
        return success(null);
    }

    public static <T> Result<T> error(int code, String message) {
        return new Result<>(code, message, null);
    }

    public static <T> Result<T> error(String message) {
        return error(500, message);
    }
}
```

## 5. 分页处理

### 5.1 分页请求/响应

```java
// 分页请求
public record PageQuery(
    @Min(1) Integer pageNum,
    @Min(1) @Max(100) Integer pageSize
) {
    public PageQuery {
        pageNum = Objects.requireNonNullElse(pageNum, 1);
        pageSize = Objects.requireNonNullElse(pageSize, 20);
    }

    public long offset() {
        return (long) (pageNum - 1) * pageSize;
    }
}

// 分页响应
@Data
public class PageResult<T> {
    private List<T> records;
    private long total;
    private long pages;
    private int current;
    private int size;

    public static <T> PageResult<T> of(List<T> records, long total, int current, int size) {
        PageResult<T> result = new PageResult<>();
        result.records = records;
        result.total = total;
        result.current = current;
        result.size = size;
        result.pages = (total + size - 1) / size;
        return result;
    }

    public static <T, E> PageResult<T> from(IPage<E> page, Function<E, T> converter) {
        return of(
            page.getRecords().stream().map(converter).toList(),
            page.getTotal(),
            (int) page.getCurrent(),
            (int) page.getSize()
        );
    }
}
```

### 5.2 Controller 分页示例

```java
@GetMapping
public Result<PageResult<UserVO>> list(@Valid PageQuery pageQuery, @Valid UserQueryDTO query) {
    Page<User> page = new Page<>(pageQuery.getPageNum(), pageQuery.getPageSize());
    IPage<User> result = userService.listUsers(page, query);
    PageResult<UserVO> pageResult = PageResult.from(result, UserConvert.INSTANCE::toVO);
    return Result.success(pageResult);
}
```

## 6. 文件上传/下载

### 6.1 单个文件上传

```java
@RestController
@RequestMapping("/api/files")
@RequiredArgsConstructor
public class FileController {
    private final FileService fileService;

    @PostMapping("/upload")
    public Result<FileVO> upload(@RequestParam("file") MultipartFile file) {
        if (file.isEmpty()) {
            throw new BusinessException("文件不能为空");
        }

        // 大小校验
        if (file.getSize() > 10 * 1024 * 1024) {
            throw new BusinessException("文件大小不能超过 10MB");
        }

        // 类型校验
        String contentType = file.getContentType();
        if (!ALLOWED_TYPES.contains(contentType)) {
            throw new BusinessException("不支持的文件类型: " + contentType);
        }

        FileVO vo = fileService.upload(file);
        return Result.success(vo);
    }

    private static final Set<String> ALLOWED_TYPES = Set.of(
        "image/jpeg", "image/png", "image/gif",
        "application/pdf", "text/plain"
    );
}
```

### 6.2 多文件上传

```java
@PostMapping("/batch-upload")
public Result<List<FileVO>> batchUpload(@RequestParam("files") List<MultipartFile> files) {
    if (files.size() > 20) {
        throw new BusinessException("单次最多上传 20 个文件");
    }

    List<FileVO> results = files.stream()
        .map(fileService::upload)
        .toList();

    return Result.success(results);
}

// 配置上传大小限制（application.yml）
spring:
  servlet:
    multipart:
      max-file-size: 10MB
      max-request-size: 50MB
```

### 6.3 文件下载

```java
@GetMapping("/download/{fileId}")
public ResponseEntity<InputStreamResource> download(@PathVariable Long fileId) {
    FileRecord record = fileService.getFileRecord(fileId);
    InputStream inputStream = fileService.getFileStream(fileId);

    return ResponseEntity.ok()
        .contentType(MediaType.parseMediaType(record.getContentType()))
        .header(HttpHeaders.CONTENT_DISPOSITION,
                "attachment; filename=\"" + URLEncoder.encode(record.getOriginalName(), StandardCharsets.UTF_8) + "\"")
        .contentLength(record.getSize())
        .body(new InputStreamResource(inputStream));
}

@GetMapping("/preview/{fileId}")
public ResponseEntity<InputStreamResource> preview(@PathVariable Long fileId) {
    FileRecord record = fileService.getFileRecord(fileId);
    InputStream inputStream = fileService.getFileStream(fileId);

    // 图片或 PDF 直接内联展示，不下载
    return ResponseEntity.ok()
        .contentType(MediaType.parseMediaType(record.getContentType()))
        .header(HttpHeaders.CONTENT_DISPOSITION, "inline")
        .body(new InputStreamResource(inputStream));
}
```

### 6.4 流式下载（大文件）

```java
@GetMapping("/export")
public ResponseEntity<StreamingResponseBody> exportCsv() {
    return ResponseEntity.ok()
        .contentType(MediaType.parseMediaType("text/csv"))
        .header(HttpHeaders.CONTENT_DISPOSITION,
                "attachment; filename=\"export-" + LocalDate.now() + ".csv\"")
        .body(outputStream -> {
            try (BufferedWriter writer = new BufferedWriter(
                    new OutputStreamWriter(outputStream, StandardCharsets.UTF_8))) {
                writer.write('\uFEFF'); // BOM for Excel
                writer.write("ID,姓名,邮箱,创建时间\n");

                dataService.streamAllData(batch -> {
                    batch.forEach(row -> {
                        writer.write(formatCsvRow(row));
                        writer.newLine();
                    });
                });

                writer.flush();
            }
        });
}
```

## 7. API 版本管理

### 7.1 URL 路径版本（推荐）

```java
// v1
@RestController
@RequestMapping("/api/v1/users")
public class UserControllerV1 {
    @GetMapping("/{id}")
    public Result<UserV1VO> getById(@PathVariable Long id) { }
}

// v2
@RestController
@RequestMapping("/api/v2/users")
public class UserControllerV2 {
    @GetMapping("/{id}")
    public Result<UserV2VO> getById(@PathVariable Long id) { }
}
```

### 7.2 请求头版本（备选）

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @GetMapping(value = "/{id}", headers = "API-Version=1")
    public Result<UserV1VO> getByIdV1(@PathVariable Long id) { }

    @GetMapping(value = "/{id}", headers = "API-Version=2")
    public Result<UserV2VO> getByIdV2(@PathVariable Long id) { }
}
```

### 7.3 版本管理原则

- 保持至少两个版本的向下兼容
- 废弃版本返回 `Warning` 响应头告知客户端升级
- 在 Swagger 文档中标注版本和废弃信息

```java
@GetMapping(value = "/{id}", headers = "API-Version=1")
@Deprecated
public Result<UserV1VO> getByIdV1(@PathVariable Long id, HttpServletResponse response) {
    response.setHeader("Warning", "299 - This API is deprecated. Please migrate to v2.");
    // ...
}
```

## 8. Controller 完整示例

```java
@RestController
@RequestMapping("/api/v1/users")
@RequiredArgsConstructor
@Tag(name = "用户管理", description = "用户CRUD接口")
public class UserController {
    private final UserService userService;

    @GetMapping
    @Operation(summary = "分页查询用户列表")
    public Result<PageResult<UserVO>> list(@Valid PageQuery pageQuery,
                                            @Valid UserQueryDTO query) {
        Page<User> page = new Page<>(pageQuery.getPageNum(), pageQuery.getPageSize());
        IPage<User> result = userService.listUsers(page, query);
        PageResult<UserVO> pageResult = PageResult.from(result, UserConvert.INSTANCE::toVO);
        return Result.success(pageResult);
    }

    @GetMapping("/{id}")
    @Operation(summary = "查询用户详情")
    public Result<UserVO> getById(@PathVariable Long id) {
        return Result.success(userService.getUserById(id));
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    @Operation(summary = "创建用户")
    public Result<UserVO> create(@Valid @RequestBody UserCreateDTO dto) {
        Long id = userService.createUser(dto);
        return Result.success(userService.getUserById(id));
    }

    @PutMapping("/{id}")
    @Operation(summary = "更新用户信息")
    public Result<UserVO> update(@PathVariable Long id,
                                  @Valid @RequestBody UserUpdateDTO dto) {
        userService.updateUser(id, dto);
        return Result.success(userService.getUserById(id));
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    @Operation(summary = "删除用户")
    public Result<Void> delete(@PathVariable Long id) {
        userService.deleteUser(id);
        return Result.success();
    }
}
```

## 9. Controller 检查清单

- [ ] 所有 Controller 类使用 `@RestController` 注解
- [ ] 类级别 `@RequestMapping` 以 `/api` 开头
- [ ] 入参使用 `@Valid` 或 `@Validated` 校验
- [ ] 返回值统一使用 `Result<T>` 包装
- [ ] 创建操作返回 `201 Created`
- [ ] 删除操作返回 `204 No Content`
- [ ] Controller 中不包含业务逻辑，只做参数接收和结果包装
- [ ] 不直接注入 Mapper
- [ ] 所有接口添加 Swagger `@Tag` 和 `@Operation` 注解
