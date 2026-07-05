# Helper（工具类）设计规范

## 1. Helper 类定义与定位

### 1.1 Helper vs Service

| 维度 | Helper（工具类） | Service（服务类） |
|------|-----------------|-------------------|
| **注入方式** | 静态方法直接调用，无需注入 | 构造器注入 `@RequiredArgsConstructor` |
| **状态** | 无状态（所有方法 static） | 可能持有依赖（如 Mapper） |
| **功能范围** | 通用的、与业务无关的纯函数 | 业务逻辑、数据持久化 |
| **依赖管理** | 不依赖 Spring Bean | 可注入其他 Bean |
| **测试难度** | 纯函数，直接单元测试 | 需 Mock 依赖 |
| **典型场景** | 字符串处理、日期转换、加解密 | 用户注册、订单创建、支付处理 |

### 1.2 创建 Helper 的判断标准

```
问题：这个功能是否需要依赖 Spring Bean？
├─ 是 → Service（Spring 管理，构造器注入）
└─ 否 → 继续判断
    ├─ 功能是否与具体业务实体强相关？
    │   ├─ 是 → 实体自身的实例方法或 Service
    │   └─ 否 → 继续判断
    └─ 功能是否可复用且无副作用？
        ├─ 是 → Helper（静态工具方法）
        └─ 否 → 独立工具对象
```

## 2. Helper 类基础模板

```java
/**
 * XXX工具类 - [一句话描述工具类的功能]
 * <p>注意：所有方法均为纯函数，无副作用，线程安全。
 *
 * @author xxx
 * @since 1.0.0
 */
public final class XxxHelper {

    private XxxHelper() {
        // 工具类禁止实例化
        throw new UnsupportedOperationException("工具类禁止实例化");
    }

    // 常量
    private static final String DEFAULT_PATTERN = "yyyy-MM-dd HH:mm:ss";

    // 公共静态方法
    public static String doSomething(String input) {
        if (input == null) {
            return "";
        }
        return input.strip();
    }
}
```

### 2.1 关键规则

1. **类声明为 `final`**：防止被继承
2. **私有构造器**：防止实例化，同时抛出异常防止反射
3. **所有方法 `static`**：无状态，不需要创建对象
4. **纯函数原则**：相同输入始终产生相同输出，无副作用
5. **防御性编程**：入参做 null 检查
6. **包位置**：统一放在 `helper` 包下

## 3. 日期时间工具

