# Veteriner Klinik Yönetim Sistemi

## Proje Adı
Veteriner Klinik Yönetim Sistemi

---

## Proje Amacı
Bu projenin amacı, nesne yönelimli programlama (OOP) kullanarak bir veteriner klinik yönetim sistemi oluşturmaktır. Sistem sayesinde sahip, hayvan, veteriner ve randevu işlemleri düzenli bir şekilde yönetilir.

---

## Hangi Problemi Çözüyor?
Bu proje:
- Hayvan ve sahip bilgilerinin karışmasını önler
- Randevu çakışmalarını kontrol eder
- Verilerin kaybolmasını engeller (JSON kayıt sistemi)
- Klinik işlemlerini dijital hale getirir

---

## Kullanılan Teknolojiler
- Python
- JSON (veri kaydetme ve yükleme)
- OOP (Nesne Yönelimli Programlama)

---

## Kullanılan OOP Yapıları
- Class
- Object
- Inheritance (Kalıtım)
- Encapsulation (Kapsülleme)
- Polymorphism (Çok biçimlilik)
- Abstraction (Soyutlama)

---

## Kullanılan Sınıflar
- Kisi (Abstract class)
- Sahip
- Veteriner
- Hayvan
- Randevu
- KlinikSistemi

---

## Proje Özellikleri
- Sahip ekleme
- Veteriner ekleme
- Hayvan ekleme
- Listeleme
- Arama
- Güncelleme
- Silme
- Randevu oluşturma
- Aşı ekleme
- JSON dosyasına kaydetme
- JSON dosyasından yükleme

---

Geliştiren:Rüveyda DURMAZ
Öğrenci Numarası:2519181013
Ders:Proglamlama 2











import json
from abc import ABC, abstractmethod

# =========================
# ABSTRACT CLASS
# =========================
class Kisi(ABC):
    def __init__(self, ad, telefon):
        self.__ad = ad
        self.__telefon = telefon

    def get_ad(self):
        return self.__ad

    def get_tel(self):
        return self.__telefon

    @abstractmethod
    def bilgi_goster(self):
        pass


# =========================
# SAHİP
# =========================
class Sahip(Kisi):
    def bilgi_goster(self):
        return f"Sahip: {self.get_ad()} - Tel: {self.get_tel()}"


# =========================
# VETERİNER
# =========================
class Veteriner(Kisi):
    def __init__(self, ad, telefon, uzmanlik):
        super().__init__(ad, telefon)
        self.__uzmanlik = uzmanlik

    def get_uzmanlik(self):
        return self.__uzmanlik

    def bilgi_goster(self):
        return f"Veteriner: {self.get_ad()} - {self.get_uzmanlik()}"


# =========================
# HAYVAN
# =========================
class Hayvan:
    def __init__(self, isim, tur, sahip):
        self.__isim = isim
        self.__tur = tur
        self.__sahip = sahip
        self.__asilar = []

    def get_isim(self):
        return self.__isim

    def get_sahip(self):
        return self.__sahip

    def asi_ekle(self, asi):
        self.__asilar.append(asi)

    def get_asilar(self):
        return self.__asilar

    def bilgi_goster(self):
        return f"{self.__isim} ({self.__tur}) - Sahip: {self.__sahip.get_ad()}"


# =========================
# RANDEVU
# =========================
class Randevu:
    def __init__(self, hayvan, veteriner, tarih):
        self.hayvan = hayvan
        self.veteriner = veteriner
        self.tarih = tarih

    def bilgi_goster(self):
        return f"{self.tarih} - {self.hayvan.get_isim()} -> {self.veteriner.get_ad()}"


