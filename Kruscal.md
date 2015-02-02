```java
	static class Kruskal {
		int n;
		List<int[]> edges;
		int unusedMax;

		public Kruskal(int n) {
			this.n = n;
			edges = new ArrayList<int[]>();
		}

		void addEdge(int u, int v, int cost) {
			edges.add(new int[] { u, v, cost });
		}
		
		void init(int unusedMax) {
			this.unusedMax = unusedMax;
			Collections.sort(edges, new Comparator<int[]>() {
				@Override
				public int compare(int[] o1, int[] o2) {
					return o1[2] - o2[2];
				}
			});
		}

		List<int[]> getEdges(int b) {
			UnionFind uf = new UnionFind(n);
			List<int[]> result = new ArrayList<int[]>();
			for (int[] edge : edges) {
				if (!(edge[0] < unusedMax && !((b & 1 << edge[0]) < 1))
						&& !(edge[1] < unusedMax && !((b & 1 << edge[1]) < 1))
						&& !uf.isSame(edge[0], edge[1])) {
					uf.unite(edge[0], edge[1]);
					result.add(edge);
				}
			}
			return result;
		}
	}
```