# docs.pnlcs.com yenileme notları

pnlcs.com gibi bu da bizim repoda: **içerik bizde** (kullanıcı kararı, 2026-10-06). Site bizim sunucumuzdan yayınlanıyor:
`main`'e her push Publish ile build alıp sunucuya yükler, yani push = yayın. Küçük düzeltmeler (yazım, küçük içerik,
workflow ayarı) sormadan `main`'e gider (kullanıcı, 2026-10-22); büyük değişiklik, yeni bölüm, güvenlik metni ve DNS için
önce sor. Commit, PR ve dosyalarda yapay zekâ aracı adı ya da imza satırı olmaz.

## Kararlar (2026-10-06)

- **Araç: Zensical** (Material for MkDocs ekibinin yeni aracı). Material 5 Kasım 2025'te bakım moduna girdi,
  güvenlik düzeltmeleri Kasım 2026'da bitiyor. Zensical `mkdocs.yml`'yi okuyor; 65 sayfa değişmeden derlendi.
- **Ayrı repo** (`pnlcs-website` içinde değil): ayrı alan adı, ayrı yayın, ayrı araç.
- **Görünüm pnlcs.com ile aynı aile:** lacivert/turkuaz, Archivo + JetBrains Mono, koyu header, aynı footer.
- **Sekmeler 10 → 7:** Home, Install, Learn (getting started + concepts), Guides (Set up / Sell / People),
  API (+ MCP), Developer, Help (troubleshooting + reference). Deploy on Plesk Install altına taşındı.
- **Açılış sayfası göreve göre:** "Ne yapmak istiyorsun?" 8 yol, Build on PNLCS, tüm konular, yardım.
- **Yalnız İngilizce** (çeviri bakımı güncelliği öldürür).

## Özellikler

- Komut değişkenleri: front matter `vars:` → sayfa başında kutu; kod bloklarındaki varsayılan değer okurunkine dönüşür,
  sayfalar arasında `localStorage` (`pnlcs-docs-vars`) ile hatırlanır. Parola bilerek yok.
