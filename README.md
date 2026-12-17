# Fruit Out uzaktan içerik deposu (`eymuremre/fruitout-icerik`)

Bu klasör GitHub'daki **herkese açık** `fruitout-icerik` deposunun içeriğidir (dal `main`). Yalnız VERİ vardır (kod yok;
Apple kuralı 2.5.2). Oyun açılışta ve ana sayfaya dönüşte (en çok 30 dk'da bir) şunu okur:

    https://raw.githubusercontent.com/eymuremre/fruitout-icerik/main/icerik.json        (App Store / TestFlight sürümü)
    https://raw.githubusercontent.com/eymuremre/fruitout-icerik/main/icerik_test.json   (debug derleme = Xcode kurulumu)

İnternet yoksa, dosya bozuksa (sha256 / boyut / biçim tutmazsa) ya da depoya ulaşılamazsa oyun HİÇBİR ŞEY değiştirmeden
kendi içindeki değerlerle devam eder. Oyun sırasında ağ isteği yapılmaz. Oyun tarafı: `oyun/kodlar/icerik_guncelleme.gd`.

## Bu dosyaları elle düzenleme

Kaynak oyun projesindedir: `Documents/kement/oyun/araclar/icerik_kaynak/` (`ayarlar.json`, `oyunlarimiz.json`,
`tanitim.json`, `dosyalar/`). Değiştir, sonra:

    cd ~/Documents/kement/oyun
    python3 araclar/icerik_yayinla.py --kanal test       # önce test kanalı (Emre'nin telefonu)
    python3 araclar/icerik_yayinla.py --kanal genel      # sonra herkes

Betik her şeyi doğrular (hata varsa hiçbir şey yazmaz), `icerik_surumu`nu 1 artırır, dosyaları buraya kopyalar.
Ardından **GitHub Desktop**: bu depo -> Commit -> Push origin.

ACİL REKLAM KAPATMA: `python3 araclar/icerik_yayinla.py --kanal genel --reklam_kapali` + Commit + Push
(geri açmak için betiği bayraksız yeniden çalıştır).

## `icerik.json` alanları

| Alan | Ne işe yarar |
|---|---|
| `bicim` | Hep `1`. |
| `icerik_surumu` | Her yayında BÜYÜR. Oyun yalnız elindekinden büyük sürümü alır. Geri almak için eski içeriği daha büyük numarayla yayınla. |
| `min_uygulama_build` | Bu içerik yalnız bu build ve üstüne gider (0 = herkese). |
| `ayarlar` | Uzaktan anahtarlar (aşağıda). Yazılmayan anahtar oyundaki varsayılanla çalışır. |
| `tanitim` | Çapraz tanıtım paketi `[{"dosya", "sha256", "boyut"}]` (isteğe bağlı). |
| `oyunlarimiz` | "Diğer oyunlarımız" listesi. Boşsa ana sayfadaki düğme görünmez. |

### Ayarlar
| Anahtar | Oyundaki varsayılan | Ne yapar |
|---|---|---|
| `reklam_kapali` | `false` | `true` -> hiçbir reklam yüklenmez / gösterilmez (ACİL ANAHTAR, REKLAM KURALI 4) |
| `tanitim_acik` | `false` | çapraz tanıtım ana anahtarı |
| `tanitim_kart_acik` | `false` | (A) ana sayfa kartı (sol kenar, logonun altı) |
| `tanitim_tam_ekran_acik` | `false` | (B) bölüm sonu tam ekran, geçiş reklamının yerine |
| `tanitim_baslangic_bolum` | `30` | tanıtım bu bölümden itibaren |
| `tanitim_gunluk_en_cok` | `2` | günde en çok tam ekran tanıtım |
| `tanitim_tam_ekran_aralik` | `3` | kaç geçiş reklamı fırsatında bir tanıtım |
| `gecis_ilk_bolum` / `gecis_aralik` / `gecis_en_az_sn` | 20 / 5 / 180 | geçiş reklamı kuralları |
| `puan_acik` / `puan_esikleri` | `true` / `[4, 30, 60]` | Apple puan penceresi |
| diğerleri | | `oyun/kodlar/uzak_ayar.gd` AYAR_SINIR |

### Diğer oyunlarımız (öğe)
`kimlik`, `ad` (<= 40), `aciklama` (<= 80), `app_store_id`, `durum` (`yakinda` görünür ama dokunulmaz / `yayinda` İndir
-> App Store / `gizli` görünmez), `sira`, isteğe bağlı `diller` (`["tr"]` / `["en"]`), `ikon`, `gorsel`, `video`, `kirp`.
Metin, kimlik, ikon ve görsel düz değer ya da `{"tr": ..., "en": ...}` olabilir. `video` `{"tr": ...}` ise YALNIZ
Türkçe oyuncuda oynar. Kurallar (OYUN_MERKEZI): yayına çıkan oyun `yayinda` + kimlik; Bağ-Daş ve Kelime Bahçesi yalnız
`tr`, Word Meadow yalnız `en`; Fruit Out'un kendisi listede olmaz.

### Çapraz tanıtım paketi (`tanitim/*.json`)
Purrfect Sort ile aynı biçim: `kimlik`, `tur` ("gorsel"), `hedef_oyun`, `app_store_id`, `metin` {tr, en},
`gorseller` {"kart": {tr|en|hepsi: dosya}, "tam_ekran": {...}}, `kurallar` {yerlesimler, baslangic_bolum, son_tarih}.
Kart ~400x520 (dikey), tam ekran ~1080x1620; yazılar görselin içinde. Görsel yoksa / bozuksa hiçbir şey gösterilmez.
Şu an: genel kanalda tanıtım YOK (kart görünmez); test kanalında Sort'un Purrfect Pour deneme paketi var.
