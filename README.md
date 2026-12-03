# 🛡️ Awesome AI Coding & Agent Security

Yapay zekâ destekli kod geliştirme süreçlerini, kodlama ajanlarını, üçüncü parti skill/MCP eklentilerini ve LLM tabanlı sistemleri güvence altına almak için derlenmiş açık kaynak araçlar, güvenlik skill'leri ve referans standartlar koleksiyonu.

> 💡 **Uyumluluk:** Listelenen skill ve koruma araçlarının büyük çoğunluğu **Claude Code, Codex CLI, Cursor, DeepSeek** ve benzeri ajan tabanlı geliştirme ortamlarıyla kullanılabilir.

---

## 🔄 Güvenlik Yaşam Döngüsü

```mermaid
flowchart LR
    A["1. Kod Güvenliği ve Denetim"] --> B["2. Skill ve MCP Doğrulama"]
    B --> C["3. Çalışma Zamanı Koruması"]
    C --> D["4. Red Teaming ve Tespit"]
```

---

## 🧭 Hangi Senaryoda Hangisi? (Başlangıç Rehberi)

| Profil / İhtiyaç | Önerilen Başlangıç Seti |
| :--- | :--- |
| **Bireysel Geliştirici / Hızlı Proje** | `vbsec` + `cc-safety-net` + `ghostsecurity/skills` |
| **Üretim Ortamı & Ekip Çalışması** | `claude-code-owasp` + `security-audit-skill` + `trailofbits/skills` |
| **3. Parti Skill & MCP Kullananlar** | `SkillSpector` + `snyk/agent-scan` + `agentguard` |
| **AI Red Teaming & Güvenlik Testi** | `promptfoo` + `garak` + `PyRIT` |
| **Blue Team / SOC Ekipleri** | `agentic-attack-detections` |

---

## 📋 Hızlı Özet Tablosu

