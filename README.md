4.
import java.util.*; 

public class BellmanFordPathVector {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int INF = 99999;

        System.out.print("Enter vertices: ");
        int n = sc.nextInt();

        int[][] a = new int[n][n];
        int[] d = new int[n];
        String[] path = new String[n];

        System.out.println("Enter cost matrix:");
        for (int i = 0; i < n; i++)
            for (int j = 0; j < n; j++)
                a[i][j] = sc.nextInt();

        System.out.print("Enter source: ");
        int s = sc.nextInt();

        Arrays.fill(d, INF);
        d[s] = 0;
        path[s] = "" + s;

        for (int k = 1; k < n; k++)
            for (int i = 0; i < n; i++)
                for (int j = 0; j < n; j++)
                    if (d[i] != INF && a[i][j] != INF &&
                        d[i] + a[i][j] < d[j]) {
                        d[j] = d[i] + a[i][j];
                        path[j] = path[i] + " -> " + j;
                    }

        System.out.println("Shortest Paths:");
        for (int i = 0; i < n; i++)
            if (d[i] == INF)
                System.out.println(i + ": No path");
            else
                System.out.println(i + ": Cost = " + d[i] +
                        ", Path = " + path[i]);

        sc.close();
    }
}




5.

serverfile 

import java.io.*;
import java.net.*;

public class FileServer {
    public static void main(String[] args) throws Exception {
        ServerSocket ss = new ServerSocket(5000);
        System.out.println("Server waiting...");
        Socket s = ss.accept();

        BufferedReader in = new BufferedReader(
            new InputStreamReader(s.getInputStream()));

        PrintWriter out = new PrintWriter(
            s.getOutputStream(), true);

        File f = new File(in.readLine());

        if (f.isFile()) {
            BufferedReader br = new BufferedReader(
                new FileReader(f));

            String line;
            while ((line = br.readLine()) != null)
                out.println(line);

            br.close();
        } else
            out.println("File not found");

        s.close();
        ss.close();
    }
}


clientfile

import java.io.*;
import java.net.*;
import java.util.*;

public class FileClient {
    public static void main(String[] args) throws Exception {
        Socket s = new Socket("localhost", 5000);
        Scanner sc = new Scanner(System.in);

        PrintWriter out = new PrintWriter(
            s.getOutputStream(), true);

        BufferedReader in = new BufferedReader(
            new InputStreamReader(s.getInputStream()));

        System.out.print("Enter file name: ");
        out.println(sc.nextLine());

        String line;
        while ((line = in.readLine()) != null)
            System.out.println(line);

        s.close();
        sc.close();
    }
}


6.

udpserver

import java.net.*;
import java.util.*;

public class UDPServer {
    public static void main(String[] args) throws Exception {
        DatagramSocket s = new DatagramSocket(5000);
        Scanner sc = new Scanner(System.in);
        InetAddress ip = InetAddress.getByName("localhost");

        while (true) {
            System.out.print("Enter message: ");
            String msg = sc.nextLine();
            byte[] b = msg.getBytes();

            s.send(new DatagramPacket(b, b.length, ip, 5001));

            if (msg.equalsIgnoreCase("exit"))
                break;
        }

        s.close();
        sc.close();
    }
}



udpclient 


import java.net.*;

public class UDPClient {
    public static void main(String[] args) throws Exception {
        DatagramSocket s = new DatagramSocket(5001);
        System.out.println("Waiting for messages...");

        while (true) {
            byte[] b = new byte[1024];
            DatagramPacket p = new DatagramPacket(b, b.length);
            s.receive(p);

            String msg = new String(b, 0, p.getLength());
            System.out.println("Server: " + msg);

            if (msg.equalsIgnoreCase("exit"))
                break;
        }

        s.close();
    }
}



7.


import java.util.*;

public class LeakyBucket {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter capacity: ");
        int c = sc.nextInt();

        System.out.print("Enter output rate: ");
        int r = sc.nextInt();

        System.out.print("Enter number of packets: ");
        int n = sc.nextInt(), b = 0;

        for (int i = 1; i <= n; i++) {
            System.out.print("Enter packet size: ");
            b += sc.nextInt();

            if (b > c) {
                System.out.println("Overflow: " + (b - c));
                b = c;
            }

            int sent = Math.min(b, r);
            b -= sent;

            System.out.println("Transmitted: " + sent);
            System.out.println("Remaining: " + b);
        }

        while (b > 0) {
            int sent = Math.min(b, r);
            b -= sent;

            System.out.println("Transmitted: " + sent);
            System.out.println("Remaining: " + b);
        }

        System.out.println("Success");
        sc.close();
    }
}

