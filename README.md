Test Plan 1:
![Hasil Test View Results in Table](screenshots/test_plan_1_view_results_in_table.png)
![Hasil Test Summary Report](screenshots/test_plan_1_summary_report.png)
![Hasil Test Graph Results](screenshots/test_plan_1_graph_results.png)

Test Plan 2:
![Hasil Test View Results in Table](screenshots/test_plan_2_view_results_in_table.png)
![Hasil Test Summary Report](screenshots/test_plan_2_summary_report.png)
![Hasil Test Graph Results](screenshots/test_plan_2_graph_results.png)

Test Plan 3:
![Hasil Test View Results in Table](screenshots/test_plan_3_view_results_in_table.png)
![Hasil Test Summary Report](screenshots/test_plan_3_summary_report.png)
![Hasil Test Graph Results](screenshots/test_plan_3_graph_results.png)

Test Results File:
![Hasil Test Results 1](screenshots/testresults1.png)
![Hasil Test Results 2](screenshots/testresults2.png)
![Hasil Test Results 3](screenshots/testresults3.png)


**REFLECTION**

1. What is the difference between the approach of performance testing with JMeter and profiling with IntelliJ Profiler in the context of optimizing application performance?

JMeter berfokus pada tampilan luar (black-box). Tujuannya untuk melihat seberapa tangguh aplikasi menerima beban (latency, throughput, error rate) dari perspektif user.

IntelliJ Profiler Berfokus pada jeroan aplikasi (white-box). Tujuannya mencari tahu di baris kode mana waktu CPU paling banyak habis atau memori paling banyak bocor.

2. How does the profiling process help you in identifying and understanding the weak points in your application?

Profiling membantu dengan visualisasi seperti Flame Graph dan Method List. Kita bisa melihat method mana yang "paling lebar" (paling lama jalan). Contohnya tadi, kita jadi tahu kalau getAllStudentsWithCourses itu titik lemahnya karena dia melakukan ribuan query (N+1) yang nggak perlu.

3. Do you think IntelliJ Profiler is effective in assisting you to analyze and identify bottlenecks in your application code?
   
Ya, Intellij Profiler sangat efektif. IntelliJ Profiler sangat membantu dalam memetakan call stack. Kita bisa melihat hubungan antar method dan mendeteksi apakah masalahnya ada di logika kita, di database (JPA/Hibernate), atau di library eksternal.

4. What are the main challenges you face when conducting performance testing and
profiling, and how do you overcome these challenges?

Tantangan yang saya alami di antaranya adlalah masalah warmup (JIT Compiler), method yang hilang karena terlalu cepat (sampling issues), dan menu yang tidak konsisten antar versi. Untuk itu, solusinya dengan melakukan warmup (hit endpoint beberapa kali sebelum direkam), menaikkan beban JMeter agar method tertangkap profiler, dan menggunakan teknik manual (seperti tabel perbandingan) jika fitur otomatis Compare tidak muncul.

5. What are the main benefits you gain from using IntelliJ Profiler for profiling your
application code?

Visibilitas: Bisa melihat bottleneck secara visual (Flame Graph).

Akurasi: Mendapatkan data CPU Time hingga satuan milidetik.

Integrasi: Langsung bisa navigasi dari grafik profiler ke baris kode yang bermasalah di IntelliJ.

6. How do you handle situations where the results from profiling with IntelliJ Profiler are not
entirely consistent with findings from performance testing using JMeter?

Situasi ini biasanya terjadi karena perbedaan unit yang diukur. JMeter mengukur Round Trip Time (termasuk jaringan), sedangkan Profiler hanya mengukur eksekusi di dalam JVM.

Cara handle: Fokus pada tren penurunan. Jika JMeter menunjukkan aplikasi lebih cepat secara keseluruhan, dan Profiler menunjukkan CPU Time method berkurang, maka optimasi dianggap berhasil meskipun angka persisnya berbeda.

7. What strategies do you implement in optimizing application code after analyzing results
from performance testing and profiling? How do you ensure the changes you make do
not affect the application's functionality?

Strategi yang saya gunakan adalah menggunakan Join Fetch atau Eager Loading untuk mengatasi N+1 Query, melakukan caching, atau memperbaiki algoritma yang kompleksitasnya terlalu tinggi. Lalu, untuk menjaga fungsi, selalu jalankan Unit Test setelah refactor untuk memastikan output data tetap sama. Selain itu, lakukan verifikasi hasil respon di JMeter, dengan memastikan respon status 200 OK dan respon json tidak berubah.
