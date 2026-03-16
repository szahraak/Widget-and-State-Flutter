# Tugas Penjelasan Kode Minggu 2

```
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  // This widget is the root of your application.
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepPurple),
        useMaterial3: true,
      ),
      home: const RowColumnPage(),
    );
  }
}

class RowColumnPage extends StatelessWidget {
  const RowColumnPage({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    MediaQueryData mediaQueryData = MediaQuery.of(context);
    double screenWidth = mediaQueryData.size.width;
    double screenHeight = mediaQueryData.size.height;
    return Scaffold(
      appBar: AppBar(
        title: const Text(
          'My First App',
          style: TextStyle(color: Colors.black),
        ),
        backgroundColor: Colors.orange[200],
        centerTitle: true,
      ),
      body: Column(
        crossAxisAlignment: CrossAxisAlignment.center,
        mainAxisAlignment: MainAxisAlignment.center,
        children: <Widget>[
          Container(
            child: AspectRatio(
              aspectRatio: 1.0,
              child: Container(
                width: MediaQuery.of(context).size.width,
                margin: EdgeInsets.fromLTRB(20.0, 5.0, 20.0, 10.0),
                padding: EdgeInsets.all(20.0),
                color: Colors.lightBlue[100],
                child: Center(
                  child: Image.network(
                    'https://picsum.photos/200',
                    fit: BoxFit.cover,
                    width: 500,
                  ),
                ),
              ),
            ),
          ),
          Container(
            width: MediaQuery.of(context).size.width,
            margin: EdgeInsets.fromLTRB(20.0, 5.0, 20.0, 10.0),
            padding: EdgeInsets.all(20.0),
            color: Colors.pink[200],
            child: Text('What image is that', style: TextStyle(fontSize: 16)),
          ),
          Container(
            width: MediaQuery.of(context).size.width,
            color: Colors.yellow[200],
            padding: EdgeInsets.all(20.0),
            margin: EdgeInsets.fromLTRB(20.0, 5.0, 20.0, 5.0),
            child: Row(
              mainAxisAlignment: MainAxisAlignment.spaceEvenly,
              crossAxisAlignment: CrossAxisAlignment.start,
              children: <Widget>[
                Column(children: [Icon(Icons.food_bank), Text("Food")]),
                Column(children: [Icon(Icons.landscape), Text("Scenery")]),
                Column(children: [Icon(Icons.people), Text("People")]),
              ],
            ),
          ),
          CounterCard(),
        ],
      ),
    );
  }
}

class CounterCard extends StatefulWidget {
  const CounterCard({super.key});

  @override
  State<CounterCard> createState() => _CounterCardState();
}

class _CounterCardState extends State<CounterCard> {
  int _counter = 0; // This is the state (data) that changes.

  void _incrementCounter() {
    setState(() {
      _counter++; // Update the state.
    });
  }

  @override
  Widget build(BuildContext context) {
    return Container(
      margin: EdgeInsets.fromLTRB(20.0, 5.0, 20.0, 5.0),
      padding: EdgeInsets.all(20.0),
      width: MediaQuery.of(context).size.width,
      color: Colors.cyan[100],
      child: Row(
        mainAxisAlignment: MainAxisAlignment.spaceBetween,
        children: [
          Text("Counter here: $_counter", style: TextStyle(fontSize: 16)),
          Container(
            color: Colors.cyan[200],
            padding: EdgeInsets.all(5.0),
            child: IconButton(
              onPressed: _incrementCounter,
              icon: Icon(Icons.add, color: Colors.black, size: 16),
            ),
          ),
        ],
      ),
    );
  }
}
```

Kode ini merupakan contoh kode flutter yang membuat aplikasi sederhana yang menampilkan gambar, teks, beberapa ikon kategori, dan counter yang bisa bertambah saat tombol ditekan.

## Root Aplikasi
```
void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  // This widget is the root of your application.
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepPurple),
        useMaterial3: true,
      ),
      home: const RowColumnPage(),
    );
  }
}
```
### Penjelasan
- **void main()**: void main() memanggil fungsi `runApp()` yang digunakan untuk menjalankan aplikasi Flutter yang kemudian menampilkan widget `MyApp`.
- **MyApp**: `MyApp` adalah widget utama yang menjadi root aplikasi. `MyApp` adalah StatelessWidget, artinya widget ini tidak memiliki state yang berubah. Widget ini bersifat immutable dan hanya akan di-rebuild jika parent-nya berubah.
- **MaterialApp**: Widget kontainer yang menyediakan material design theme dan struktur dasar aplikasi Flutter.
- **Tema**: Mengatur warna dasar aplikasi dengan `deepPurple` dan mengaktifkan Material 3 design system.
- **Home**: Menentukan halaman pertama yang ditampilkan adalah `RowColumnPage()`.

