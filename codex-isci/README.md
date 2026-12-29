# codex-isci

Kod inceleme, hata düzeltme ve görsel üretme işlerini bilgisayarındaki resmi OpenAI Codex CLI'a devreden Claude Code skilli. Claude görevi hazırlar, Codex'e verir, sonucu kontrol eder ve özetler.

## Gereksinimler

- Windows ve Git Bash
- [Codex CLI](https://github.com/openai/codex) (0.180.0 sürümüyle denendi)
- Açık bir Codex oturumu (`codex login`)

## Kurulum

```bash
git clone https://github.com/benmertkocak/skills.git
mkdir -p ~/.claude/skills
cp -r skills/codex-isci ~/.claude/skills/
```

## Kullanım

Claude'a doğal dille söylemen yeterli:

- "Bu projedeki hataları Codex'e sor"
- "Şu hatayı Codex'e düzelttir"
- "Codex ile bir kapak görseli üret"

## Güvenlik

- Varsayılan mod salt okumadır. Dosya değiştirmek için iş başına kullanıcı onayı gerekir.
- Codex'in onay ve koruma adımlarını atlayan seçenekler kullanılmaz.
- Codex'in okuduğu içerik OpenAI'a gönderilir. Parola veya anahtar içeren klasörlerde kullanma.

## Durum

| Özellik | Durum |
|---|---|
| Kod okuma ve inceleme | Denendi |
| Görsel üretme | Denendi |
| Dosya değiştirme | Henüz denenmedi |

Talimatların tamamı [SKILL.md](SKILL.md) dosyasındadır.