- "Updated <tarih>": içe aktarmadaki PNLCS tarihi ile bu repodaki son commit'in yenisi (`tools/build.py`).
- "Did this page help?" → `dataLayer` `docs_feedback`. GTM henüz eklenmedi (pnlcs.com'daki kap + çerez bandı eklenecek).
- Sayfayı Markdown kopyala düğmesi, her sayfanın `.md` sürümü, `llms.txt` / `llms-full.txt` (Zensical yerleşik).
- Arama penceresi boşken "Popular pages" ve örnek aramalar (Zensical aramayı shadow DOM'da çiziyor, `pnlcs.js` içine ekliyor).
- Ücretli kurulum kutusu (`partials/offer.html`): yalnız ana sayfa + `offer: true` olan sayfalar (install, your-first-sale,
  migrate-from-whmcs). Her sayfaya konmaz. Metin pnlcs.com ile aynı: ücretli, ilk görüşme ücretsiz. `data-cta="docs-offer-…"`.
- Ana sayfa hero'sunda katkıcı avatarları (GitHub API canlı, HTML'de yedek), "Improve a page" / "Contribute to PNLCS".
- Mobil menü: ana sayfada kenar çubuğu yalnız masaüstünde gizli (`hide: navigation` kullanma, mobil menüyü boşaltır).
  Drawer başlığı `overrides/partials/nav.html`; altında Live demo + pnlcs.com bağlantıları.
- Önbellek: `tools/build.py` CSS/JS adreslerine `?v=<içerik özeti>` ekler; `zensical build` tek başına yetmez, hep build.py.
- Eskime takibi: `sources:` + `tools/upstream.py stale`; günlük otomasyon eskiyen sayfaları issue'da listeler.

## İçerik durumu

2026-10-22: bütün sayfalar PNLCS 1.6.1'e (cf89b175) göre kontrol edildi, ~30 yeni sayfa yazıldı (93 sayfa).
`AUDIT.md`'de açık madde yok; `data/upstream.json` `checked` = cf89b175. Her sayfada `sources:` var (20 sayfa hariç).

2026-11-07: issue #5'teki 73 eskimiş sayfa PNLCS 05260461'e göre kontrol edildi (58 düzeltildi), `checked` = 05260461 (ac9a87f). Not: API sayfaları upstream'de üretiliyor (`pnlcs:api-docs`); elle eklenen satırlar (api/index giriş sınırı, system validatelogin 429, invoices taslak→unpaid, tickets kapanış hook'u, clients silinmiş e-posta) upstream'e de girmezse eşitlemede çakışabilir.

2026-11-10: issue #10'daki 51 eskimiş sayfa PNLCS b365a2fa'ya göre kontrol edildi (25 sayfa düzeltildi: kredi ödeme sayılır, kısmi iade, Add Funds proforma, kurulum ücreti, tek fiyat, Markdown açıklama ve çevirileri, NBP, alan adı ekranı, RDAP, kart bağlantısı), `checked` = b365a2fa.

2026-11-22: issue #12'deki 52 eskimiş sayfa PNLCS dc99c6b5'e (1.30.0) göre kontrol edildi (27 sayfa düzeltildi: hesap eşitleme ve Plesk bayileri, e-posta kopyası, 1-12 aylık dönemler, Panelica lisans sayfası, vergisiz belge notu, fatura numarası genişliği, promosyon sınırı ve ücretsiz kurulum, EPP'siz transfer, ülkeye göre para birimi). PR #11 ile gelen `guides/plesk-existing-accounts.md` kodla düzeltilip menüye eklendi; `sell-panelica-licenses.md`'ye `sources:` eklendi. `checked` = dc99c6b5 (0084540).

2026-11-30: PR #13 (PNLCS a02b70a2 eşitlemesi) birleştirildi, eşitleme 1.34.0'a (c133aeb9) kadar sürdürüldü; yeni upstream sayfası `developer/addon-executor.md` menüye girdi ve koda göre yeniden yazıldı (upstream "Stage 1" anlatıyordu). Issue #14'teki 66 sayfa kontrol edildi: API sayfaları upstream'le aynı (yalnız bilinen elle eklenen satırlar farklı), 53 sayfadan ~36'sı düzeltildi. Yeni: Bank payments eklentisi (PLN ve Nest Bank ile sınırlı) `guides/payment-gateways.md#bank-payments-add-on` altında, ürün eklentisi teslimi (`ADDONS_FULFILLMENT_ENABLED`, kapalı), WhatsApp telefon doğrulama, güvenilir cihazlar, Invoice items sayfası, "Extensions" → "Add-ons" (`guides/modules.md#add-ons`), alan adı uygunluk sırası (registrar → RDAP → WHOIS) ve gereken dış erişim. Ayrı `guides/bank-payments.md` taslağı yazıldı ama yayına alınmadı (içerik ödeme sayfasında). `checked` = c133aeb9.

2026-12-01: PR #15 eşitlemesi + issue #16'daki 45 sayfa PNLCS 37039666'ya (1.34.0 sonrası main) göre kontrol edildi, 19 sayfa düzeltildi: birleşik Modules ekranı kalktı (Setup → Server modules; diğer türler kendi sayfalarında), Panelica özel IPv4 eklentisi (asıl yer `modules/panelica.md#dedicated-ipv4-add-on`), Expected module artık denetleniyor, ödeme sağlayıcısı görünen adı, kullanılmayan proforma silme, banka eklentisi düzeltmeleri (INV34 referansı eşleşir, Standard döküm, tek aday reddi), KSeF Gönderilenler, kapalı registrar uygunluk sorgusunda atlanır (ama ödenmiş alan adını yine kaydeder), WhatsApp eksik ayar uyarısı. `checked` = 37039666.

2026-12-03: PNLCS 1.35.0'a (ba09176b) eşitlendi; 3 yeni upstream sayfası menüye girdi ve koda göre yeniden yazıldı: `guides/product-feed.md` (Setup → Add-ons), `developer/modules-platform.md` ve `developer/modules-migration.md` (upstream çok şeyi olmuş gibi anlatıyordu: bugün yalnız sunucu modüllerinin server/product kapsamı çalışıyor, hiçbir yerleşik modül kullanmıyor). 50 eskimiş sayfa kontrol edildi, ~25'i düzeltildi: hizmete özel kart (`guides/payment-gateways.md#a-card-for-each-service`), birleşik proforma e-postası, kapalı registrar artık kayıt yapmaz (transfer ise aktif görünür, bildirim yok), varsayılan registrar boş, Panelica bayi hesabı (`modules/panelica.md#reseller-accounts`), IPv4 iptali, modül anahtarı tür yetkisi, Setup → Module platform, module:* komutları. `checked` = ba09176b.

2026-12-06: PR #17 eşitlemesi + issue #18'deki 54 sayfa PNLCS d9db1821'e göre kontrol edildi, ~34 sayfa düzeltildi: ürün askıya alınmasın (-1), ödeme anında askıdan çıkarma, kapalı registrar'a ödenmiş transfer artık bekletiliyor (Retry yok, elle başlat), varsayılan registrar artık Domain Registrars sayfasında (`guides/sell-domains.md#the-default-registrar`), personel talep eklerini görür ve dosya ekler, hizmet kartı seçimi `invoices` yetkisi ister, sayfa diline göre sayı biçimi, Product Feed 422 JSON, Proxmox/HestiaCP/Panelica modül platformunda (`developer/modules-platform.md` dinamik seçenekler + standart sunucu alanları), Clients menü adları. `checked` = d9db1821.

2026-12-13: PR #19 eşitlemesi + issue #20'deki 73 sayfa PNLCS 7c6b7d04'e (1.37.0 ve sonraki dört commit) göre kontrol edildi, ~44 sayfa düzeltildi: modül manifest'i ve kullanım sağlayıcısı (`developer/modules-platform.md#the-module-manifest`, `#usage-metrics`; HestiaCP, cPanel, Plesk, DirectAdmin), ticket mesajı düzenleme/silme, bölme ve birleştirme, kapalı ticket temizliği (`guides/support.md`), müşteri birleştirme ve Users sekmesi (`guides/client-logins-and-permissions.md#merging-two-accounts`), taslak yenileme faturaları, vade ve ödeme koşulları, alacak dekontu, elle fatura çalıştırma (`guides/invoices.md`), ödeme ücreti (`guides/payment-gateways.md#payment-fees`), AB KDV oranları (`guides/tax-rules.md`), Tor engeli, doğrulanmamış kayıt, ücretsiz alan adı yenilemesi ve Retry transfer (`guides/sell-domains.md`), kurulum betiğinin yeni sistem/PHP kuralı (RHEL ailesinde PHP her zaman Remi'den), 47 yetki, 38 e-posta şablonu. API sayfaları upstream'le aynı (yalnız bilinen elle eklenen satırlar farklı). Yeni upstream sayfası `developer/adr/0001-module-manifest.md` başına "karar kaydı" notu eklenerek menüye girdi (içinde sonradan farklı yapılan ayrıntılar var). `checked` = 7c6b7d04.

2026-12-27: PR #21 eşitlemesi + issue #22'deki 77 sayfa PNLCS 1.40.0'a (6701a0b2) göre kontrol edildi, 60 sayfa düzeltildi (16 çakışma elle çözüldü). Menüye iki yeni sayfa girdi: `guides/mailbox-usage-warning.md`, `guides/service-expiry-notice.md`. Başlıca: günlük faturalama saati ayarı (sabit saatler artık "varsayılan"), fatura birleştirme, "Cancel, Do Not Raise Again", numaralama ve First number, gateway'de yapılan iadeler (`guides/payment-gateways.md#refunds`), seçeneklerle fiyatlanan ürün, KSeF ortam başına kimlik, WHMCS fatura geçmişi, varsayılan registrar'ın General Settings → Domains'e taşınması, Tor puanı, e-posta yanıtı kırpma ve bölüm adresinden gönderme, panel sertifika kontrolü, hesabı var olan hizmete bağlama, gateway/registrar/SSL ayar şemaları. `checked` = 6701a0b2.

## Önizleme

```bash
cd pnlcs-docs
python3 tools/build.py && python3 -m http.server 8094 --directory site
```

## Açık işler

- [x] Repo açıldı (2026-10-20): `ertugrulkeyvan/docs.pnlcs.com`, public.
- [x] Otomasyon (2026-10-20): **Follow PNLCS** her gün 04:17 UTC'de PNLCS `docs/` değişikliklerini üç yönlü birleştirip
  `pnlcs-sync` PR'ı açar, "Pages that may be out of date" issue'sunu tutar. **Publish** her `main` push'unda build alır,
  `DEPLOY_*` secret'ları girilince `site/`'ı sunucuya rsync'ler. Actions'ın PR açma izni repo ayarında açık.
- [x] Sunucuda docs.pnlcs.com yeri + yalnız yazabilen deploy kullanıcısı hazır (2026-10-22).
- [x] Yayında (2026-10-22): secret'lar girildi, Publish her `main` push'unda sunucuya yüklüyor, DNS yeni sunucuya çevrildi.
- [ ] Eski GitHub Pages yayını (Panelica deposu) trafik almıyor; kaldırılması ya da yönlendirilmesi Panelica ekibiyle konuşulacak.
- [x] Panelica ekibi geçişi onayladı (2026-10-22). Upstream `docs/` yazılmaya devam ediyor, otomasyon her gün çekiyor.
- [x] AUDIT.md bitti; referanslar (yetkiler, env, artisan, tema token'ları, genel ayarlar) koddan üretildi (2026-10-22).
- [ ] PNLCS'e upstream merge PR'larını (`pnlcs-sync`) kontrolden sonra elle birleştiriliyor.
- [ ] GTM + çerez bandı, og görselleri, Playwright ile otomatik ekran görüntüleri.
- [ ] pnlcs.com'daki Docs bağlantıları (menü, footer) yeni sekme yapısına göre gözden geçir.
