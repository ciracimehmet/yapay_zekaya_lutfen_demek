# Prompt Üslubu ve LLM Yanıtları: İki Aşamalı Pilot Deney

Bu depo, farklı prompt üsluplarının bir büyük dil modelinin yanıt uzunluğu ve yanıt süresiyle ilişkisini inceleyen küçük ölçekli pilot deneyin analiz dosyalarını içerir.

## Deney özeti

- Model: `aya-expanse:8b`
- Çalıştırma ortamı: Ollama
- Üsluplar: nötr (`neutral`), kibar (`polite`), buyurgan (`bossy`)
- Aşamalar: genel açıklama (`general`), teknik takip (`technical`)
- Her üslup ve aşama için 5 gözlem
- Toplam 15 konuşma ve 30 model çağrısı
- Son deneyde `num_predict=512`
- Parametreler: `temperature=0.7`, `top_p=0.9`

## Dosyalar

- `uslup_iki_asamali_deney.csv`: Deney gözlemleri. Kullanıcı prompt metinleri CSV dosyasına kaydedilmemiştir.
- `analiz.py`: CSV dosyasından grup özetlerini ve grafikleri üretir.
- `uslup_cikti_token_dagilimi.png`: Çıktı token sayılarının dağılımı.
- `uslup_yanit_suresi_dagilimi.png`: Yanıt sürelerinin dağılımı.

## Windows kurulum adımları

### 1. Ollama kurulumu

Ollama'yı yalnızca resmî web sitesinden indirin:

https://ollama.com/download

Kurulum tamamlandıktan sonra PowerShell veya Komut İstemi'nde sürümü kontrol edin:

```bash
ollama --version
```

Modeli indirin:

```bash
ollama pull aya-expanse:8b
```

Modeli yerel ortamda çalıştırarak kontrol edin:

```bash
ollama run aya-expanse:8b
```

### 2. Python paketlerinin kurulumu

Python'ın kurulu olduğunu kontrol edin:

```bash
python --version
```

Deney kodunu çalıştırmak için Ollama Python paketini kurun:

```bash
python -m pip install ollama==0.6.5
```

Analiz dosyasını çalıştırmak için gerekli paketler:

```bash
python -m pip install pandas matplotlib numpy
```

### 3. Analiz dosyasını çalıştırma

Depo klasöründe aşağıdaki komutu çalıştırın:

```bash
python analiz.py
```

Bu dosya, daha önce oluşturulmuş CSV verisini analiz eder; deney çağrılarını yeniden çalıştırmaz.

## Windows güvenlik uyarısı

Kurulum sırasında Windows güvenlik uyarısı görürseniz Windows Defender Güvenlik Duvarı'nı, SmartScreen'i veya Akıllı Uygulama Denetimi'ni genel olarak devre dışı bırakmanız gerekmez.

Öncelikle indirdiğiniz kurulum dosyasının resmî Ollama kaynağından geldiğini doğrulayın. Güvenlik uyarısının hangi uygulama ve işlem için gösterildiğini kontrol edin.

Ollama'yı yalnızca kendi bilgisayarınızda yerel olarak (`localhost`) kullanıyorsanız genellikle güvenlik duvarında geniş kapsamlı bir gelen bağlantı izni vermeniz gerekmez. Bir izin talebiyle karşılaşırsanız kapsamını ve nedenini kontrol etmeden izin vermeyin.

## Ölçümlerin yorumlanması

- `input_tokens`: Modele gönderilen giriş bağlamının token sayısıdır.
- `output_tokens`: Modelin ürettiği yanıtın token sayısıdır.
- `total_tokens`: Giriş ve çıkış tokenlarının toplamıdır.
- `response_time_seconds`: Ollama'nın `total_duration` değerinin saniyeye çevrilmiş hâlidir; yalnızca metin üretim süresini ifade etmez.
- İkinci aşamada giriş tokenları önceki konuşma geçmişini de içerir.
- `num_predict`, tek bir çağrıda üretilebilecek azami token sayısını belirler; bağlam penceresiyle aynı şey değildir.

## Önemli sınırlılıklar

Bu çalışma keşif amaçlı küçük bir pilot deneydir. Her grup yalnızca beş gözlem içerir. Buyurgan promptlarda kısa ve doğrudan yanıt verme talimatları daha belirgindir. Bu nedenle gözlenen farklılıklar yalnızca üslubun etkisi olarak yorumlanamaz.

Grafiklerdeki hata çubukları ortalama ± 1 örnek standart sapmayı gösterir; güven aralığı veya istatistiksel anlamlılık testi değildir.

Daha güçlü bir deney için promptların içerik, uzunluk ve biçim kısıtları eşitlenmeli, tekrar sayısı artırılmalı ve farklı modellerde de test edilmelidir.
