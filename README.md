# V NFT Leaderboard – Yerel ve Vercel Yayınlama

Bu repo statik bir HTML sayfasından oluşur. Vercel üzerinde barındırmak ve yerelde çalıştırmak çok kolaydır.

## Yerelde Çalıştırma (Windows PowerShell)

Ön koşul: Node.js kurulu olmalı (v14+). Kurulu değilse https://nodejs.org adresinden yükleyin.

- Depoyu bilgisayarınıza indirin veya klonlayın.
- Proje klasöründe aşağıdaki komutu çalıştırın:

```powershell
npm run dev
```

- Tarayıcıda şu adresi açın: http://localhost:3000
- Sayfa, `v-nft-transfer-history-son.json` dosyasını kök klasörden (/) çekecektir. Dosya repoda mevcut olduğu için doğrudan çalışır.

Not: Dosyayı çift tıklayıp tarayıcıda file:// ile açarsanız fetch hatası alırsınız. Mutlaka bir yerel HTTP sunucu ile açın (yukarıdaki komut bunu sağlar).

## Vercel’e Yayınlama

Bu proje tamamen statik. `vercel.json` içinde aşağıdaki yönlendirme ayarlı:

- `/` ve `/index.html` istekleri `v-nft-holder-leaderboard.html` dosyasına yönlendirilir.
- `v-nft-transfer-history-son.json` için `Cache-Control: no-store` header’ı eklenir (her seferinde taze veri yüklemek için).

Yayınlama seçenekleri:

1) Vercel Dashboard ile
- https://vercel.com üzerinde yeni bir Project oluşturun ve bu repoyu bağlayın.
- Framework seçimi: “Other” (veya Static).
- Build komutu: boş (gerekmez). Output Directory: `.` (kök).
- Deploy’e tıklayın. Yayınlandıktan sonra ana URL `/` doğrudan leaderboard sayfasını gösterecek.

2) Vercel CLI ile
- Vercel CLI kurulu değilse:

```powershell
npm i -g vercel
```

- Proje klasöründe:

```powershell
vercel
```

- İlk kurulumdan sonra aynı klasörde:

```powershell
vercel --prod
```

## Dosya Yapısı
- `v-nft-holder-leaderboard.html`: Ana sayfa
- `v-nft-transfer-history-son.json`: Sayfanın okuduğu veri dosyası
- `vercel.json`: Yönlendirme ve header kuralları
- `package.json`: Yerel sunucu için script’ler
- `vonvana.jfif`: Header arka plan görseli

## İpuçları
- JSON dosyasını güncellediğinizde, sayfa otomatik olarak yeni verileri çeker (yerelde `no-store` ile cache devre dışı). Vercel’de de `no-store` header’ı mevcut.
- URL’de `/leaderboard` veya `/leaderboard/` path’i de aynı sayfaya yönlenir.

Herhangi bir sorun olursa, PowerShell çıktısını ve tarayıcı konsol hatalarını paylaşın; yardımcı olayım.