```java
public final class DateTimeHelper {

    private DateTimeHelper() {
        throw new UnsupportedOperationException("工具类禁止实例化");
    }

    public static final String DATE_PATTERN = "yyyy-MM-dd";
    public static final String DATETIME_PATTERN = "yyyy-MM-dd HH:mm:ss";
    public static final String TIME_PATTERN = "HH:mm:ss";
    public static final String ISO_DATETIME_PATTERN = "yyyy-MM-dd'T'HH:mm:ss";

    private static final ZoneId DEFAULT_ZONE = ZoneId.of("Asia/Shanghai");

    public static String format(LocalDateTime dateTime) {
        return format(dateTime, DATETIME_PATTERN);
    }

    public static String format(LocalDateTime dateTime, String pattern) {
        if (dateTime == null) {
            return "";
        }
        return dateTime.format(DateTimeFormatter.ofPattern(pattern));
    }

    public static LocalDateTime parseDateTime(String text) {
        return parseDateTime(text, DATETIME_PATTERN);
    }

    public static LocalDateTime parseDateTime(String text, String pattern) {
        if (text == null || text.isBlank()) {
            return null;
        }
        return LocalDateTime.parse(text, DateTimeFormatter.ofPattern(pattern));
    }

    public static LocalDate parseDate(String text) {
        if (text == null || text.isBlank()) {
            return null;
        }
        return LocalDate.parse(text, DateTimeFormatter.ofPattern(DATE_PATTERN));
    }

    public static LocalDateTime now() {
        return LocalDateTime.now(DEFAULT_ZONE);
    }

    public static LocalDate today() {
        return LocalDate.now(DEFAULT_ZONE);
    }

    public static long toTimestamp(LocalDateTime dateTime) {
        if (dateTime == null) {
            return 0L;
        }
        return dateTime.atZone(DEFAULT_ZONE).toInstant().toEpochMilli();
    }

    public static LocalDateTime fromTimestamp(long timestamp) {
        return LocalDateTime.ofInstant(Instant.ofEpochMilli(timestamp), DEFAULT_ZONE);
    }

    public static LocalDateTime startOfDay(LocalDate date) {
        return date.atStartOfDay();
    }

    public static LocalDateTime endOfDay(LocalDate date) {
        return date.atTime(LocalTime.MAX);
    }

    public static LocalDateTime startOfMonth(LocalDate date) {
        return date.withDayOfMonth(1).atStartOfDay();
    }

    public static LocalDateTime endOfMonth(LocalDate date) {
        return date.withDayOfMonth(date.lengthOfMonth()).atTime(LocalTime.MAX);
    }

    public static long diffDays(LocalDateTime from, LocalDateTime to) {
        if (from == null || to == null) {
            return 0;
        }
        return ChronoUnit.DAYS.between(from.toLocalDate(), to.toLocalDate());
    }

    public static long diffMinutes(LocalDateTime from, LocalDateTime to) {
        if (from == null || to == null) {
            return 0;
        }
        return ChronoUnit.MINUTES.between(from, to);
    }

    public static boolean isBetween(LocalDateTime target, LocalDateTime start, LocalDateTime end) {
        if (target == null || start == null || end == null) {
            return false;
        }
        return !target.isBefore(start) && !target.isAfter(end);
    }

    public static String toFriendlyTime(LocalDateTime dateTime) {
        if (dateTime == null) {
            return "";
        }
        long diff = diffMinutes(dateTime, now());
        if (diff < 1) return "刚刚";
        if (diff < 60) return diff + "分钟前";
        if (diff < 1440) return (diff / 60) + "小时前";
        if (diff < 43200) return (diff / 1440) + "天前";
        return format(dateTime, DATE_PATTERN);
    }
}
```

## 4. 字符串工具

```java
public final class StringHelper {

    private StringHelper() {
        throw new UnsupportedOperationException("工具类禁止实例化");
    }

    public static final String EMPTY = "";

    public static boolean isEmpty(CharSequence cs) {
        return cs == null || cs.isEmpty();
    }

    public static boolean isNotEmpty(CharSequence cs) {
        return !isEmpty(cs);
    }

    public static boolean isBlank(CharSequence cs) {
        return cs == null || cs.toString().isBlank();
    }

    public static boolean isNotBlank(CharSequence cs) {
        return !isBlank(cs);
    }

    public static String defaultIfBlank(String str, String defaultStr) {
        return isBlank(str) ? defaultStr : str;
    }

    public static String truncate(String str, int maxLength) {
        if (str == null) return null;
        if (str.length() <= maxLength) return str;
        return str.substring(0, maxLength) + "...";
    }

    public static String maskPhone(String phone) {
        if (phone == null || phone.length() != 11) {
            return phone;
        }
        return phone.substring(0, 3) + "****" + phone.substring(7);
    }

    public static String maskEmail(String email) {
        if (email == null || !email.contains("@")) {
            return email;
        }
        String[] parts = email.split("@");
        String name = parts[0];
        String hidden = name.length() > 2
            ? name.charAt(0) + "***" + name.charAt(name.length() - 1)
            : name.charAt(0) + "***";
        return hidden + "@" + parts[1];
    }

    public static String toCamelCase(String input) {
        if (isEmpty(input)) return input;
        StringBuilder sb = new StringBuilder();
        boolean nextUpper = false;
        for (char c : input.toCharArray()) {
            if (c == '_' || c == '-') {
                nextUpper = true;
            } else if (nextUpper) {
                sb.append(Character.toUpperCase(c));
                nextUpper = false;
            } else {
                sb.append(c);
            }
        }
        return sb.toString();
    }

    public static String toSnakeCase(String input) {
        if (isEmpty(input)) return input;
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < input.length(); i++) {
            char c = input.charAt(i);
            if (Character.isUpperCase(c)) {
                if (i > 0) sb.append('_');
                sb.append(Character.toLowerCase(c));
            } else {
                sb.append(c);
            }
        }
        return sb.toString();
    }

    public static String generateRandomString(int length) {
        String chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";
        SecureRandom random = new SecureRandom();
        return random.ints(length, 0, chars.length())
            .mapToObj(chars::charAt)
            .map(String::valueOf)
            .collect(Collectors.joining());
    }

    public static String generateUuid() {
        return UUID.randomUUID().toString().replace("-", "");
    }

    public static String join(Collection<?> collection, String separator) {
        if (collection == null || collection.isEmpty()) {
            return EMPTY;
        }
        return collection.stream()
            .map(Object::toString)
            .collect(Collectors.joining(separator));
    }

    public static List<String> split(String str, String separator) {
        if (isBlank(str)) {
            return List.of();
        }
        return Arrays.stream(str.split(separator))
            .map(String::strip)
            .filter(s -> !s.isEmpty())
            .toList();
    }
}
```

