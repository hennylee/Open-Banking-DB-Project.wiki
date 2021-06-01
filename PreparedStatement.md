
## Insert

```java
PreparedStatement pstmt = conn.prepareStatement(sb.toString());
pstmt.executeUpdate(); // commit 까지 완료
```