| # | Kategori | Araç / Repo | Ne İşe Yarar? |
| :-: | :--- | :--- | :--- |
| 1 | 🔍 Kod Güvenliği ve Denetim | [tanviet12/vbsec](https://github.com/tanviet12/vbsec) | Hızlı geliştirilen projelerde kod yazma aşamasında güvenlik taraması yapar. |
| 2 | 🔍 Kod Güvenliği ve Denetim | [agamm/claude-code-owasp](https://github.com/agamm/claude-code-owasp) | OWASP Top 10 ve ASVS kontrollerini kod inceleme sürecine entegre eder. |
| 3 | 🔍 Kod Güvenliği ve Denetim | [ghostsecurity/skills](https://github.com/ghostsecurity/skills) | Kod tabanında secret sızıntılarını, zafiyetleri ve bağımlılık risklerini tarar. |
| 4 | 🔍 Kod Güvenliği ve Denetim | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | Çok aşamalı güvenlik denetimi yapar ve bulguları karşıt doğrulamadan geçirir. |
| 5 | 🔍 Kod Güvenliği ve Denetim | [trailofbits/skills](https://github.com/trailofbits/skills) | Statik analiz, varyant analizi ve ileri seviye kod denetimi skill'leri sunar. |
| 6 | 🔍 Kod Güvenliği ve Denetim | [codexstar69/bug-hunter](https://github.com/codexstar69/bug-hunter) | Güvenlik açıklarını tespit eder ve otomatik düzeltme (*remediation*) uygular. |
| 7 | 🔍 Kod Güvenliği ve Denetim | [AgriciDaniel/pya](https://github.com/AgriciDaniel/pya) | Çoklu uzman ajanlı, varsayılan olarak çevrimdışı kod ve tedarik zinciri denetimi yapar. |
| 8 | 🔍 Kod Güvenliği ve Denetim | [anthropics/defending-code-reference-harness](https://github.com/anthropics/defending-code-reference-harness) | Otomatik zafiyet keşfi, doğrulama ve yama hattı için referans mimari sunar. |
| 9 | 🤖 Ajan, Skill ve MCP Güvenliği | [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | Üçüncü parti skill'leri kurulum öncesi gizli talimat ve veri sızıntısına karşı tarar. |
| 10 | 🤖 Ajan, Skill ve MCP Güvenliği | [snyk/agent-scan](https://github.com/snyk/agent-scan) | MCP sunucularını ve ajan araçlarını *tool poisoning* ve prompt enjeksiyonuna karşı denetler. |
| 11 | 🤖 Ajan, Skill ve MCP Güvenliği | [AxoraSecurity/agentguard](https://github.com/AxoraSecurity/agentguard) | Ajanların çalışma zamanındaki riskli dosya, secret ve sistem işlemlerini izler. |
| 12 | 🤖 Ajan, Skill ve MCP Güvenliği | [kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net) | Yıkıcı terminal ve Git komutlarını yürütülmeden önce (*PreToolUse*) engeller. |
| 13 | 🧪 AI Red Teaming & Test | [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | LLM ve ajan uygulamaları için otomatik güvenlik testi, red teaming ve değerlendirme yapar. |
| 14 | 🧪 AI Red Teaming & Test | [NVIDIA/garak](https://github.com/NVIDIA/garak) | LLM'lerde jailbreak, veri sızıntısı ve prompt enjeksiyonu taraması gerçekleştiren zafiyet tarayıcısıdır. |
| 15 | 🧪 AI Red Teaming & Test | [microsoft/PyRIT](https://github.com/microsoft/PyRIT) | Üretken yapay zekâ sistemleri için çok turlu otonom red teaming otomasyon çerçevesidir. |
| 16 | 🔵 Blue Team & Tespit | [ThreatDefence/agentic-attack-detections](https://github.com/ThreatDefence/agentic-attack-detections) | Ajan tabanlı saldırı çerçevelerini tespit etmek için KQL, Sigma ve YARA kuralları sunar. |

---

## 🔍 1. Kod Güvenliği ve Denetim

### 1. VBsec
- **Repo:** [tanviet12/vbsec](https://github.com/tanviet12/vbsec)
- **Odak:** Geliştirme sırasındaki hızlı güvenlik kontrolleri
- **Açıklama:** Sabit kodlanmış kimlik bilgileri, erişim kontrolü hataları, güvensiz JWT kullanımı ve enjeksiyon açıkları gibi hızlı geliştirme süreçlerinde sık karşılaşılan zafiyetleri kodlama aşamasında yakalamaya odaklanır.

### 2. OWASP Security Skill
- **Repo:** [agamm/claude-code-owasp](https://github.com/agamm/claude-code-owasp)
- **Odak:** OWASP Top 10 & ASVS uyumluluğu
- **Açıklama:** Giriş noktalarını ve güven sınırlarını haritalayarak kodu OWASP Top 10, OWASP ASVS ve 20'den fazla programlama diline özgü güvenlik kurallarına göre değerlendirir; triyaj yaklaşımıyla yanlış pozitif oranını düşürür.

### 3. Ghost Security Skills
- **Repo:** [ghostsecurity/skills](https://github.com/ghostsecurity/skills)
- **Odak:** AppSec, secret taraması ve bağımlılık analizi
- **Açıklama:** Kodlama ajanlarına depo bağlamı oluşturma, hassas anahtar sızıntılarını tespit etme, üçüncü parti paket risklerini inceleme ve doğrulanmış düzeltmeler önerme yeteneği kazandırır.

### 4. Cloudflare Security Audit Skill
- **Repo:** [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)
- **Odak:** Yapılandırılmış çok aşamalı güvenlik denetimi
- **Açıklama:** Mimari haritalama, tehdit sınıfı bazlı tarama ve bulguların bağımsız bir doğrulama aşamasından (*adversarial verification*) geçirilmesi prensibiyle çalışır; çıktıları doğrulanmış şema formatında raporlar.

### 5. Trail of Bits Skills
- **Repo:** [trailofbits/skills](https://github.com/trailofbits/skills)
- **Odak:** Modüler kod denetimi ve statik analiz
- **Açıklama:** CodeQL, Semgrep, varyant analizi ve spesifik zafiyet sınıflarına yönelik denetim süreçlerini modüler skill'ler hâlinde sunar; ihtiyaca göre yalnızca ilgili denetim modüllerinin yüklenmesine olanak tanır.

### 6. Bug Hunter
- **Repo:** [codexstar69/bug-hunter](https://github.com/codexstar69/bug-hunter)
- **Odak:** Çoklu ajan zafiyet keşfi ve otomatik düzeltme
- **Açıklama:** Güvenlik zafiyetlerini, mantık hatalarını ve çalışma zamanı problemlerini çoklu ajan rolleriyle analiz eder; yapılandırılmış bulgular üzerinden izole bir dalda (*branch*) otomatik yama stratejisi üretir.

### 7. PYA (Protect Your Ass)
- **Repo:** [AgriciDaniel/pya](https://github.com/AgriciDaniel/pya) *(eski adıyla `claude-cybersecurity`)*
- **Odak:** Çevrimdışı kapsamlı güvenlik ve tedarik zinciri denetimi
- **Açıklama:** Varsayılan olarak çevrimdışı çalışan, salt okunur (*read-only*) uzman ajanlarla kod, Dockerfile, kilit dosyaları (*lockfile*) ve yerel tehdit akışı üzerinden güvenlik değerlendirmesi gerçekleştiren eklentidir.

### 8. Anthropic Defending Code Reference Harness
- **Repo:** [anthropics/defending-code-reference-harness](https://github.com/anthropics/defending-code-reference-harness)
- **Odak:** Kurumsal güvenlik otomasyonu referans mimarisi
- **Açıklama:** Keşif, tarama, yalıtılmış ortamda (*sandbox*) doğrulama, raporlama ve yama (*Recon → Find → Verify → Report → Patch*) döngüsünü kendi altyapısında kurmak isteyen ekipler için açık kaynaklı referans uygulama sunar.

---

## 🤖 2. Ajan, Skill ve MCP Güvenliği

### 9. NVIDIA SkillSpector
- **Repo:** [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector)
- **Odak:** Kurulum öncesi skill güvenlik taraması
- **Açıklama:** Üçüncü parti skill ve talimat dosyalarını sisteme eklemeden önce tarar; gizli prompt enjeksiyonları, yetki yükseltme girişimleri, veri sızdırma kalıpları, YARA imzaları ve zafiyetli bağımlılıkları raporlar.

### 10. Snyk Agent Scan
- **Repo:** [snyk/agent-scan](https://github.com/snyk/agent-scan) *(eski adıyla `invariantlabs-ai/mcp-scan`)*
- **Odak:** MCP sunucusu ve ajan aracı güvenliği
- **Açıklama:** Yerel geliştirme ortamlarındaki ajan yapılandırmalarını ve MCP sunucularını otomatik keşfeder; araç zehirlenmesi (*tool poisoning*), çapraz kaynaklı araç gölgeleme (*tool shadowing*) ve gizli komut kalıplarına karşı denetler.

### 11. AgentGuard
- **Repo:** [AxoraSecurity/agentguard](https://github.com/AxoraSecurity/agentguard)
- **Odak:** Çalışma zamanı (*runtime*) ajan koruması
- **Açıklama:** Kodlama ajanlarının yerel ortamda gerçekleştirdiği hassas dosya/secret okumaları, şüpheli sistem çağrıları ve riskli eklenti davranışlarını çalışma anında denetleyen güvenlik izleyicisidir.

### 12. CC Safety Net
- **Repo:** [kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)
- **Odak:** Ön-yürütme (*PreToolUse*) terminal güvenliği
- **Açıklama:** Ajanın terminal araç çağrılarını semantik olarak ayrıştırarak `rm -rf`, `git reset --hard`, zorunlu push veya `.env`/SSH anahtarı okuma gibi yıkıcı ve yetkisiz işlemleri çalışmadan önce durdurur.

---

## 🧪 3. AI Red Teaming & Değerlendirme

### 13. Promptfoo
- **Repo:** [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo)
- **Odak:** Otomatik red teaming ve CI/CD güvenlik değerlendirmesi
- **Açıklama:** Prompt enjeksiyonu, PII sızıntısı, yetkisiz araç çağrısı ve politika ihlalleri için otomatik test senaryoları çalıştırır; CI/CD süreçlerine entegre edilerek model ve ajan değişikliklerinde regresyon kontrolü sağlar.

### 14. NVIDIA Garak
- **Repo:** [NVIDIA/garak](https://github.com/NVIDIA/garak)
- **Odak:** LLM zafiyet taraması
- **Açıklama:** Dil modellerini ve model uç noktalarını jailbreak, halüsinasyon, veri sızıntısı, zararlı içerik üretimi ve enjeksiyon saldırılarına karşı kapsamlı sondalarla (*probes*) sistematik biçimde test eder.

### 15. Microsoft PyRIT
- **Repo:** [microsoft/PyRIT](https://github.com/microsoft/PyRIT)
- **Odak:** Çok turlu otonom AI red teaming
- **Açıklama:** Güvenlik araştırmacıları ve mühendisler için üretken yapay zekâ ve ajan sistemlerine yönelik otomatik, çok adımlı saldırı senaryoları oluşturma ve risk skorlama altyapısı sunar.

---

## 🔵 4. Blue Team & Tespit Mühendisliği

### 16. Agentic Attack Detections
- **Repo:** [ThreatDefence/agentic-attack-detections](https://github.com/ThreatDefence/agentic-attack-detections)
- **Odak:** SIEM/XDR tespit kuralları ve tehdit avcılığı
- **Açıklama:** Otonom ve yapay zekâ destekli saldırı çerçevelerinin davranışsal izlerini yakalamak üzere **Microsoft Sentinel** ve **Defender XDR** için KQL sorguları; ek olarak Sigma, YARA, Suricata/Zeek kuralları ve STIX göstergeleri içerir.

---

## 📚 Referans Standartlar ve Tehdit Modelleri

- **[OWASP GenAI Security Project](https://genai.owasp.org/):** LLM ve ajan tabanlı sistemlere yönelik Top 10 risk listeleri, mimari kılavuzlar ve savunma kontrol listeleri.
- **[OWASP Agentic Skills Top 10](https://github.com/OWASP/www-project-agentic-skills-top-10):** Kodlama ajanları ve üçüncü parti skill ekosistemlerine özgü güvenlik riskleri sınıflandırması.
- **[MITRE ATLAS](https://atlas.mitre.org/):** Yapay zekâ sistemlerine yönelik gerçek dünya saldırı taktik ve tekniklerinin bilgi tabanı.

---

## 🤝 Katkıda Bulunun

Yeni bir açık kaynak araç, güvenlik skill'i veya tespit kuralı deposu önermek için issue açabilir veya pull request gönderebilirsiniz. Önerilerin aktif bakımı yapılan, açık kaynaklı ve doğrudan AI kodlama/ajan güvenliği odağına sahip olması beklenir.