## 5. 集合工具

```java
public final class CollectionHelper {

    private CollectionHelper() {
        throw new UnsupportedOperationException("工具类禁止实例化");
    }

    public static <T> boolean isEmpty(Collection<T> collection) {
        return collection == null || collection.isEmpty();
    }

    public static <T> boolean isNotEmpty(Collection<T> collection) {
        return !isEmpty(collection);
    }

    public static <T> List<T> emptyListIfNull(List<T> list) {
        return list == null ? List.of() : list;
    }

    public static <T> List<T> nonNull(List<T> list) {
        if (list == null) return List.of();
        return list.stream().filter(Objects::nonNull).toList();
    }

    public static <T> List<List<T>> partition(List<T> list, int size) {
        if (isEmpty(list)) return List.of();
        List<List<T>> partitions = new ArrayList<>();
        for (int i = 0; i < list.size(); i += size) {
            partitions.add(list.subList(i, Math.min(i + size, list.size())));
        }
        return partitions;
    }

    public static <T, R> List<R> mapList(List<T> source, Function<T, R> mapper) {
        if (isEmpty(source)) return List.of();
        return source.stream().map(mapper).toList();
    }

    public static <T> List<T> distinctBy(List<T> list, Function<? super T, ?> keyExtractor) {
        if (isEmpty(list)) return List.of();
        Set<Object> seen = new HashSet<>();
        return list.stream()
            .filter(e -> seen.add(keyExtractor.apply(e)))
            .toList();
    }

    public static <K, V> Map<K, V> toMap(List<V> list, Function<V, K> keyExtractor) {
        if (isEmpty(list)) return Map.of();
        return list.stream()
            .collect(Collectors.toMap(keyExtractor, Function.identity(), (a, b) -> a));
    }

    public static <T> List<T> union(List<T> a, List<T> b) {
        List<T> result = new ArrayList<>(emptyListIfNull(a));
        result.addAll(emptyListIfNull(b));
        return result.stream().distinct().toList();
    }

    public static <T> List<T> intersection(List<T> a, List<T> b) {
        List<T> listA = emptyListIfNull(a);
        List<T> listB = emptyListIfNull(b);
        return listA.stream().filter(listB::contains).toList();
    }

    public static <T> List<T> subtract(List<T> a, List<T> b) {
        List<T> listA = emptyListIfNull(a);
        Set<T> setB = new HashSet<>(emptyListIfNull(b));
        return listA.stream().filter(e -> !setB.contains(e)).toList();
    }
}
```

## 6. 加解密工具

