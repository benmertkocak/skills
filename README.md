# skills

Claude için kendi yazdığımız açık kaynak skiller.

| Skill | Ne yapar | Durum |
|---|---|---|
| [codex-isci](codex-isci/SKILL.md) | Kod inceleme, hata düzeltme veya görsel üretme işini bilgisayardaki resmi OpenAI Codex CLI'a devreder | Okuma ve görsel üretme denendi, dosya değiştirme henüz denenmedi |

## codex-isci

**Gerekenler:** Windows, Git Bash, [Codex CLI](https://github.com/openai/codex) (0.180.0 ile denendi) ve açık bir Codex girişi (`codex login`).

**Kurulum (Claude Code):** `codex-isci` klasörünü `~/.claude/skills/` içine kopyala.

```bash
git clone https://github.com/benmertkocak/skills.git
mkdir -p ~/.claude/skills
cp -r skills/codex-isci ~/.claude/skills/
```

**Kullanım:** Claude'a "Codex'e sor", "Codex'e yaptır" veya "Codex ile görsel üret" de.

**Güvenlik:**

- Varsayılan mod salt okumadır. Dosya değiştirmek için kullanıcı onayı istenir.
- Codex'in okuduğu içerik OpenAI'a gider. Gizli bilgi içeren klasörlerde kullanma.
- Skill yalnızca bir talimat dosyasıdır, içinde çalıştırılabilir program yoktur. Kurmadan önce `SKILL.md` dosyasını oku.

Bu proje OpenAI veya Anthropic ile bağlantılı değildir.

## Lisans

[MIT](LICENSE)
