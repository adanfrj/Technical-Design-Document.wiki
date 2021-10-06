# INCREMENTAL GAME

## Content Version History<br>	
<table>
        <tr>
            <td>Time</td>
            <td>Ver.</td>
            <td>Author</td>
            <td>Changes</td>
        </tr>
        <tr>
            <td>09 - 09 - 2021</td>
            <td>0.0</td>
            <td>Adan</td>
            <td>Initial Prototype Game</td>
        </tr>
        <tr>
            <td>30 - 09 - 2021</td>
            <td>0.1</td>
            <td>Adan</td>
            <td>Implementasi Firebase</td>
        </tr>
        <tr>
            <td>02 - 10 - 2021</td>
            <td>0.2</td>
            <td>Adan</td>
            <td>Playtesting</td>
        </tr>
        <tr>
            <td>03 - 10 - 2021</td>
            <td>0.3</td>
            <td>Adan</td>
            <td>Game Rilis</td>
        </tr>
    </table>

## Table Of Content<br>

Content Version History<br>
1. Introduction<br>**
Purpose & Objective<br>	
2. Technical Overview<br>
Target System Requirement<br>	
Tools Used<br>
Engines & Middleware<br>	
File Format<br>	
Technical Code<br>
3. Technical Feature<br>
Collect Per Second<br>	
Tap To Earn Gold<br>	
Upgrade Role / Level<br>	
Gold Tambahan Untuk Level Tertentu<br>	
Implementasi Firebase<br>	
4. Technical Design<br>
Class Diagram<br>	
Activity Diagram<br>
5. Administrative Data<br>	
Server<br>	
Database<br>	
Other<br>	
6. Reusable Codes<br>
7. Other Notes

## 1. Introduction
Incremental game merupakan sebuah game casual dimana player memiliki tujuan untuk mengumpulkan gold sebanyak mungkin untuk meningkatkan progressnya didalam game. Player dapat men-tap / menyentuh koin untuk menghasilkan gold lebih banyak agar dapat memperkaya player.<br>

**1.1. Purpose & Objective<br>**
Game ini ditargetkan untuk pemain casual yang memainkan game di sela – sela aktifitas atau ketika pemain sedang bosan dan tidak tahu mau melakukan apa.
Target utama dari game ini adalah mengumpulkan gold sebanyak mungkin dengan melakukan tap pada koin untuk mengupgrade ke role – role (unlock achievement) tertentu yang tersedia didalam game. Semakin tinggi role yang diraih, maka tambahan bonus gold per click / second juga akan semakin besar.<br>

**1.2. Project Scope<br>**
Pada game ini, di implementasikan fitur – fitur berikut :<br>

•	Fitur collect per second untuk tambahan gold player.<br>
•	Tap To Earn gold<br>
•	Upgrade role / level<br>
•	Tambahan gold untuk setiap role yang diraih<br>
•	Implementasi firebase (save local / cloud )<br>

## 2. Technical Overview<br>
**2.1. Target System Requirement<br>**
* Platform / OS : Android 4.1 API Level<br>
* RAM : 512 MB

**2.2. Tool Used<br>**
<table>
        <tr>
            <td>Users</td>
            <td>Tool</td>
            <td>Use</td>
        </tr>
        <tr>
            <td>Programmer</td>
            <td>Firebase SDK</td>
            <td>Firebase SDK 8.3.0</td>
        </tr>
        <tr>
            <td>Programmer</td>
            <td>Android JDK</td>
            <td>OpenJDK 1.8.0_152</td>
        </tr>
        <tr>
            <td>Programmer</td>
            <td>Unity</td>
            <td>Ver. 2018.3.3f1</td>
        </tr>
        <tr>
            <td>Programmer</td>
            <td>API Compatibility Level</td>
            <td>.NET 4x</td>
        </tr>
        <tr>
            <td>Programmer</td>
            <td>Build System</td>
            <td>Gradle</td>
        </tr>
</table>


**2.3. Engines & Middleware<br>**
Game dibuat dengan menggunakan game engine Unity 2D dan tidak diterapkan physic didalam game.<br>

