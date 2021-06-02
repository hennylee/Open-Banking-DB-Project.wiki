검색 결과를 받기 전에 검증 먼저 해야함

			```java
			  boolean found;
			  ResultSet rs;
			  ...
			  // execute the query and then
			  found = rs.next();
			  if (found)
			      System.out.println("Record found");
			  else
			      System.out.println("RECORD NOT FOUND");
			```