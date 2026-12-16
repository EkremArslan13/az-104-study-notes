# AZ-104: Microsoft Azure Administrator — Study Notes

Bu depo, **AZ-104 (Microsoft Azure Administrator)** sınavına hazırlanırken çıkardığım **kendi özgün Türkçe çalışma notlarımı**, sınav ipuçlarını ve faydalandığım **ücretsiz resmî Microsoft Learn kaynaklarını** içerir.

> [!NOTE]
> Bu repodaki tüm notlar kendi çalışma özetlerimden oluşmaktadır. Herhangi bir telifli ders görseli, video karesi veya sınav sorusu (dump) içermez; tüm resmî doküman ve eğitim bağlantıları doğrudan **Microsoft Learn**'e yönlendirir.

---

## 🎯 Resmî Microsoft Learn Kaynakları (Ücretsiz)

| Konu / Alan | Resmî Kaynak |
| :--- | :--- |
| **AZ-104 Sınav Genel Bakış & Ücretsiz Deneme Sınavı** | [Microsoft Certified: Azure Administrator Associate](https://learn.microsoft.com/credentials/certifications/azure-administrator/?wt.mc_id=studentamb_696855) |
| **Öğrenciler İçin Ücretsiz \$100 Azure Kredisi** | [Azure for Students (Kredi Kartsız)](https://azure.microsoft.com/free/students/?wt.mc_id=studentamb_696855) |
| **Bölüm 1: Azure Yöneticileri İçin Önkoşullar** | [AZ-104: Prerequisites for Azure Administrators](https://learn.microsoft.com/training/paths/az-104-administrator-prerequisites/?wt.mc_id=studentamb_696855) |
| **Bölüm 2: Kimlik ve İdare Yönetimi (Öğrenme Yolu)** | [AZ-104: Manage Identities and Governance in Azure](https://learn.microsoft.com/training/paths/az-104-manage-identities-governance/?wt.mc_id=studentamb_696855) |
| **Modül: Microsoft Entra ID Temelleri** | [Understand Microsoft Entra ID](https://learn.microsoft.com/training/modules/understand-azure-active-directory/?wt.mc_id=studentamb_696855) |
| **Modül: Azure RBAC ile Kaynak Güvenliği** | [Secure Your Azure Resources with Azure RBAC](https://learn.microsoft.com/training/modules/secure-azure-resources-with-rbac/?wt.mc_id=studentamb_696855) |
| **Ön Hazırlık (AZ-900)** | [Azure Fundamentals (AZ-900)](https://learn.microsoft.com/credentials/certifications/azure-fundamentals/?wt.mc_id=studentamb_696855) |

---

## 📚 Çalışma Notları (Bölüm Bölüm)

### 1. Microsoft Entra ID & Kimlik Yönetimi
- **Tenant vs. Entra ID Directory (1:1):** Kiracı (Tenant) kaynak yönetimi ve faturalandırma yapısını kapsarken, Entra ID dizini kimlik ve erişim yönetiminden sorumludur.
- **Authentication vs. Authorization:** *Authentication* kullanıcının kim olduğunu doğrulamasıdır; *Authorization* (RBAC vb.) doğrulanan kimliğe hangi kaynaklarda ne yetki verileceğidir.
- **ADDS → Entra ID:** Şirket içi Active Directory (Kerberos, NTLM, LDAP, GPO) yapısının bulutta OpenID Connect, OAuth 2.0, REST API ve Conditional Access gibi modern ilkelere evrilmiş halidir.
- **Security Principals vs. Service Principals:**
  - *Security Principals:* Kullanıcılar, gruplar ve cihazlar. (En iyi pratik: İzinleri kullanıcıya değil her zaman **Security Group**'a ver; M365 grupları RBAC için kullanılmaz.)
  - *Service Principals:* Uygulamalar ve **Managed Identities** (System-assigned / User-assigned).
- **Hibrit Eşitleme:**
  - *Entra Connect Cloud Sync:* PaaS tabanlıdır, şirket içinde ekstra sunucu bakımı gerektirmez.
  - *Entra Connect Sync:* Şirket içi sunucuya kurulur, daha ayrıntılı eşitleme kontrolü sunar.
- **Lisanslama Farkları (Sınav Notu):**
  - *Free:* Temel dizin hizmetleri.
  - *Entra ID P1:* **Dynamic Groups** ve **Conditional Access** için gereken minimum lisans.
  - *Entra ID P2:* **Identity Protection** ve **PIM (Privileged Identity Management)** ekler.
- **B2B & B2C:** B2B konuk davetlerinde kimlik doğrulama kullanıcının kendi ana kiracısında, RBAC yetkilendirmesi ise davet eden kiracıda yapılır.
- **Parola Güvenliği (Length over Strength):** Kısa ve karmaşık parolalar yerine uzun parola ifadeleri (*passphrase*) önerilir.

> İlgili Modül: [Understand Microsoft Entra ID](https://learn.microsoft.com/training/modules/understand-azure-active-directory/?wt.mc_id=studentamb_696855)

---

### 2. Azure Çekirdek Mimarisi, Yönetişim (Governance) ve Azure Policy
- **Hiyerarşi:** `Tenant Root` → `Management Groups` (en fazla 7 katman, 10.000 grup) → `Subscriptions` (faturalandırma sınırı) → `Resource Groups` (ortak yaşam döngüsü önerilir) → `Resources`.
- **Kalıtım (Inheritance) Farkı (Sınav Tuzağı):**
  - **RBAC izinleri** ve **Resource Locks** (ReadOnly / CanNotDelete) alt kaynaklara **miras geçer**.
  - **Tags (Etiketler)** alt kaynaklara **miras geçmez** (bir nesnede en fazla 50 etiket bulunabilir). Etiketlemeyi zorunlu kılmak için **Azure Policy** kullanılır.
- **Regions, Availability Zones & Region Pairs:**
  - Bir bölgedeki (*Region*) veri merkezleri arası yayınlanan gecikme `≤ 2 ms` hedeflenir.
  - *Availability Zones:* Bölge içi veri merkezi yedekliliği sağlar (bölge numaraları kullanıcıya göre farklı eşlenebilir).
  - *Region Pairs:* Tüm bölgenin devre dışı kalmasına karşı Microsoft tarafından yönetilen eşleşmiş bölgelerdir.
- **Azure Policy & Initiatives:**
  - Kaynak oluşturma/güncelleme isteklerini ARM katmanında denetleyen JSON tabanlı uyumluluk kurallarıdır (ör. izin verilen SKU boyutları, bölge kısıtı, zorunlu etiket).
  - *Initiative:* Birden fazla Policy tanımını tek pakette gruplar (ör. GDPR, HIPAA).

> İlgili Öğrenme Yolu: [AZ-104: Manage Identities and Governance in Azure](https://learn.microsoft.com/training/paths/az-104-manage-identities-governance/?wt.mc_id=studentamb_696855)

---

### 3. Azure Role-Based Access Control (RBAC)
- **Temel Model:** `Kim (Security Principal)` + `Ne (Role Definition)` + `Nerede (Scope)`.
- **Temel Yerleşik Roller:**
  - *Reader:* Yalnızca görüntüler, değişiklik yapamaz.
  - *Contributor:* Kaynakları oluşturur, düzenler, siler; **izin/rol değiştiremez**.
  - *Owner:* Tam yetki + rol ve RBAC ataması yapabilir.
- **İzin Mantığı:** Azure *secure by default* (varsayılan kapalı) çalışır. Grup üyeliklerinden gelen izinler birikir; ancak açık bir **Deny** (veya `NotActions`) kuralı her zaman izinlerin önüne geçer.
- **Önemli Ayrım:** Azure RBAC rolleri (kaynak yönetimi) ile Microsoft Entra ID rolleri (kimlik/dizin yönetimi) birbirinden farklı rol kümeleridir.

> İlgili Modül: [Secure Your Azure Resources with Azure RBAC](https://learn.microsoft.com/training/modules/secure-azure-resources-with-rbac/?wt.mc_id=studentamb_696855)

---

### 4. Azure Kaynak Yönetimi, Cloud Shell ve IaC (ARM & Bicep)
- **Yönetim Araçları:** Azure Portal (GUI), Azure PowerShell, Azure CLI (Bash), ARM Templates (JSON) ve Bicep. Tüm yönetim istekleri **Azure Resource Manager (ARM)** üzerinden ilgili Resource Provider'a iletilir.
- **Azure Cloud Shell:** Tarayıcıdan erişilir, PowerShell ve Bash destekler; ilk kullanımda kalıcı dosya depolaması için bir Storage Account oluşturur.
- **Infrastructure as Code (IaC):**
  - Altyapıyı tekrarlanabilir, hızlı ve tutarlı şekilde kod/şablonla dağıtmayı sağlar.
  - **ARM Template Bileşenleri:** `schema`, `parameters` (dışarıdan alınan değerler), `variables` (şablon içi değerler), `functions` (`concat()`, `uniqueString()`, `toLower()`), `resources`, `outputs`.
  - **Bicep:** ARM şablonlarına göre daha sade, okunabilir ve kompakt bir sözdizimi sunar.
- **Kritik Ayrım:** IaC altyapıyı (VM, Network, Storage vb.) yeniden oluşturur; **veriyi yedekleyen Backup'ın yerini tutmaz.**

> İlgili Öğrenme Yolu: [AZ-104: Prerequisites for Azure Administrators](https://learn.microsoft.com/training/paths/az-104-administrator-prerequisites/?wt.mc_id=studentamb_696855)

---

## 💡 Sınav İçin Hızlı Hatırlatmalar
1. Ek bilgi verilmediğinde **varsayılan (default) değerleri** esas al.
2. Birden fazla doğru çözüm varsa **en az yönetim çabası** (*minimum administrative effort*) gerektireni seç.
3. Lisans ve katman tablolarında yalnızca **ayırt edici farklara** odaklan (ör. Dynamic Group / Conditional Access = min. P1).
4. Etiketler miras geçmez; izinler ve kilitler miras geçer.

---

*Hazırlayan: [Ekrem Arslan](https://www.linkedin.com/in/ekremarslan13/) — Öğrenmeye, üretmeye ve kendimi geliştirmeye tam gaz devam! 💻🔥*
