# projek1
# Sistem Manajemen Perpustakaan 

## Deskripsi
Projek ini merupakan aplikasi manajemen perpustakaan sederhana
menggunakan bahasa Python dengan konsep Pemrograman Berorientasi Objek (PBO).

## Fitur
- Manajemen data buku
- Manajemen data anggota
- Peminjaman buku
- Menu interaktif berbasis terminal

## Konsep PBO
- Class & Object
- Encapsulation
- Relasi antar class

## Cara Menjalankan
1. Pastikan Python terinstall
2. Jalankan perintah:
   python main.py

   # =======================
# CLASS BUKU
# =======================
class Buku:
    def __init__(self, id_buku, judul, penulis, stok):
        self.id_buku = id_buku
        self.judul = judul
        self.penulis = penulis
        self.stok = stok

    def tampilkan_info(self):
        print(f"ID      : {self.id_buku}")
        print(f"Judul   : {self.judul}")
        print(f"Penulis : {self.penulis}")
        print(f"Stok    : {self.stok}")


# =======================
# CLASS ANGGOTA
# =======================
class Anggota:
    def __init__(self, id_anggota, nama):
        self.id_anggota = id_anggota
        self.nama = nama

    def tampilkan_info(self):
        print(f"ID Anggota : {self.id_anggota}")
        print(f"Nama       : {self.nama}")


# =======================
# CLASS PEMINJAMAN
# =======================
class Peminjaman:
    def __init__(self, anggota, buku):
        self.anggota = anggota
        self.buku = buku

    def info(self):
        print(f"{self.anggota.nama} meminjam buku '{self.buku.judul}'")


# =======================
# CLASS PERPUSTAKAAN
# =======================
class Perpustakaan:
    def __init__(self):
        self.daftar_buku = []
        self.daftar_anggota = []
        self.daftar_peminjaman = []

    def tambah_buku(self, buku):
        self.daftar_buku.append(buku)

    def tampilkan_buku(self):
        for buku in self.daftar_buku:
            print("----------------")
            buku.tampilkan_info()

    def tambah_anggota(self, anggota):
        self.daftar_anggota.append(anggota)

    def tampilkan_anggota(self):
        for anggota in self.daftar_anggota:
            print("----------------")
            anggota.tampilkan_info()

    def pinjam_buku(self, id_anggota, id_buku):
        anggota = next((a for a in self.daftar_anggota if a.id_anggota == id_anggota), None)
        buku = next((b for b in self.daftar_buku if b.id_buku == id_buku), None)

        if anggota and buku:
            if buku.stok > 0:
                buku.stok -= 1
                self.daftar_peminjaman.append(Peminjaman(anggota, buku))
                print("Peminjaman berhasil!")
            else:
                print("Stok buku habis.")
        else:
            print("Data tidak ditemukan.")

    def tampilkan_peminjaman(self):
        for p in self.daftar_peminjaman:
            p.info()


# =======================
# PROGRAM UTAMA
# =======================
perpus = Perpustakaan()

while True:
    print("\n=== SISTEM PERPUSTAKAAN ===")
    print("1. Tambah Buku")
    print("2. Tampilkan Buku")
    print("3. Tambah Anggota")
    print("4. Tampilkan Anggota")
    print("5. Pinjam Buku")
    print("6. Tampilkan Peminjaman")
    print("0. Keluar")

    menu = input("Pilih menu: ")

    if menu == "1":
        perpus.tambah_buku(
            Buku(
                input("ID Buku: "),
                input("Judul: "),
                input("Penulis: "),
                int(input("Stok: "))
            )
        )

    elif menu == "2":
        perpus.tampilkan_buku()

    elif menu == "3":
        perpus.tambah_anggota(
            Anggota(
                input("ID Anggota: "),
                input("Nama: ")
            )
        )

    elif menu == "4":
        perpus.tampilkan_anggota()

    elif menu == "5":
        perpus.pinjam_buku(
            input("ID Anggota: "),
            input("ID Buku: ")
        )

    elif menu == "6":
        perpus.tampilkan_peminjaman()

    elif menu == "0":
        print("Terima kasih!")
        break

    else:
        print("Menu tidak valid!")










 
  HASIL :
  
 === SISTEM PERPUSTAKAAN ===
1. Tambah Buku
2. Tampilkan Buku
3. Tambah Anggota
4. Tampilkan Anggota
5. Pinjam Buku
6. Tampilkan Peminjaman
0. Keluar
Pilih menu: 0
Terima kasih!