```java
public final class CryptoHelper {

    private CryptoHelper() {
        throw new UnsupportedOperationException("工具类禁止实例化");
    }

    private static final String AES_ALGORITHM = "AES/GCM/NoPadding";
    private static final int GCM_TAG_LENGTH = 128;

    public static String md5(String input) {
        try {
            MessageDigest md = MessageDigest.getInstance("MD5");
            byte[] digest = md.digest(input.getBytes(StandardCharsets.UTF_8));
            return HexFormat.of().formatHex(digest);
        } catch (NoSuchAlgorithmException e) {
            throw new RuntimeException("MD5 算法不可用", e);
        }
    }

    public static String sha256(String input) {
        try {
            MessageDigest md = MessageDigest.getInstance("SHA-256");
            byte[] digest = md.digest(input.getBytes(StandardCharsets.UTF_8));
            return HexFormat.of().formatHex(digest);
        } catch (NoSuchAlgorithmException e) {
            throw new RuntimeException("SHA-256 算法不可用", e);
        }
    }

    public static String base64Encode(String input) {
        return Base64.getEncoder().encodeToString(input.getBytes(StandardCharsets.UTF_8));
    }

    public static String base64Decode(String encoded) {
        return new String(Base64.getDecoder().decode(encoded), StandardCharsets.UTF_8);
    }

    public static String aesEncrypt(String plainText, SecretKey key) {
        try {
            Cipher cipher = Cipher.getInstance(AES_ALGORITHM);
            byte[] iv = new byte[12];
            SecureRandomHolder.RANDOM.nextBytes(iv);
            GCMParameterSpec spec = new GCMParameterSpec(GCM_TAG_LENGTH, iv);

            cipher.init(Cipher.ENCRYPT_MODE, key, spec);
            byte[] encrypted = cipher.doFinal(plainText.getBytes(StandardCharsets.UTF_8));

            byte[] combined = new byte[iv.length + encrypted.length];
            System.arraycopy(iv, 0, combined, 0, iv.length);
            System.arraycopy(encrypted, 0, combined, iv.length, encrypted.length);

            return Base64.getEncoder().encodeToString(combined);
        } catch (Exception e) {
            throw new RuntimeException("AES 加密失败", e);
        }
    }

    public static String aesDecrypt(String cipherText, SecretKey key) {
        try {
            byte[] combined = Base64.getDecoder().decode(cipherText);
            byte[] iv = Arrays.copyOfRange(combined, 0, 12);
            byte[] encrypted = Arrays.copyOfRange(combined, 12, combined.length);

            Cipher cipher = Cipher.getInstance(AES_ALGORITHM);
            cipher.init(Cipher.DECRYPT_MODE, key, new GCMParameterSpec(GCM_TAG_LENGTH, iv));

            return new String(cipher.doFinal(encrypted), StandardCharsets.UTF_8);
        } catch (Exception e) {
            throw new RuntimeException("AES 解密失败", e);
        }
    }

    private static class SecureRandomHolder {
        static final SecureRandom RANDOM = new SecureRandom();
    }
}
```

## 7. JSON 工具

```java
public final class JsonHelper {

    private JsonHelper() {
        throw new UnsupportedOperationException("工具类禁止实例化");
    }

    private static final ObjectMapper MAPPER = JsonMapper.builder()
        .configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false)
        .addModule(new JavaTimeModule())
        .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS)
        .build();

    public static String toJson(Object obj) {
        if (obj == null) return null;
        try {
            return MAPPER.writeValueAsString(obj);
        } catch (JsonProcessingException e) {
            throw new RuntimeException("JSON 序列化失败", e);
        }
    }

    public static String toPrettyJson(Object obj) {
        if (obj == null) return null;
        try {
            return MAPPER.writerWithDefaultPrettyPrinter().writeValueAsString(obj);
        } catch (JsonProcessingException e) {
            throw new RuntimeException("JSON 序列化失败", e);
        }
    }

    public static <T> T fromJson(String json, Class<T> clazz) {
        if (json == null) return null;
        try {
            return MAPPER.readValue(json, clazz);
        } catch (JsonProcessingException e) {
            throw new RuntimeException("JSON 反序列化失败", e);
        }
    }

    public static <T> List<T> fromJsonList(String json, Class<T> elementClass) {
        if (json == null) return List.of();
        try {
            JavaType type = MAPPER.getTypeFactory()
                .constructCollectionType(List.class, elementClass);
            return MAPPER.readValue(json, type);
        } catch (JsonProcessingException e) {
            throw new RuntimeException("JSON 列表反序列化失败", e);
        }
    }

    public static JsonNode parse(String json) {
        if (json == null) return null;
        try {
            return MAPPER.readTree(json);
        } catch (JsonProcessingException e) {
            throw new RuntimeException("JSON 解析失败", e);
        }
    }

    public static Map<String, Object> toMap(String json) {
        if (json == null) return Map.of();
        try {
            return MAPPER.readValue(json, new TypeReference<>() {});
        } catch (JsonProcessingException e) {
            throw new RuntimeException("JSON 转 Map 失败", e);
        }
    }
}
```

## 8. 数字工具

