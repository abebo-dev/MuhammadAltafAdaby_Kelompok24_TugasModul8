from collections import deque
from typing import Optional
import tkinter as tk
from tkinter import messagebox, ttk

WATERMARK = "Kelompok24 Shift4"


class AlatLab:
    def __init__(self, nama_peminjam: str, nama_alat: str):
        self.nama_peminjam = nama_peminjam
        self.nama_alat = nama_alat

    def batas_hari(self) -> int:
        return 3

    def info(self) -> str:
        return f"{self.nama_peminjam} - {self.nama_alat} (maks {self.batas_hari()} hari)"


class AlatMikrokontroler(AlatLab):
    def batas_hari(self) -> int:
        return 7


class AlatJaringan(AlatLab):
    def batas_hari(self) -> int:
        return 2


class SistemLab:
    def __init__(self):
        self.antrean: deque[AlatLab] = deque()
        self.riwayat_kembali: list[AlatLab] = []

    def tambah_pinjam(self, peminjam: str, alat: str, kategori: str) -> AlatLab:
        if kategori == "Mikrokontroler":
            item: AlatLab = AlatMikrokontroler(peminjam, alat)
        elif kategori == "Jaringan":
            item = AlatJaringan(peminjam, alat)
        else:
            item = AlatLab(peminjam, alat)
        self.antrean.append(item)
        return item

    def proses_kembali(self) -> Optional[AlatLab]:
        if not self.antrean:
            return None
        item = self.antrean.popleft()
        self.riwayat_kembali.append(item)
        return item

    def batalkan_kembali(self) -> Optional[AlatLab]:
        if not self.riwayat_kembali:
            return None
        item = self.riwayat_kembali.pop()
        self.antrean.appendleft(item)
        return item


def self_test() -> None:
    lab = SistemLab()
    lab.tambah_pinjam("Andi", "STM32F4", "Mikrokontroler")
    lab.tambah_pinjam("Budi", "Crimping Tool", "Jaringan")
    assert lab.antrean[0].batas_hari() == 7
    selesai = lab.proses_kembali()
    assert selesai is not None and selesai.nama_peminjam == "Andi"
    batal = lab.batalkan_kembali()
    assert batal is not None and batal.nama_peminjam == "Andi" and len(lab.antrean) == 2


class AplikasiLabGUI:
    def __init__(self, root: tk.Tk, sistem: SistemLab):
        self.root = root
        self.sistem = sistem
        self.root.title(f"LabGear - {WATERMARK}")
        self.root.geometry("460x445")
        self.root.resizable(False, False)

        tk.Label(root, text="Peminjaman Alat Lab Hardware", font=("Arial", 13, "bold")).pack(pady=8)

        form = tk.Frame(root)
        form.pack(pady=4)

        tk.Label(form, text="Nama Peminjam:").grid(row=0, column=0, sticky="w", padx=4, pady=3)
        self.entry_nama = tk.Entry(form, width=26)
        self.entry_nama.grid(row=0, column=1, pady=3)

        tk.Label(form, text="Nama Alat:").grid(row=1, column=0, sticky="w", padx=4, pady=3)
        self.entry_alat = tk.Entry(form, width=26)
        self.entry_alat.grid(row=1, column=1, pady=3)

        tk.Label(form, text="Kategori:").grid(row=2, column=0, sticky="w", padx=4, pady=3)
        self.combo_kategori = ttk.Combobox(
            form, values=["Mikrokontroler", "Jaringan", "Umum"], state="readonly", width=23
        )
        self.combo_kategori.current(0)
        self.combo_kategori.grid(row=2, column=1, pady=3)

        tombol = tk.Frame(root)
        tombol.pack(pady=8)
        tk.Button(tombol, text="Tambah Antrean", command=self.aksi_tambah).pack(side="left", padx=4)
        tk.Button(tombol, text="Kembalikan (FIFO)", command=self.aksi_kembali).pack(side="left", padx=4)
        tk.Button(tombol, text="Undo Kembali (LIFO)", command=self.aksi_undo).pack(side="left", padx=4)

        tk.Label(root, text="Antrean Peminjaman Aktif (FIFO):").pack(anchor="w", padx=16)
        self.list_antrean = tk.Listbox(root, width=58, height=6)
        self.list_antrean.pack(padx=16, pady=2)

        tk.Label(root, text="Riwayat Pengembalian (Stack LIFO):").pack(anchor="w", padx=16)
        self.list_riwayat = tk.Listbox(root, width=58, height=5)
        self.list_riwayat.pack(padx=16, pady=2)

        tk.Label(root, text=WATERMARK, fg="#777777", font=("Arial", 8, "italic")).pack(side="bottom", pady=6)

    def aksi_tambah(self) -> None:
        nama = self.entry_nama.get().strip()
        alat = self.entry_alat.get().strip()
        if not nama or not alat:
            messagebox.showwarning("Input Kosong", "Nama peminjam dan nama alat wajib diisi.")
            return
        self.sistem.tambah_pinjam(nama, alat, self.combo_kategori.get())
        self.entry_nama.delete(0, tk.END)
        self.entry_alat.delete(0, tk.END)
        self.perbarui_tampilan()

    def aksi_kembali(self) -> None:
        if not self.sistem.proses_kembali():
            messagebox.showinfo("Kosong", "Tidak ada peminjaman dalam antrean.")
            return
        self.perbarui_tampilan()

    def aksi_undo(self) -> None:
        if not self.sistem.batalkan_kembali():
            messagebox.showinfo("Kosong", "Belum ada riwayat pengembalian untuk dibatalkan.")
            return
        self.perbarui_tampilan()

    def perbarui_tampilan(self) -> None:
        self.list_antrean.delete(0, tk.END)
        for nomor, item in enumerate(self.sistem.antrean, start=1):
            self.list_antrean.insert(tk.END, f"{nomor}. {item.info()}")

        self.list_riwayat.delete(0, tk.END)
        for item in reversed(self.sistem.riwayat_kembali):
            self.list_riwayat.insert(tk.END, f"[Selesai] {item.info()}")


if __name__ == "__main__":
    self_test()
    print(f"=== {WATERMARK} ===")
    window = tk.Tk()
    AplikasiLabGUI(window, SistemLab())
    window.mainloop()