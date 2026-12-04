# Turkish Markov

Büyük Türkçe metin derlemleri (korpusları) için akışlı (streaming) ve disk tabanlı bir Markov zinciri aracı.
Derlemi veya geçiş grafiğini RAM'e yüklemeden kelime (`word`) düzeyinde cümle ve karakter (`char`) düzeyinde sahte kelime modelleri üretir; Python 3.10+ ve standart kütüphane (`sqlite3`) dışında çalışma zamanı bağımlılığı yoktur.

## Veri Seti ve Önceden Eğitilmiş Veritabanı

Büyük veri seti ve önceden indekslenmiş veritabanı Hugging Face üzerinde barındırılır:
- **Hugging Face Dataset:** [https://huggingface.co/datasets/beert00/turkish-markov](https://huggingface.co/datasets/beert00/turkish-markov)
- **Seçenek A — Hızlı Başlangıç:** [`turkish.db`](https://huggingface.co/datasets/beert00/turkish-markov/resolve/main/turkish.db) dosyasını indirip proje köküne yerleştirin (yayın sayfasında SHA-256 varsa doğrulayın).
- **Seçenek B — Sıfırdan İndeksleme:** [`birlesmis.txt`](https://huggingface.co/datasets/beert00/turkish-markov/resolve/main/birlesmis.txt) ham derlemini indirip CLI üzerinden indeksleyin.

> **Veri yönetişimi notu:** Bağlantılı harici dosyalar için kaynak provenance, yeniden dağıtım hakkı ve SHA-256 doğrulaması henüz tamamlanmamıştır. Ayrıntılar: [`docs/DATA_GOVERNANCE.md`](docs/DATA_GOVERNANCE.md).

## Hızlı Başlangıç

```powershell
# Veritabanı oluşturma ve metin üretme
python main.py build-db --input-dir . --order 2 --db turkish.db
python main.py generate --db turkish.db --prompt "İstanbul" --length 50 --temperature 0.8

# Farklı mod ve seçenekler (word | char | both)
python main.py build-db --input-dir C:\corpora --db words.db --mode char --order 3
python main.py generate --db words.db --mode char --prompt "IŞI" --length 12 --temperature 0.9 --seed 42

# Paket olarak kurulum
python -m pip install .
turkish-markov --help
```

- **Windows Yerel Web Arayüzü:** Terminal penceresi olmadan yerel tarayıcı arayüzünü açmak için `arayuz.pyw` dosyasına çift tıklayın (veriler yalnızca yerel makinede kalır).
- **Derleme ve İnce Ayar:** `--order N` (varsayılan `2`), `--temperature` (`0` deterministik, `1.0` dağılım örneklemesi), `--workers`, `--chunk-size-mb` (256 MiB), `--batch-size` (100.000), `--overwrite` (atomik güncelleme), `--encoding-errors replace`.
- **Türkçe Normalizasyon:** UTF-8 çözümleme, NFKC/NFC normalizasyonu ve `I → ı` / `İ → i` dönüşümü hem indekslemede hem istemlerde uygulanır.

## Proje Yapısı ve Testler

```text
turkish_markov/
  cleaner.py    Türkçe normalizasyon, tokenizasyon ve detokenizasyon
  database.py   SQLite şemaları, parça birleştirme ve geçiş okuma
  indexer.py    Akışlı çoklu işlem (multiprocessing) indeksleme hattı
  markov.py     Backoff, sıcaklık ölçeklendirme ve örnekleme
  cli.py        build-db ve generate komutları
  webgui.py     Yerel HTTP arayüzü
main.py         Kaynak ağacı giriş noktası
tests/          Birim ve web arayüzü testleri
```

Bağımlılıksız test paketini çalıştırmak için:

```powershell
python -m unittest discover -v
```

## Dokümantasyon

- Katkı kuralları: [`CONTRIBUTING.md`](CONTRIBUTING.md)
- Değişiklik günlüğü: [`CHANGELOG.md`](CHANGELOG.md)
- Veri yönetişimi: [`docs/DATA_GOVERNANCE.md`](docs/DATA_GOVERNANCE.md)
