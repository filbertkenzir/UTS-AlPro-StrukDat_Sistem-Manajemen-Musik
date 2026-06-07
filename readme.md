# README - Sistem Manajemen Playlist & Pemutar Musik Virtual

Program pada `main.cpp` adalah aplikasi CLI untuk manajemen lagu yang menggabungkan:

1. **Single Linked List** (library lagu)
2. **Double Linked List** (playlist dengan prev/next)
3. **Circular Linked List** (repeat mode)
4. **Priority Queue** (antrian putar berdasarkan rating)
5. **Stack** (riwayat lagu diputar)

## Struktur Data

### `struct Song`
Menyimpan data lagu:
- `id`, `title`, `artist`, `genre`, `duration`, `rating`

Dan pointer yang dipakai lintas struktur:
- `next` untuk single linked list (library)
- `prev` + `dnext` untuk double linked list (playlist)
- `cnext` untuk circular linked list (repeat)

### `struct QueueNode`
Node antrian prioritas:
- `song`: pointer lagu
- `priority`: prioritas (diambil dari `rating`)
- `next`: pointer node berikutnya

### `struct StackNode`
Node stack riwayat:
- `song`: pointer lagu
- `next`: pointer node di bawahnya

---

## Global State di Namespace `MusicPlayer`

- `libraryHead`: head library
- `playlistHead`, `playlistTail`: head/tail playlist
- `circularHead`, `currentCircular`: head dan posisi saat ini untuk repeat mode
- `queueHead`: head priority queue
- `stackTop`: puncak stack history
- `songIdCounter`: counter ID otomatis

---

## Penjelasan Tiap Function

### `inline void printLine()`
**Kegunaan:** cetak garis pemisah tampilan.

**Logika:** menulis string garis horizontal ke output.

---

### `inline void printSong(Song* s)`
**Kegunaan:** menampilkan 1 lagu dengan format konsisten.

**Logika:**
1. Cetak ID, title, artist, genre.
2. Ubah `duration` (detik) menjadi format `menit:detik`.
3. Cetak rating.

---

### `void traverseLibrary(Song* head, void (*action)(Song*))`
**Kegunaan:** traversal generic library dengan callback.

**Logika:**
1. Mulai dari `head`.
2. Selama node ada, jalankan `action(curr)`.
3. Maju lewat `curr->next`.

---

### `void actionPrint(Song* s)`
**Kegunaan:** callback untuk mencetak lagu.

**Logika:** memanggil `printSong(s)`.

---

### `int searchSong(const string& keyword, void (*action)(Song*))`
**Kegunaan:** cari lagu berdasarkan **title** (substring, case-insensitive).

**Logika:**
1. Ubah keyword ke lowercase.
2. Traversal seluruh library.
3. Ubah title tiap lagu ke lowercase.
4. Jika title mengandung keyword, jalankan callback dan hitung.
5. Return total temuan.

---

### `int searchSong(const string& keyword, bool byArtist, void (*action)(Song*))`
**Kegunaan:** cari lagu berdasarkan **artist** (substring, case-insensitive).

**Logika:**
1. Ubah keyword ke lowercase.
2. Traversal library.
3. Ubah artist ke lowercase.
4. Jika artist mengandung keyword, jalankan callback dan hitung.
5. Return total temuan.

**Catatan:** parameter `byArtist` dipakai untuk membedakan overload signature.

---

### `Song* searchSong(int id)`
**Kegunaan:** cari lagu berdasarkan ID (exact match).

**Logika:** traversal library sampai ID ketemu; jika tidak ada return `nullptr`.

---

### `void addToLibrary(const string& title, const string& artist, const string& genre, int duration, int rating = 3)`
**Kegunaan:** tambah lagu baru ke library.

**Logika:**
1. Alokasi `Song` baru.
2. Isi field lagu dan set pointer ke `nullptr`.
3. Jika library kosong jadikan head; jika tidak, sambung di node terakhir.
4. Cetak pesan sukses.

**Catatan:** rating default = `3`.

---

### `void deleteFromLibrary(int id)`
**Kegunaan:** hapus lagu dari library berdasarkan ID.

**Logika:**
1. Jika library kosong, tampilkan pesan.
2. Cari node target sambil simpan pointer sebelumnya.
3. Jika tidak ketemu, tampilkan pesan.
4. Jika ketemu, relink list (kasus head/non-head), lalu `delete`.

---

### `void displayLibrary()`
**Kegunaan:** tampilkan seluruh isi library.

**Logika:** validasi kosong -> cetak header -> traversal dengan callback `actionPrint` -> cetak separator.

---

### `void addToPlaylist(int songId)`
**Kegunaan:** tambah lagu ke playlist dari library.

**Logika:**
1. Cari lagu di library berdasarkan ID.
2. Buat node baru (copy data lagu), pointer playlist diinisialisasi ulang.
3. Masukkan ke tail double linked list playlist.

**Penting:** playlist memakai **copy node**, bukan node asli library.

---

### `void deleteFromPlaylist(int songId)`
**Kegunaan:** hapus lagu dari playlist.

**Logika:**
1. Cari node dengan ID target pada playlist.
2. Jika tidak ada, tampilkan pesan.
3. Jika ada, relink `prev` dan `dnext` sesuai posisi (head/middle/tail).
4. Update `playlistHead/playlistTail` jika perlu, lalu `delete`.

---

### `void displayPlaylist()`
**Kegunaan:** tampilkan isi playlist.

