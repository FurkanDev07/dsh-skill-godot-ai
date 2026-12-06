---
description: "DeepSeek Harness'e Godot Creator modu ve oyun geliştirme Skill pazarı ekler; Godot oyunlarının oluşturulmasını ve doğrulanmasını sağlar."
kind: "package-bundle"
---

# dsh-skill-godot-ai

Türkçe | [English](README.en.md)

## Genel Bakış

DeepSeek Harness'e, Godot oyunları geliştirmeye özel **Godot Creator** modunu ekler. Oyunu tarif edersiniz; yapay zekâ, açık olan editörde orijinal [Godot AI](https://github.com/hi-godot/godot-ai) aracılığıyla sahneler oluşturur, scriptleri düzenler, arayüz hazırlar, oyunu çalıştırır ve sonuçları inceler. Eklenti ayrıca bir oyun geliştirme çalışma alanı, 16 Godot Skill'i, 3 iş akışı ve üçüncü taraf Skill pazarı sunar. Godot AI Addon'u hedef projede elle kurup etkinleştirmeniz gerekir.

`0.7.1` sürümü DSH `0.2.2-rc.3` Web ile uyumludur; eski rc8 desteklenmez. Tüm yetenekler tek bir `godot-creator` preset'inde toplanır; Adaptive modu yoktur.

## İçindekiler

