# claude-isci

Kod inceleme, ikinci görüş ve hata düzeltme işlerini bilgisayarındaki resmi Claude Code'a devreden Codex skilli. Codex görevi hazırlar, Claude'a verir, sonucu kontrol eder ve özetler. [codex-isci](../codex-isci/) skillinin ters yönüdür.

## Gereksinimler

- Windows ve PowerShell
- [Claude Code](https://code.claude.com/docs/en/setup) 2.1.259 veya üstü (2.1.332 ile denendi)
- Açık bir Claude oturumu (`claude auth login`)
- [Codex](https://github.com/openai/codex)

## Kurulum

Git Bash'te:

```bash
git clone https://github.com/benmertkocak/skills.git
mkdir -p ~/.agents/skills
cp -r skills/claude-isci ~/.agents/skills/
```

Sonra Codex'i yeniden başlat.

## Kullanım

- "Bu projedeki hataları Claude'a sor"
- "Şu hatayı Claude'a düzelttir"
- "Bu plan için Claude'dan ikinci görüş al"

Codex skilli kendiliğinden açmazsa isteğin başına `$claude-isci` yaz.

## Güvenlik

- Varsayılan mod salt okumadır. Dosya değiştirmek için iş başına kullanıcı onayı gerekir.
- Claude'a komut çalıştırma aracı verilmez. Bu, iki skillin birbirini sonsuz döngüde çağırmasını da önler.
- Codex, `claude` komutunu korumalı alan dışında çalıştırmak için her işte tek seferlik izin ister.
- Claude'un okuduğu içerik Anthropic'e gönderilir. Parola veya anahtar içeren klasörlerde kullanma.

## Durum

| Özellik | Durum |
|---|---|
| Kod okuma ve inceleme komutu | PowerShell'den denendi |
| Dosya değiştirme komutu | PowerShell'den denendi |
| Codex içinden Claude'a ulaşıp cevap alma | Denendi |
| Codex içinden dosya okutma ve değiştirtme | Henüz denenmedi |

Talimatların tamamı [SKILL.md](SKILL.md) dosyasındadır.
