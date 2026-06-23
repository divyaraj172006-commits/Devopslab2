import java.util.*;

public class Main {

    static long[] logId;
    static int[] priority;
    static long[] timestamp;
    static int[] index;
    static int[] temp;

    static void mergeSort(int left, int right) {
        if (left >= right) return;

        int mid = (left + right) / 2;

        mergeSort(left, mid);
        mergeSort(mid + 1, right);

        int i = left, j = mid + 1, k = left;

        while (i <= mid && j <= right) {
            if (comesBefore(index[i], index[j])) {
                temp[k++] = index[i++];
            } else {
                temp[k++] = index[j++];
            }
        }

        while (i <= mid) temp[k++] = index[i++];
        while (j <= right) temp[k++] = index[j++];

        for (i = left; i <= right; i++) {
            index[i] = temp[i];
        }
    }

    static boolean comesBefore(int a, int b) {
        // Higher priority first (1 > 2 > 3)
        if (priority[a] != priority[b]) {
            return priority[a] < priority[b];
        }

        // Earlier timestamp first
        if (timestamp[a] != timestamp[b]) {
            return timestamp[a] < timestamp[b];
        }

        // Maintain original input order (stable)
        return a < b;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();

        logId = new long[n];
        priority = new int[n];
        timestamp = new long[n];

        index = new int[n];
        temp = new int[n];

        for (int i = 0; i < n; i++) {
            logId[i] = sc.nextLong();
            priority[i] = sc.nextInt();
            timestamp[i] = sc.nextLong();
            index[i] = i;
        }

        mergeSort(0, n - 1);

        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < n; i++) {
            if (i > 0) sb.append(" ");
            sb.append(logId[index[i]]);
        }

        System.out.println(sb);
        sc.close();
    }
}

















import java.util.*;

public class Main {

    static String[] arr;
    static int[] dist;
    static int[] idx;
    static int[] temp;

    static boolean comesBefore(int a, int b) {
        // Smaller ladder distance first
        if (dist[a] != dist[b]) {
            return dist[a] < dist[b];
        }

        // Lexicographical order
        int cmp = arr[a].compareTo(arr[b]);
        if (cmp != 0) {
            return cmp < 0;
        }

        // Maintain input order if completely equal
        return a < b;
    }

    static void mergeSort(int left, int right) {
        if (left >= right) return;

        int mid = (left + right) / 2;

        mergeSort(left, mid);
        mergeSort(mid + 1, right);

        int i = left;
        int j = mid + 1;
        int k = left;

        while (i <= mid && j <= right) {
            if (comesBefore(idx[i], idx[j])) {
                temp[k++] = idx[i++];
            } else {
                temp[k++] = idx[j++];
            }
        }

        while (i <= mid) {
            temp[k++] = idx[i++];
        }

        while (j <= right) {
            temp[k++] = idx[j++];
        }

        for (i = left; i <= right; i++) {
            idx[i] = temp[i];
        }
    }

    static int ladderDistance(String s, String ref) {
        int count = 0;
        for (int i = 0; i < s.length(); i++) {
            if (s.charAt(i) != ref.charAt(i)) {
                count++;
            }
        }
        return count;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        String ref = sc.next();

        arr = new String[n];
        dist = new int[n];
        idx = new int[n];
        temp = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.next();
            dist[i] = ladderDistance(arr[i], ref);
            idx[i] = i;
        }

        mergeSort(0, n - 1);

        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < n; i++) {
            sb.append(arr[idx[i]]).append("\n");
        }

        System.out.print(sb);

        sc.close();
    }
}