## Row Column Page
```
class RowColumnPage extends StatelessWidget {
  const RowColumnPage({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    MediaQueryData mediaQueryData = MediaQuery.of(context);
    double screenWidth = mediaQueryData.size.width;
    double screenHeight = mediaQueryData.size.height;
    return Scaffold(
      appBar: AppBar(
        title: const Text(
          'My First App',
          style: TextStyle(color: Colors.black),
        ),
        backgroundColor: Colors.orange[200],
        centerTitle: true,
      ),
      body: Column(
        crossAxisAlignment: CrossAxisAlignment.center,
        mainAxisAlignment: MainAxisAlignment.center,
        children: <Widget>[
          Container(
            child: AspectRatio(
              aspectRatio: 1.0,
              child: Container(
                width: MediaQuery.of(context).size.width,
                margin: EdgeInsets.fromLTRB(20.0, 5.0, 20.0, 10.0),
                padding: EdgeInsets.all(20.0),
                color: Colors.lightBlue[100],
                child: Center(
                  child: Image.network(
                    'https://picsum.photos/200',
                    fit: BoxFit.cover,
                    width: 500,
                  ),
                ),
              ),
            ),
          ),
          Container(
            width: MediaQuery.of(context).size.width,
            margin: EdgeInsets.fromLTRB(20.0, 5.0, 20.0, 10.0),
            padding: EdgeInsets.all(20.0),
            color: Colors.pink[200],
            child: Text('What image is that', style: TextStyle(fontSize: 16)),
          ),
          Container(
            width: MediaQuery.of(context).size.width,
            color: Colors.yellow[200],
            padding: EdgeInsets.all(20.0),
            margin: EdgeInsets.fromLTRB(20.0, 5.0, 20.0, 5.0),
            child: Row(
              mainAxisAlignment: MainAxisAlignment.spaceEvenly,
              crossAxisAlignment: CrossAxisAlignment.start,
              children: <Widget>[
                Column(children: [Icon(Icons.food_bank), Text("Food")]),
                Column(children: [Icon(Icons.landscape), Text("Scenery")]),
                Column(children: [Icon(Icons.people), Text("People")]),
              ],
            ),
          ),
          CounterCard(),
        ],
      ),
    );
  }
}
```
### Penjelasan
- **RowColumnPage**: `RowColumnPage` adalah halaman utama aplikasi. `RowColumnPage` merupakan StatelessWidget yang tidak memiliki state yang berubah-ubah, hanya menampilkan UI secara statis.
- **Scaffold**: Widget yang menyediakan struktur tata letak elemen dasar Material Design. Bertindak sebagai "skeleton" dari layar untuk mengatur elemen umum UI, seperti `AppBar`, `floatingActionButton`, dan `body`.
- **AppBar**: Menampilkan title 'My First App' dengan background warna orange dan centered title.
- **MediaQuery**: Digunakan untuk mendapatkan ukuran layar device sehingga widget bisa responsive terhadap berbagai ukuran layar.
- **Column & Row**: Column mengatur widget secara vertikal, sementara Row secara horizontal. `RowColumnPage` menggunakan column yang memiliki properti CrossAxisAlignment serta MainAxisAlignment berada di center, sehingga komponen berada tepat di tengah layar.
- **Container**: Widget fleksibel untuk menampung child widget dengan properti styling seperti margin, padding, color, dan width. `RowColumnPage` memiliki 3 container yang masing-masing digunakan untuk menampilkan gambar dari internet, menampilkan text, serta menampilkan 3 icon.
- **Container Gambar**: `AspectRasio` digunakan untuk menjaga rasio ukuran widget, pada kode ini digunakan rasio 1 (panjang = lebar). `Image.network` menampilkan gambar dari URL internet dengan fit `BoxFit.cover` sehingga gambar memenuhi container.
- **Container Text**: Menampilkan teks "What image is that" dengan background warna pink.
- **Container Icon**: Row digunakan untuk menyusun widget secara horizontal. Di dalam Row terdapat 3 Column yang masing-masing berisi icon dan text.
- **CounterCard**: Memanggil widget `CounterCard` di akhir.

## Counter Card
```
class CounterCard extends StatefulWidget {
  const CounterCard({super.key});

  @override
  State<CounterCard> createState() => _CounterCardState();
}

class _CounterCardState extends State<CounterCard> {
  int _counter = 0; // This is the state (data) that changes.

  void _incrementCounter() {
    setState(() {
      _counter++; // Update the state.
    });
  }

  @override
  Widget build(BuildContext context) {
    return Container(
      margin: EdgeInsets.fromLTRB(20.0, 5.0, 20.0, 5.0),
      padding: EdgeInsets.all(20.0),
      width: MediaQuery.of(context).size.width,
      color: Colors.cyan[100],
      child: Row(
        mainAxisAlignment: MainAxisAlignment.spaceBetween,
        children: [
          Text("Counter here: $_counter", style: TextStyle(fontSize: 16)),
          Container(
            color: Colors.cyan[200],
            padding: EdgeInsets.all(5.0),
            child: IconButton(
              onPressed: _incrementCounter,
              icon: Icon(Icons.add, color: Colors.black, size: 16),
            ),
          ),
        ],
      ),
    );
  }
}
```
### Penjelasan
- **CounterCard**: `CounterCard` adalah StatefulWidget yang memiliki state yang dapat berubah. StatefulWidget memerlukan pembuatan State class terpisah.
- **createState()**: Method yang mengembalikan instance dari State class `_CounterCardState`. Ini dipanggil sekali saat widget pertama kali dibuat.
- **State Class (_CounterCardState)**: Kelas yang mewarisi `State<CounterCard>` dan mengelola data mutable. Kelas ini menyimpan variabel `_counter` yang bisa berubah.
- **Variabel _counter**: Variabel int yang menyimpan nilai counter saat ini.
- **_incrementCounter()**: Method yang menaikkan nilai `_counter` sebesar 1 dan membungkusnya dalam `setState()` sehingga perubahan ter-render ke UI.
- **Tampilan Container CounterCard**: Container yang mengatur properti styling margin, padding, width, dan color. Menggunakan Row dengan properti MainAxisAlignment.spaceBetween yang berisikan text dan tombol icon. 
- **Text counter**: `Text("Counter here: $_counter")` memunculkan string yang disertai nilai dari variabel `_counter`. Setiap kali state berubah dan rebuild terjadi, nilai `_counter` baru ditampilkan.
- **IconButton**: Widget yang menampilkan button berisi icon plus. Saat tombol ditekan, ia memanggil fungsi `_incrementCounter()` sehingga nilai `_counter` akan bertambah.