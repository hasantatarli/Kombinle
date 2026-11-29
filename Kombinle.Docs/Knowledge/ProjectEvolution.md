# Project evolution

Bu kronoloji sohbetlerden geri getirilen kararlar ve mevcut repo dokümanlarının sentezidir; tam sohbet arşivi değildir.

- 12 Ocak 2026: dolap fotoğrafları + hava + mekân + aktivite fikri; gerektiğinde bütçeye göre satın alma önerisi gelecekteki ürün fikri. Hedef kullanıcı → 60 saniye yolculuğu → ürün pusulası.
- 16 Ocak: H2.3a anlamlı ve signature-unique alternatifler; generator/scorer/ranker ile decision summary sorumluluk ayrımı. İlk teknik roadmap: in-memory MVP → JSON OccasionCatalog ve validation → daha sonra DB/admin/versioning/A-B (öneri, teslim taahhüdü değil).
- 23 Ocak: üyelik öncesi P0, 60 saniye UX contract; pre/post-membership matrix ve C0 JSON externalization planı.
- İlk engine evrimi: Generate → Score → Rank, Anchor/Supporter/Slot, hard/soft requirements, bounded variants, fallback ve açıklamalar. RuleEngine'den ayrılma önceki sohbet özetinde kayıtlı; kesin commit tarihi doğrulanmadı.
- Nisan: API decision contract, Safe/Warning/HardFail, context health, RecommendedAlternative yalnızca Poor durumda; category-based/gender-independent yaklaşım.
- 15 Mayıs: kullanılabilir MVP için wardrobe management, persistent profiles, session flow ve outfit history hedefleri. AI/photo tagging ilk MVP dışında. Bunlar plan, tamamlanmış özellikler değil.
- Mayıs: Open-Meteo, şehir ve override UX, JSON wardrobe profiles, deterministic rotation, category catalog, trait/slot/group ayrımı; 25 Mayıs taxonomy-driven generation migration (Milestones).
- 26 Mayıs: casual anchor allowedSlots; formal/smart allowedCategories ile occasion karakterini koruma yaklaşımı.
- Haziran ve sonrası: style/thermal ayrımı, category string ID migration, Polo ve geniş erkek gardırop, summer guardrails, category-first diversity. Güncel kodda normal generation gruplaması var; TopBottom eşdeğeri yok.
- 29 Kasım: dokümantasyon baseline; runtime değişikliği yok.

İlk roadmap ile güncel öncelikleri karıştırma. Güncel çalışma için CurrentTask ve ChatGPTReview.
