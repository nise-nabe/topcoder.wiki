```java
package gcj;

import lombok.Builder;
import lombok.extern.slf4j.Slf4j;

import java.io.*;
import java.util.Scanner;
import java.util.concurrent.Executors;
import java.util.stream.Collectors;
import java.util.stream.IntStream;

@Slf4j
@Builder
public class GCJMain implements Comparable<GCJMain> {
    @Override
    public int compareTo(GCJMain o) {
        return t - o.t;
    }

    @Override
    public String toString() {
        return String.format("Case #%d: %s", t, output);
    }

    public static void main(String[] args) throws IOException {
        InputStream is = System.in;
        boolean debug = true; // TODO
        if (debug) {
            PipedOutputStream pos = new PipedOutputStream();
            PrintWriter pw = new PrintWriter(pos);

            is = new PipedInputStream(pos);

            Executors.newSingleThreadExecutor().execute(() -> {
                pw.println(""); // TODO sample input
                pw.close();
            });
        } else {
            System.setOut(new PrintStream(new FileOutputStream("output.txt")));
        }

        Scanner s = new Scanner(is);
        IntStream.iterate(1, t -> 1 + t).limit(Integer.valueOf(s.nextLine()))
                .mapToObj(i -> GCJMain.builder().t(i).s(GCJMain.input(s)).build())
                .collect(Collectors.toList())
                .parallelStream().map(GCJMain::run).sorted()
                .collect(Collectors.toList())
                .forEach(System.out::println);
    }

    private int t;
    private Scanner s;
    private String output;
    public static Scanner input(Scanner s) {
        return new Scanner(s.nextLine()); // TODO parse input
    }

    private IntStream it(int init) {
        return IntStream.iterate(init, i -> i + 1);
    }

    public GCJMain run() {
        // TODO main logic
        return this;
    }
}
```
```