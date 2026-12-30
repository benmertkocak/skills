# Claude Skills

[![Lisans: MIT](https://img.shields.io/badge/Lisans-MIT-blue.svg)](LICENSE)

Claude Code ve Codex için sıfırdan yazılmış, güvenliği öne alan açık kaynak skill koleksiyonu.

Her skill kendi klasöründe durur, tek başına kurulabilir ve ne yaptığını açıkça anlatır. Koleksiyon yeni skillerle büyümeye devam ediyor.

## Skiller

| Skill | Açıklama | Platform |
|---|---|---|
| [**codex-isci**](codex-isci/) | Kod inceleme, hata düzeltme ve görsel üretme işlerini resmi OpenAI Codex CLI'a devreder | Windows |
| [**claude-isci**](claude-isci/) | Codex'ten kod inceleme, ikinci görüş ve hata düzeltme işlerini resmi Claude Code'a devreder | Windows |

## Kurulum

Repoyu indir ve istediğin skillin klasörünü, onu çalıştıracak aracın skill klasörüne kopyala:

```bash
git clone https://github.com/benmertkocak/skills.git
mkdir -p ~/.claude/skills
cp -r skills/codex-isci ~/.claude/skills/

mkdir -p ~/.agents/skills
cp -r skills/claude-isci ~/.agents/skills/
```

`codex-isci` Claude Code'a, `claude-isci` Codex'e kurulur. İkisi birbirinden bağımsızdır, yalnızca istediğini kurabilirsin. Windows'ta komutları Git Bash'te çalıştır.

Gereksinimler ve kullanım örnekleri her skillin kendi sayfasındadır.

## Güvenlik yaklaşımı

- **En az yetki:** Skiller yalnızca işin gerektirdiği izni ister. Riskli adımlardan önce kullanıcıya sorulur.
- **Okunabilir içerik:** Talimatlar düz metindir. Kurmadan önce ilgili `SKILL.md` dosyasını okuyabilirsin.
- **Resmi araçlar:** Dış araç gerektiğinde resmi kaynaklar tercih edilir.
- **Açık sınırlar:** Denenmemiş özellikler skillin sayfasında belirtilir.

## Repo yapısı

```text
skills/
├── claude-isci/
│   ├── agents/
│   │   └── openai.yaml  # Codex'te görünen ad ve kısa açıklama
│   ├── README.md
│   └── SKILL.md         # Codex'in izlediği talimatlar
├── codex-isci/
│   ├── README.md        # tanıtım, gereksinimler, kullanım
│   └── SKILL.md         # Claude'un izlediği talimatlar
├── LICENSE
└── README.md
```

## Geri bildirim

Hata bildirmek veya yeni bir skill önermek için [issue açabilirsin](https://github.com/benmertkocak/skills/issues).

## Lisans

[MIT](LICENSE) lisansıyla yayınlanır. Bu proje bağımsızdır, Anthropic veya OpenAI ile resmi bir bağlantısı yoktur.