```java
public final class NumberHelper {

    private NumberHelper() {
        throw new UnsupportedOperationException("工具类禁止实例化");
    }

    public static Integer parseInt(String str) {
        return parseInt(str, null);
    }

    public static Integer parseInt(String str, Integer defaultValue) {
        try {
            return Integer.parseInt(str.strip());
        } catch (NumberFormatException | NullPointerException e) {
            return defaultValue;
        }
    }

    public static Long parseLong(String str) {
        return parseLong(str, null);
    }

    public static Long parseLong(String str, Long defaultValue) {
        try {
            return Long.parseLong(str.strip());
        } catch (NumberFormatException | NullPointerException e) {
            return defaultValue;
        }
    }

    public static BigDecimal parseDecimal(String str) {
        return parseDecimal(str, BigDecimal.ZERO);
    }

    public static BigDecimal parseDecimal(String str, BigDecimal defaultValue) {
        try {
            return new BigDecimal(str.strip());
        } catch (NumberFormatException | NullPointerException e) {
            return defaultValue;
        }
    }

    public static String formatDecimal(BigDecimal number, int scale) {
        if (number == null) return "0";
        return number.setScale(scale, RoundingMode.HALF_UP).stripTrailingZeros().toPlainString();
    }

    public static boolean isNumeric(String str) {
        if (str == null || str.isBlank()) return false;
        return str.matches("-?\\d+(\\.\\d+)?");
    }

    public static boolean isInRange(long value, long min, long max) {
        return value >= min && value <= max;
    }
}
```

## 9. 常用业务 Helper 示例

### 9.1 IP 工具

```java
public final class IpHelper {

    private IpHelper() {
        throw new UnsupportedOperationException("工具类禁止实例化");
    }

    public static String getClientIp(HttpServletRequest request) {
        String ip = request.getHeader("X-Forwarded-For");
        if (ip == null || ip.isBlank() || "unknown".equalsIgnoreCase(ip)) {
            ip = request.getHeader("X-Real-IP");
        }
        if (ip == null || ip.isBlank() || "unknown".equalsIgnoreCase(ip)) {
            ip = request.getRemoteAddr();
        }
        // 多级代理取第一个
        if (ip != null && ip.contains(",")) {
            ip = ip.split(",")[0].strip();
        }
        return ip;
    }

    public static boolean isInternalIp(String ip) {
        if (ip == null) return false;
        try {
            InetAddress addr = InetAddress.getByName(ip);
            return addr.isSiteLocalAddress() || addr.isLoopbackAddress();
        } catch (Exception e) {
            return false;
        }
    }
}
```

### 9.2 树形结构工具

```java
public final class TreeHelper {

    private TreeHelper() {
        throw new UnsupportedOperationException("工具类禁止实例化");
    }

    public static <T extends TreeNode<T>> List<T> buildTree(List<T> nodes) {
        if (CollectionHelper.isEmpty(nodes)) {
            return List.of();
        }

        Map<Long, List<T>> parentMap = nodes.stream()
            .collect(Collectors.groupingBy(
                n -> n.getParentId() == null ? 0L : n.getParentId()
            ));

        List<T> roots = parentMap.getOrDefault(0L, List.of());
        roots.forEach(root -> fillChildren(root, parentMap));
        return roots;
    }

    private static <T extends TreeNode<T>> void fillChildren(T parent, Map<Long, List<T>> parentMap) {
        List<T> children = parentMap.getOrDefault(parent.getId(), List.of());
        parent.setChildren(children);
        children.forEach(child -> fillChildren(child, parentMap));
    }

    public interface TreeNode<T> {
        Long getId();
        Long getParentId();
        void setChildren(List<T> children);
    }
}
```

## 10. Helper 编写检查清单

- [ ] 类声明为 `final`，防止继承
- [ ] 构造器声明为 `private`，并抛出 `UnsupportedOperationException`
- [ ] 所有方法声明为 `static`
- [ ] 方法为纯函数：相同输入→相同输出，无副作用
- [ ] 对入参做 null 检查（防御性编程）
- [ ] 不引用 Spring Bean（如需依赖注入→改为 Service）
- [ ] 包位置统一在 `helper` 包下
- [ ] 类名以 `Helper` 结尾，如 `DateTimeHelper`、`StringHelper`
- [ ] 常量定义为 `private static final`
- [ ] 不持有可变状态
