Welcome to the IncrementalGame-Firebase wiki!
# Technical Design Document
Incremental Game with Firebase

## Content version history
| Time |  ver  | author  | Changes |
|------|-------|---------|---------| 
| 06-10-2021  | 0.0 |  Krisna  | Initial Document |
| 06-10-2021  | 0.1 |  Krisna | Membuat 2 branch baru untuk save local dan save Cloud (Firebase) |

## Table of Content
## 1. Introduction
Incremental Game adalah sebuah Game idle yang player mendapatkan Gold secara auto dengan menunggu waktu idle atau dengan melakukan tap - tap pada area koin.

### 1.1. Purpose & Objective
Incremental ditargetkan untuk pemain casual agar dapat dimainkan di sela-sela aktifitas para pemain yang tidak ingin bermain terlalu sering melainkan hanya untuk menghabiskan waktu.
Permainan ini berkategori Game Idle yang dimana pemain tidak melakukan apapun untuk bermain. Target utama dalam game ini adalah untuk mendapatkan coin sebanyak-banyaknya dengan cara mengklik/tap dengan menggunakan dan mengupgrade resource untuk meningkatkan level agar mendapatkan gold yang lebih banyak sesuai level dari resourcenya

### 1.2. Project Scope
Pada game ini akan diimplementasikan fitur-fitur berikut:
•	Klik/tap untuk menambah gold (Tap to collect gold)
•	Menambah gold secara otomatis sesuai modifiernya ( Auto Collect Gold)
•	Membuka dan mengupgrade kemampuan pemain (Unlock Resource)
•	Membuat penyimpanan cloud dan local

##  2. Technical Overview
### 2.1. Target System Requirements
* Platform/OS: Android 4.1 API level 16
* RAM: 512MB

### 2.2. Tools Used

| Users | tool | use |
|-------|------|-----|
| Prog | Unity | 2018.3.3f1 |          
| Prog | Java SDK | jdk_v1.8.0_291 and jre_v1.8.0_291-b10 |           
| Prog | Firebase | Firebase Unity SDK |
| Prog | Android SDK | Android API Level 30 |

### 2.3. Engines & Middleware
Game ini akan dibuat menggunakan Unity2D game engine. UI dalam game pun akan menggunakan fitur Canvas UI dari Unity dan Database yang digunakan menggunakan Firebase yang diakses dengan library dari Firebase Unity SDK.

### 2.4. File Format

|Type|Extension|Description|
|------|------------|-------------|
 |Asset|.png|asset gambar untuk game|   
 |Asset|.ogg|asset audio untuk game|
 |Code|.cs|code C# untuk game|             

### 2.5. Technical Code
#### 2.5.1. Technical specification

|Type|Description|
|----|-----------|
|Platform|Android Mobile|              
|Programming language|C# 

## 3. Technical Feature
### 3.1. Unlock Resource
Ketika koin yang dimiliki player sudah cukup atau lebih besar daripada harga resource yang belum dibuka, maka player dapat membuka (unlock) resource tersebut.

#### 3.1.1. Implementation 1 – Active/Deadactive Game Object
Setiap resource unlock cost merupakan game object sehingga ketika game object tersebut active maka resource yang mewakili game object resource unlock cost tersebut akan ter-unlock.
    
#### 3.1.2. Selected Implementation
Fitur unlock resource akan menggunakan implementasi 1 karena lebih mudah dalam pengerjaannya

### 3.2. Tap to Collect Gold
Player dapat men-tap gambar koin pada layar untuk mendapatkan gold. Banyaknya gold yang didapat setiap tap adalah total output gold setiap resource yang sudah ter-unlock.

#### 3.2.1. Implementation 1 – Tap Area 
Membuat game object Tap Area yang mencakup semua area yang dapat di tap oleh player untuk mendapatkan gold.
 
#### 3.2.2. Selected Implementation
Dengan menggunakan Tap Area maka player dapat tap dimana saja asal didalam Tap Area tersebut.

### 3.3. Auto Collect Gold
Player akan mendapatkan gold secara otomatis tanpa perlu tap koin setiap detik. Jumlah gold yang didapatkan per detik adalah 10% dari output gold normal (dengan tap koin)

#### 3.3.1. Implementation 1 –  Game  Manager
Game manager akan mengeksekusi fungsi auto-collect setiap detik. Dalam fungsi tersebut dapat berisi menghitung jumlah gold yang didapat lalu tambahkan ke property total gold pada game manager

#### 3.3.2. Selected Implementation
Selected Implementation 1 yaitu game manager karena belum ada solusi lain

### 3.4. Local Save Data
Semua progress player akan disimpan di sebuah file save game, sehingga ketika game keluar progress tidak di-reset.

#### 3.4.1. Implementation 1 –  playerPrefs
Load data menggunakan PlayerPrefs. Data yang akan di load dalam bentuk JSON, maka kita perlu konversi ke class UserProgressData. Jika tidak didapatkan key datanya, maka perlu dibuatkan key baru dan load permainan baru.
#### 3.4.2. Implementation 2 - File
Buat file save game secara manual sehingga dapat dienkripsi dengan metode apapun.
#### 3.4.3. Selected Implementation
Selected Implementation 1 yaitu playerPrefs karena lebih cepat pengerjaannya dan sudah didukung oleh Unity.

### 3.5. Cloud Save Data
Save game lokal akan dikirim ke server cloud.

#### 3.5.1. Implementation 1 –  FireBase
Dapatkan cloud storage-nya terlebih dahulu. Kemudian dapatkan datanya dalam bentuk JSON. Lalu konversi data JSON tersebut ke class UserProgressData. Jika berhasil mendapatkan file JSON, maka load scene permainannya. Jika tidak berhasil mendapatkan file JSON, maka load game dari local storage.

#### 3.5.2. Selected Implementation
File save game akan disimpan di Storage Firebase, karena lebih mudah implementasinya serta Firebase sudah didesain untuk digunakan oleh aplikasi mobile.

## 4. Technical Design
### 4.1. Class Diagram
![](https://firebasestorage.googleapis.com/v0/b/dilo-incremental-games.appspot.com/o/Gambar%20TDD%2FClass%20Diagram.png?alt=media&token=ffac997a-f2fa-4197-8bf9-9ee11114204a)
### 4.2. Activity Diagram
![](https://firebasestorage.googleapis.com/v0/b/dilo-incremental-games.appspot.com/o/Gambar%20TDD%2FACTIVITY%20DIAGRAM%202.png?alt=media&token=46f86f82-abaf-4011-be5f-d7c9d0da1c81)
## *5. Administrative Data*
### *5.1 Firebase*
*Item|Value|Note*
:-----:|:-----:|:-----:
Google Firebase Account|krisnapramulya@gmail.com|Akun Gmail
Username|incrementalfirebase (Not Real)|Username Firebase
Password|Incrementalfirebase12 (Not Real)|PasswordFirebase
## 5. Other Notes
Dokumen ini dibuat dan digunakan untuk menyelesaikan tugas Dilo Game Academy