**2.4. File Format<br>**
<table>
        <tr>
            <td>Assets</td>
            <td>.png</td>
            <td>Image Used In Game</td>
        </tr>
        <tr>
            <td>Script Code</td>
            <td>.cs</td>
            <td>Game Script</td>
        </tr>
        <tr>
            <td>Font</td>
            <td>.tff</td>
            <td>Font Used In Game</td>
        </tr>
</table>

**2.5. Technical Code<br>**

2.5.1. Technical Specification<br>
<table>
        <tr>
            <td>Platform</td>
            <td>Android Mobile</td>
        </tr>
        <tr>
            <td>Programming Languange</td>
            <td>C#</td>
        </tr>
</table>


## 3. Technical Feature<br>

**3.1. Collect Per Second<br>**
Fitur collect per second adalah fitur penambahan gold per detik untuk player, semakin tinggi role achievement yang diperoleh player maka nilai penambahan gold per detik akan semakin besar. Problem yang ditemukan adalah fitur ini tidak berjalan sesuai dengan yang diharapkan. <br>

3.1.1.  Implementasi fungsi pada Game Manager<br>
Penambahan fungsi CollectPerSecond dan Unscaled delta time pada method Update() untuk selalu mengeksekusi CollectPerSecond setiap detik<br>

3.1.2.  Membuat script baru untuk eksekusi fitur<br>
Penambahan berupa script baru yang digunakan sebagai pengeksekusi fitur Collect Per Second.<br>

3.1.3.  Selected Implementation<br>
Implementasi fungsi CollectPerSecond pada method Update() di script Game Manager akan berguna sebagai pengeksekusi fitur penambahan gold setiap detik sehingga fitur dapat berjalan.<br>



**3.2. Tap To Earn Gold<br>**
Fitur tap to earn ini adalah fitur penambahan gold ketika player melakukan tap pada sprite coin  yang ada didalam game. 1 kali tap akan dihitung penambahan gold sebanyak +2. Problem yang ditemukan adalah coin tidak bereaksi ketika di tap dan tidak ada penambahan gold. <br>

3.2.1.  Implementasi RigidBody dan fungsi Tap to Collect<br>
Pada gameObject coin ditambahkan komponen RigidBody2D agar coin dapat bereaksi ketika di tap dan juga membuat script baru untuk menjalankan fungsi tap to collect.<br>

3.2.2.  Membuat script baru untuk mengatur tap area<br>
Pada gameObject coin ditambahkan script baru yang mengatur batas tap area dari coin sehingga coin dapat berinteraksi dengan tap player dan menambahkan gold.<br>

3.2.3.  Selected Implementation<br>
Penambahan komponen rigidbody2D pada gameObject Coin berguna agar coin dapat berinteraksi dengan sentuhan / tap player. Fungsi tap to collect berguna untuk penambahan gold sebanyak +2 ketika player melakukan tap pada gameObject coin.<br>



**3.3. Upgrade Role / Level<br>**
Fitur upgrade role / level ini adalah fitur peningkatan progress yang dijalani player. Dengan jumlah koin tertentu, player dapat melakukan upgrade ke role / level yang lebih tinggi. Tidak ditemukan problem pada proses pembuatan fitur ini. <br>

3.3.1.  Penambahan kode pada beberapa script, button dan listeners<br>
Ditambahkan button dan listenersnya untuk pengeksekusi fitur upgrade level. Ada penambahan beberapa kode pada script ResourceController dan GameManager.<br>

3.3.2.  Membuat script baru yang berfungsi sebagai pengeksekusi fitur<br>
Inherited script dari script GameManager yang berfungsi sebagai pengeksekusi fitur yang dibuat.<br>

3.3.3.  Selected Implementation<br>
Penambahan button dan listeners berguna untuk player mengupgrade level dalam game. Penambahan beberapa kode pada beberapa script berguna untuk menjalankan eksekusi apabila player menekan button upgrade level tersebut.<br>




**3.4. Gold Tambahan Untuk Role Tertentu<br>**
Fitur role gold tambahan ini adalah fitur penambahan gold sesuai dengan role yang telah dicapai. Semakin tinggi role yang dicapai, maka tambahan gold yang didapat player juga akan semakin besar. Tidak ditemukan problem dalam proses pembuatan fitur ini. <br>

