```java
	static class StringUtils {
		public static char[][] toCharArray(String[] strs) {
			int n = strs.length;
			char[][] cs = new char[n][];
			for (int k = 0; k < n; ++k) {
				cs[k] = strs[k].toCharArray();
			}
			return cs;
		}
		
		public static String reverse(String str) {
			return new StringBuilder(str).reverse().toString();
		}
	}
```