<h1 align="center">💉 SQLMap Command Builder</h1>

<p align="center"><em>Build a sqlmap command by picking target, detection level/risk, techniques, enumeration and evasion options — each flag explained live in English and Turkish. Runs entirely in your browser.</em></p>

<p align="center">
  <a href="https://tagmachan.com/sqlmap-command-builder.tagox"><img alt="Live demo" src="https://img.shields.io/badge/▶_Try_it_live-tagmachan.com-4ade80?style=for-the-badge"></a>
  <a href="./LICENSE"><img alt="MIT" src="https://img.shields.io/badge/License-MIT-38bdf8?style=for-the-badge"></a>
  <img alt="No dependencies" src="https://img.shields.io/badge/Dependencies-0-a855f7?style=for-the-badge">
</p>

<p align="center"><strong>English</strong> · <a href="#türkçe">Türkçe</a></p>

---

## English

Build a sqlmap command by picking target, detection level/risk, techniques, enumeration and evasion options — each flag explained live in English and Turkish. Runs entirely in your browser.

- ⚡ **Zero dependencies** — one file, no build step, no framework.
- 🔒 **100% private** — everything runs in your browser; nothing you type ever leaves the page.
- 🌍 **Bilingual** — English / Türkçe toggle built in.

### ▶ Try it live

**[tagmachan.com/sqlmap-command-builder.tagox](https://tagmachan.com/sqlmap-command-builder.tagox)**

### 🧩 Embed it on your own site

**Recommended — one line, always up to date.** Paste this where you want the tool to appear. The script is served from tagmachan.com, so you always get the latest version and never host anything yourself:

```html
<script src="https://tagmachan.com/embed.js"
        data-tool="sqlmap-command-builder"
        data-title="SQLMap Command Builder" async></script>
```

That's it. The script drops the tool in, auto-resizes it to fit, and adds a small "powered by tagmachan.com" link underneath.

<details>
<summary><strong>Prefer a plain iframe?</strong> (no external script)</summary>

```html
<iframe src="https://tagmachan.com/sqlmap-command-builder.tagox?embed"
        title="SQLMap Command Builder"
        width="100%" height="560" loading="lazy"
        style="border:1px solid #1e1e1e;border-radius:10px"></iframe>
```

To let it auto-resize, listen for the height the page posts:

```html
<script>
  addEventListener('message', function (e) {
    if (e.origin === 'https://tagmachan.com' && e.data && e.data.tagmachanEmbed)
      document.querySelector('iframe[title="SQLMap Command Builder"]').style.height = e.data.height + 'px';
  });
</script>
```
</details>

### 💾 Self-host instead

Want to run it fully on your own domain, offline? Download [`index.html`](./index.html) — it is a single self-contained file (HTML + CSS + JS inlined). Open it in any browser or drop it on any static host.

### 🛠️ Part of ~/tools

One of a dozen browser-based security & developer utilities at **[tagmachan.com/tools](https://tagmachan.com/tools.tagox)**.

---

## Türkçe

Hedef, tespit level/risk, teknikler, enumerasyon ve atlatma seçeneklerini seçerek bir sqlmap komutu oluşturun — her bayrak İngilizce ve Türkçe olarak anlık açıklanır. Tamamen tarayıcınızda çalışır.

- ⚡ **Sıfır bağımlılık** — tek dosya, derleme yok, framework yok.
- 🔒 **%100 gizli** — her şey tarayıcınızda çalışır; yazdığınız hiçbir şey sayfadan çıkmaz.
- 🌍 **İki dilli** — dahili English / Türkçe geçişi.

### ▶ Canlı deneyin

**[tagmachan.com/sqlmap-command-builder.tagox](https://tagmachan.com/sqlmap-command-builder.tagox)**

### 🧩 Kendi sitenize gömün

**Önerilen — tek satır, her zaman güncel.** Aracın görünmesini istediğiniz yere şunu yapıştırın. Script tagmachan.com üzerinden servis edilir; böylece hep en güncel sürümü alırsınız ve hiçbir şeyi kendiniz barındırmazsınız:

```html
<script src="https://tagmachan.com/embed.js"
        data-tool="sqlmap-command-builder"
        data-title="SQLMap Command Builder" async></script>
```

Hepsi bu. Script aracı yerleştirir, boyunu içeriğe göre otomatik ayarlar ve altına küçük bir "powered by tagmachan.com" bağlantısı ekler.

<details>
<summary><strong>Düz iframe mi tercih edersiniz?</strong> (harici script yok)</summary>

```html
<iframe src="https://tagmachan.com/sqlmap-command-builder.tagox?embed"
        title="SQLMap Command Builder"
        width="100%" height="560" loading="lazy"
        style="border:1px solid #1e1e1e;border-radius:10px"></iframe>
```

Otomatik boyutlanması için sayfanın gönderdiği yüksekliği dinleyin:

```html
<script>
  addEventListener('message', function (e) {
    if (e.origin === 'https://tagmachan.com' && e.data && e.data.tagmachanEmbed)
      document.querySelector('iframe[title="SQLMap Command Builder"]').style.height = e.data.height + 'px';
  });
</script>
```
</details>

### 💾 Kendiniz barındırın

Tamamen kendi alan adınızda, çevrimdışı çalıştırmak mı istiyorsunuz? [`index.html`](./index.html) dosyasını indirin — tek başına çalışan tek bir dosyadır (HTML + CSS + JS gömülü). Herhangi bir tarayıcıda açın veya herhangi bir statik sunucuya koyun.

### 🛠️ ~/tools'un parçası

**[tagmachan.com/tools](https://tagmachan.com/tools.tagox)** adresindeki bir düzine tarayıcı tabanlı güvenlik & geliştirici aracından biri.

---

<p align="center"><sub>© 2026 Tağmaç Han (Tagoletta) · MIT License · <a href="https://github.com/Tagoletta/SQLMap-Command-Builder">SQLMap-Command-Builder</a></sub></p>