3.4.1.  Penambahan kode pada beberapa script<br>
Ditambahkan kode baru pada script GameManager dan ResourceController yang digunakan sebagai eksekusi jumlah tambahan gold pada setiap role yang diraih.<br>

3.4.2.  Membuat Inherited Script<br>
Inherited script dari script ResourceController yang berfungsi sebagai pengeksekusi fitur yang dibuat.<br>

3.4.3.  Selected Implementation<br>
Dilakukan penambahan beberapa kode pada beberapa script karena berguna untuk menjalankan fungsi gold tambahan pada setiap jenis role tertentu yang telah diraih.<br>



**3.5. Implementasi Firebase<br>**
Fitur firebase ini adalah fitur untuk menyimpan semua data yang dilakukan didalam game, seperti game save dan analytic game report. Dalam proses implementasi, ditemukan problem pada aplikasi tidak bisa mengakses server cloud save. <br>

3.5.1.  Melakukan Resolve<br>
Resolve berfungsi untuk merefresh dependacies pada unity.<br>

3.5.2.  Membuat Force Resolve<br>
Force Resolve berfungsi untuk merefresh lengkap dependacies pada unity.<br>

3.5.3.  Selected Implementation<br>
Ketika setelah melakukan force resolve, fungsi cloud save dapat berjalan normal dan data terekspor ke server firebase.<br>


## 4. Technical Design<br>
**4.1. Class Diagram<br>**

![](https://github.com/adanfrj/Technical-Design-Document/blob/main/ClassDiagram.png)<br>

**4.2. Activity Diagram<br>**

![](https://github.com/adanfrj/Technical-Design-Document/blob/main/Activity%20Diagram.png)<br>


## 5. Administrative Data<br>

**5.1. Server<br>**

<table>
        <tr>
            <td>Item</td>
            <td>Value</td>
            <td>Note</td>
        </tr>
        <tr>
            <td>Host IP</td>
            <td>Tidak ada</td>
            <td>Tidak ada</td>
        </tr>
        <tr>
            <td>Domain Name</td>
            <td>Adanfrj-incremental-game.appspot.com</td>
            <td>Storage Bucket</td>
        </tr>
        <tr>
            <td>Username</td>
            <td>mramadhan742@gmail.com</td>
            <td>Username Firebase</td>
        </tr>
        <tr>
            <td>Password</td>
            <td>Qwertyu1211</td>
            <td>Password Firebase</td>
        </tr>
</table>


**5.2. Database<br>**

<table>
        <tr>
            <td>Item</td>
            <td>Value</td>
            <td>Note</td>
        </tr>
        <tr>
            <td>Host IP</td>
            <td>Tidak ada</td>
            <td>Tidak ada</td>
        </tr>
        <tr>
            <td>Domain Name</td>
            <td>Adanfrj-incremental-game.appspot.com</td>
            <td>Storage Bucket</td>
        </tr>
        <tr>
            <td>Username</td>
            <td>mramadhan742@gmail.com</td>
            <td>Username Firebase</td>
        </tr>
        <tr>
            <td>Password</td>
            <td>Qwertyu1211</td>
            <td>Password Firebase</td>
        </tr>
        <tr>
            <td>DB Username</td>
            <td>Tidak ada</td>
            <td>Tidak ada</td>
        </tr>
        <tr>
            <td>DB Password</td>
            <td>Tidak ada</td>
            <td>Tidak ada</td>
        </tr>
</table>



**5.3. Other<br>**

<table>
        <tr>
            <td>Item</td>
            <td>Value</td>
            <td>Note</td>
        </tr>
        <tr>
            <td>Google Store Account</td>
            <td>Tidak ada</td>
            <td>Tidak ada</td>
        </tr>
        <tr>
            <td>Apple Developer ID</td>
            <td>Tidak ada</td>
            <td>Tidak ada</td>
        </tr>
        <tr>
            <td>Username</td>
            <td>Tidak ada</td>
            <td>Tidak ada</td>
        </tr>
        <tr>
            <td>Password</td>
            <td>Tidak ada</td>
            <td>Tidak ada</td>
        </tr>
       
</table><br>

## 6. Reusable Codes<br>
Dalam project ini tidak ada Reusable Codes. <br>

## 7. Other Notes<br>
Tidak ada catatan. <br>