**Logika:** traversal dari `playlistHead` melalui `dnext`, cetak dengan nomor urut.

---

### `void pushHistory(Song* s)`
**Kegunaan:** push lagu ke stack riwayat.

**Logika:**
1. Buat `StackNode` baru.
2. Set `node->song = s`.
3. Tautkan ke top lama (`node->next = stackTop`).
4. Geser `stackTop = node`.

**Peran:** jadi fungsi terpusat untuk pencatatan history dari fitur pemutaran.

---

### `void popHistory()`
**Kegunaan:** menghapus lagu paling atas dari stack riwayat (LIFO).

**Logika:**
1. Jika `stackTop == nullptr`, fungsi langsung selesai.
2. Simpan node top saat ini ke variabel sementara.
3. Tampilkan detail lagu yang akan di-pop dengan `printSong(tmp->song)`.
4. Geser `stackTop` ke node berikutnya.
5. Hapus node lama dengan `delete`.

---

### `void playlistNext(Song*& current)`
**Kegunaan:** pindah ke lagu berikutnya di playlist.

**Logika:**
1. Jika `current` kosong atau sudah di akhir playlist, tampilkan pesan.
2. Jika masih ada, geser ke `current->dnext`.
3. Cetak lagu aktif.

**Catatan:** baris pencatatan history pada fungsi ini masih di-comment.

---

### `void playlistPrev(Song*& current)`
**Kegunaan:** pindah ke lagu sebelumnya di playlist.

**Logika:**
1. Jika `current` kosong atau sudah di awal playlist, tampilkan pesan.
2. Jika masih ada, geser ke `current->prev`.
3. Cetak lagu aktif.

**Catatan:** baris pencatatan history pada fungsi ini masih di-comment.

---

### `void buildCircularFromPlaylist()`
**Kegunaan:** bangun circular linked list dari playlist untuk repeat mode.

**Logika:**
1. Reset pointer circular (`circularHead`, `currentCircular`).
2. Jika playlist kosong, proses dibatalkan.
3. Salin tiap node playlist ke list circular baru.
4. Sambungkan tail ke head (`tail->cnext = circularHead`).
5. Set `currentCircular` ke head dan tampilkan jumlah lagu.

---

### `void playNextCircular()`
**Kegunaan:** putar lagu di mode repeat lalu maju ke lagu selanjutnya.

**Logika:**
1. Jika mode circular belum aktif, tampilkan pesan.
2. Cetak lagu saat ini (`currentCircular`).
3. Geser ke node berikutnya (`currentCircular = currentCircular->cnext`).
4. Simpan ke riwayat lewat `pushHistory(currentCircular)`.

---

### `void enqueue(int songId)`
**Kegunaan:** tambah lagu ke priority queue berdasarkan rating.

**Logika:**
1. Cari lagu dari library.
2. Buat `QueueNode` baru (`priority = rating`).
3. Sisipkan secara descending (rating tertinggi di depan).
4. Cetak konfirmasi.

---

### `void dequeue()`
**Kegunaan:** putar lagu prioritas tertinggi dari queue.

**Logika:**
1. Jika queue kosong, tampilkan pesan.
2. Ambil node head queue.
3. Catat ke history dengan `pushHistory(front->song)`.
4. Cetak lagu yang diputar.
5. Hapus node queue yang sudah diambil.

---

### `void displayQueue()`
**Kegunaan:** tampilkan isi antrian priority queue.

**Logika:** traversal seluruh `QueueNode`, tampilkan urutan + prioritas + detail lagu.

---

### `void displayHistory()`
**Kegunaan:** tampilkan riwayat lagu dari stack (LIFO).

**Logika:** traversal dari `stackTop`; item paling baru ditampilkan lebih dulu.

---

### `void cleanup()`
**Kegunaan:** membebaskan seluruh memori dinamis sebelum program selesai.

**Logika:**
1. Hapus semua node library.
2. Hapus semua node playlist.
3. Untuk circular list: putus dulu loop circular, lalu hapus satu per satu.
4. Hapus semua node queue.
5. Hapus semua node stack.

---

### `string inputLine(const string& prompt)`
**Kegunaan:** helper input string dengan `getline`.

**Logika:** tampilkan prompt -> baca satu baris penuh -> kembalikan string.

---

### `int main()`
**Kegunaan:** entry point aplikasi dan pengendali seluruh menu.

**Logika utama:**
1. Inisialisasi data dummy ke library.
2. Jalankan menu `do-while` sampai user pilih `0`.
3. Tiap pilihan menu memanggil function terkait:
   - Tambah/hapus/tampilkan/cari library
   - Tambah/hapus/tampilkan/navigasi playlist
   - Putar dari priority queue
   - Aktifkan & putar repeat circular
   - Tampilkan history dan pop history (stack)
4. Saat keluar program, panggil `MusicPlayer::cleanup()`.

---

## Ringkasan Alur Antarfungsi

1. Lagu disimpan di library (`addToLibrary`).
2. Lagu library bisa disalin ke playlist (`addToPlaylist`).
3. Playlist bisa dibangun jadi circular repeat (`buildCircularFromPlaylist`).
4. Lagu diputar dari priority queue (`enqueue` + `dequeue`).
5. Riwayat dipusatkan lewat `pushHistory(...)`, bisa dilihat dengan `displayHistory()`, dan dihapus teratasnya dengan `popHistory()`.

--- 

`Made by Kaysan Jago & codex 5.3 dengan token HIGH jadi mahal, trims`