# =========================
# ANA SİSTEM
# =========================
class KlinikSistemi:
    def __init__(self):
        self.sahipler = []
        self.veterinerler = []
        self.hayvanlar = []
        self.randevular = []

    # ---------------------
    # EKLEME
    # ---------------------
    def sahip_ekle(self):
        ad = input("Ad: ")
        tel = input("Telefon: ")
        self.sahipler.append(Sahip(ad, tel))

    def veteriner_ekle(self):
        ad = input("Ad: ")
        tel = input("Telefon: ")
        uzm = input("Uzmanlık: ")
        self.veterinerler.append(Veteriner(ad, tel, uzm))

    def hayvan_ekle(self):
        isim = input("İsim: ")
        tur = input("Tür: ")
        self.sahipleri_listele()
        sec = int(input("Sahip seç: "))
        self.hayvanlar.append(Hayvan(isim, tur, self.sahipler[sec]))

    # ---------------------
    # LİSTELE
    # ---------------------
    def sahipleri_listele(self):
        for i, s in enumerate(self.sahipler):
            print(i, "-", s.bilgi_goster())

    def veterinerleri_listele(self):
        for i, v in enumerate(self.veterinerler):
            print(i, "-", v.bilgi_goster())

    def hayvanlari_listele(self):
        for i, h in enumerate(self.hayvanlar):
            print(i, "-", h.bilgi_goster())

    # ---------------------
    # ARAMA
    # ---------------------
    def hayvan_ara(self):
        isim = input("Hayvan adı: ")
        for h in self.hayvanlar:
            if h.get_isim() == isim:
                print(h.bilgi_goster())

    # ---------------------
    # SİLME
    # ---------------------
    def hayvan_sil(self):
        self.hayvanlari_listele()
        sec = int(input("Silinecek hayvan: "))
        self.hayvanlar.pop(sec)

    # ---------------------
    # GÜNCELLEME
    # ---------------------
    def sahip_guncelle(self):
        self.sahipleri_listele()
        sec = int(input("Seç: "))
        yeni_tel = input("Yeni telefon: ")
        self.sahipler[sec]._Kisi__telefon = yeni_tel

    # ---------------------
    # RANDEVU
    # ---------------------
    def randevu_olustur(self):
        self.hayvanlari_listele()
        h = int(input("Hayvan: "))
        self.veterinerleri_listele()
        v = int(input("Veteriner: "))
        tarih = input("Tarih: ")

        for r in self.randevular:
            if r.veteriner == self.veterinerler[v] and r.tarih == tarih:
                print("Çakışma var!")
                return

        self.randevular.append(Randevu(self.hayvanlar[h], self.veterinerler[v], tarih))

    # ---------------------
    # AŞI
    # ---------------------
    def asi_ekle(self):
        self.hayvanlari_listele()
        sec = int(input("Hayvan: "))
        asi = input("Aşı: ")
        self.hayvanlar[sec].asi_ekle(asi)

    # ---------------------
    # KAYDET (FULL)
    # ---------------------
    def kaydet(self):
        data = {
            "sahipler": [{"ad": s.get_ad(), "tel": s.get_tel()} for s in self.sahipler],
            "veterinerler": [{"ad": v.get_ad(), "tel": v.get_tel(), "uzmanlik": v.get_uzmanlik()} for v in self.veterinerler],
            "hayvanlar": [{
                "isim": h.get_isim(),
                "sahip": h.get_sahip().get_ad(),
                "asilar": h.get_asilar()
            } for h in self.hayvanlar],
            "randevular": [{
                "hayvan": r.hayvan.get_isim(),
                "veteriner": r.veteriner.get_ad(),
                "tarih": r.tarih
            } for r in self.randevular]
        }

        with open("data.json", "w") as f:
            json.dump(data, f, indent=4)

        print("Kaydedildi!")

    # ---------------------
    # YÜKLE (FULL)
    # ---------------------
    def yukle(self):
        try:
            with open("data.json", "r") as f:
                data = json.load(f)

            self.sahipler = []
            self.veterinerler = []
            self.hayvanlar = []
            self.randevular = []

            sahip_dict = {}

            for s in data["sahipler"]:
                sahip = Sahip(s["ad"], s["tel"])
                self.sahipler.append(sahip)
                sahip_dict[s["ad"]] = sahip

            vet_dict = {}
            for v in data["veterinerler"]:
                vet = Veteriner(v["ad"], v["tel"], v["uzmanlik"])
                self.veterinerler.append(vet)
                vet_dict[v["ad"]] = vet

            hayvan_dict = {}
            for h in data["hayvanlar"]:
                hayvan = Hayvan(h["isim"], "bilinmiyor", sahip_dict[h["sahip"]])
                for asi in h["asilar"]:
                    hayvan.asi_ekle(asi)
                self.hayvanlar.append(hayvan)
                hayvan_dict[h["isim"]] = hayvan

            for r in data["randevular"]:
                self.randevular.append(
                    Randevu(
                        hayvan_dict[r["hayvan"]],
                        vet_dict[r["veteriner"]],
                        r["tarih"]
                    )
                )

            print("Yüklendi!")

        except:
            print("Dosya yok!")

    # ---------------------
    # MENÜ
    # ---------------------
    def menu(self):
        while True:
            print("\n--- VETERİNER ---")
            print("1- Sahip ekle")
            print("2- Veteriner ekle")
            print("3- Hayvan ekle")
            print("4- Randevu")
            print("5- Aşı ekle")
            print("6- Hayvan listele")
            print("7- Veteriner listele")
            print("8- Hayvan ara")
            print("9- Hayvan sil")
            print("10- Sahip güncelle")
            print("11- Kaydet")
            print("12- Yükle")
            print("0- Çıkış")

            try:
                sec = int(input("Seç: "))

                if sec == 1: self.sahip_ekle()
                elif sec == 2: self.veteriner_ekle()
                elif sec == 3: self.hayvan_ekle()
                elif sec == 4: self.randevu_olustur()
                elif sec == 5: self.asi_ekle()
                elif sec == 6: self.hayvanlari_listele()
                elif sec == 7: self.veterinerleri_listele()
                elif sec == 8: self.hayvan_ara()
                elif sec == 9: self.hayvan_sil()
                elif sec == 10: self.sahip_guncelle()
                elif sec == 11: self.kaydet()
                elif sec == 12: self.yukle()
                elif sec == 0:
                    print("Çıkış")
                    break
                else:
                    print("Hatalı seçim")

            except Exception as e:
                print("Hata:", e)


# =========================
# ÇALIŞTIR
# =========================
sistem = KlinikSistemi()
sistem.menu()