- [Kurulum ve başlangıç](#kurulum-ve-başlangıç)
- [Neler yapılabilir?](#neler-yapılabilir)
- [Bu modun temeli nedir?](#bu-modun-temeli-nedir)
- [Skills ve güncellemeler](#skills-ve-güncellemeler)
- [Uygulama ayrıntıları](#uygulama-ayrıntıları)
- [Modelin çalışma biçimi](#modelin-çalışma-biçimi)
- [Sınırlamalar ve doğrulama](#sınırlamalar-ve-doğrulama)
- [Geliştirme](#geliştirme)

## Kurulum ve başlangıç

### 1. Gereksinimler

DSH `0.2.2-rc.3` Web, Node.js `24.9.0+` ve `uvx` gerekir. Godot `4.5` veya üzeri olmalıdır; `4.7+` önerilir. Arka uç, doğrulanmış Godot AI `3.1.5` sürümüne sabitlenmiştir.

Önce `uvx` kurulumunu doğrulayın:

```bash
uvx --version
```

### 2. Eklentiyi kurun veya güncelleyin

Web örneğinizle aynı profili kullanın. Örneğin, yerel `dsh-web` başlatıcısı `web-rc2` profilini kullanır:

```bash
dsh plugin --profile web-rc2 add dsh-skill-godot-ai@0.7.1
```

Genel kurulumunuzdaki `dsh`, kaynak kopyanızdaki sürümden eskiyse aşağıdaki komutu yeni DSH kaynak dizininde çalıştırın:

```bash
node --import tsx/esm apps/cli/src/bin.ts plugin --profile web-rc2 add dsh-skill-godot-ai@0.7.1
```

Kurulumdan sonra devam eden görevler tamamlandığında kullandığınız Web komutunu yeniden başlatın. Godot Creator, Agent preset listesinde otomatik olarak görünür. **Ayrı bir mod kurulum düğmesine basmanız gerekmez** ve kullanıcı dizininize ek bir preset kopyası oluşturulmaz.

Mod seçeneği görünmüyorsa ayarlardan “Kod çalışma görünümünü göster” seçeneğini etkinleştirin ve Agent preset'lerini kontrol edin. Godot Creator'ı yeni oturumlar için varsayılan mod da yapabilirsiniz.

### 3. Godot projesinde Addon'u etkinleştirin

1. Hedef projeyi Godot'ta açın.
2. AssetLib'de **Godot AI** aratıp arka uçla uyumlu `3.1.5` Addon'u kurun.
3. **Project → Project Settings → Plugins** bölümünü açıp Godot AI'ı etkinleştirin.
4. Projeyi editörde açık tutun.

AssetLib'de yalnızca `3.1.5`'ten daha yeni bir sürüm varsa [v3.1.5 kaynak kodundaki](https://github.com/hi-godot/godot-ai/tree/v3.1.5) `addons/godot_ai` dizinini kullanın. Doğrulanmamış yeni bir Addon'u eski arka uçla gelişigüzel birlikte kullanmayın. Eklenti projenize otomatik olarak dosya yazmaz. Kurulum yardımı ve bağlantı tanılaması DSH ayarlarındaki Godot AI kartında bulunur.

### 4. Üretime başlayın

Yeni bir oturum açıp **Godot Creator**'ı seçin. Üst bölümdeki oyun çalışma alanını açın; bağlantı durumunu ve hedef projeyi doğrulayın. Birden fazla projeniz varsa önce doğru hedefi seçin. Örneğin:

```text
480×720 boyutlarında bir 2D kaçınma oyunu oluştur.
Oyuncu sağa sola hareket edip zıplayabilsin; engellere çarpınca yeniden doğsun.
Bitişe ulaşınca zafer ekranı gösterilsin ve yeniden başlat düğmesi bulunsun.
Tamamlandığında oyunu çalıştır, günlükleri ve görüntüyü kontrol et.
```

Çalışma alanındaki “2D oyun iskeleti”, “3D oynanabilir prototip” ve “Menüler ve HUD” kısayolları yalnızca istek metnini giriş alanına ekler. İsteği kendiliğinden göndermez ve mevcut taslağın üzerine yazmaz.

## Neler yapılabilir?

- Sahneler, düğümler, GDScript/C# scriptleri, kaynaklar, sinyaller ve girdi ayarları oluşturup düzenleyin.
- Arayüz, animasyon, materyal, shader, parçacık, ses, kamera ve ortam öğeleri hazırlayın.
- Oyunu çalıştırıp sahne ağacını, çalışma durumunu, hataları, uyarıları, günlükleri ve görüntüleri inceleyin; araçların desteklediği ölçüde girdi simülasyonu yapın.
- “Oku → küçük bir değişiklik grubu uygula → yeniden oku → çalıştır → doğrula” akışıyla ilerleyin; hata durumunda son doğrulanmış aşamadan devam edin.
- Çalışma alanında proje, Addon, arka uç ve sürüm durumunu kontrol edin; üçüncü taraf bilgilerini pazarda inceleyin, kurun, güncelleyin veya önceki sürüme döndürün.

Editör işlemlerini orijinal Godot AI gerçekleştirir. Bu eklenti DSH modunu, konuşma kurallarını, bilgileri, iş akışlarını ve arayüzü sağlar; oyun motorunun yerini almaz ve tek cümleyle eksiksiz bir oyun oluşturulacağını garanti etmez.

## Bu modun temeli nedir?

Bu mod ne Minimal'i kopyalar ne de kullanıcı dizinindeki Standard preset'ini çoğaltır. Temelinde, **DSH `0.2.2-rc.3` resmi Web PTC preset'inin bildirimsel yapılandırması** bulunur; buna Godot'a özel kurallar, MCP ve Skill sağlayıcıları eklenir.

Dosya, shell, arama, Skills, planlama, hedefler, bağlam sıkıştırma ve doğrulama araçları kullanılabilir olmaya devam eder. Yerel PTC, modelin doğrudan çağırdığı giriş noktasını `run_code` ile sınırlar; amaç mühendislik araçlarını kaldırmak değil, araç orkestrasyonunu odaklamaktır. DSH'nin Standard, Minimal ve diğer yerleşik modları değiştirilmez.

`0.6.0` sürümünden yükseltirken DSH'yi de yükseltmeniz gerekir. Yeni oturumlarda Godot Creator'ı seçin. Eski `godot-creator-adaptive` oturumlarının kayıpsız kurtarılması garanti edilmez. Eski kullanıcı preset dosyaları otomatik silinmez; eski yapılandırmaları ve oturumları önceden yedekleyin.

## Skills ve güncellemeler

Paketle gelen 16 Godot Skill'i çevrimdışı yedek bilgi olarak çalışır ve npm sürümüyle birlikte güncellenir. Her Skill'in içeriği ihtiyaç olduğunda yüklenir; tüm dizin her isteme eklenmez. DSH'nin kapsam ve öncelik kuralları uyarınca proje veya kullanıcıya ait aynı adlı Skill'ler bu yedek sürümlerin önüne geçebilir. Kaynaklar ve lisanslar için [Skills açıklamasına](skills/README.md) bakın.

Üçüncü taraf pazarı dört sekme sunar: **Installed (Yüklü)**, **Curated (Seçilmiş)**, **GitHub import (GitHub'dan içe aktar)** ve **Updates (Güncellemeler)**.

- Sabitlenmiş commit'ler indirilir; kurulumdan önce içerik, farklar, lisanslar ve riskler incelenir. Üçüncü taraf script'leri ve kurulum araçları çalıştırılmaz.
- Yeni kurulumlar varsayılan olarak devre dışıdır. Etkinleştirilen üçüncü taraf Skill'leri yalnızca kullanıcının açık isteğiyle çağrılabilir; model bunları kendiliğinden çağıramaz.
- Kritik bulgular kurulumu kesin olarak engeller; yüksek ve orta düzey bulgular için ayrı ayrı onay gerekir. Statik tarama bir sandbox değildir ve içeriğin kesinlikle güvenli olduğunu kanıtlamaz.
- Catalog; Ed25519 imzaları, birden fazla güven anahtarı, geri alma saldırılarına karşı seri numarası ve başlangıç hash'i kullanır. İmza, içeriğin güvenli olduğunun onayı değildir.
- Güncellemeleri öncelikle elle kontrol edin; arka plan kontrolü günde en fazla bir kez çalışır. Güncellemeler yeniden incelenir ve geri alma için en fazla üç eski sürüm saklanır.

Pazar verileri, kullanıcıların mevcut kurulumlarını korumak için `$DSH_HOME/dsh-godot-ai/skill-market/v1` dizininde tutulur. Bu yalnızca kalıcı veri dizinidir; eklentinin kimliğini belirtmez. Bir adayın pazarda bulunması varsayılan olarak kurulacağı anlamına gelmez: Three.js ve web oyunu Skill'leri otomatik kurulmaz; lisans veya güvenlik durumu uygun olmayan öğeler kurulamaz. Ayrıntılar için [üçüncü taraf bildirimlerine](THIRD_PARTY_NOTICES.md) bakın.

Eklentiyi güncellemek için yeni sürümü aynı kurulum komutuyla yükleyin ve DSH'yi yeniden başlatın. Yeni Godot AI sürümleri doğrulanmayı bekleyen güncellemeler olarak gösterilir; arka uç veya Addon otomatik değiştirilmez.

## Uygulama ayrıntıları

<details>
<summary>Katkıda bulunanlar için teknik ayrıntılar</summary>

[cordis.patch.yml](cordis.patch.yml) bir Host eklentisi ve bir Godot Creator preset'i tanımlar. Preset içindeki Agent eklentisi Persona'yı, Skills'i ve Godot AI MCP'yi bağlar. Host; mod durumunu salt okunur biçimde sunar, entegrasyon tanılaması ve Skill pazarı yönetimini sağlar. Client ise ayarlara ve oturum başlığına arayüz ekler. Mod kimliği yeni oturum yansımalarından okunur; PTC çalıştırıcısı preset'in Agent kapsamlı `dsh-tool-executor-ptc` eklentisidir.

Preset'in temel eklenti bileşimi DSH `0.2.2-rc.3` resmi Web PTC yapılandırmasıyla uyumludur. Godot Creator yalnızca kendi Persona bağlamını ve Agent eklentisini ekler. Sözleşme testleri bu bileşimi ve Agent kapsamlı PTC çalıştırıcısını doğrular. DSH'nin sonraki sürümleri için yeniden uyarlama ve doğrulama gerekir. DSH kaynak kodu değiştirilmez; araç adı dönüştürme yaması veya ilk tur için özel yönlendirme durum makinesi yoktur.

</details>

## Modelin çalışma biçimi

Model doğrudan `run_code` giriş noktasını ve o anda oluşturulan TypeScript SDK'yı görür; Godot ve proje araçlarını SDK üzerinden çağırır. Üretim kuralları önce hedef projenin doğrulanmasını, Skill'lerin ihtiyaç oldukça yüklenmesini, birbirine bağlı yazma işlemlerinin sırayla yapılmasını ve her değişiklik grubunun yeniden okunmasını ister. Yanıtlar yalnızca mevcut karar için gereken özeti içermelidir. Üçüncü taraf Skill'leri yine kullanıcının açıkça çağırması gerekir.

## Sınırlamalar ve doğrulama

Bu sürümde Node.js 24.9.0 altında TypeScript tür denetimi ve derleme tamamlanmış, 94 otomatik test geçmiş; yerel tarball DSH `0.2.2-rc.3` CLI ile kurulmuştur. Web Host gerçekten başlatılmış; preset, entegrasyon durumu ve Skill pazarı rotaları `0.7.1` durumunu döndürmüştür. Profil yapılandırmasında resmi PTC çalıştırıcısı bulunur. Ayrıntılar için [doğrulama kayıtlarına](PLUGIN-CAPABILITY.md) bakın.

Bu doğrulama ortamında Godot çalıştırılabilir dosyası, bağlı Godot AI Addon/editör bağlantısı veya gerçek model kimlik bilgileri yoktu. Bu nedenle PTC araç çağrıları, Godot sahne/script yazımı, oyun çalıştırma ve uçtan uca üretim doğrulanmadı. Godot AI `4.x` ve DSH `0.2.3` üzerindeki sürümler de doğrulanmamıştır.

## Geliştirme

```bash
pnpm install
pnpm check
pnpm test
pnpm build
```

Yayımlamadan önce paketlenmiş çıktıyı test edin ve test edilen aynı tarball'ı yayımlayın. Ardından npm, GitHub eki ve yerel SHA-256 değerlerini karşılaştırın. Geçiş planı için [0.7.0 planına](docs/10-plans/godot-creator-rc2/plan.json), sürüm değişiklikleri için [CHANGELOG'a](CHANGELOG.md) bakın. Lisans: MIT.

### Geliştirme notu

Ek bir çalışma zamanı deney modu yoktur.
