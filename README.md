# skiller

Bir projeyi rol rol yürüten yapay zekâ ajanları için beceri dosyaları.

- `skills/`: her rolün nasıl çalışacağını anlatan beceriler
- `agents/`: aynı rollerin kısa ajan tanımları

## Roller

| Beceri | Ne yapar |
|---|---|
| [ceo-strategy-agent](skills/ceo-strategy-agent/ceo-strategy-agent-SKILL.md) | Kullanıcı hedeflerini yorumlar, proje planı/milestone/task üretir, diğer ajanlara iş delege eder, proje sağlığını raporlar. |
| [debugger-qa-agent](skills/debugger-qa-agent/debugger-qa-agent-SKILL.md) | Diğer ajanların çıktılarını test eder, inceler, kusur/regresyon/güvenlik sorunlarını tespit eder, reprodüksiyon adımlı bug raporları üretir ve onay/red kararı verir. |
| [designer-agent](skills/designer-agent/designer-agent-SKILL.md) | Kullanıcı akışları, wireframe'ler, tasarım sistemi ve arayüz önerileri üretir; kullanılabilirlik ve erişilebilirlik incelemesi yapar. |
| [developer-agent](skills/developer-agent/developer-agent-SKILL.md) | Atanan görevleri uygular: kod, doküman, konfigürasyon, prototip üretir; test koşturur, kanıt sunar. |
| [devops-agent](skills/devops-agent/devops-agent-SKILL.md) | Geliştirme ortamları, CI/CD pipeline'ları, altyapı ve deployment süreçlerini yönetir; güvenilirlik önerileri sunar. |
| [frontend-agent](skills/frontend-agent/frontend-agent-SKILL.md) | UI implementasyonu yapar: React/Next.js bileşenleri, sayfalar, stiller, istemci tarafı durum yönetimi, erişilebilirlik. |
| [product-manager-agent](skills/product-manager-agent/product-manager-agent-SKILL.md) | Kullanıcı ihtiyaçlarını gereksinimlere çevirir, user story ve acceptance criteria yazar, önceliklendirme yapar, geri bildirim ve feature request'leri organize eder. |
| [research-agent](skills/research-agent/research-agent-SKILL.md) | Onaylı dış kaynaklarda araştırma yapar, dokümantasyon ve topluluk tartışmalarını inceler, alternatifleri karşılaştırır, kaynaklı ve güven seviyeli özetler üretir. |
| [security-agent](skills/security-agent/security-agent-SKILL.md) | İzinleri, bağımlılıkları, kimlik doğrulamayı, veri işlemeyi ve tehdit modelini inceler; yüksek riskli bulguları eskale eder; güvenlik düzeltmelerini doğrular. |
| [technical-writer-agent](skills/technical-writer-agent/technical-writer-agent-SKILL.md) | Dokümantasyon, API docs, kullanım kılavuzları, onboarding materyalleri ve sürüm notları üretir. |

## Düşünme modları

Roller bu iki moddan birini kullanır. Hangisi olduğu her becerinin başında yazar.

| Beceri | Ne yapar |
|---|---|
| [kimik3-thinking](skills/kimik3-thinking/kimik3-thinking-SKILL.md) | Kimi K3 tarzı ajantik, hızlı ve paralel düşünme/çalışma modu. |
| [opus55-thinking](skills/opus55-thinking/opus55-thinking-SKILL.md) | Opus 5.5 tarzı dikkatli, planlı ve verifikasyon odaklı düşünme modu. |
